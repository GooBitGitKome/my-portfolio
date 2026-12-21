# GooBitGitKome's Tech Portfolio

数理最適化（GA/LHS）のアルゴリズム研究から、自律型AI協調開発による低レイヤ・通信・フルスタックWeb/Mobileプロダクトまでをまとめた技術ポートフォリオサイトです。

Material for MkDocs をベースに構築されており、GitHub Pages にて公開されています。

---

## 🌐 サイト構成 & 掲載コンテンツ

### 1. 🔬 Core Foundations（自力研究・スクラッチ実装）
アルゴリズムの理論的背景の理解に基づき、外部ライブラリに頼らずゼロから設計・実装した数理最適化技術です。

- **[遺伝的アルゴリズム (Genetic Algorithm; GA) 実装 in Python](docs/Optimization/Genetic%20Algorithm%20in%20Python.md)**: GA の仕組みと Python でのスクラッチ実装
- **[Latin Hypercube Sampling (LHS) の理論と有用性](docs/Optimization/Latin%20Hypercube%20Sampling%20(LHS)%20の理論と有用性.md)**: 多次元空間の均一サンプリング手法と設計空間探索

### 2. ⚡ Featured Projects（AI協調開発）
要件・設計判断・検証を自分で持ち、実装を AI コーディングエージェントと分担したプロジェクトのうち、3件を専用ページで解説しています。

| プロジェクト | 概要 | 主な技術スタック |
| :--- | :--- | :--- |
| **[PocketKeys](docs/projects/pocket-keys.md)** | iPhone のタッチ・音声入力を BLE で Mac / Windows へ送る入力支援 | `Swift` `CoreBluetooth` `Rust` `Tauri` |
| **[JoyOrbitPad](docs/projects/joy-orbit-pad.md)** | ゲームパッドでポインタ・スクロール・ショートカットを操作する macOS アプリ | `Swift` `GameController` `IOKit HID` |
| **[ゆるねこ家計簿](docs/projects/yuruneko-kakeibo.md)** | 金額だけで記録でき、予算の概算がすぐ出る iOS 家計簿 | `Swift` `SwiftUI` `WidgetKit` |

その他は [docs/projects/others.md](docs/projects/others.md) と [GitHub](https://github.com/GooBitGitKome?tab=repositories) を参照してください。

### 3. 🤝 Contributions
- **[Daylight](https://github.com/Gonsix/daylight)**（Gonsix 氏作の Obsidian コミュニティプラグイン）: カンバン機能などの PR 4件がマージ済み

---

## 🛠️ ポートフォリオサイトの技術スタック

- **Static Site Generator**: [MkDocs](https://www.mkdocs.org/) (Material for MkDocs)
- **パッケージ・環境管理**: [uv](https://docs.astral.sh/uv/) (Python 3.10+)
- **Plugins / Extensions**:
  - `mkdocs-awesome-pages-plugin` (ディレクトリ階層ベースのナビゲーション制御)
  - `mkdocs-jupyter` (Jupyter Notebook 表示サポート)
  - `mkdocstrings` (Python docstrings 自動ドキュメント生成)
  - `pymdownx.superfences` (Mermaid ダイアグラム描画サポート)
  - `markdown-katex` / `arithmatex` (数式レンダリング)
- **CI / CD**: GitHub Actions (`main` ブランチへのプッシュ時に `uv run mkdocs gh-deploy` で自動デプロイ)

---

## 🚀 ローカル開発手順

### 前提条件
- Python 3.10+
- [uv](https://docs.astral.sh/uv/) がインストールされていること

### 1. 依存関係のインストール
```bash
uv sync
```

### 2. ローカルプレビューサーバーの起動
```bash
uv run mkdocs serve
```
ブラウザで `http://127.0.0.1:8000/` にアクセスして確認できます。ファイルの変更は即時ホットリロードされます。

### 3. 静的サイトのビルド
```bash
uv run mkdocs build
```
`site/` ディレクトリに HTML / CSS / JS / アセット群が生成されます。

---

## 📁 ディレクトリ構成

```text
tech-post-ai/
├── docs/                      # ドキュメントソース (Markdown, Assets)
│   ├── index.md               # ポートフォリオ トップページ
│   ├── .pages                 # ナビゲーション定義 (awesome-pages)
│   ├── projects/              # 各プロダクトの詳細解説ページ & 画像
│   └── Optimization/          # 数理最適化・アルゴリズム解説記事 & Notebook
├── site/                      # ビルド済み静的Webサイト成果物
├── .github/workflows/         # CI/CD パイプライン (GitHub Pages 自動デプロイ)
├── mkdocs.yml                 # MkDocs 設定ファイル
├── pyproject.toml             # プロジェクト設定・依存パッケージ定義
├── uv.lock                    # 依存パッケージロックファイル
└── README.md                  # 本ドキュメント
```

---

## 👤 Author

**GooBitGitKome**
- GitHub: [@GooBitGitKome](https://github.com/GooBitGitKome)
