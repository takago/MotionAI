# MotionAI

生成AIでバーチャルキャラクターに動きを与える．

[English](README.md) · [はじめに](#クイックスタート) · [関連プロジェクト](#関連プロジェクト)

MotionAIは，モーション生成・認識・自律動作を扱うTAKAGO LAB.のオープンソースプロジェクトです．共通のサーバとSDKを通じて，デスクトップ，Unity，XRなどの環境で利用できます．

## 特徴

- テキスト・音声による指示からVRMAを生成．
- カメラ・映像からVRMAを生成し，VRMAの動作を自然言語で説明．
- 現在姿勢を考慮した連続モーション生成とエンドレスな自律動作．
- REST APIとリアルタイムストリーミングによる連携，対応バックエンドのローカル実行．

## 関連プロジェクト

| プロジェクト | 役割 | ダウンロード |
| --- | --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | モーションAIサーバ・WebConsole | [リリース](https://github.com/takago/VRM-Motion-Engine/releases) |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | 共通C# SDK，Unity・StereoKitアダプター，サンプル・デモ | [リリース・UPM・NuGet・Android APK](https://github.com/takago/MotionAI-DotNet/releases) |
| [FusionVRM](https://github.com/takago/FusionVRM) | デスクトップAIキャラクターアプリケーション | [リリース](https://github.com/takago/FusionVRM/releases) |

### モーション処理バックエンド

| バックエンド | 機能 |
| --- | --- |
| [text-to-vrma](https://github.com/takago/text-to-vrma) | テキスト → VRMA |
| [voice-to-vrma](https://github.com/takago/voice-to-vrma) | 音声 → VRMA |
| [video-to-vrma](https://github.com/takago/video-to-vrma) | カメラ・映像 → VRMA |
| [vrma-to-text](https://github.com/takago/vrma-to-text) | VRMA → 動作の説明 |

## システム構成

```mermaid
flowchart TD
    subgraph SDK[MotionAI-DotNet]
        U[Unity Sample / Demo] --> UA[Unity Adapter]
        S[StereoKit Sample / Demo] --> SA[StereoKit Adapter]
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

Engineはバックエンドの依存関係を管理します．UnityとStereoKitはMotionAI-DotNetの共通SDKを利用し，Gitサブモジュールは不要です．映像入力には対応環境でSRTを利用できます．

## クイックスタート

1. [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine)を起動し，WebConsoleを開きます．オフラインのサンプル再生にAI推論は不要ですが，生成・認識には対応するバックエンドと計算資源が必要です．
2. UnityではPackage Managerから以下のGit URLを指定し，必要に応じてSamplesからQuick StartまたはFull Demoをインポートします．

   ```text
   https://github.com/takago/MotionAI-DotNet.git#upm-v0.3.0
   ```

3. StereoKitのデスクトップ・XR版は[SDKの導入手順](https://github.com/takago/MotionAI-DotNet/tree/v0.3.0)を参照してください．Android ARM64版の実験的APKとNuGetパッケージは[v0.3.0リリース](https://github.com/takago/MotionAI-DotNet/releases/tag/v0.3.0)から取得できます．NuGetパッケージはGitHub Releaseで配布しており，nuget.orgには未登録です．
4. デスクトップAIキャラクターには[FusionVRM](https://github.com/takago/FusionVRM)を利用できます．

AI機能を利用する場合は設定済みのEngineへ接続します．APIキーなどは公開しないでください．

## 開発状況

MotionAIは開発中です．v0.3.0からUnityとStereoKitの機能はMotionAI-DotNetに統合されています．旧単独リポジトリはレガシー扱いとし，新規開発には統合SDKを利用してください．今回のリリースではAndroid実機およびUnity IL2CPP/AOTの互換性は未検証です．インターフェースは変更される場合があります．

このリポジトリはプロジェクト全体の紹介・導入窓口であり，一括インストーラではありません．個々の動作要件，詳細文書，不具合報告先は各リポジトリを参照してください．

## ライセンス

このポータルには[MIT License](LICENSE)を適用します．各ソフトウェア，モデル，素材にはそれぞれのライセンスや利用条件が適用されます．

Developed by TAKAGO LAB.
