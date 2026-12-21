---
title: Projects
---

# Projects

継続して開発しているプロジェクトのうち、設計判断まで説明できるものを 3 件に絞って掲載しています。
それ以外は [その他のプロジェクト](others.md) と [GitHub](https://github.com/GooBitGitKome?tab=repositories) にあります。

## Featured

<div class="grid cards" markdown>

-   ![PocketKeys Icon](assets/pocket-keys/icon.svg){ width="44" align="right" }
    **PocketKeys**

    iPhone のタッチ・音声入力を、BLE で Mac / Windows のフォーカス中アプリへ送る入力支援システム。分割送信・ACK・再送を備えた独自プロトコルと、Rust / Tauri の PC Receiver。

    `Swift` `CoreBluetooth` `Rust` `Tauri` `Accessibility`

    [:material-arrow-right-circle: 詳細](pocket-keys.md) · [:material-github: GitHub](https://github.com/GooBitGitKome/pocket-keys)

-   ![JoyOrbitPad Icon](assets/joy-orbit-pad/icon.png){ width="44" align="right" style="border-radius: 8px;" }
    **JoyOrbitPad**

    ゲームパッドで Mac を操作するメニューバーアプリ。L1 + 右スティックで選ぶショートカットホイールと、GameController / IOKit HID の両対応。MIT License で公開。

    `Swift` `GameController` `IOKit HID` `macOS`

    [:material-arrow-right-circle: 詳細](joy-orbit-pad.md) · [:material-github: GitHub](https://github.com/GooBitGitKome/JoyOrbitPad)

-   ![ゆるねこ家計簿 アイコン](assets/yuruneko-kakeibo/icon.png){ width="44" align="right" style="border-radius: 8px;" }
    **ゆるねこ家計簿**

    金額だけで記録でき、予算の概算がすぐ出る iOS 家計簿。管理する範囲を絞り、データ構造から作り直した。App Store 公開準備中。

    `Swift` `SwiftUI` `WidgetKit`

    [:material-arrow-right-circle: 詳細](yuruneko-kakeibo.md) · [:material-help-circle: サポートページ](https://goobitgitkome.github.io/yuruneko/)

</div>

## Contributions

他の人が作っているプロジェクトへの貢献です。

**[Daylight](https://github.com/Gonsix/daylight)** — Gonsix 氏が作っている Obsidian コミュニティプラグイン（日々のタイムライン、カンバン、プロジェクト管理）。
カンバンのカードへのノート先頭の表示、カードの右クリックメニュー、サブタスクの親子関係の解除、ライトモードでの背景表示の不具合修正を実装し、PR 4 件がマージされています。
[:material-source-pull: PR 一覧](https://github.com/Gonsix/daylight/pulls?q=is%3Apr+author%3AGooBitGitKome)

## 開発の進め方

いずれのプロジェクトも AI コーディングエージェントと協調して開発しています。

- 要件、設計判断、テスト設計、最終レビュー、リリース判断は自分が持ち、実装は AI と分担する
- 生成されたコードや文書は正しい前提で扱わず、ソース・テスト・実機で確認する。確認していないことは「未確認」と明記する
- 判断の経緯は会話履歴ではなく、仕様書・ADR・変更履歴としてリポジトリに残す
