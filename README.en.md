# QV USB Device Manager (VNewCam)

English | [简体中文](README.md)

Create **real USB cameras and microphones** on Windows. The devices are enumerated at the system level by a **self-developed USB bus driver**, so to OBS, Zoom/Teams, WeChat, TikTok Live Studio, browsers and PotPlayer they are indistinguishable from a physical UVC / UAC device — no per-application adaptation, no process injection, no API hooking.

![Main window: several virtual cameras with live state, source and streaming progress](assets/img/hero-list.webp)

## Download

The latest package is published under **[Releases](https://github.com/fredliujq/QVDevice/releases/latest)** of this repository. Extract it and run `VNewCam.exe`; to upgrade, extract over the existing program folder.

| | |
| --- | --- |
| OS | Windows 7 SP1 / 10 / 11 (x64) |
| Runtime | .NET Framework 4.8 required on Windows 7 |
| Disk | ~120 MB extracted (FFmpeg runtime DLLs and driver files included) |
| Privileges | Administrator rights are required to install the driver |
| Driver signing | Not code-signed yet — **Windows test signing must be enabled** |

First run: sign in → enable test signing in the wizard and reboot → install the driver → add a camera and mount it. Full steps: <http://47.77.220.154/guide.html>.

> Windows 7 is limited to USB 2.0 and UVC 1.0 / 1.1. After enabling test signing, the "Test Mode" watermark on the desktop is expected.

## Why "a real USB device"

| | Application-level virtual camera | QV (this project) |
| --- | --- | --- |
| Mechanism | DirectShow virtual source / DLL injection | Device nodes created by a bus driver |
| Who can see it | Only DirectShow-based software | Anything that enumerates UVC / UAC devices |
| Device Manager | Not listed | Real camera / audio nodes appear |
| Target-app support | Adapted one app at a time | Guaranteed by the USB standard |

The bus driver reports a complete set of USB descriptors — device, configuration, interface association, video control / video streaming interfaces and frame descriptors. The host-side `usbvideo.sys` / `usbaudio.sys` enumerate and start the stream exactly as they would for real hardware, so the limits are the limits of USB itself, not of an application-layer shim.

## Highlights

### 1. Self-developed USB bus driver

- A dedicated bus driver with independent device nodes; **up to 16 ports** mounted concurrently;
- Per-port choice of **USB 2.0 High-Speed** or **USB 3.0 SuperSpeed**;
- **UVC 1.0 / 1.1** plus **UVC 1.5 Frame-Based**, with both isochronous and bulk transfer paths implemented;
- Version, serial number and vendor strings are served through USB string descriptors — Device Manager shows the name you set;
- Descriptors are signed by the server and verified in-kernel with ECDSA P-256 under a limited validity window, so copying the program to another machine does not yield working devices.

### 2. Multiple frame formats, with zero-transcode pass-through

A single virtual camera can declare **a primary and a secondary format** (for example H.265 + MJPEG); each host application picks the one it supports, so players and the built-in Camera app can coexist.

| Format | UVC descriptor | Typical consumers | Notes |
| --- | --- | --- | --- |
| **H.265 / HEVC** | Frame-Based (GUID `HEVC`), Annex B | OBS, PotPlayer, VLC | Lowest bitrate at a given resolution; 4K / high frame rate friendly |
| **H.264** | Frame-Based (GUID `H264`), Annex B | OBS, PotPlayer, VLC | The most widely supported compressed format |
| **MJPEG** | `VS_FORMAT_MJPEG` | Windows Camera, conferencing apps, browsers | Intra-frame, single frame decodable, best compatibility |
| **YUY2** | `VS_FORMAT_UNCOMPRESSED` | Nearly every UVC application | Uncompressed 4:2:2, no decode cost, bandwidth hungry |
| **NV12** | `VS_FORMAT_UNCOMPRESSED` (GUID `NV12`) | Hardware-oriented pipelines | Uncompressed semi-planar 4:2:0, `W*H*3/2` bytes per frame |

**Zero-transcode pass-through**: when the source already produces H.264 / H.265 and the virtual camera declares the same codec, access units are handed to the driver as-is — no decode, no re-encode, negligible CPU. Network streams, OBS output and local HEVC files all benefit.

![Add camera: 4K, H.265 primary + MJPEG secondary, USB 3.0, UVC 1.5](assets/img/addcam-obs.webp)

### 3. Resolution and frame rate: 4K@60 and beyond, as far as the hardware goes

Resolution and frame rate are **editable fields**, preset up to `3840x2160` and `120` fps. What you can actually sustain depends on USB bandwidth and the codec hardware.

- Defaults: 3840×2160@30 on USB 3.0, 1920×1080@30 on USB 2.0 — both adjustable;
- 4K@60+ works with a compressed format such as H.264 / H.265 (uncompressed YUY2 at 4K needs more than USB 3.0 can carry);
- The first-run wizard benchmarks the machine's **hardware decode / encode** capability with a built-in 1080p clip and recommends a combination that will actually hold.

### 4. Five kinds of sources

| Source | Form | Notes |
| --- | --- | --- |
| Local video files | File or playlist | Looping, multiple files; new material can be filtered by resolution / frame rate / codec |
| Desktop / window | Full screen or a specific window | Captured and encoded directly |
| Network stream | `rtsp://` `rtmp://` `http(s)://` HLS `udp://` MPEG-TS | Connected when the stream starts, with back-off reconnect |
| Local camera / capture card | DirectShow capture device | Turn a USB camera, capture card or HDMI grabber into a virtual camera |
| OBS shared memory | Requires the OBS plugin | Lowest latency; OBS output goes straight into the virtual camera |

### Also

- **Virtual microphone**: one audio track per camera, or standalone microphones; audio file sources, sample rate (48000 / 44100 / 32000 …), channels and volume;
- **16 concurrent devices**, each feeding a different application;
- **Incremental in-client updates**: only files that actually changed are downloaded;
- **Bilingual UI** (Chinese / English) with light and dark themes.

## Screenshots

| | |
| --- | --- |
| ![Five source types](assets/img/addcam-source-types.webp) | ![Format and frame rate](assets/img/addcam-format.webp) |
| Five source types | Primary / secondary format, resolution and fps |
| ![Desktop and window source](assets/img/addcam-desktop.webp) | ![Codec settings](assets/img/settings-codec.webp) |
| Desktop and window source | Hardware decoder / encoder settings |
| ![PotPlayer playing H.265](assets/img/player-h265-frame.webp) | ![Windows Camera with OBS output](assets/img/win-camera-obs.webp) |
| PotPlayer playing an H.265 virtual camera | Windows Camera playing an OBS shared-memory camera |
| ![First-run wizard](assets/img/wizard-driver.webp) | ![Main window](assets/img/hero-list.webp) |
| First-run wizard: test signing and driver install | Multiple devices and the run log |

## How it works

```
source ──► decode / encode (FFmpeg + hardware) ──► frame queue ──► QVBus port ──► USB transfer ──► host UVC / UAC driver ──► app
           (same codec: passed through untouched)               (ISO / bulk)      (usbvideo.sys / usbaudio.sys)
```

- **Bus driver (kernel)**: enumerates virtual devices, serves descriptors, handles control requests and the data-plane URBs;
- **Backend process**: pulls the source, decodes / encodes, pushes frames to the driver in the negotiated format and cadence;
- **Client**: device configuration, mount / unmount, driver install and status, account and online updates.

## Compatibility notes

- The built-in Windows Camera app **cannot** play H.264 / H.265 virtual cameras — verify those with PotPlayer / VLC / OBS, or set the secondary format to MJPEG;
- Most applications enumerate devices only at startup: mount first, then (re)start the target app;
- The OBS shared-memory source shows "unavailable" while OBS is not running and recovers automatically once it starts;
- The driver is not code-signed, so test signing is mandatory; on Windows 7, disable driver search over Windows Update to stop QVBus from being replaced.

## More

- User guide: <http://47.77.220.154/guide.html>
- FAQ: <http://47.77.220.154/faq.html>
- Version history: <http://47.77.220.154/download.html>
- Email 237921088@qq.com ｜ QQ 237921088 ｜ [Contact](http://47.77.220.154/contact.html)

> The GitHub repository [`fredliujq/QVDevice`](https://github.com/fredliujq/QVDevice) hosts release packages and documentation only — no source code.
