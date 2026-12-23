# Claude Google Design Knowledge Pack

Google/Gemini/Chrome が公開しているデザイン・フロントエンド・画像/動画生成リソースを、Claude Projects と Claude Code で活用するための資料集です。

## 目的

ClaudeにGoogleの画面をそのまま模倣させるのではなく、次の制作能力を高めるための参照資料とワークフローを提供します。

- 目的とターゲットに沿ったアートディレクション
- デザインの根拠を言語化する力
- 色・タイポグラフィ・余白・レイアウトの一貫性
- 優れたサイトからデザインシステムを抽出する力
- 現代的なCSS/ブラウザ機能を用いた実装
- アクセシビリティ・レスポンシブ・パフォーマンス検証
- 画像・動画生成プロンプトの具体化

## パッケージ構成

| ファイル | 用途 |
|---|---|
| `CLAUDE.md` | 全プロジェクト共通指示（PCの `~/.claude/CLAUDE.md` に置く） |
| `knowledge/01-resource-catalog.md` | 11項目の公式URL・内容・使い分け |
| `knowledge/02-google-visual-principles.md` | Google AI Eraの記事から抽出したデザイン原則 |
| `knowledge/03-design-system-guide.md` | DESIGN.mdの作り方とテンプレート |
| `knowledge/04-workflow.md` | Web/UI/画像/動画の制作・レビュー手順 |
| `knowledge/05-prompt-patterns.md` | UI・画像・動画のプロンプト設計 |
| `setup/claude-projects.md` | Claude Projectsへの登録方法 |
| `setup/claude-code.md` | Claude CodeのSkills/MCP導入手順 |

## Claude Projectsで使う場合

1. ClaudeでProjectを作成する。
2. `knowledge/` 内のMarkdownをProject Knowledgeにアップロードする。
3. `setup/claude-projects.md` の指示文をProject Instructionsに設定する。
4. 案件ごとにロゴ、参考サイト、既存デザイン、要件書などを追加する。

Projectsに資料をアップロードするだけでは、外部のSkillやMCPはインストールされません。

## Claude Codeで使う場合

1. `CLAUDE.md` をPCの `~/.claude/CLAUDE.md` に、`knowledge/` を `~/.claude/knowledge/` に置く（全プロジェクト共通で読まれる）。
2. プロジェクト固有の決まりは、そのプロジェクト直下の `CLAUDE.md` に書く（共通分を繰り返さない）。
3. `setup/claude-code.md` を読み、必要なSkills/MCPのみ導入する。

## リソースの分類

- **知識・デザイン思想**：Google Design Library、Google AI Era Visual Identity、Learn Responsive Design
- **デザイン仕様**：DESIGN.md、Atmospheric Glass
- **Agent Skills**：Gemini DemoLab、Stitch Skills、Modern Web Guidance
- **ブラウザ検証ツール**：Chrome DevTools MCP
- **生成AIのプロンプトガイド**：Nano Banana、Veo 3.1

## 重要な注意

- 元投稿では `stitch-skills` が2回掲載されていました。URLとしては重複で、実質11項目・10個の異なるURLです。④と⑤は同一リポジトリ内の別Skillです。
- `DESIGN.md` はAlpha段階のフォーマットです。仕様やCLIは変わる可能性があります。
- `Atmospheric Glass` は独立ツールではなく、DESIGN.mdリポジトリ内のサンプルです。
- Nano Banana/VeoはGoogleの生成モデル用ガイドです。Claudeがそのモデルを直接実行できるようになるわけではありません。
- Skills/MCPはコードや外部アクセス権限を伴う場合があります。README、ライセンス、依存関係、権限、Telemetryを確認してから導入してください。
- 公式URLは作成時点で確認した参照先です。導入前に最新のREADMEと公式ドキュメントを再確認してください。
