<p align="center">
  <img src="assets/motionai-logo.png" alt="MotionAI" width="600">
</p>

<h3 align="center">Generative AI brings 3D characters to life.</h3>
<p align="center"><strong>Unity · VR / MR · Desktop · Android</strong></p>

<p align="center">
  <a href="README.ja.md">日本語</a> ·
  <a href="#supported-platforms">Platforms</a> ·
  <a href="#see-it-in-action">Videos</a> ·
  <a href="#powered-by-ai-research">AI research</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#how-it-works">Architecture</a>
</p>

MotionAI is an **open-source motion AI platform for 3D characters in games, VR/MR spaces and desktop applications**. Generate movement from text, speech or camera input, understand existing motion, and let characters move autonomously.

Integrate these capabilities into your own 3D applications with the Unity or StereoKit SDK. Developed by TAKAGO LAB.

## Supported platforms

| Unity — Games and 3D applications | StereoKit — VR and MR spaces |
| :--- | :--- |
| Apply AI-generated motion to Humanoid characters. Integrate motion generation and autonomous behavior into your own games and 3D applications. | Bring AI-driven characters into VR and MR spaces using OpenXR, or try the desktop simulator. |
| [Unity SDK, samples and demo](https://github.com/takago/MotionAI-DotNet#readme) · [Install](#unity-install-the-sdk) | [StereoKit SDK and XR demo](https://github.com/takago/MotionAI-DotNet#readme) |
| **Android — Mobile 3D demo** | **FusionVRM — Desktop AI** |
| Try the experimental StereoKit-based Android ARM64 demo distributed as an APK. | See generated motion in action in a standalone desktop AI character application. |
| [Download the APK](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0) | [Explore FusionVRM](https://github.com/takago/FusionVRM) |

The Unity and StereoKit SDKs, adapters, samples and demos are maintained together in [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet). AI generation and recognition require a configured VRM-Motion-Engine. Check release notes for Android device and XR hardware validation status.

## See it in action

These two videos show one of the supported use cases: MotionAI in use with [FusionVRM](https://github.com/takago/FusionVRM), a desktop AI character application.

| FusionVRM Demo 1 | FusionVRM Demo 2 |
| :---: | :---: |
| [![FusionVRM demo 1](https://i.ytimg.com/vi/Lx7I9qF3LtU/hqdefault.jpg)](https://youtu.be/Lx7I9qF3LtU) | [![FusionVRM demo 2](https://i.ytimg.com/vi/i430Kyqmqnw/hqdefault.jpg)](https://youtu.be/i430Kyqmqnw) |
| [Watch on YouTube](https://youtu.be/Lx7I9qF3LtU) | [Watch on YouTube](https://youtu.be/i430Kyqmqnw) |
| VRM character: [VRoid Studio AvatarSample_A](https://hub.vroid.com/characters/2843975675147313744/models/5644550979324015604) (VRoid Project) | |

## Powered by AI Research

MotionAI brings together research models and practical AI components in a unified motion platform for games, VR/MR and other 3D applications.

| AI technology | Role in MotionAI | Backend |
| --- | --- | --- |
| [NVIDIA ARDY](https://research.nvidia.com/labs/sil/projects/ardy/) · SIGGRAPH 2026 | Full-body motion generation from natural language with pose constraints | [text-to-vrma](https://github.com/takago/text-to-vrma) |
| [MG-MotionLLM](https://github.com/BizhuWu/MG-MotionLLM) · CVPR 2025 | Motion understanding and natural-language descriptions | [vrma-to-text](https://github.com/takago/vrma-to-text) |
| [InstantHMR](https://github.com/Naturalpad-studio/InstantHMR) | 3D human pose estimation from video | [video-to-vrma](https://github.com/takago/video-to-vrma) |
| [RF-DETR](https://github.com/roboflow/rf-detr) · ICLR 2026 | Person detection in video | video-to-vrma |
| [Silero VAD](https://github.com/snakers4/silero-vad) | Speech activity detection | [voice-to-vrma](https://github.com/takago/voice-to-vrma) |
| OpenAI-compatible ASR | Transcription of spoken instructions | voice-to-vrma via configured API |
| OpenAI-compatible LLM | Multilingual prompt processing and autonomous behavior planning | Configured API integration |

**What MotionAI adds:** a shared pose representation, pose-conditioned transitions, continuous motion generation, motion understanding, autonomous behavior and reusable platform adapters. These make the research technologies accessible from Unity, StereoKit, VR/MR and desktop applications through a common motion service.

The LLM and ASR endpoints are configurable, not tied to a single model or provider. We acknowledge the upstream researchers and developers; their code, weights and assets retain their own licenses and usage conditions. See each backend and upstream project for details.

## What can MotionAI do?

| Input or goal | What MotionAI does |
| --- | --- |
| Text or spoken instructions | Generates character motion (VRMA) |
| Camera or video | Converts human movement into VRMA |
| Existing VRMA animation | Describes the movement in natural language |
| Continuous movement | Generates new motion while taking the current pose into account |
| Autonomous characters | Generates successive motions rather than simply looping a fixed animation |

VRMA is the VRM Animation format for humanoid motion. Supported AI backends can run locally.

## Get started

Choose the environment in which you want to use MotionAI.

| I want to… | Start here |
| --- | --- |
| Try motion AI in a web browser | [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) — bundled WebConsole |
| Integrate AI motion into Unity games and 3D apps | [Unity SDK and demos](https://github.com/takago/MotionAI-DotNet) — install via Unity Package Manager |
| Animate characters in VR / MR spaces (StereoKit / OpenXR) | [StereoKit adapter and demo](https://github.com/takago/MotionAI-DotNet) — build from source |
| Try the Android demo | [Download the experimental ARM64 APK](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0) |
| Use a desktop AI character | [FusionVRM](https://github.com/takago/FusionVRM) — standalone desktop application |
| Build my own C# application | [MotionAI-DotNet SDK](https://github.com/takago/MotionAI-DotNet) · [NuGet files on GitHub](https://github.com/takago/MotionAI-DotNet/releases) |

### Unity: install the SDK

In Unity, open **Window → Package Manager**, choose **Install package from git URL** (the label may vary by Unity version), and enter:

```text
https://github.com/takago/MotionAI-DotNet.git#upm-v0.3.0
```

Choose **Quick Start** or **Full Demo** from Samples if you want to try the examples. The SDK can also be used without importing either sample. See the [SDK documentation](https://github.com/takago/MotionAI-DotNet) for details.

### VR / MR: try the StereoKit demo

Follow the [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) setup and build instructions. Run `make run` for desktop mode or `make xr` in a compatible OpenXR environment. An experimental Android ARM64 APK is available from [GitHub Releases](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0).

### Do I need a server?

Local sample animation playback does not require an AI server. AI-powered generation, recognition and autonomous motion require a configured [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine), the appropriate backends and compute resources. Keep API keys private.

## How it works

![MotionAI architecture: Unity and StereoKit apps use their respective adapters and MotionAI Core. FusionVRM connects independently to the Engine, which integrates four motion AI backends and external LLM and ASR services.](assets/motionai-architecture-en.png)

The Engine handles AI inference and motion services. MotionAI-DotNet provides a shared C# core, platform adapters, samples and demos for Unity and StereoKit. Each application uses the shared core through its platform adapter. FusionVRM is a separate desktop application using the Engine. The Engine integrates OpenAI-compatible LLM and ASR services for multilingual processing, autonomous planning and speech recognition. The diagram shows logical integration rather than detailed network paths.

## Projects

| Repository | Role |
| --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | Motion AI server and WebConsole |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | C# SDK, Unity and StereoKit adapters, samples and demos |
| [FusionVRM](https://github.com/takago/FusionVRM) | Desktop AI character application |

<details>
<summary>Motion inference backends</summary>

- [text-to-vrma](https://github.com/takago/text-to-vrma) — text to motion
- [voice-to-vrma](https://github.com/takago/voice-to-vrma) — speech to motion
- [video-to-vrma](https://github.com/takago/video-to-vrma) — video to motion
- [vrma-to-text](https://github.com/takago/vrma-to-text) — motion understanding

</details>

[Engine releases](https://github.com/takago/VRM-Motion-Engine/releases) · [SDK releases](https://github.com/takago/MotionAI-DotNet/releases) · [FusionVRM releases](https://github.com/takago/FusionVRM/releases)

## Project status and license

MotionAI is under active development. The former standalone Unity and StereoKit projects have moved to MotionAI-DotNet. Android device operation and Unity IL2CPP/AOT compatibility have not yet been verified for SDK v0.3.0. NuGet files are distributed through GitHub Releases, not nuget.org.

This repository is the project portal, not an installer. See the individual repositories for requirements, documentation and issue reporting. The portal is licensed under the [MIT License](LICENSE); individual software, models and assets may have separate terms.

<p align="center">Developed by <strong>TAKAGO LAB.</strong></p>
