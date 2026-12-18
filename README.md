# MotionAI

Bringing AI-driven motion to virtual characters.

[日本語](README.ja.md) · [Get started](#quick-start) · [Projects](#projects)

MotionAI is an open-source project by TAKAGO LAB. for motion generation, motion understanding and autonomous virtual characters. The server and reusable SDK support desktop, Unity and XR applications.

## Features

- Generate VRMA from text or spoken instructions.
- Convert camera or video input to VRMA and describe VRMA in natural language.
- Generate consecutive motions conditioned on the current pose, including continuous autonomous motion.
- Integrate locally hosted AI backends through REST and real-time streaming APIs.

## Projects

| Project | Role | Downloads |
| --- | --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | Motion AI server and WebConsole | [Releases](https://github.com/takago/VRM-Motion-Engine/releases) |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | Unified C# SDK, Unity and StereoKit adapters, samples and demos | [Releases / UPM / NuGet / Android APK](https://github.com/takago/MotionAI-DotNet/releases) |
| [FusionVRM](https://github.com/takago/FusionVRM) | Desktop AI character application | [Releases](https://github.com/takago/FusionVRM/releases) |

### Motion backends

| Backend | Function |
| --- | --- |
| [text-to-vrma](https://github.com/takago/text-to-vrma) | Text to VRMA |
| [voice-to-vrma](https://github.com/takago/voice-to-vrma) | Speech to VRMA |
| [video-to-vrma](https://github.com/takago/video-to-vrma) | Camera / video to VRMA |
| [vrma-to-text](https://github.com/takago/vrma-to-text) | VRMA to natural-language description |

## Architecture

```mermaid
flowchart TD
    subgraph SDK[MotionAI-DotNet]
        U[Unity samples and demo] --> UA[Unity adapter]
        S[StereoKit samples and demo] --> SA[StereoKit adapter]
        UA --> D[MotionAI Core]
        SA --> D
    end
    D <-->|REST / streaming| E[VRM-Motion-Engine]
    F[FusionVRM] <-->|REST / streaming| E
    W[WebConsole] <--> E
    E --> T[text-to-vrma]
    E --> V[voice-to-vrma]
    E --> C[video-to-vrma]
    E --> R[vrma-to-text]
```

The Engine manages its backend dependencies. Unity and StereoKit share the SDK in MotionAI-DotNet without Git submodules. Video capture can use SRT where supported.

## Quick start

1. Start [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) and open its WebConsole. Offline sample playback does not require AI inference; generation and recognition require the relevant backends and resources.
2. For Unity, install the following Git URL in Unity Package Manager and optionally import Quick Start or Full Demo from Samples:

   ```text
   https://github.com/takago/MotionAI-DotNet.git#upm-v0.3.0
   ```

3. For StereoKit desktop/XR development, follow the [SDK instructions](https://github.com/takago/MotionAI-DotNet/tree/v0.3.0). An experimental Android ARM64 APK and NuGet packages are available from the [v0.3.0 release](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0). NuGet packages are Release assets, not published to nuget.org.
4. For a desktop AI character application, see [FusionVRM](https://github.com/takago/FusionVRM).

Connect clients to a configured Engine for AI-powered features. Keep API keys private.

## Project status

MotionAI is under active development. Unity and StereoKit integration has moved to MotionAI-DotNet as of v0.3.0. The former standalone repositories are legacy projects; use the unified SDK for new development. Android hardware operation and Unity IL2CPP/AOT compatibility remain unverified for this release. Interfaces may change.

This repository is the project portal, not an installer. See each component for requirements, documentation and issue reporting.

## License

The portal is licensed under the [MIT License](LICENSE). Individual software, models and assets have their own license terms.

Developed by TAKAGO LAB.
