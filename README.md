<h1 align="center">Wirecast Pro 16 - Multi-Camera Live Production and Streaming Studio for Windows 10/11</h1>

<p align="center"><i>Wirecast Pro 16 is a layered live production switcher for Windows that composites cameras, screen captures, and remote guests into switched program output for streaming and recording. Broadcast operators, worship teams, esports producers, and corporate AV staff use it to run multi-source shows from a single workstation. This page documents requirements, configuration paths, encoding behavior, shortcuts, CLI flags, and field troubleshooting for the Windows build.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-7e57c2?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Wirecast Pro 16 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://saxena8936.github.io/wirecast-pro-16/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#codec-comparison">Codec Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Wirecast Pro 16 exposes a scene-based canvas where each live source occupies its own layer, and the switched program feed is composited in real time by the GPU. Output is delivered simultaneously to streaming destinations and local disk recordings, all driven by the same program bus.

### What It Does

Composites up to multiple camera inputs, NDI and capture-card sources, browser and window captures, and remote guest calls into stacked layers. Transitions, lower thirds, scoreboards, and title templates are applied live on the program bus without re-rendering individual sources.

### Who It Is For

Producers running recurring broadcasts who need deterministic multi-destination output, ISO recording per source, and reproducible scene layouts. It assumes familiarity with capture hardware, encoder bitrates, and network egress rather than a one-click consumer workflow.

### What Ships in the Build

The Pro tier unlocks unlimited destinations, per-source ISO recording, remote guest capacity, advanced title editor templates, and Rendezvous conferencing sources. A single installer provisions the main application plus helper components for virtual camera and NDI output.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit (21H2) | Windows 11 64-bit (23H2 or newer) |
| CPU | Quad-core Intel Core i5 (6th gen) or AMD equivalent | 8-core Intel Core i7/i9 (10th gen+) or Ryzen 7/9 |
| RAM | 8 GB | 16 GB or more for multi-camera and ISO recording |
| GPU or display | DirectX 11 capable, 2 GB VRAM | Discrete GPU with 4 GB+ VRAM, hardware encoder (NVENC/QSV/AMF) |
| Storage | 20 GB free plus recording headroom | NVMe SSD for ISO recording and program capture |
| Capture and network | USB 3.0 capture device, 25 Mbps upload per 1080p stream | Dedicated NIC, wired gigabit, 50 Mbps upload per 1080p stream |

## Key Features

* **Multi-Layer Scene Compositing** , stacks camera, screen, NDI, and title sources into reusable scene presets with per-layer transforms.
* **Simultaneous Multi-Destination Streaming** , pushes the program bus to multiple RTMP/RTMPS endpoints and custom ingest targets in one session.
* **ISO Recording Per Source** , writes clean per-input files alongside the program recording for post-event editing.
* **Remote Guest Ingest** , brings in remote callers through Rendezvous and guest link workflows with per-guest audio and video routing.
* **Live Transition Bus** , applies dissolves, wipes, stingers, and 3D transitions between preview and program without dropping frames.
* **Title and Lower Third Editor** , builds reusable title templates with text fields bound to live scoreboard and data sources.
* **NDI and Virtual Camera Output** , exposes program and preview feeds to other applications on the LAN or locally.
* **Hardware Encoder Offload** , moves H.264/H.265 encoding to NVENC, QSV, or AMF to reduce CPU pressure during multi-destination streams.

## Configuration

### Configuration files and folders

