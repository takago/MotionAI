<p align="center">
  <img src="assets/motionai-logo.png" alt="MotionAI" width="600">
</p>

<h3 align="center">A platform for naturally moving 3D characters</h3>
<p align="center"><strong>Unity · VR / MR · Desktop · Android</strong></p>
<p align="center">
  <a href="README.ja.md">日本語</a> ·
  <a href="#supported-platforms">Platforms</a> ·
  <a href="#see-it-in-action">Videos</a> ·
  <a href="#technologies--credits">Technologies & credits</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#architecture">Architecture</a>
</p>

MotionAI is an open-source motion AI platform for 3D characters in games, VR/MR spaces and desktop applications. Generate motion from text, speech or video, and let characters move autonomously.

## Supported platforms

| Unity — Games and 3D apps | StereoKit — VR / MR spaces |
| :--- | :--- |
| Integrate AI-generated motion into games and 3D apps with humanoid characters. | Animate characters in OpenXR-based VR/MR spaces, or try desktop mode. |
| [SDK, samples and demos](https://github.com/takago/MotionAI-DotNet) · [Install](#unity) | [SDK and XR demo](https://github.com/takago/MotionAI-DotNet) · [Setup](#stereokit) |
| **Android — Mobile 3D demo** | **FusionVRM — Desktop AI** |
| Experimental StereoKit-based demo for Android ARM64. | A desktop AI character application powered by MotionAI. |
| [Download APK](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.7.2) | [FusionVRM](https://github.com/takago/FusionVRM) |

## See it in action

![Milo running in StereoKit and Unity](assets/motionai-stereokit-unity-demo.png)

Milo in two environments using the shared SDK and VRM-Motion-Engine. Left: StereoKit (desktop simulator); right: Unity Full Demo.

MotionAI in use with [FusionVRM](https://github.com/takago/FusionVRM).

<p align="center">
  <a href="https://youtu.be/i430Kyqmqnw"><img src="https://i.ytimg.com/vi/i430Kyqmqnw/hqdefault.jpg" alt="FusionVRM demo" width="480"></a>
</p>
<p align="center"><a href="https://youtu.be/i430Kyqmqnw">Watch on YouTube</a></p>

## Key features

- **Motion generation** — Text, speech and video to VRMA (VRM Animation).
- **Motion understanding** — Describe VRMA motion in natural language.
- **Continuous generation** — Generate successive motions with pose-conditioned transitions.
- **Autonomous behavior** — Plan and generate the next action using LLMs and motion understanding.
- **Shared SDK and local deployment** — Unity and StereoKit adapters, a common C# core, and locally hosted AI backends.

## Technologies & Credits

MotionAI integrates the following research models and AI technologies.

| Developers & Research Institutions | Technology | Role | Publication Venue |
| --- | --- | --- | --- |
| NVIDIA Research / ETH Zürich (Zhao et al.) | [ARDY](https://research.nvidia.com/labs/sil/projects/ardy/) | Pose-conditioned motion generation | SIGGRAPH 2026 |
| Shenzhen University, University of Nottingham (including Ningbo China), National University of Singapore and Sun Yat-sen University (Wu et al.) | [MG-MotionLLM](https://github.com/BizhuWu/MG-MotionLLM) | Motion understanding and description | CVPR 2025 |
| NaturalPad / LAAS-CNRS (Adjel, Chalabi, Bonnet) | [InstantHMR](https://github.com/Naturalpad-studio/InstantHMR) | 3D human pose estimation | — |
| Roboflow and collaborators (Robinson et al.) | [RF-DETR](https://github.com/roboflow/rf-detr) | Person detection | ICLR 2026 |
| Silero Team | [Silero VAD](https://github.com/snakers4/silero-vad) | Speech activity detection | — |

InstantHMR builds on Meta's [SAM 3D Body](https://github.com/facebookresearch/sam-3d-body) annotations and [MHR](https://github.com/facebookresearch/MHR) body model.

Configurable OpenAI-compatible LLM and ASR APIs provide multilingual processing, action planning and speech recognition. Models and providers are interchangeable.

**Related technologies:** [Unity](https://unity.com/) (Unity Technologies), [StereoKit](https://github.com/StereoKit/StereoKit) (Nick Klingensmith and contributors), [OpenXR](https://www.khronos.org/openxr/) (Khronos Group), and [VRM / VRMA](https://vrm.dev/) (VRM Consortium).

The Unity demo uses [UniVRM / UniGLTF](https://github.com/vrm-c/UniVRM) (MIT) for VRM 1.0 and GLB/glTF import. We gratefully acknowledge the VRM Consortium and the UniVRM developers and contributors.

We thank the upstream researchers and developers. Their code, model weights and assets retain their respective licenses.

## Get started

AI generation, recognition and autonomous motion require a configured [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine), suitable backends and compute resources. Local sample playback requires no server.

- **Browser** — Try the Engine's bundled WebConsole.
- **C# development** — [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) and [NuGet packages](https://github.com/takago/MotionAI-DotNet/releases).
- **Desktop AI** — Install [FusionVRM](https://github.com/takago/FusionVRM).

### Unity

In Package Manager, select **Install package from git URL** and enter:

```text
https://github.com/takago/MotionAI-DotNet.git#upm-v0.7.2
```

Optionally import **Quick Start** or **Full Demo** from Samples.

### StereoKit

Build using the [SDK instructions](https://github.com/takago/MotionAI-DotNet). Run `make run` for desktop mode or `make xr` in a compatible OpenXR environment. The experimental Android demo is available as an [APK](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.7.2).

## Architecture

![MotionAI architecture: applications, adapters, shared core, Engine, motion AI backends and external LLM/ASR APIs](assets/motionai-architecture-en.png)

Logical architecture; detailed network paths are omitted.

## Projects

| Repository | Role |
| --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | Motion AI server and WebConsole |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | C# SDK, Unity/StereoKit adapters and demos |
| [FusionVRM](https://github.com/takago/FusionVRM) | Desktop AI character application |

**AI backends:** [text-to-vrma](https://github.com/takago/text-to-vrma) · [voice-to-vrma](https://github.com/takago/voice-to-vrma) · [video-to-vrma](https://github.com/takago/video-to-vrma) · [vrma-to-text](https://github.com/takago/vrma-to-text)

## Status and license

Under active development. Android device operation and Unity IL2CPP/AOT remain unverified. NuGet packages are distributed via GitHub Releases, not nuget.org. The former standalone Unity and StereoKit projects have moved to MotionAI-DotNet.

This repository is a portal, not an installer. See individual repositories for requirements, setup and license details. The portal uses the [MIT License](LICENSE).

<p align="center">Developed by <strong>TAKAGO LAB.</strong></p>
