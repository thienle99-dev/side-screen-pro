# SideScreen Rust Cross-Platform Rewrite — Design Spec

## Overview

Rewrite SideScreen from Swift (macOS host) + Kotlin (Android client) to a Rust-based cross-platform architecture. The goal is to support multiple host platforms (macOS, Windows, Linux) and multiple client platforms (Android, iOS/iPadOS, Windows) from a shared codebase.

**Priority:** Client first (Windows → Android → iOS), then hosts later.

**Framework:** Rust + egui (via eframe) + wgpu for rendering. Platform-specific video decode/encode via FFI.

**Protocol:** Keep the existing custom TCP binary protocol unchanged for backward compatibility with the current Swift host.

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│                   sidescreen-ui                  │
│              (egui + wgpu rendering)             │
│         Connection screen, settings, stats       │
├─────────────────────────────────────────────────┤
│                 sidescreen-core                  │
│     Protocol, connection mgmt, frame buffer,     │
│     settings, platform abstraction traits        │
├──────────┬──────────┬───────────────────────────┤
│ platform │ platform │ platform                   │
│ -android │  -ios    │ -windows                   │
│ MediaCodec│VideoTB  │ Media Foundation           │
│ + NDK    │ + Metal  │ + D3D11                    │
└──────────┴──────────┴───────────────────────────┘
```

### Crate Structure

- `sidescreen-core` — Shared library: TCP protocol, frame parsing, touch event serialization, connection state machine, settings model
- `sidescreen-ui` — egui-based UI: connection screen, settings panel, stats overlay, video texture display
- `sidescreen-platform-android` — Android: MediaCodec H.265 decoding via NDK, SurfaceTexture → wgpu texture, touch event capture
- `sidescreen-platform-ios` — iOS: VideoToolbox decoding, Metal texture interop, touch event capture
- `sidescreen-platform-windows` — Windows: Media Foundation H.265 decoding, D3D11 texture, touch/mouse input
- `sidescreen-platform-desktop` — Shared desktop utilities (for future macOS/Linux hosts)

### Core Platform Traits

```rust
pub trait VideoDecoder: Send {
    fn decode(&mut self, nal_data: &[u8]) -> Result<DecodedFrame>;
    fn flush(&mut self) -> Result<()>;
}

pub trait PlatformBridge: Send {
    fn create_decoder(&self, width: u32, height: u32) -> Result<Box<dyn VideoDecoder>>;
    fn upload_frame_to_texture(&self, frame: &DecodedFrame, texture: &wgpu::Texture) -> Result<()>;
}
```

---

## Core Protocol & Networking (`sidescreen-core`)

### Message Types (unchanged from current implementation)

**Endianness note:** Host→Client messages generally use big-endian integers (video frame, display config), except Pong (`0x05`) which uses little-endian to match the Ping timestamp format it echoes. Client→Host messages (touch, ping) use little-endian for all fields including floats and integers. This matches the existing Kotlin client which uses `ByteOrder.LITTLE_ENDIAN` for outbound messages.

| Type byte | Name | Direction | Format | Endianness |
|-----------|------|-----------|--------|------------|
| `0x00` | Video frame | Host→Client | `[type:1][size:4][H.265 NAL data:N]` | BE |
| `0x01` | Display config | Host→Client | `[type:1][width:4][height:4][rotation:4]` | BE |
| `0x02` | Touch event | Client→Host | `[type:1][pointerCount:1][x1:4f][y1:4f][...xN:4f][yN:4f][action:4]` (max 2 pointers, total: 14 or 22 bytes) | LE |
| `0x03` | Reserved | — | — | — |
| `0x04` | Ping | Client→Host | `[type:1][timestamp:8]` | LE |
| `0x05` | Pong | Host→Client | `[type:1][timestamp:8]` | LE |

**Message sizes:** Video frame (`0x00`) has variable length encoded in its 4-byte size field. Display config (`0x01`) is always 13 bytes. Touch event (`0x02`) is `2 + pointerCount*8 + 4` bytes (14 bytes for 1 pointer, 22 bytes for 2 pointers). `pointerCount` is capped at 2 — the protocol does not support more than 2 simultaneous touch points. Ping/Pong are always 9 bytes.

**Unknown message types:** If the client receives an unrecognized type byte, it should log a warning and disconnect gracefully, since the message length cannot be determined. Attempt reconnection via the standard backoff strategy.

### Core Modules

```
sidescreen-core/
├── src/
│   ├── lib.rs
│   ├── protocol.rs      # Message parsing/serialization (zero-copy where possible)
│   ├── connection.rs     # TCP client state machine
│   ├── frame_buffer.rs   # Ring buffer for decoded frames, backpressure
│   ├── touch.rs          # Touch event model + serialization
│   ├── settings.rs       # Shared settings model
│   └── stats.rs          # FPS/bitrate/latency tracking
```

### Connection State Machine

```
Disconnected → Connecting → WaitingForConfig → Streaming → Disconnected
                                                    ↕
                                              Reconnecting