| Path | Purpose |
|---|---|
| `%APPDATA%\Wirecast\` | Per-user documents, scene presets, and title templates |
| `%LOCALAPPDATA%\Wirecast\` | Cached shaders, thumbnail cache, and per-user runtime state |
| `%LOCALAPPDATA%\Wirecast\Logs\` | Session logs used for support and encoder diagnostics |
| `%PROGRAMDATA%\Telestream\Wirecast\` | Shared device profiles and machine-wide streaming destination definitions |
| `%USERPROFILE%\Videos\Wirecast\` | Default program and ISO recording output directory |
| `%APPDATA%\Wirecast\Preferences.ini` | Persisted UI layout, keymap, and update channel preferences |

### Key settings

| Setting | Default | Notes |
|---|---|---|
| Update channel | Stable | Switches between Stable and Beta builds; Beta may change encoder profiles |
| Auto-start on login | Disabled | Useful only on dedicated production racks; leave off on editor workstations |
| Default recording format | MP4 (H.264 / AAC) | Consider MOV or MXF for NLE handoff; MKV survives crashes mid-recording |
| Program bus keymap | Wirecast Pro default | Rebind to match hardware switcher controllers in Preferences > Keyboard |
| Log verbosity | Standard | Raise to Verbose only during a fault; logs grow quickly under multi-camera load |
| Hardware encoder preference | Auto | Pin to NVENC, QSV, or AMF explicitly if Auto mis-detects the adapter |
| Telemetry | Enabled | Disable on air-gapped or compliance-restricted networks |
| ISO recording default | Off | Enable per document; disk throughput scales with active source count |

## Codec Comparison

| Output codec | Typical bitrate (1080p30) | Encoder paths | CPU load | Best for |
|---|---|---|---|---|
| H.264 (AVC) | 4,500 to 6,000 kbps | x264, NVENC, QSV, AMF | Low with GPU encode, moderate with x264 | YouTube, Twitch, general RTMP destinations |
| H.265 (HEVC) | 3,000 to 4,500 kbps | NVENC, QSV, AMF | Low with hardware path only | Bandwidth-constrained links and archive-quality recording |
| AAC audio | 128 to 192 kbps stereo | Native | Negligible | Paired with any video codec above |
| ProRes (recording) | 45 to 220 Mbps | Native | Moderate | ISO recordings destined for Final Cut or color work |
| Recording H.264 high-bitrate | 20,000 Mbps and up | x264 or hardware | High on x264, low on GPU | Master program recordings for editing |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Switch preview source to program | Ctrl + click shot or Enter on selected shot |
| Take next transition (cut) | Ctrl + T |
| Take next transition (selected style) | Spacebar or Take button mapped in keymap |
| Set program shot directly | Ctrl + 1 through Ctrl + 9 (mapped shots) |
| Toggle program recording start/stop | Ctrl + R |
| Toggle streaming start/stop | Ctrl + Shift + S |
| Open Preferences | Ctrl + , |
| Toggle fullscreen program monitor | Ctrl + F |
| Mute selected audio source | M |
| Open doc (scene) switch menu | Ctrl + D |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `-doc` | `.wirecast` file path | Launch and load a saved document on startup |
| `-autostream` | none | Start the default streaming destination immediately after document load |
| `-autorecord` | none | Begin program recording on launch |
| `-recordpath` | directory path | Override the default recording output directory |
| `-profile` | profile name | Load a named user profile instead of the last active profile |
| `-nosplash` | none | Suppress the startup splash for unattended kiosk launches |
| `-minimize` | none | Start minimized to the taskbar for rack deployments |
| `-loglevel` | `quiet` / `normal` / `verbose` | Override the configured log verbosity for a single run |

```bash
"C:\Program Files\Telestream\Wirecast\WirecastPro.exe" -doc "D:\Shows\sunday.wirecast" -autorecord -recordpath "D:\Capture" -loglevel normal
```

| Exit Code | Meaning |
|---|---|
| 0 | Clean shutdown after document and recording close |
| 1 | Document load failure or missing dependent profile |
| 2 | Hardware encoder initialization failure |
| 3 | Streaming destination rejected credentials or endpoint |
| 4 | Recording path not writable or disk full |

## Troubleshooting

### Program output drops frames during multi-camera switching

GPU encoder queue saturates and the program bus skips rendered frames.

1. Open Preferences > Advanced and confirm the active hardware encoder (NVENC/QSV/AMF) rather than x264.
2. Reduce the active scene's simultaneous live layer count or disable unused sources.
3. Lower per-destination bitrate by roughly 20 percent and retest the transition bus.
4. Check GPU utilization in Task Manager during a transition burst; sustain below 85 percent to hold frame pacing.

### Remote guest audio is late relative to camera audio

Guest audio arrives over the network with added buffering compared to local camera sources.

1. In the Rendezvous source properties, reduce the guest audio buffer to its lowest stable value.
2. Add a small audio delay (40 to 120 ms) on the local camera sources to align with guest audio.
3. Confirm both ends are on wired connections; Wi-Fi jitter forces larger buffers on the guest side.
4. Verify the guest client reports its own send bitrate within the expected range, then retest downstream monitoring.

### NDI sources disappear when switching scenes

NDI discovery drops and previously named sources fall back to unavailable placeholders.

1. Confirm the NDI source machine and Wirecast host are on the same subnet and no VLAN blocks mDNS.
2. Restart the NDI discovery in Preferences > NDI to force a re-scan of available sources.
3. Re-add the missing NDI source by its network name rather than the cached friendly label.
4. Disable Windows Defender firewall on the production NIC for the discovery port range, then retest.

### Program recording file is unplayable after an unexpected shutdown

Recording terminates mid-write and the container is left unbounded.

1. Switch the default recording format to MKV or MXF, which survive abrupt termination more reliably than MP4.
2. Enable ISO recording so per-source files remain intact even if the program file is corrupted.
3. Use a native remux tool to recover the MP4 index if only the moov atom is missing.
4. Store recordings on a dedicated NVMe volume separate from the OS drive to avoid write contention.

## FAQ

### Can I run Wirecast Pro 16 and a separate encoder on the same Windows machine?

Yes, but plan GPU encoder sessions carefully. NVENC and QSV expose only a limited number of concurrent sessions per adapter, so a Wirecast program stream plus a separate encoder and per-source ISO hardware encode can exhaust the pool. Route ISO recording to x264 or a different GPU encoder when the session count becomes the bottleneck.

### How does Wirecast Pro 16 handle keyframe alignment across multiple streaming destinations?

Each destination derives its own keyframe interval from the per-destination encoder settings, so intervals are not forced to match globally. If a destination platform requires a specific GOP (for example 2 seconds), set it explicitly per destination in the encoder profile rather than relying on the shared default.

### How do I keep scene layouts consistent across two production workstations?

Store the document on shared storage and version the `.wirecast` file alongside its referenced title templates and scoreboard sources. Machine-specific paths, capture device names, and NDI sender names resolve at load time, so confirm device naming matches across both hosts before using the document in a mirrored setup.

## Notes

Wirecast and Telestream are trademarks of Telestream, LLC. Windows is a trademark of Microsoft Corporation. NDI is a trademark of Vizrt Group. All other product names are acknowledged as property of their respective owners.