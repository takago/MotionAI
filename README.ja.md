<p align="center">
  <img src="assets/motionai-logo.png" alt="MotionAI" width="600">
</p>

<h3 align="center">生成AIで，3Dキャラクターに命を吹き込む．</h3>
<p align="center"><strong>Unity · VR / MR · デスクトップ · Android</strong></p>
<p align="center">
  <a href="README.md">English</a> ·
  <a href="#対応プラットフォーム">対応環境</a> ·
  <a href="#デモ動画">デモ動画</a> ·
  <a href="#採用ai技術">採用AI技術</a> ·
  <a href="#使ってみる">使ってみる</a> ·
  <a href="#システム構成">システム構成</a>
</p>

MotionAIは，ゲームやVR・MR空間，デスクトップで3Dキャラクターを動かすためのオープンソースのモーションAI基盤です．自然言語・音声・映像から動作を生成し，キャラクターを自律的に動かすこともできます．

## 対応プラットフォーム

| Unity — ゲーム・3Dアプリ | StereoKit — VR・MR空間 |
| :--- | :--- |
| HumanoidにAIモーションを適用し，ゲームや3Dアプリに組み込む． | OpenXR対応のVR・MR空間でAIキャラクターを動かす．デスクトップでも試せます． |
| [SDK・サンプル・デモ](https://github.com/takago/MotionAI-DotNet) · [導入方法](#unity) | [SDK・XRデモ](https://github.com/takago/MotionAI-DotNet) · [導入方法](#stereokit) |
| **Android — モバイル3Dデモ** | **FusionVRM — デスクトップAI** |
| StereoKitベースのAndroid ARM64向け実験版． | MotionAIを活用したデスクトップAIキャラクターアプリ． |
| [APKダウンロード](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0) | [FusionVRM](https://github.com/takago/FusionVRM) |

## デモ動画

[FusionVRM](https://github.com/takago/FusionVRM) でのMotionAIの利用例です．

| FusionVRM デモ 1 | FusionVRM デモ 2 |
| :---: | :---: |
| [![FusionVRM デモ 1](https://i.ytimg.com/vi/Lx7I9qF3LtU/hqdefault.jpg)](https://youtu.be/Lx7I9qF3LtU) | [![FusionVRM デモ 2](https://i.ytimg.com/vi/i430Kyqmqnw/hqdefault.jpg)](https://youtu.be/i430Kyqmqnw) |
| [YouTubeで見る](https://youtu.be/Lx7I9qF3LtU) | [YouTubeで見る](https://youtu.be/i430Kyqmqnw) |
| VRMキャラクター：[VRoid Studio サンプルアバターA](https://hub.vroid.com/characters/2843975675147313744/models/5644550979324015604)（VRoid Project / pixiv） | |

## 主な機能

- **モーション生成** — テキスト・音声・映像からVRMA（VRM Animation）を生成．
- **モーション認識** — VRMAの動作を自然言語で説明．
- **連続生成** — 現在姿勢を考慮し，自然につながる動作を生成し続ける．
- **自律動作** — LLMとモーション認識を組み合わせ，次の動作を計画・生成．
- **共通SDK・ローカル運用** — Unity／StereoKit向けAdapterと共通C# Core．対応AIバックエンドをローカルで運用可能．

## 採用AI技術

*Powered by AI Research*

MotionAIは次の研究成果・AI技術を統合しています．

| 技術（公式プロジェクト） | 開発元・研究者 | 用途 |
| --- | --- | --- |
| [ARDY](https://research.nvidia.com/labs/sil/projects/ardy/)（SIGGRAPH 2026） | NVIDIA Research / ETH Zürich（Zhao et al.） | 姿勢条件付きモーション生成 |
| [MG-MotionLLM](https://github.com/BizhuWu/MG-MotionLLM)（CVPR 2025） | 深圳大学・ノッティンガム大学（寧波校を含む）・シンガポール国立大学・中山大学の研究者（Wu et al.） | モーション認識・説明 |
| [InstantHMR](https://github.com/Naturalpad-studio/InstantHMR) | NaturalPad / LAAS-CNRS（Adjel, Chalabi, Bonnet） | 3D人体姿勢推定 |
| [RF-DETR](https://github.com/roboflow/rf-detr)（ICLR 2026） | Roboflow ほか（Robinson et al.） | 人物検出 |
| [Silero VAD](https://github.com/snakers4/silero-vad) | Silero Team | 発声区間の検出 |

InstantHMRはMetaの[SAM 3D Body](https://github.com/facebookresearch/sam-3d-body)のアノテーションと[MHR](https://github.com/facebookresearch/MHR)人体モデルを利用しています．

LLM・ASRはOpenAI互換APIで接続します（多言語処理・行動計画・音声認識）．モデル・提供元は選択可能です．

**関連技術：** [Unity](https://unity.com/)（Unity Technologies），[StereoKit](https://github.com/StereoKit/StereoKit)（Nick Klingensmith・コミュニティ），[OpenXR](https://www.khronos.org/openxr/)（Khronos Group），[VRM / VRMA](https://vrm.dev/)（VRMコンソーシアム）．

各研究者・開発者に感謝します．コード・モデル重み・素材には個別のライセンスが適用されます．

## 使ってみる

AIによる生成・認識・自律動作には，設定済みの[VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine)と対応バックエンド・計算資源が必要です．同梱モーションの再生だけならサーバは不要です．

- **ブラウザ** — Engine付属のWebConsoleで試す．
- **C#アプリ開発** — [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet)・[NuGet配布ファイル](https://github.com/takago/MotionAI-DotNet/releases)．
- **デスクトップAI** — [FusionVRM](https://github.com/takago/FusionVRM)を導入．

### Unity

Package Managerの **Install package from git URL** から導入します．

```text
https://github.com/takago/MotionAI-DotNet.git#upm-v0.3.0
```

必要に応じてSamplesから **Quick Start** または **Full Demo** をインポートします．

### StereoKit

[SDKの手順](https://github.com/takago/MotionAI-DotNet)に従ってビルドし，`make run`（デスクトップ），または対応OpenXR環境で `make xr` を実行します．Android実験版は[APK](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0)で配布しています．

## システム構成

![MotionAIのシステム構成：アプリ・Adapter・共通Core・Engine・AIバックエンド・外部LLM／ASR](assets/motionai-architecture-ja.png)

図は機能上の連携関係を示します（詳細な通信経路は省略）．

## 関連プロジェクト

| リポジトリ | 役割 |
| --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | モーションAIサーバ・WebConsole |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | C# SDK・Unity／StereoKit Adapter・デモ |
| [FusionVRM](https://github.com/takago/FusionVRM) | デスクトップAIキャラクターアプリ |

**AIバックエンド：** [text-to-vrma](https://github.com/takago/text-to-vrma) · [voice-to-vrma](https://github.com/takago/voice-to-vrma) · [video-to-vrma](https://github.com/takago/video-to-vrma) · [vrma-to-text](https://github.com/takago/vrma-to-text)

## 開発状況・ライセンス

開発中のプロジェクトです．SDK v0.3.0ではAndroid実機とUnity IL2CPP/AOTは未検証です．NuGetファイルはGitHub Releaseで配布しています（nuget.org未登録）．旧Unity／StereoKit版はMotionAI-DotNetに統合済みです．

このリポジトリはポータルです（一括インストーラではありません）．要件・手順・ライセンスの詳細は各リポジトリへ．ポータルは[MIT License](LICENSE)です．

<p align="center">Developed by <strong>TAKAGO LAB.</strong></p>
