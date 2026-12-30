# Awesome Obsidian AI Engineering

[English README](README.md)

ローカルの Markdown Vault を、**機械系エンジニアのための AI 支援ナレッジベース**として使うための **Obsidian** リソース集です。Vault を読み書きする AI エージェント・スキル・MCP サーバー、CAD ファイル・図・数式・文献向けのプラグイン、そして **Grav** サイトへの公開を含むノート公開の方法をまとめています。

Obsidian 自体は仕事での利用も含めて無料で使えますが、オープンソースではありません。ここに載せたプラグイン、MCP サーバー、公開ツールは、注記がない限りオープンソースまたは無料のプロジェクトです。バッジは GitHub の統計（⭐ スター数・最新リリース日 YYYY/MM/DD・最終コミット）で、[shvyac/b](https://github.com/shvyac/b) が毎日更新します。

## 目次

- [はじめに](#はじめに)
- [他の Awesome Obsidian リスト](#他の-awesome-obsidian-リスト)
- [Obsidian 公式](#obsidian-公式)
- [AI エージェント・スキル・プラグイン](#ai-エージェントスキルプラグイン)
- [Vault 用 MCP サーバー](#vault-用-mcp-サーバー)
- [ナレッジベースの基本](#ナレッジベースの基本)
- [機械工学: CAD・CAE・要求ファイル](#機械工学-cadcae要求ファイル)
- [図と数式](#図と数式)
- [文献・PDF・文書](#文献pdf文書)
- [同期・バックアップ・バージョン管理](#同期バックアップバージョン管理)
- [公開と Grav](#公開と-grav)
- [文書の Markdown 変換](#文書の-markdown-変換)
- [AI エージェントを安全に使う](#ai-エージェントを安全に使う)
- [関連リスト](#関連リスト)
- [コントリビュート](#コントリビュート)
- [shvyac の awesome リスト](#shvyac-の-awesome-リスト)

## はじめに

| やりたいこと | まず見るもの |
|---|---|
| Obsidian の基本を知る | [Obsidian ヘルプ](https://obsidian.md/help)、[Bases](https://obsidian.md/help/bases)、[Canvas](https://obsidian.md/canvas) |
| Claude Code、Codex などのエージェントに Vault で作業させる | [obsidian-skills](https://github.com/obsidianmd/obsidian-skills)、[Claudian](https://github.com/YishenTu/claudian)、[mcpvault](https://github.com/bitbonsai/mcpvault) |
| 設計ノートを CAD や要求ファイルのそばに置く | [STP Viewer](https://github.com/DFCEO/obsidian-stp-viewer)、[CAD Viewer](https://github.com/liamzy2021/Obsidian-CAD-DWG-DXF-viewer)、[Omni Viewer](https://github.com/battlecook/omni-viewer-obsidian) |
| システム・MBSE・プロセスの図を描く | [Excalidraw](https://github.com/zsviczian/obsidian-excalidraw-plugin)、[Diagrams](https://github.com/zapthedingbat/drawio-obsidian)、Mermaid（標準搭載）、[Local PlantUML](https://github.com/DeeliN221/obsidian-local-plantuml) |
| 論文と数式を管理する | [ZotLit](https://github.com/aidenlx/zotlit)、[PDF++](https://github.com/RyotaUshio/obsidian-pdf-plus)、[Latex Suite](https://github.com/artisticat1/obsidian-latex-suite) |
| ノートを Web や Grav サイトで公開する | [Quartz](https://github.com/jackyzha0/quartz)、[Obsidian から Grav へのパイプライン](https://github.com/lbakyl/Converting-Markdown-into-Grav) |
| 他の Obsidian コレクションと比べる | [他の Awesome Obsidian リスト](#他の-awesome-obsidian-リスト) |

## 他の Awesome Obsidian リスト

汎用の Obsidian コレクションはすでに存在し、規模も大きいです。このリストはそれらを置き換えるものではなく、AI と機械工学での利用に絞っています。テーマ、CSS スニペット、一般的なプラグイン、Vault の紹介は、以下のリストを参照してください。日付は 2026-12-27 時点で確認した最終 push です。

### 汎用コレクション

- [kmaasrud/awesome-obsidian](https://github.com/kmaasrud/awesome-obsidian) ![](https://shvyac.github.io/b/kmaasrud/awesome-obsidian.svg) - 最もよく知られた汎用リスト。プラグイン、テーマ、CSS スニペット、テンプレート、公開、開発者向け資料。**更新停止:** 最終 push は 2024 年 4 月。
- [thebigby10/awesome-obsidian](https://github.com/thebigby10/awesome-obsidian) ![](https://shvyac.github.io/b/thebigby10/awesome-obsidian.svg) - 用途別プラグイン、テーマ、CSS スニペット、公開、CLI ワークフロー、補助アプリ、変換ツール、スターター Vault を扱う、活発に保守されている汎用ガイド。2026 年 12 月に見直し済み。
- [AwesomeDog/awesome-obsidian](https://github.com/AwesomeDog/awesome-obsidian) ![](https://shvyac.github.io/b/AwesomeDog/awesome-obsidian.svg) - Vault の用途ごとに整理した、保守状況を意識した簡潔なプラグイン・テーマ・ワークフローの地図。役割別プレイブックと検索できる Web 版あり。
- [mansucache/awesome-obsidian](https://github.com/mansucache/awesome-obsidian) ![](https://shvyac.github.io/b/mansucache/awesome-obsidian.svg) - プラグイン、テーマ、テンプレート、AI、ワークフロー、学習資料など約 230 件のコミュニティガイド。検索・絞り込み付きの Web サイトあり。
- [simplememofast/awesome-obsidian](https://github.com/simplememofast/awesome-obsidian) ![](https://shvyac.github.io/b/simplememofast/awesome-obsidian.svg) - プラグイン、テーマ、CSS スニペット、テンプレート、Dataview、Vault、ワークフロー、静的サイトジェネレーター。
- [noghartt/awesome-obsidian-plugins](https://github.com/noghartt/awesome-obsidian-plugins) ![](https://shvyac.github.io/b/noghartt/awesome-obsidian-plugins.svg) - 初期のプラグイン・テーマのリスト。**更新停止:** 最終 push は 2021 年 10 月。
- [ajmasia/awesome-obsidian](https://github.com/ajmasia/awesome-obsidian) ![](https://shvyac.github.io/b/ajmasia/awesome-obsidian.svg) - Vault テンプレートと基本リソースの小さなコレクション。最終 push は 2025 年 10 月。
- [PKM-er/awesome-obsidian-zh](https://github.com/PKM-er/awesome-obsidian-zh) ![](https://shvyac.github.io/b/PKM-er/awesome-obsidian-zh.svg) - 中国語のプラグイン、テーマ、リソース。AI エージェント向けのプラグイン索引あり。活発に更新中。

### AI・エージェント・スキル

- [danielrosehill/Awesome-Obsidian-AI-Tools](https://github.com/danielrosehill/Awesome-Obsidian-AI-Tools) ![](https://shvyac.github.io/b/danielrosehill/Awesome-Obsidian-AI-Tools.svg) - AI と LLM を使う Obsidian プラグインの大規模な分類リスト。文章作成、RAG、ローカル LLM、チャット、Canvas、音声など。
- [zhuyansen/awesome-obsidian-ai-skills](https://github.com/zhuyansen/awesome-obsidian-ai-skills) ![](https://shvyac.github.io/b/zhuyansen/awesome-obsidian-ai-skills.svg) - Claude Code、Codex などのエージェント向けの Obsidian スキル、MCP サーバー、AI プラグイン。実際に動かしたテストの記録付き（英語・中国語）。
- [BCS1037/awesome-obsidian-skills](https://github.com/BCS1037/awesome-obsidian-skills) ![](https://shvyac.github.io/b/BCS1037/awesome-obsidian-skills.svg) - Obsidian 向け Claude Code スキル集。kepano の公式スキルのコピーを含む。最終 push は 2026 年 1 月。
- [LIUBINfighter/Awesome-Obsidian-AI-Plugin](https://github.com/LIUBINfighter/Awesome-Obsidian-AI-Plugin) ![](https://shvyac.github.io/b/LIUBINfighter/Awesome-Obsidian-AI-Plugin.svg) - AI プラグインの小さな表。最終 push は 2025 年 2 月。

### Vault・Bases・プラグイン・特定分野

- [obsidian-pkm-vault/awesome-obsidian-vault](https://github.com/obsidian-pkm-vault/awesome-obsidian-vault) ![](https://shvyac.github.io/b/obsidian-pkm-vault/awesome-obsidian-vault.svg) - トピック別にまとめた、ダウンロードできる Vault と Markdown サイト。リンクチェックあり。
- [connerohnesorge/awesome-vaults](https://github.com/connerohnesorge/awesome-vaults) ![](https://shvyac.github.io/b/connerohnesorge/awesome-vaults.svg) - プラグイン、機能、ノート集、ワークフローを紹介する Vault。最終 push は 2025 年 5 月。
- [livingdream01/awesome-obsidian-bases](https://github.com/livingdream01/awesome-obsidian-bases) ![](https://shvyac.github.io/b/livingdream01/awesome-obsidian-bases.svg) - Obsidian Bases 上に作られたもの全般。ビュー、プラグイン、スターター Vault、エージェント向けツール、作例。
- [vaultpicks/awesome-obsidian-plugins](https://github.com/vaultpicks/awesome-obsidian-plugins) ![](https://shvyac.github.io/b/vaultpicks/awesome-obsidian-plugins.svg) - インストール数上位 100 のコミュニティプラグイン。リリース日から算出した保守状況付き（2026 年 8 月時点）。
- [jeffersongoncalves/awesome-obsidian-plugins](https://github.com/jeffersongoncalves/awesome-obsidian-plugins) ![](https://shvyac.github.io/b/jeffersongoncalves/awesome-obsidian-plugins.svg) - 自動生成された短いプラグインリスト。
- [ganesshkumar/awesome-obsidian-beta-plugins](https://github.com/ganesshkumar/awesome-obsidian-beta-plugins) ![](https://shvyac.github.io/b/ganesshkumar/awesome-obsidian-beta-plugins.svg) - 主に BRAT で入れるベータプラグインを JSON で追跡。最終 push は 2025 年 7 月。
- [jiyee/awesome-obsidian-vim](https://github.com/jiyee/awesome-obsidian-vim) ![](https://shvyac.github.io/b/jiyee/awesome-obsidian-vim.svg) - Obsidian の Vim モード向けプラグイン。最終 push は 2025 年 7 月。
- [louis030195/awesome-obsidian-templates](https://github.com/louis030195/awesome-obsidian-templates) ![](https://shvyac.github.io/b/louis030195/awesome-obsidian-templates.svg) - テンプレートの小さなコレクション。
- [leonlin21/awesome-obsidian-sync](https://github.com/leonlin21/awesome-obsidian-sync) ![](https://shvyac.github.io/b/leonlin21/awesome-obsidian-sync.svg) - 同期方法の選び方を扱う中国語ガイド。プラグインとチュートリアル付き。
- [cybersader/awesome-obsidian-and-cyber](https://github.com/cybersader/awesome-obsidian-and-cyber) ![](https://shvyac.github.io/b/cybersader/awesome-obsidian-and-cyber.svg) - サイバーセキュリティの知識管理に使う Obsidian。スターター、プラグイン、GRC やインシデント対応などの用途。最終 push は 2025 年 6 月。
- [slimhk45/awesome-obsidian-alternatives](https://github.com/slimhk45/awesome-obsidian-alternatives) ![](https://shvyac.github.io/b/slimhk45/awesome-obsidian-alternatives.svg) - 無料・オープンソースの Obsidian クローンを、Vault 形式との互換性で分類。

## Obsidian 公式

- [Obsidian](https://obsidian.md/) - 公式サイト。仕事での利用も含めて無料。商用ライセンスは任意の支援。
- [Obsidian ヘルプ](https://obsidian.md/help) - 公式ドキュメント。([ソース](https://github.com/obsidianmd/obsidian-help))
- [Obsidian CLI](https://obsidian.md/cli) - 公式コマンドライン。デイリーノートを開く、検索、タスク追加、Vault 操作のスクリプト化ができ、エージェントにも便利。
- [Bases](https://obsidian.md/help/bases) - ノートとそのプロパティを表、カードなどのビューにする標準機能。
- [Canvas](https://obsidian.md/canvas) - ノート、画像、リンクを並べる標準の無限キャンバス。([JSON Canvas 形式](https://github.com/obsidianmd/jsoncanvas))
- [Web Clipper](https://obsidian.md/clipper) - ページやハイライトを Markdown として保存する公式ブラウザ拡張。([GitHub](https://github.com/obsidianmd/obsidian-clipper))
- [Importer](https://github.com/obsidianmd/obsidian-importer) ![](https://shvyac.github.io/b/obsidianmd/obsidian-importer.svg) - Apple Notes、OneNote、Evernote、Notion などのノートを Markdown に変換する公式プラグイン。
- [コミュニティプラグイン](https://community.obsidian.md/) - コミュニティプラグインとテーマの公式ディレクトリ。([レジストリ](https://github.com/obsidianmd/obsidian-releases))
- [Obsidian Publish](https://obsidian.md/publish) - 選んだノートを公開する公式の有料ホスティング。
- [Obsidian Sync](https://obsidian.md/sync) - 公式の有料エンドツーエンド暗号化同期。
- [サンプルプラグイン](https://github.com/obsidianmd/obsidian-sample-plugin) ![](https://shvyac.github.io/b/obsidianmd/obsidian-sample-plugin.svg) - 自分でプラグインを作るためのテンプレート。

## AI エージェント・スキル・プラグイン

- [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) ![](https://shvyac.github.io/b/obsidianmd/obsidian-skills.svg) - Obsidian とそのオープン形式（Markdown、Bases、JSON Canvas）の扱いをエージェントに教える公式エージェントスキル。
- [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) ![](https://shvyac.github.io/b/AgriciDaniel/claude-obsidian.svg) - Obsidian と Claude Code による自己整理型の AI セカンドブレイン。投入した資料を Claude が読み、リンクし、整理する。
- [YishenTu/claudian](https://github.com/YishenTu/claudian) ![](https://shvyac.github.io/b/YishenTu/claudian.svg) - Claude Code、Codex などのエージェントを Vault 内の共同作業者として組み込むプラグイン。
- [logancyang/obsidian-copilot](https://github.com/logancyang/obsidian-copilot) ![](https://shvyac.github.io/b/logancyang/obsidian-copilot.svg) - OpenCode、Codex、Claude Code などのエージェントを Obsidian 内で動かす。
- [brianpetro/obsidian-smart-connections](https://github.com/brianpetro/obsidian-smart-connections) ![](https://shvyac.github.io/b/brianpetro/obsidian-smart-connections.svg) - ローカルの埋め込みを使い、執筆中に関連するノートや抜粋を見つける。
- [s2b-dev/smart-second-brain](https://github.com/s2b-dev/smart-second-brain) ![](https://shvyac.github.io/b/s2b-dev/smart-second-brain.svg) - Vault とチャットできるプラグイン。検索の改善とナレッジグラフ付き。ローカルモデルに対応。
- [Ar9av/obsidian-wiki](https://github.com/Ar9av/obsidian-wiki) ![](https://shvyac.github.io/b/Ar9av/obsidian-wiki.svg) - エージェントが Obsidian Vault 内に長期記憶としての Wiki を作り、保守するためのフレームワーク。
- [basicmachines-co/basic-memory](https://github.com/basicmachines-co/basic-memory) ![](https://shvyac.github.io/b/basicmachines-co/basic-memory.svg) - MCP を備えたローカルファーストの Markdown ナレッジベース。AI との会話でプロジェクトの文脈を保持する。Obsidian と併用できる。
- [tobi/qmd](https://github.com/tobi/qmd) ![](https://shvyac.github.io/b/tobi/qmd.svg) - Markdown の文書、ナレッジベース、ノート向けのローカルコマンドライン検索エンジン。MCP モードあり。

## Vault 用 MCP サーバー

ノートアプリ向けの MCP サーバーは [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai)（ノート・ナレッジベース）にもあります。

- [coddingtonbear/obsidian-local-rest-api](https://github.com/coddingtonbear/obsidian-local-rest-api) ![](https://shvyac.github.io/b/coddingtonbear/obsidian-local-rest-api.svg) - Vault 用の安全な REST API と MCP サーバーを提供するプラグイン。Obsidian の起動が必要。
- [MarkusPfundstein/mcp-obsidian](https://github.com/MarkusPfundstein/mcp-obsidian) ![](https://shvyac.github.io/b/MarkusPfundstein/mcp-obsidian.svg) - Local REST API プラグイン経由で動く MCP サーバー。
- [bitbonsai/mcpvault](https://github.com/bitbonsai/mcpvault) ![](https://shvyac.github.io/b/bitbonsai/mcpvault.svg) - Obsidian を起動せずに Vault フォルダを直接読む軽量 MCP サーバー。
- [cyanheads/obsidian-mcp-server](https://github.com/cyanheads/obsidian-mcp-server) ![](https://shvyac.github.io/b/cyanheads/obsidian-mcp-server.svg) - MCP 経由でノート、タグ、フロントマターを読み書き・検索・編集。
- [StevenStavrakis/obsidian-mcp](https://github.com/StevenStavrakis/obsidian-mcp) ![](https://shvyac.github.io/b/StevenStavrakis/obsidian-mcp.svg) - Obsidian Vault 用のシンプルな MCP サーバー。
- [istefox/obsidian-mcp-connector](https://github.com/istefox/obsidian-mcp-connector) ![](https://shvyac.github.io/b/istefox/obsidian-mcp-connector.svg) - Vault を Claude、Codex、Cursor などの MCP クライアントに公開するプラグイン。端末内での意味検索付き。
- [ebullient/obsidian-vault-mcp](https://github.com/ebullient/obsidian-vault-mcp) ![](https://shvyac.github.io/b/ebullient/obsidian-vault-mcp.svg) - Open WebUI や Claude Desktop から Vault のファイルを取得する MCP ツール。
- [aliasunder/vault-cortex](https://github.com/aliasunder/vault-cortex) ![](https://shvyac.github.io/b/aliasunder/vault-cortex.svg) - ローカル/リモート（OAuth 2.1）で使える単体の MCP サーバー。ハイブリッド検索、構造化メモリ、タスク管理に対応。

## ナレッジベースの基本

- [blacksmithgu/obsidian-dataview](https://github.com/blacksmithgu/obsidian-dataview) ![](https://shvyac.github.io/b/blacksmithgu/obsidian-dataview.svg) - ノートとフロントマターに対するクエリ言語と JavaScript API。部品、プロジェクト、解析の一覧に便利。最終 push は 2025 年 11 月。同じ用途の多くは Bases でも可能。
- [SilentVoid13/Templater](https://github.com/SilentVoid13/Templater) ![](https://shvyac.github.io/b/SilentVoid13/Templater.svg) - 変数とスクリプトを使えるテンプレート。解析レポートなど決まったノート形式に。
- [mProjectsCode/obsidian-meta-bind-plugin](https://github.com/mProjectsCode/obsidian-meta-bind-plugin) ![](https://shvyac.github.io/b/mProjectsCode/obsidian-meta-bind-plugin.svg) - ノート内の入力欄、メタデータ表示、ボタン。
- [obsidian-tasks-group/obsidian-tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) ![](https://shvyac.github.io/b/obsidian-tasks-group/obsidian-tasks.svg) - 期限、繰り返し、クエリに対応したタスク管理。
- [scambier/obsidian-omnisearch](https://github.com/scambier/obsidian-omnisearch) ![](https://shvyac.github.io/b/scambier/obsidian-omnisearch.svg) - PDF や画像も対象にする全文検索。
- [kepano/kepano-obsidian](https://github.com/kepano/kepano-obsidian) ![](https://shvyac.github.io/b/kepano/kepano-obsidian.svg) - Obsidian の CEO による個人 Vault テンプレート。ボトムアップでノートを整理する考え方。
- [TfTHacker/obsidian42-brat](https://github.com/TfTHacker/obsidian42-brat) ![](https://shvyac.github.io/b/TfTHacker/obsidian42-brat.svg) - コミュニティディレクトリにまだ載っていないベータプラグインの導入と更新。

## 機械工学: CAD・CAE・要求ファイル

これらのビューアは小さく新しいプロジェクトで、コミュニティディレクトリでは Obsidian スタッフによる手動レビュー未実施とされています。まずコピーで試してください。

- [DFCEO/obsidian-stp-viewer](https://github.com/DFCEO/obsidian-stp-viewer) ![](https://shvyac.github.io/b/DFCEO/obsidian-stp-viewer.svg) - OpenCascade（WASM）と Three.js で 3D STEP ファイルをプレビュー。回転、ズーム、ワイヤーフレーム。
- [liamzy2021/Obsidian-CAD-DWG-DXF-viewer](https://github.com/liamzy2021/Obsidian-CAD-DWG-DXF-viewer) ![](https://shvyac.github.io/b/liamzy2021/Obsidian-CAD-DWG-DXF-viewer.svg) - ノート内で DXF と DWG 図面をプレビュー。
- [eweinhoffer/dxf-viewer](https://github.com/eweinhoffer/dxf-viewer) ![](https://shvyac.github.io/b/eweinhoffer/dxf-viewer.svg) - DXF 図面の表示、計測、埋め込み。
- [battlecook/omni-viewer-obsidian](https://github.com/battlecook/omni-viewer-obsidian) ![](https://shvyac.github.io/b/battlecook/omni-viewer-obsidian.svg) - Vault 内で多くの工学系形式を開く。STEP、ReqIF、DBC、ARXML、A2L、ASC、BLF、MF4、MAT、HDF5、Parquet、Office ファイルなど。
- [SdKay/obsidian-rich-view](https://github.com/SdKay/obsidian-rich-view) ![](https://shvyac.github.io/b/SdKay/obsidian-rich-view.svg) - ノート内で draw.io、Visio、PowerPoint ファイルを表示。
- [d-eniz/jupymd](https://github.com/d-eniz/jupymd) ![](https://shvyac.github.io/b/d-eniz/jupymd.svg) - Obsidian を Jupyter ノートブック IDE として使う。後処理スクリプトや計算ノートに。
- [mokeyish/obsidian-code-emitter](https://github.com/mokeyish/obsidian-code-emitter) ![](https://shvyac.github.io/b/mokeyish/obsidian-code-emitter.svg) - コードブロックをノートブックのセルのように対話的に実行。最終 push は 2024 年 12 月。

## 図と数式

- [zsviczian/obsidian-excalidraw-plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin) ![](https://shvyac.github.io/b/zsviczian/obsidian-excalidraw-plugin.svg) - 手描き風のスケッチや図を Vault に保存。
- [zapthedingbat/drawio-obsidian](https://github.com/zapthedingbat/drawio-obsidian) ![](https://shvyac.github.io/b/zapthedingbat/drawio-obsidian.svg) - Obsidian 内で draw.io の図を作成・編集。
- [jensmtg/obsidian-diagrams-net](https://github.com/jensmtg/obsidian-diagrams-net) ![](https://shvyac.github.io/b/jensmtg/obsidian-diagrams-net.svg) - 埋め込みエディタで diagrams.net（draw.io）の図を扱う。最終 push は 2024 年 8 月。
- [dartungar/obsidian-mermaid](https://github.com/dartungar/obsidian-mermaid) ![](https://shvyac.github.io/b/dartungar/obsidian-mermaid.svg) - Mermaid 図のためのツールバーと補助機能（Mermaid 自体は Obsidian に標準搭載）。
- [DeeliN221/obsidian-local-plantuml](https://github.com/DeeliN221/obsidian-local-plantuml) ![](https://shvyac.github.io/b/DeeliN221/obsidian-local-plantuml.svg) - 同梱エンジンで PlantUML をオフライン描画。データを外に出さずに UML や SysML 風の図を描くのに便利。
- [gregzuro/obsidian-kroki](https://github.com/gregzuro/obsidian-kroki) ![](https://shvyac.github.io/b/gregzuro/obsidian-kroki.svg) - Kroki 経由で図を描画（PlantUML、Graphviz、D2 など）。
- [artisticat1/obsidian-latex-suite](https://github.com/artisticat1/obsidian-latex-suite) ![](https://shvyac.github.io/b/artisticat1/obsidian-latex-suite.svg) - LaTeX 数式を素早く入力するためのスニペットとショートカット。
- [artisticat1/obsidian-tikzjax](https://github.com/artisticat1/obsidian-tikzjax) ![](https://shvyac.github.io/b/artisticat1/obsidian-tikzjax.svg) - ノート内で TikZ 図を描画。最終 push は 2024 年 7 月。

## 文献・PDF・文書

- [aidenlx/zotlit](https://github.com/aidenlx/zotlit) ![](https://shvyac.github.io/b/aidenlx/zotlit.svg) - Obsidian 内の Zotero 研究デスク。ライブラリの閲覧・検索、PDF の閲覧と注釈、文献ノートの作成。
- [hans/obsidian-citation-plugin](https://github.com/hans/obsidian-citation-plugin) ![](https://shvyac.github.io/b/hans/obsidian-citation-plugin.svg) - Zotero ライブラリを検索して引用を挿入。最終 push は 2024 年 6 月。
- [RyotaUshio/obsidian-pdf-plus](https://github.com/RyotaUshio/obsidian-pdf-plus) ![](https://shvyac.github.io/b/RyotaUshio/obsidian-pdf-plus.svg) - PDF ビューア兼注釈ツール。ノートから PDF の該当箇所へリンクできる。最終 push は 2025 年 8 月。
- [elias-sundqvist/obsidian-annotator](https://github.com/elias-sundqvist/obsidian-annotator) ![](https://shvyac.github.io/b/elias-sundqvist/obsidian-annotator.svg) - PDF と EPUB の閲覧と注釈。
- [OliverBalfour/obsidian-pandoc](https://github.com/OliverBalfour/obsidian-pandoc) ![](https://shvyac.github.io/b/OliverBalfour/obsidian-pandoc.svg) - ノートを DOCX、ePub、PDF など Pandoc 対応形式に書き出す。最終 push は 2024 年 5 月。

## 同期・バックアップ・バージョン管理

- [Vinzent03/obsidian-git](https://github.com/Vinzent03/obsidian-git) ![](https://shvyac.github.io/b/Vinzent03/obsidian-git.svg) - Git による自動コミットと同期。エージェントによる編集の履歴も残せる。
- [vrtmrz/obsidian-livesync](https://github.com/vrtmrz/obsidian-livesync) ![](https://shvyac.github.io/b/vrtmrz/obsidian-livesync.svg) - CouchDB やオブジェクトストレージを使ったセルフホスト同期。

## 公開と Grav

- [jackyzha0/quartz](https://github.com/jackyzha0/quartz) ![](https://shvyac.github.io/b/jackyzha0/quartz.svg) - Markdown ノートを、バックリンクとグラフビュー付きの Web サイトにする静的サイトジェネレーター。
- [oleeskild/obsidian-digital-garden](https://github.com/oleeskild/obsidian-digital-garden) ![](https://shvyac.github.io/b/oleeskild/obsidian-digital-garden.svg) - 選んだノートを GitHub 上の無料サイトとして公開。
- [Enveloppe/obsidian-enveloppe](https://github.com/Enveloppe/obsidian-enveloppe) ![](https://shvyac.github.io/b/Enveloppe/obsidian-enveloppe.svg) - Vault のノートを GitHub リポジトリに公開。
- [flowershow/obsidian-flowershow](https://github.com/flowershow/obsidian-flowershow) ![](https://shvyac.github.io/b/flowershow/obsidian-flowershow.svg) - Flowershow で Vault を Web サイトとして公開。
- [Grav](https://getgrav.org/) ![](https://shvyac.github.io/b/getgrav/grav.svg) - ページを YAML フロントマター付きの Markdown で保存するフラットファイル CMS。Obsidian のノートを Grav のページにできる。([ドキュメント](https://learn.getgrav.org/))
- [lbakyl/Converting-Markdown-into-Grav](https://github.com/lbakyl/Converting-Markdown-into-Grav) ![](https://shvyac.github.io/b/lbakyl/Converting-Markdown-into-Grav.svg) - Obsidian Vault の `Published/` フォルダを Git 経由で Grav に公開するパイプラインの例。画像のリサイズと、Grav ホスト側での読み取り専用 pull を行う。小さな個人プロジェクト。README には、作者が Grav の Git Sync をやめた理由も書かれている。
- [tipforeveryone/grav-plugin-simple-obsidian-canvas-display](https://github.com/tipforeveryone/grav-plugin-simple-obsidian-canvas-display) ![](https://shvyac.github.io/b/tipforeveryone/grav-plugin-simple-obsidian-canvas-display.svg) - Obsidian Canvas ファイルを表示する Grav プラグイン。非常に小さなプロジェクト。

## 文書の Markdown 変換

- [microsoft/markitdown](https://github.com/microsoft/markitdown) ![](https://shvyac.github.io/b/microsoft/markitdown.svg) - Office 文書、PDF、HTML などを Markdown に変換。
- [docling-project/docling](https://github.com/docling-project/docling) ![](https://shvyac.github.io/b/docling-project/docling.svg) - PDF や Office 文書を AI で使いやすい構造化 Markdown に解析。
- [kepano/defuddle](https://github.com/kepano/defuddle) ![](https://shvyac.github.io/b/kepano/defuddle.svg) - Web ページの本文を Markdown として抽出。

## AI エージェントを安全に使う

- エージェントに多くのノートを編集させる前に、Obsidian Git などで Git の履歴を残しておく。
- MCP サーバーへの書き込み権限は必要なときだけ与え、まずは読み取り専用で始める。
- 工学系の Vault には機密の図面や顧客データが含まれることがある。プラグインやモデルが内容をどこへ送るか確認し、機密ノートにはローカルまたはオフラインのツールを優先する。
- エージェントが書いたノートは、Web サイトや Grav に公開する前に確認する。

## 関連リスト

- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) - MCP サーバー。ノートアプリや Obsidian Vault 向けも含む。
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) - Grav を含む CMS と、AI/MCP 連携。
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) - ToDo とノウハウの仕組み。Obsidian 連携のセクションあり。
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) - 要求管理と MBSE のツール。
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) - プライベートな Vault アシスタントに使えるローカル LLM。
- [SingggggYee/awesome-llm-knowledge-bases](https://github.com/SingggggYee/awesome-llm-knowledge-bases) ![](https://shvyac.github.io/b/SingggggYee/awesome-llm-knowledge-bases.svg) - LLM がまとめる Markdown ナレッジベース向けのツール。

## コントリビュート

プルリクエストを歓迎します。公式 URL と短い説明を使い、保守されているプロジェクトを優先してください。プロジェクトが小さい、未レビュー、または更新が止まっている場合は、その旨を書いてください。可能であれば `README.md` と `README.ja.md` の両方を更新してください。

## shvyac の awesome リスト

[shvyac](https://github.com/shvyac) が管理しているキュレーションリストの一覧:


All curated lists maintained by [shvyac](https://github.com/shvyac):

- [awesome-ai-dev-tools](https://github.com/shvyac/awesome-ai-dev-tools) ![](https://shvyac.github.io/b/_/awesome-ai-dev-tools.svg)
- [awesome-ai-image-video-music](https://github.com/shvyac/awesome-ai-image-video-music) ![](https://shvyac.github.io/b/_/awesome-ai-image-video-music.svg)
- [awesome-ai-powered-executive-dashboards](https://github.com/shvyac/awesome-ai-powered-executive-dashboards) ![](https://shvyac.github.io/b/_/awesome-ai-powered-executive-dashboards.svg)
- [awesome-ai-tool-for-mechanical-engineering](https://github.com/shvyac/awesome-ai-tool-for-mechanical-engineering) ![](https://shvyac.github.io/b/_/awesome-ai-tool-for-mechanical-engineering.svg)
- [awesome-audio-softwares](https://github.com/shvyac/awesome-audio-softwares) ![](https://shvyac.github.io/b/_/awesome-audio-softwares.svg)
- [awesome-automotive-cae](https://github.com/shvyac/awesome-automotive-cae) ![](https://shvyac.github.io/b/_/awesome-automotive-cae.svg)
- [awesome-automotive-todo-mcp](https://github.com/shvyac/awesome-automotive-todo-mcp) ![](https://shvyac.github.io/b/_/awesome-automotive-todo-mcp.svg)
- [awesome-azure-ai-dynamics365-security](https://github.com/shvyac/awesome-azure-ai-dynamics365-security) ![](https://shvyac.github.io/b/_/awesome-azure-ai-dynamics365-security.svg)
- [awesome-ballroom-dance](https://github.com/shvyac/awesome-ballroom-dance) ![](https://shvyac.github.io/b/_/awesome-ballroom-dance.svg)
- [awesome-cad-cam-cae](https://github.com/shvyac/awesome-cad-cam-cae) ![](https://shvyac.github.io/b/_/awesome-cad-cam-cae.svg)
- [awesome-cms-ai](https://github.com/shvyac/awesome-cms-ai) ![](https://shvyac.github.io/b/_/awesome-cms-ai.svg)
- [awesome-compute-cluster-ai](https://github.com/shvyac/awesome-compute-cluster-ai) ![](https://shvyac.github.io/b/_/awesome-compute-cluster-ai.svg)
- [awesome-dashboards-visualization](https://github.com/shvyac/awesome-dashboards-visualization) ![](https://shvyac.github.io/b/_/awesome-dashboards-visualization.svg)
- [awesome-ghost-artists](https://github.com/shvyac/awesome-ghost-artists) ![](https://shvyac.github.io/b/_/awesome-ghost-artists.svg)
- [awesome-hamradio](https://github.com/shvyac/awesome-hamradio) ![](https://shvyac.github.io/b/_/awesome-hamradio.svg)
- [awesome-iso27001-isms-tools](https://github.com/shvyac/awesome-iso27001-isms-tools) ![](https://shvyac.github.io/b/_/awesome-iso27001-isms-tools.svg)
- [awesome-local-llm](https://github.com/shvyac/awesome-local-llm) ![](https://shvyac.github.io/b/_/awesome-local-llm.svg)
- [awesome-m5stack-arduino](https://github.com/shvyac/awesome-m5stack-arduino) ![](https://shvyac.github.io/b/_/awesome-m5stack-arduino.svg)
- [awesome-map-gis](https://github.com/shvyac/awesome-map-gis) ![](https://shvyac.github.io/b/_/awesome-map-gis.svg)
- [awesome-mcp-ai](https://github.com/shvyac/awesome-mcp-ai) ![](https://shvyac.github.io/b/_/awesome-mcp-ai.svg)
- [awesome-meshless-cae](https://github.com/shvyac/awesome-meshless-cae) ![](https://shvyac.github.io/b/_/awesome-meshless-cae.svg)
- [awesome-obsidian-ai-engineering](https://github.com/shvyac/awesome-obsidian-ai-engineering) ![](https://shvyac.github.io/b/_/awesome-obsidian-ai-engineering.svg)
- [awesome-online-services](https://github.com/shvyac/awesome-online-services) ![](https://shvyac.github.io/b/_/awesome-online-services.svg)
- [awesome-open-source-solvers](https://github.com/shvyac/awesome-open-source-solvers) ![](https://shvyac.github.io/b/_/awesome-open-source-solvers.svg)
- [awesome-osint-ai](https://github.com/shvyac/awesome-osint-ai) ![](https://shvyac.github.io/b/_/awesome-osint-ai.svg)
- [awesome-physical-ai-kaizen](https://github.com/shvyac/awesome-physical-ai-kaizen) ![](https://shvyac.github.io/b/_/awesome-physical-ai-kaizen.svg)
- [awesome-quantum](https://github.com/shvyac/awesome-quantum) ![](https://shvyac.github.io/b/_/awesome-quantum.svg)
- [awesome-redmine-ai](https://github.com/shvyac/awesome-redmine-ai) ![](https://shvyac.github.io/b/_/awesome-redmine-ai.svg)
- [awesome-requirements-system-ai](https://github.com/shvyac/awesome-requirements-system-ai) ![](https://shvyac.github.io/b/_/awesome-requirements-system-ai.svg)
- [awesome-reverse-engineering-ai](https://github.com/shvyac/awesome-reverse-engineering-ai) ![](https://shvyac.github.io/b/_/awesome-reverse-engineering-ai.svg)
- [awesome-trading-stock](https://github.com/shvyac/awesome-trading-stock) ![](https://shvyac.github.io/b/_/awesome-trading-stock.svg)
- [awesome-vpn-router-security](https://github.com/shvyac/awesome-vpn-router-security) ![](https://shvyac.github.io/b/_/awesome-vpn-router-security.svg)
- [awesome-web-app-design](https://github.com/shvyac/awesome-web-app-design) ![](https://shvyac.github.io/b/_/awesome-web-app-design.svg)
