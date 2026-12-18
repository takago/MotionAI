<p align="center">
  <img src="assets/motionai-logo.png" alt="MotionAI" width="600">
</p>

<h3 align="center">生成AIで，3Dキャラクターに命を吹き込む．</h3>
<p align="center"><strong>Unity · VR / MR · デスクトップ · Android</strong></p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="#対応プラットフォーム">対応環境</a> ·
  <a href="#デモ動画">デモ動画</a> ·
  <a href="#採用ai技術--powered-by-ai-research">採用AI技術</a> ·
  <a href="#使ってみる">使ってみる</a> ·
  <a href="#システム構成">システム構成</a>
</p>

MotionAIは，**ゲームやVR・MR空間，デスクトップで3Dキャラクターを生成AIによって動かすためのオープンソース基盤**です．自然言語や音声，カメラ映像からモーションを生成し，キャラクターを自律的に動かすこともできます．

UnityやStereoKit向けのSDKを使えば，自分の3Dアプリケーションにも組み込めます．TAKAGO LAB. が開発しています．

## 対応プラットフォーム

| Unity — ゲーム・3Dアプリ開発 | StereoKit — VR・MR空間 |
| :--- | :--- |
| Humanoidに生成AIによるモーションを適用．自分のゲームや3Dアプリに動作生成・自律動作を組み込めます． | OpenXRを利用したVR・MR空間にキャラクターを配置し，AIによる動作を体験できます．デスクトップのシミュレータでも試せます． |
| [Unity SDK・サンプル・デモ](https://github.com/takago/MotionAI-DotNet#readme) · [導入方法](#unityでの導入) | [StereoKit SDK・XRデモ](https://github.com/takago/MotionAI-DotNet#readme) |
| **Android — モバイル3Dデモ** | **FusionVRM — デスクトップAI** |
| StereoKitを利用したAndroid ARM64向けの実験版デモをAPKで配布しています． | デスクトップのAIキャラクターに生成モーションを適用する応用アプリです． |
| [APKをダウンロード](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0) | [FusionVRMを見る](https://github.com/takago/FusionVRM) |

Unity・StereoKitのSDK，アダプター，サンプル，デモは [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) に統合されています．AIによる生成・認識には設定済みのVRM-Motion-Engineが必要です．Android実機や個別のXR機器での動作保証については，各リリースの注意事項を参照してください．

## デモ動画

以下の2本は対応環境のうちFusionVRMでの利用例です．

デスクトップAIキャラクターアプリ [FusionVRM](https://github.com/takago/FusionVRM) でMotionAIによる動作をご覧ください．

| FusionVRM デモ 1 | FusionVRM デモ 2 |
| :---: | :---: |
| [![FusionVRM デモ 1](https://i.ytimg.com/vi/Lx7I9qF3LtU/hqdefault.jpg)](https://youtu.be/Lx7I9qF3LtU) | [![FusionVRM デモ 2](https://i.ytimg.com/vi/i430Kyqmqnw/hqdefault.jpg)](https://youtu.be/i430Kyqmqnw) |
| [YouTubeで見る](https://youtu.be/Lx7I9qF3LtU) | [YouTubeで見る](https://youtu.be/i430Kyqmqnw) |
| VRMキャラクター：[VRoid Studio サンプルアバターA](https://hub.vroid.com/characters/2843975675147313744/models/5644550979324015604)（VRoid Project） | |

## 採用AI技術 — Powered by AI Research

MotionAIは，複数のAI研究成果と実用的なAIコンポーネントを統合し，ゲームやVR・MR空間などの3Dアプリケーションで利用できるモーションAI基盤を実現しています．

| AI技術 | MotionAIでの役割 | バックエンド |
| --- | --- | --- |
| [NVIDIA ARDY](https://research.nvidia.com/labs/sil/projects/ardy/) · SIGGRAPH 2026 | 自然言語と姿勢条件に基づく全身モーション生成 | [text-to-vrma](https://github.com/takago/text-to-vrma) |
| [MG-MotionLLM](https://github.com/BizhuWu/MG-MotionLLM) · CVPR 2025 | モーションの認識・自然言語による説明 | [vrma-to-text](https://github.com/takago/vrma-to-text) |
| [InstantHMR](https://github.com/Naturalpad-studio/InstantHMR) | 映像からの3D人体姿勢推定 | [video-to-vrma](https://github.com/takago/video-to-vrma) |
| [RF-DETR](https://github.com/roboflow/rf-detr) · ICLR 2026 | 映像内の人物検出 | video-to-vrma |
| [Silero VAD](https://github.com/snakers4/silero-vad) | 発声区間の検出 | [voice-to-vrma](https://github.com/takago/voice-to-vrma) |
| OpenAI互換ASR | 音声指示の文字起こし | voice-to-vrmaから設定済みAPIを利用 |
| OpenAI互換LLM | 多言語の指示処理・自律行動の計画 | 設定済みAPIとの連携 |

**MotionAIが実現するもの：** 共通姿勢表現，現在姿勢を考慮した動作遷移，連続モーション生成，動作認識，自律動作，再利用可能なプラットフォーム別アダプターです．これらの研究技術を共通のモーションサービスにまとめることで，Unity，StereoKit，VR・MR，デスクトップアプリから利用できるようにしています．

LLM・ASRは接続先を変更でき，特定のモデルやサービスに限定されません．元の研究者・開発者に敬意を表します．各技術のコード，モデル重み，素材にはそれぞれのライセンスと利用条件が適用されます．詳細は各バックエンドと開発元を参照してください．

## MotionAIでできること

| 入力・目的 | MotionAIの機能 |
| --- | --- |
| テキスト・音声による指示 | 指示に応じたキャラクターの動作（VRMA）を生成 |
| カメラ・映像 | 人の動作をVRMAに変換 |
| 既存のVRMA | 動作の内容を自然言語で説明 |
| 連続した動作 | 現在の姿勢を考慮しながら次のモーションを生成 |
| 自律動作 | 固定アニメーションの繰り返しではなく，新しいモーションを次々に生成 |

VRMAは，Humanoidの動作を扱うVRM Animation形式です．対応するAIバックエンドはローカル環境でも実行できます．

## 使ってみる

目的に合った環境を選んでください．

| やりたいこと | 導入先 |
| --- | --- |
| ブラウザでモーションAIを試す | [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) — 付属のWebConsole |
| Unityのゲーム・3DアプリにAI動作を組み込む | [Unity SDK・デモ](https://github.com/takago/MotionAI-DotNet) — Package Managerから導入 |
| VR・MR空間でキャラクターを動かす（StereoKit / OpenXR） | [StereoKit Adapter・デモ](https://github.com/takago/MotionAI-DotNet) — ソースからビルド |
| Androidで試す | [実験版ARM64 APKのダウンロード](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0) |
| デスクトップAIキャラクターを使う | [FusionVRM](https://github.com/takago/FusionVRM) — 独立したデスクトップアプリ |
| 自分のC#アプリを開発する | [MotionAI-DotNet SDK](https://github.com/takago/MotionAI-DotNet)・[NuGet配布ファイル](https://github.com/takago/MotionAI-DotNet/releases) |

### Unityでの導入

Unityの **Window → Package Manager** を開き，**Install package from git URL**（Unityのバージョンにより表示名が異なります）から以下のURLを指定します．

```text
https://github.com/takago/MotionAI-DotNet.git#upm-v0.3.0
```

Samplesから **Quick Start** または **Full Demo** を選択してインポートできます．サンプルを追加せずにSDKだけを利用することも可能です．詳細は[SDKのREADME](https://github.com/takago/MotionAI-DotNet)を参照してください．

### VR・MR空間で試す（StereoKit）

[MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) の導入手順に沿ってSDKをビルドした後，デスクトップで `make run`，対応するOpenXR環境では `make xr` でデモを起動できます．Android ARM64向けの実験版は [GitHub Release](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0) から入手できます．

### サーバは必要？

同梱のモーションを再生するだけならAIサーバは不要です．生成・認識・自律動作を利用する場合は，設定済みの[VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine)，対応バックエンドおよび計算資源が必要です．APIキーなどは公開しないでください．

## システム構成

![MotionAIの構成：UnityとStereoKitのアプリは各Adapterを介してMotionAI Coreを利用．FusionVRMは独立したクライアント．EngineはモーションAIバックエンドを管理し，LLM・ASRと連携する．](assets/motionai-architecture-ja.png)

EngineはAI推論とモーション処理を担当します．MotionAI-DotNetはUnityとStereoKitで利用できる共通C#ライブラリ，アダプター，サンプル，デモを提供します．各アプリケーションは対応するAdapterを介して共通Coreを利用します．FusionVRMはEngineを利用する独立したデスクトップアプリです．EngineはOpenAI互換のLLM／ASRサービスと連携し，多言語処理・自律行動・音声認識を支援します．図は機能上の連携関係を示しており，個々のネットワーク経路は省略しています．

## 関連プロジェクト

| リポジトリ | 役割 |
| --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | モーションAIサーバ・WebConsole |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | C# SDK・Unity／StereoKit Adapter・サンプル・デモ |
| [FusionVRM](https://github.com/takago/FusionVRM) | デスクトップAIキャラクターアプリ |

<details>
<summary>モーション推論バックエンド</summary>

- [text-to-vrma](https://github.com/takago/text-to-vrma) — テキストから動作生成
- [voice-to-vrma](https://github.com/takago/voice-to-vrma) — 音声から動作生成
- [video-to-vrma](https://github.com/takago/video-to-vrma) — 映像から動作生成
- [vrma-to-text](https://github.com/takago/vrma-to-text) — 動作の認識・説明

</details>

[Engineのリリース](https://github.com/takago/VRM-Motion-Engine/releases) · [SDKのリリース](https://github.com/takago/MotionAI-DotNet/releases) · [FusionVRMのリリース](https://github.com/takago/FusionVRM/releases)

## 開発状況・ライセンス

MotionAIは開発中です．旧Unity版・StereoKit版はMotionAI-DotNetへ統合しました．SDK v0.3.0ではAndroid実機動作とUnity IL2CPP/AOTは未検証です．NuGetファイルはGitHub Releaseで配布しており，nuget.orgには未登録です．

このリポジトリは紹介・導入窓口であり，一括インストーラではありません．詳細な要件や導入手順，不具合報告先は各リポジトリを参照してください．ポータルは[MIT License](LICENSE)で公開しています．各ソフトウェア，モデル，素材には個別の利用条件が適用される場合があります．

<p align="center">Developed by <strong>TAKAGO LAB.</strong></p>
