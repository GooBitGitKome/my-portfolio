---
title: PocketKeys — iPhone を PC のアクセシブルな入力面にする BLE 入力支援
tags:
  - ios
  - swift
  - rust
  - tauri
  - ble
  - accessibility
---

# PocketKeys

![PocketKeys Icon](assets/pocket-keys/icon.svg){ width="96" align="right" }

**iPhone のタッチ・音声入力を、BLE で Mac / Windows のフォーカス中アプリへ送る入力支援システム**

`iOS 15+` `Swift / SwiftUI` `CoreBluetooth` `Rust` `Tauri` `React` `BLE`

[:material-github: GitHub リポジトリ](https://github.com/GooBitGitKome/pocket-keys){ .md-button .md-button--primary }

!!! info "現在の状態（v0.2.0 / 仕様 2.7 / BLE プロトコル 2）"
    プロトタイプとして開発中です。iPhone → Mac の送受信は実機で確認済みです。
    Windows での実機動作、長時間の BLE・電力挙動、署名済みインストーラーの配布は未検証・準備中です。

---

## 背景

手指の細かい動きや強い打鍵が難しい人にとって、PC の物理キーボードとマウスは負担が大きい入力手段です。
一方で、多くの人は iPhone のフリック入力や音声入力を日常的に使いこなしています。

PocketKeys は、手元の iPhone を PC 用の「外付け入力面」にします。
iPhone 上で文章を確認・推敲してから送信し、よく使うキー操作は大きなボタンとして配置します。
通信は近距離の BLE のみで、Wi-Fi やクラウドを経由しません。

## 主な機能

- 日本語・英語のシステムキーボードと音声入力。送信前に内容を確認し、明示的に送る
- 下書き・履歴の保護、定型文、ページ単位で編集できるショートカットボタン
- PC 側の Receiver（Mac / Windows）：接続状態の表示、権限の案内、ログイン時起動、端末の固定
- 対応端末でのトラックパッド操作
- 動作ログはメタデータのみ。本文やクリップボードの内容は記録しない

## 構成

```mermaid
flowchart TB
    subgraph iOS["iPhone アプリ (Swift / SwiftUI)"]
        UI["入力画面 / ショートカット"] --> KM["KeyboardModel"]
        KM --> SM["SessionManager\n(送信順序・ACK・再送)"]
        SM --> CC["ChunkCodec\n(プロトコル2 のフレーム分割)"]
        CC --> PER["CoreBluetooth Peripheral"]
    end

    PER <== "BLE GATT" ==> REC

    subgraph PC["PC Receiver (Rust / Tauri, Mac・Windows)"]
        REC["BLE 接続・再接続"] --> FR["framing.rs\n(チャンク復元)"]
        FR --> MSG["message.rs\n(検証・ACK 生成)"]
        MSG --> PRC["processor.rs\n(入力処理・重複結果キャッシュ)"]
        PRC --> IN["input.rs\n(OS へのキー・ポインター入力)"]
        MENU["React メニュー"] --> REC
    end

    IN --> APP["フォーカス中のアプリ"]
```

BLE の 1 回の書き込みに収まらない文章は、送信側で分割し、受信側で復元します。
受信側は処理結果を ACK で返し、送信側は上限付きで再送します。同じメッセージが重複して届いても、入力は 1 回だけ実行します。
Swift と Rust は共通のテストデータ（`tests/fixtures/protocol.json`）で同じプロトコルケースを検証しています。

## 設計判断

| 判断 | 理由 |
| :--- | :--- |
| 通信を BLE のみに限定 | 入力内容をネットワークに出さない。同一 LAN やサーバーを前提にしない |
| 送信前に iPhone 上で確認させる | 誤変換や途中送信をフォーカス中のアプリに流さない |
| PC Receiver を Python（CLI / Tkinter）から Rust / Tauri へ置き換え | 常駐アプリとしての配布・権限案内・再接続処理を一本化するため。Python 版と Linux / X11 対応は削除した |
| 実験・評価モードを一旦非表示に | Rust Receiver に評価機能を移植していないため。iPhone 内の過去の記録は削除しない |

置き換えの経緯や接続トラブルの調査は、日付付きの記録としてリポジトリの `docs/engineering/` と `openspec/` に残しています。

## AI との分担

AI コーディングエージェントを使って開発しています（方針はリポジトリの `AI_USAGE.md`）。

- **自分が担当**：要件、設計判断、テスト設計、最終レビュー、リリース判断、実機での確認
- **AI と分担**：実装、リファクタリング、ドキュメント、テストコード
- 生成物は正しい前提で扱わず、ソースとテストに照らして確認する。実行していない確認は「未確認」と明記する

## 技術スタック

| コンポーネント | 技術 |
| :--- | :--- |
| iPhone アプリ | Swift, SwiftUI, CoreBluetooth（Peripheral） |
| PC Receiver | Rust, Tauri, React |
| テスト・CI | Swift Core テスト, Rust 結合テスト, GitHub Actions（Rust・UI・Swift・iOS のビルド検証） |
| 仕様管理 | OpenSpec, ADR |
