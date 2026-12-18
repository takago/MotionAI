# MotionAI

**生成AIでバーチャルキャラクターに動きを与える．**

[English](README.md) · [はじめに](#クイックスタート) · [関連プロジェクト](#関連プロジェクト)

MotionAIは，生成AIとバーチャルキャラクターの身体表現をつなぐTAKAGO LAB.のオープンソースプロジェクトです．モーション生成・認識・自律動作を共通のサーバとSDKにまとめ，デスクトップやXRなどのさまざまな環境から利用できます．

## 特徴

- テキストや音声による指示からVRMAを生成．
- カメラや映像から身体動作を取得し，VRMAに変換．
- VRMAの動作を自然言語で説明．
- キャラクターの現在姿勢を考慮した連続モーション生成．
- 既存のモーションを繰り返すだけでなく，再生と並行して新しいモーションを生成するエンドレスな自律動作．
- REST APIやリアルタイムストリーミングによるアプリケーション連携．
- 対応するAIバックエンドのローカル実行と，共通SDKの活用．

## 関連プロジェクト

| プロジェクト | 役割 | ダウンロード |
| --- | --- | --- |
| [VRM-Motion-Engine](https://github.com/takago/VRM-Motion-Engine) | モーション生成・認識・自律動作サーバ．**VRM Motion Engine WebConsole** を付属 | [リリース](https://github.com/takago/VRM-Motion-Engine/releases) |
| [MotionAI-DotNet](https://github.com/takago/MotionAI-DotNet) | Engine連携用の共通C#ライブラリ | [リリース](https://github.com/takago/MotionAI-DotNet/releases) |
| [MotionAI-StereoKit](https://github.com/takago/MotionAI-StereoKit) | XR向けSDKと **MotionAI StereoKit Demo**．Android ARM64版も提供 | [リリース・APK](https://github.com/takago/MotionAI-StereoKit/releases) |
| [MotionAI-Unity](https://github.com/takago/MotionAI-Unity) | Unity Humanoid向けSDKと **MotionAI Unity Demo** | [リリース](https://github.com/takago/MotionAI-Unity/releases) |
| [FusionVRM](https://github.com/takago/FusionVRM) | Engineを利用するデスクトップAIキャラクターアプリケーション | [リリース](https://github.com/takago/FusionVRM/releases) |

### モーション処理バックエンド

| バックエンド | 機能 |
| --- | --- |
| [text-to-vrma](https://github.com/takago/text-to-vrma) | テキスト → VRMA |
| [voice-to-vrma](https://github.com/takago/voice-to-vrma) | 音声指示 → VRMA |
| [video-to-vrma](https://github.com/takago/video-to-vrma) | カメラ・映像 → VRMA |
| [vrma-to-text](https://github.com/takago/vrma-to-text) | VRMA → 動作の説明 |

## システム構成

```mermaid
flowchart TD
    subgraph Clients[クライアント]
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
    UN -. 共通SDKへの移行予定 .-> DN
```

バックエンドの依存関係はEngineが管理します．StereoKitはMotionAI-DotNetを利用しています．Unityは現在独自の連携実装を使用しており，共通ライブラリへの移行を予定しています．映像入力には対応環境でSRTも利用できます．

## クイックスタート

**1．ブラウザでEngineを試す．** [Engineの導入手順](https://github.com/takago/VRM-Motion-Engine#readme)に従って起動し，付属のWebConsoleを開きます．サンプル再生にはAI推論は不要です．生成・認識には対応するバックエンドと計算資源が必要です．

**2．利用したいクライアントを選ぶ．** デスクトップ・XRなら[StereoKit](https://github.com/takago/MotionAI-StereoKit#readme)，Unity Humanoidなら[Unity](https://github.com/takago/MotionAI-Unity#readme)，デスクトップAIキャラクターなら[FusionVRM](https://github.com/takago/FusionVRM#readme)を利用します．AI機能を利用する場合は，設定済みのEngineに接続します．

**3．独自アプリケーションを開発する．** [共通C#ライブラリ](https://github.com/takago/MotionAI-DotNet#readme)や[EngineのAPI関連文書](https://github.com/takago/VRM-Motion-Engine#readme)を参照してください．

Android版は開発プレビューです．導入方法や制約はStereoKitのリリースノートを参照してください．EngineのAPIキーなどの接続情報は公開しないでください．

## 開発状況

現在も開発中です．今後はUnityのMotionAI-DotNetへの移行，Blenderとの連携，XR実機での検証拡充などを予定しています．開発中はインターフェースが変更される可能性があります．

このリポジトリはプロジェクト全体の紹介・導入窓口です．一括インストーラやモノレポではありません．各ソフトウェアのソースコード・リリース・動作要件・詳細文書はそれぞれのリポジトリを参照してください．個別の不具合は該当するリポジトリのIssueへお願いします．

## ライセンス

このポータルには[MIT License](LICENSE)を適用します．個々のソフトウェア，モデル，素材にはそれぞれのライセンスや利用条件が適用されます．

Developed by **TAKAGO LAB.**
