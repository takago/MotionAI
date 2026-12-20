<p align="center">
  <img src="assets/motionai-logo.png" alt="MotionAI" width="600">
</p>

<h3 align="center">自然に動く3Dキャラクターのためのプラットフォーム</h3>
<p align="center"><strong>Unity · VR / MR · デスクトップ · Android</strong></p>
<p align="center">
  <a href="README.md">English</a> ·
  <a href="#対応プラットフォーム">対応環境</a> ·
  <a href="#デモ動画">デモ動画</a> ·
  <a href="#採用技術と謝辞">採用技術と謝辞</a> ·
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
| [APKダウンロード](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.7.2) | [FusionVRM](https://github.com/takago/FusionVRM) |

## デモ動画

![StereoKitとUnityで動作する共通デモアバターMilo](assets/motionai-stereokit-unity-demo.png)

共通SDKとVRM-Motion-Engineを利用するMiloの実行例．左：StereoKit（デスクトップシミュレータ），右：Unity Full Demo．

[FusionVRM](https://github.com/takago/FusionVRM) でのMotionAIの利用例です．

<p align="center">
  <a href="https://youtu.be/i430Kyqmqnw"><img src="https://i.ytimg.com/vi/i430Kyqmqnw/hqdefault.jpg" alt="FusionVRM デモ" width="480"></a>
</p>
<p align="center"><a href="https://youtu.be/i430Kyqmqnw">YouTubeで見る</a></p>

## 主な機能

- **モーション生成** — テキスト・音声・映像からVRMA（VRM Animation）を生成．
- **モーション認識** — VRMAの動作を自然言語で説明．
- **連続生成** — 現在姿勢を考慮し，自然につながる動作を生成し続ける．
- **自律動作** — LLMとモーション認識を組み合わせ，次の動作を計画・生成．
- **共通SDK・ローカル運用** — Unity／StereoKit向けAdapterと共通C# Core．対応AIバックエンドをローカルで運用可能．

## 採用技術と謝辞

MotionAIは次の研究成果・AI技術を統合しています．

| 開発元・研究機関 | 採用技術 | 用途 | 発表先 |
| --- | --- | --- | --- |
| NVIDIA Research / ETH Zürich（Zhao et al.） | [ARDY](https://research.nvidia.com/labs/sil/projects/ardy/) | 姿勢条件付きモーション生成 | SIGGRAPH 2026 |
| 深圳大学・ノッティンガム大学（寧波校を含む）・シンガポール国立大学・中山大学の研究者（Wu et al.） | [MG-MotionLLM](https://github.com/BizhuWu/MG-MotionLLM) | モーション認識・説明 | CVPR 2025 |
| NaturalPad / LAAS-CNRS（Adjel, Chalabi, Bonnet） | [InstantHMR](https://github.com/Naturalpad-studio/InstantHMR) | 3D人体姿勢推定 | — |
| Roboflow ほか（Robinson et al.） | [RF-DETR](https://github.com/roboflow/rf-detr) | 人物検出 | ICLR 2026 |
| Silero Team | [Silero VAD](https://github.com/snakers4/silero-vad) | 発声区間の検出 | — |

InstantHMRはMetaの[SAM 3D Body](https://github.com/facebookresearch/sam-3d-body)のアノテーションと[MHR](https://github.com/facebookresearch/MHR)人体モデルを利用しています．

LLM・ASRはOpenAI互換APIで接続します（多言語処理・行動計画・音声認識）．モデル・提供元は選択可能です．

**関連技術：** [Unity](https://unity.com/)（Unity Technologies），[StereoKit](https://github.com/StereoKit/StereoKit)（Nick Klingensmith・コミュニティ），[OpenXR](https://www.khronos.org/openxr/)（Khronos Group），[VRM / VRMA](https://vrm.dev/)（VRMコンソーシアム）．

UnityでのVRM 1.0・GLB・glTFの読み込みには [UniVRM / UniGLTF](https://github.com/vrm-c/UniVRM)（MIT）を利用しています．VRMコンソーシアムならびにUniVRMの開発者・コントリビューターの皆様に深く感謝します．

各研究者・開発者に感謝します．コード・モデル重み・素材には個別のライセンスが適用されます．

## 使ってみる

AIによる生成・認識・自律動作には，設定済みの[VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine)と対応バックエンド・計算資源が必要です．同梱モーションの再生だけならサーバは不要です．

- **ブラウザ** — Engine付属のWebConsoleで試す．
- **C#アプリ開発** — [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet)・[NuGet配布ファイル](https://github.com/takago/MotionAI-DotNet/releases)．
- **デスクトップAI** — [FusionVRM](https://github.com/takago/FusionVRM)を導入．

### Unity

Package Managerの **Install package from git URL** から導入します．

```text
https://github.com/takago/MotionAI-DotNet.git#upm-v0.7.2
```

必要に応じてSamplesから **Quick Start** または **Full Demo** をインポートします．

### StereoKit

[SDKの手順](https://github.com/takago/MotionAI-DotNet)に従ってビルドし，`make run`（デスクトップ），または対応OpenXR環境で `make xr` を実行します．Android実験版は[APK](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.7.2)で配布しています．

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

開発中のプロジェクトです．Android実機とUnity IL2CPP/AOTは未検証です．NuGetファイルはGitHub Releaseで配布しています（nuget.org未登録）．旧Unity／StereoKit版はMotionAI-DotNetに統合済みです．

このリポジトリはポータルです（一括インストーラではありません）．要件・手順・ライセンスの詳細は各リポジトリへ．ポータルは[MIT License](LICENSE)です．

<p align="center">Developed by <strong>TAKAGO LAB.</strong></p>
