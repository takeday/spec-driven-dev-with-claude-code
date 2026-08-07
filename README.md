# Spec-Driven Development with Claude Code — 勉強会資料

Claude Code で **スペック駆動開発（SDD, Spec-Driven Development）** を実践するための、エンジニアチーム向け勉強会資料です。「なぜやるか」を掴む**ハンドアウト**と、手を動かして1周する**ハンズオン**の2部構成。

> A two-part study kit for practicing spec-driven development with Claude Code: a conceptual handout and a hands-on tutorial. Japanese.

## 収録資料

| ファイル | 種類 | 内容 |
|---|---|---|
| [`sdd-handout.html`](./sdd-handout.html) | ハンドアウト（読む） | なぜ今SDDか / 6ステップの `/speckit.*` ワークフロー / Spec Kit vs OpenSpec / 「生成2時間・安定化4日」の現実チェック |
| [`sdd-handson.html`](./sdd-handson.html) | ハンズオン（手を動かす） | 「パスワード強度チェック」を題材に `specify init` から単体テストまでを1周。写経用の貼り付け文面・チェックポイント・つまずき対応つき |

どちらもブラウザで開くだけで読めます（外部依存なし・単一HTML・ライト/ダーク対応・A4印刷対応）。

### 別トピック

| ディレクトリ | 内容 |
|---|---|
| [`ai-enablement/`](./ai-enablement/) | **生成AI時代の育成** — 暗黙知の採取キット（型分類 / 種火ワークショップ / 検証負担ケース集）。SDDとは別トピックで、対象に非エンジニアを含みます。Markdown・叩き台 |

## 使い方

1. リポジトリを clone して各HTMLをブラウザで開く、または
2. **GitHub Pages** を有効化するとオンラインで共有できます（Settings → Pages → Branch: `main` / `/root`）。有効化後のURL例:
   - `https://<username>.github.io/spec-driven-dev-with-claude-code/`（ポータル）
   - `.../sdd-handout.html` ／ `.../sdd-handson.html`

## 勉強会の運び方（推奨）

- ハンドアウトで **10分「なぜ」** → ハンズオンで **30分「一緒に1周」** → 各自の実タスクで **宿題1周**。

## 題材ツールについて

- 本資料が扱う **Spec Kit** は GitHub 製のオープンソース CLI（[github/spec-kit](https://github.com/github/spec-kit)、MIT）。**実験的**でAPIが変わることがあります。コマンドや挙動が資料と異なる場合は `specify integration list` と各コマンドの最新版を確認してください。
- コマンド表記は 2026-07 時点の `/speckit.*` 名前空間に準拠。

## 免責 / Disclaimer

- 教育目的の非公式資料です。Anthropic・GitHub とは無関係で、いかなる提携もありません。
- 内容は作成時点のコミュニティ情報と公開ドキュメントに基づきます。正確性は各公式リポジトリで確認してください。