```

Uses `tokio` for async TCP. The client connects, receives the display config message first, initializes the decoder with the correct resolution, then enters the streaming loop.

---

## Video Decoding & Rendering Pipeline

### Frame Flow

```
TCP Stream → Protocol Parser → NAL Unit Extractor → Platform Decoder → Texture Upload → egui/wgpu Render
```

### Per-Platform Decoder Strategy

| Platform | Decoder API | Texture Path | Notes |
|----------|------------|--------------|-------|
| Android | MediaCodec (via NDK/JNI) | SurfaceTexture → OES → wgpu | Hardware H.265, `android-activity` crate |
| iOS | VideoToolbox (via objc2 FFI) | CVPixelBuffer → Metal → wgpu | Hardware H.265, zero-copy Metal interop |
| Windows | Media Foundation (via windows-rs) | IMFSample → D3D11Texture2D → wgpu | Hardware H.265, DXVA2 acceleration |

### Backpressure

1. TCP reader task receives raw bytes, parses protocol messages
2. Video frames go into a bounded channel (`tokio::sync::mpsc`, capacity 3)
3. Decoder task pulls from channel, decodes, produces `DecodedFrame`
4. Render thread picks up latest frame (dropping stale ones if behind)
5. Frame is uploaded as a wgpu texture and drawn as a fullscreen quad in egui

### NAL Unit Handling

The existing protocol sends Annex-B formatted H.265 (start codes `00 00 00 01`). The Rust parser extracts VPS/SPS/PPS from keyframes and feeds them to the decoder's configure step, then streams slice NALs for each frame.

### Rendering

- egui renders the settings UI
- Video surface is a `wgpu::Texture` displayed as an `egui::Image` or a custom paint callback for fullscreen rendering
- Stats overlay (FPS, bitrate, latency) drawn as egui widgets on top of the video

---

## Touch Input

### Client-Side Touch Model

```rust
pub struct TouchEvent {
    pub pointer_count: u8,
    pub points: [(f32, f32); 2],  // normalized 0.0-1.0
    pub action: TouchAction,       // Down=0, Move=1, Up=2
}
```

### Per-Platform Capture

- Android: `MotionEvent` via native activity
- iOS: `UITouch` events on the video view
- Windows: `WM_POINTER` / `WM_TOUCH` messages

Client normalizes touch coordinates to 0.0–1.0 relative to the video surface, serializes using the existing binary protocol (`0x02` message type). No gesture interpretation on the client — that stays on the host side.

### Latency Measurement

Client sends `0x04` ping with timestamp every second. Host echoes back as `0x05` pong. Client measures RTT for stats overlay.

---

## UI Design (`sidescreen-ui`)

### Connection Screen

- Server IP/hostname input (default: `localhost`)
- Port input (default: `8080`)
- Connect/Disconnect button
- Connection status indicator
- Recent connections list (persisted)

### Streaming View (fullscreen)

- Video rendered as fullscreen wgpu texture
- Floating stats overlay (toggle): FPS, bitrate, latency, resolution
- Settings gear icon → opens settings panel as overlay

### Settings Panel

- Stats display toggle
- Reconnect behavior (auto-reconnect on/off)
- Buffer size adjustment

### Platform Behavior

- Mobile (Android/iOS): immersive fullscreen
- Windows desktop: resizable window

### egui Integration

- `eframe` as app framework (wraps winit + wgpu + egui)
- Android: `eframe` via `android-activity` crate
- iOS: `eframe` via `winit` iOS backend
- Windows: native window via winit

**Mobile maturity risk:** eframe on Android (via `android-activity`) is functional but has rough edges around lifecycle management (pause/resume), system bars, and orientation changes. eframe on iOS (via winit) is even less mature — App Store shipping with this stack is largely uncharted.

**Mitigation strategy:**
- Phase 1 (Windows) validates the core Rust architecture with no mobile risk
- Phase 2 (Android) is the first mobile test — if eframe proves too limiting, the fallback is to use a thin native Kotlin/Jetpack Compose shell for UI with the Rust core as a shared library via JNI (same architecture, just swap the UI layer)
- Phase 3 (iOS) — if eframe iOS is not viable, fallback to a thin SwiftUI shell with the Rust core as a static library via C FFI
- The Rust core (`sidescreen-core`) and platform decoder crates are UI-agnostic by design, so swapping the UI layer does not require rewriting the video pipeline

### Persistence

Settings and recent connections via `serde` + platform-appropriate storage:
- Android/iOS: app data directory
- Windows: `%APPDATA%/SideScreen/`

---

## Build & Cross-Compilation

### Workspace Layout

```
sidescreen-rs/
├── Cargo.toml              # workspace root
├── crates/
│   ├── sidescreen-core/    # shared protocol, networking, settings
│   ├── sidescreen-ui/      # egui UI + wgpu rendering
│   ├── platform-android/   # MediaCodec decoder, Android activity
│   ├── platform-ios/       # VideoToolbox decoder, iOS app
│   └── platform-windows/   # Media Foundation decoder, Win32
├── apps/
│   ├── android/            # Android Gradle wrapper + Rust NDK build
│   ├── ios/                # Xcode project shell for iOS
│   └── desktop/            # Desktop binary (Windows/macOS/Linux)
```

### Build Targets

| Platform | Target triple | Build tool | Output |
|----------|--------------|------------|--------|
| Windows | `x86_64-pc-windows-msvc` | `cargo build` | `.exe` |
| Android | `aarch64-linux-android` | `cargo-ndk` + Gradle | `.apk` / `.aab` |
| iOS | `aarch64-apple-ios` | `cargo-xcode` or manual | `.app` via Xcode |
| macOS (future) | `aarch64-apple-darwin` | `cargo build` | `.app` bundle |
| Linux (future) | `x86_64-unknown-linux-gnu` | `cargo build` | binary |

### Key Dependencies

- `tokio` — async runtime for TCP networking
- `egui` + `eframe` — UI framework
- `wgpu` — GPU rendering (video texture + egui backend)
- `serde` + `serde_json` — settings serialization
- `tracing` — structured logging
- `windows-rs` — Windows API bindings (Media Foundation, D3D11)
- `ndk` / `jni` — Android NDK bindings
- `objc2` — iOS/macOS Objective-C FFI

---

## Implementation Phases

### Phase 1: Windows Client (first priority)

Build `sidescreen-core` + `sidescreen-ui` + `platform-windows`. Validates the entire Rust architecture on the easiest platform to develop and debug.

### Phase 2: Android Client

Add `platform-android`. MediaCodec decoding via NDK, Android activity integration with eframe.

### Phase 3: iOS Client

Add `platform-ios`. VideoToolbox decoding via objc2, iOS app shell via Xcode.

### Phase 4: Host Platforms (future)

Host-side crates for macOS, Windows, and Linux. Each requires OS-specific APIs:
- macOS: CGVirtualDisplay, ScreenCaptureKit, VideoToolbox encoding, CGEvent injection
- Windows: IddCx virtual display driver, DXGI Desktop Duplication, Media Foundation encoding
- Linux: Virtual framebuffer / KMS, PipeWire/X11 capture, VA-API/NVENC encoding

---

## Error Handling

- Connection errors: auto-reconnect with exponential backoff (1s, 2s, 4s, max 30s). Backoff resets to 1s after a successful connection reaches the Streaming state.
- Decode errors: log and skip frame, request keyframe if available
- Render errors: fall back to software rendering if wgpu hardware backend fails

## Testing Strategy

- `sidescreen-core`: unit tests for protocol parsing, connection state machine, frame buffer
- Integration tests: mock TCP server sending pre-recorded H.265 frames
- Platform crates: manual testing on each target device
- CI: Windows + Linux builds via GitHub Actions (iOS/Android require specialized runners)
