# MotionAI

**Bringing AI-driven motion to virtual characters.**

[日本語](README.ja.md) · [Get started](#quick-start) · [Projects](#projects)

MotionAI is an open-source project by **TAKAGO LAB.** that connects generative AI with the body motion of virtual characters. It brings motion generation, motion understanding and autonomous behavior together in a reusable server and client SDKs, with support for desktop and XR applications.

## Features

- Generate VRMA animations from natural-language instructions or spoken commands.
- Capture body motion from camera or video input and convert it to VRMA.
- Describe VRMA motion in natural language.
- Generate consecutive motions conditioned on the character's current pose.
- Keep characters moving autonomously by generating new motions during playback, rather than simply looping a fixed animation.
- Integrate motion services into applications using REST and real-time streaming interfaces.
- Run supported AI backends locally and use reusable SDKs for different client environments.

## Projects

| Project | Role | Downloads |
| --- | --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | Motion generation, recognition and autonomous behavior server; includes the **VRM Motion Engine WebConsole** | [Releases](https://github.com/takago/VRM-Motion-Engine/releases) |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | Shared C# library for Engine integration | [Releases](https://github.com/takago/MotionAI-DotNet/releases) |
| [MotionAI-StereoKit](https://github.com/takago/MotionAI-StereoKit) | XR SDK and **MotionAI StereoKit Demo**, including an Android ARM64 build | [Releases / APK](https://github.com/takago/MotionAI-StereoKit/releases) |
| [MotionAI-Unity](https://github.com/takago/MotionAI-Unity) | Unity Humanoid SDK and **MotionAI Unity Demo** | [Releases](https://github.com/takago/MotionAI-Unity/releases) |
| [FusionVRM](https://github.com/takago/FusionVRM) | Desktop AI character application using the Engine | [Releases](https://github.com/takago/FusionVRM/releases) |

### Motion backends

| Backend | Function |
| --- | --- |
| [text-to-vrma](https://github.com/takago/text-to-vrma) | Text → VRMA |
| [voice-to-vrma](https://github.com/takago/voice-to-vrma) | Spoken commands → VRMA |
| [video-to-vrma](https://github.com/takago/video-to-vrma) | Camera / video → VRMA |
| [vrma-to-text](https://github.com/takago/vrma-to-text) | VRMA → natural-language description |

## Architecture

```mermaid
flowchart TD
    subgraph Clients
        SK[MotionAI StereoKit Demo] --> DN[MotionAI-DotNet]
        UN[MotionAI Unity Demo]
        FV[FusionVRM]
        WEB[VRM Motion Engine WebConsole]
    end
    DN <-->|REST / streaming| E[VRM-Motion-Engine]
    UN <-->|REST / streaming| E
    FV <-->|REST / streaming| E
    WEB <--> E
    E --> T[text-to-vrma]
    E --> V[voice-to-vrma]
    E --> C[video-to-vrma]
    E --> R[vrma-to-text]
    UN -. Planned shared SDK migration .-> DN
```

The Engine manages backend dependencies. The StereoKit SDK uses MotionAI-DotNet. Unity currently has its own integration; migration to the shared library is planned. Video capture can use SRT where supported.

## Quick start

**1. Try the Engine in a browser.** Follow the [Engine installation guide](https://github.com/takago/VRM-Motion-Engine#readme), then open the bundled WebConsole. Sample playback can be tried without AI inference. Generation and recognition require the corresponding backends and resources.

**2. Choose a client.** Use the [StereoKit demo](https://github.com/takago/MotionAI-StereoKit#readme) for desktop/XR, the [Unity demo](https://github.com/takago/MotionAI-Unity#readme) for Unity Humanoid characters, or [FusionVRM](https://github.com/takago/FusionVRM#readme) for desktop AI characters. Connect the client to a configured Engine for AI-powered features.

**3. Develop your own application.** Start from the [C# shared library](https://github.com/takago/MotionAI-DotNet#readme) or the [Engine API documentation](https://github.com/takago/VRM-Motion-Engine#readme).

Android builds are technical previews; consult the StereoKit release notes for installation and known limitations. Keep Engine credentials private.

## Project status

MotionAI is under active development. Planned work includes moving the Unity integration to MotionAI-DotNet, exploring Blender integration, and expanding XR device validation. Interfaces may change during development.

This repository is the project portal, not a monorepo or an installer. Each linked repository has its own source, releases, requirements and documentation. Report component-specific issues in the corresponding repository.

## License

The portal is available under the [MIT License](LICENSE). Each component, model and asset is subject to its own license and terms; refer to its repository or provider.

Developed by **TAKAGO LAB.**
