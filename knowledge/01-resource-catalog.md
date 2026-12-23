# Resource Catalog — 11項目

この一覧は、ユーザーが提示した11項目をClaude向けに整理したもの。stitch-skillsのURLは2回重複していたため、別々のSkillとして④⑤に分けている。

## ① Gemini DemoLab — gemini-frontend-design

- **URL**：https://github.com/google-gemini/demolab
- **関連Skill**：`gemini-frontend-design`
- **種類**：GeminiチームのAgent Skillsリポジトリ
- **内容**：WebサイトやWebアプリのデザイン・構築に関するSkill。画面構成、レイアウト、色、タイポグラフィ、独自画像、コピー、モーションなどを扱う。
- **使いどころ**：新規LP、Webサイトのリデザイン、アプリUIのアートディレクション。
- **Claudeでの扱い**：Agent Skills形式の移植・導入を検討できるが、リポジトリはGeminiモデル向けに調整されている。Gemini固有ツールやモデル前提の記述を確認し、Claudeで使える部分だけ採用する。
- **注意**：Google GeminiチームによるSkillであっても、Claudeで同じ評価・挙動が得られる保証はない。
- **公式README**：https://github.com/google-gemini/demolab/blob/main/README.md

## ② DESIGN.md

- **URL**：https://github.com/google-labs-code/design.md
- **種類**：Coding Agent向けデザインシステム記述フォーマットとCLI
- **内容**：YAML形式の機械可読トークンと、Markdown形式の人間向けデザイン意図を組み合わせる。
- **記述対象**：Colors、Typography、Layout、Elevation、Shapes、Motion、Voice & Content Strategy、Components、Do's and Don'tsなど。
- **CLI例**：
  ```bash
  npx @google/design.md lint DESIGN.md
  npx @google/design.md export --format css-tailwind DESIGN.md
  npx @google/design.md export --format json-tailwind DESIGN.md
  npx @google/design.md export --format dtcg DESIGN.md
  ```
- **使いどころ**：ブランドルールの一元管理、複数画面の一貫性維持、デザイントークンの検証・出力。
- **Claudeでの扱い**：プロジェクトに `DESIGN.md` を置き、Claudeに制作前・実装中に参照させる。
- **注意**：フォーマットはAlpha段階。スキーマとCLIは更新される可能性がある。
- **仕様**：https://github.com/google-labs-code/design.md

## ③ Atmospheric Glass — DESIGN.mdのサンプル

- **URL**：https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md
- **種類**：②のリポジトリに含まれるデザインシステム例
- **内容**：Atmospheric Glassというビジュアルテーマのデザイン仕様。ガラス質感や色、タイポグラフィ、UIの構成などを具体的なDESIGN.md形式で表す。
- **使いどころ**：Glassmorphismを使う画面の参考、DESIGN.mdの書き方の学習。
- **Claudeでの扱い**：構造・説明方法・トークンの表現を参考にする。別案件に色や値をそのまま適用しない。
- **注意**：独立したインストーラブルツールではなく、DESIGN.mdの例。

## ④ Stitch Skills — extract-design-md

- **リポジトリ**：https://github.com/google-labs-code/stitch-skills
- **Skill**：`stitch::extract-design-md`
- **種類**：Google Labs Stitch向けAgent Skill
- **内容**：フロントエンドのソースコードなどからデザインシステムを読み取り、DESIGN.mdを作成する。
- **抽出対象の例**：色、タイポグラフィ、レイアウト、余白、UIコンポーネント、視覚的なルール。
- **使いどころ**：既存サイトの分析、リニューアル前のデザイン把握、既存UIのルール化。
- **Claudeでの扱い**：Stitch SkillsはClaude Codeを対応エージェントとして記載している。Stitch MCPとの連携やSkillの依存関係を確認して導入する。
- **注意**：Skillの現行仕様を確認し、ソースコードから観測できない値を推測で確定しない。

## ⑤ Stitch Skills — enhance-prompt

- **リポジトリ**：https://github.com/google-labs-code/stitch-skills
- **Skill**：`stitch::enhance-prompt`
- **種類**：Google Labs Stitch向けAgent Skill
- **内容**：曖昧なUIアイデアを、画面構造やUI/UX用語を含む具体的なStitch向けプロンプトへ変換する。
- **使いどころ**：「設定画面を作って」「カフェサイトを作って」などの短い依頼を、実装可能な画面要件へ具体化する。
- **Claudeでの扱い**：Stitch向け最適化部分はStitchで使用する場合に活用。Claude単独で使う場合は、要件整理・プロンプト改善の考え方を移植する。
- **注意**：Stitch専用の出力形式やツール呼び出しは、他の制作環境にそのまま適用できない。

## ⑥ Modern Web Guidance

- **URL**：https://github.com/GoogleChrome/modern-web-guidance
- **導入ガイド**：https://developer.chrome.com/docs/modern-web-guidance/get-started
- **種類**：Google ChromeチームのCoding Agent向けWebプラットフォームSkill/CLI
- **内容**：モダンなブラウザ機能、CSSレイアウト、Web API、パフォーマンス等に関するガイドを検索・取得する。
- **使いどころ**：現代的なCSS、View Transitions、ブラウザAPI、レイアウト、パフォーマンス改善。
- **Claude Code導入例**：
  ```text
  /plugin marketplace add GoogleChrome/modern-web-guidance
  /plugin install modern-web-guidance@googlechrome
  ```
  導入後、必要に応じて `/reload-plugins`。
- **注意**：README記載のTelemetry、オプトアウト、バージョン要件を確認する。Telemetryを無効にする環境変数の例は `DISABLE_TELEMETRY=1`。

## ⑦ Chrome DevTools MCP — a11y-debugging

- **URL**：https://github.com/ChromeDevTools/chrome-devtools-mcp
- **Skill**：`a11y-debugging`
- **種類**：Chrome DevToolsをAIエージェントに接続するMCPサーバー/CLIとSkills
- **内容**：Chromeブラウザの操作、ページ確認、スクリーンショット、コンソール・ネットワーク・パフォーマンスの調査、アクセシビリティ検証など。
- **a11y-debuggingの対象**：セマンティックHTML、ARIA、フォーカス状態、キーボード操作、タップターゲット、色のコントラスト。
- **Claude Code導入例**：
  ```text
  /plugin marketplace add ChromeDevTools/chrome-devtools-mcp
  /plugin install chrome-devtools-mcp@chrome-devtools-plugins
  ```
  またはMCPのみなら：
  ```bash
  claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
  ```
- **注意**：ブラウザ接続と権限が必要。既に同じMCPを設定している場合は二重登録しない。

## ⑧ Nano Banana — 公式画像生成ガイド

- **URL**：https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana?hl=en
- **種類**：Google Cloudの画像生成プロンプトガイド
- **内容**：画像生成・編集、参照画像、構図、光、質感、画像内文字、部分編集、マスク、透明背景、レイヤー分解、編集可能なSVG等のプロンプト設計。
- **基本の考え方**：Subject + Action + Location/Context + Composition + Style/Specs。
- **編集の考え方**：変更対象を明確にし、維持する要素をKeep clauseとして指定する。
- **使いどころ**：Web用メインビジュアル、広告バナー、商品画像、画像編集、複数素材の一貫性維持。
- **Claudeでの扱い**：画像生成プロンプトを設計するための参考資料。実際の生成には対応するNano Banana/Gemini環境と必要な利用権限が別途必要。
- **注意**：モデル世代・機能・API・料金は記事公開後も更新される。記事内の対象モデルを確認する。

## ⑨ Veo 3.1 — 公式動画生成ガイド

- **URL**：https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1?hl=en
- **種類**：Google Cloudの動画生成プロンプトガイド
- **内容**：カメラワーク、ショット、被写体、動作、背景、スタイル、照明、音声、参照素材、開始/終了フレームなど。
- **基本構成**：Cinematography + Subject + Action + Context + Style & Ambiance。
- **使いどころ**：広告動画、Web背景動画、プロモーション、絵コンテ、ショット設計。
- **Claudeでの扱い**：動画の演出設計・プロンプト作成に使う。生成自体はVeoを利用できる別環境で行う。
- **注意**：記事の公開時期と現行モデル仕様を照合し、現行機能として保証されているか確認する。

## ⑩ Google AI Era Visual Identity

- **URL**：https://design.google/library/google-ai-era-visual-identity
- **記事名**：Google in the AI Era — The craft and strategy behind the brand's new visual language
- **種類**：Google Designのブランドデザイン解説記事
- **内容**：GoogleのAI時代のビジュアルアイデンティティ刷新。エネルギーというメタファー、半透明レイヤー、発光する色、応答するグラデーション、色相シフト、アプリアイコン、形状、モーション、Google Sans Flexなどを解説。
- **使いどころ**：ブランドの視覚言語、色の設計意図、モーション、アイコン、システム全体の一貫性を学ぶ。
- **Claudeでの扱い**：単なるGoogle風の色やグラデーションの模倣ではなく、デザイン判断の理由を学ぶために使う。
- **注意**：Googleのブランド固有の事例であり、すべての案件に同じ色・表現を適用するためのテンプレートではない。

## ⑪ Learn Responsive Design

- **URL**：https://web.dev/learn/design
- **種類**：Web.devの無料レスポンシブデザイン学習コース
- **内容**：レスポンシブデザインの考え方、メディアクエリ、レイアウト、タイポグラフィ、国際化など。
- **使いどころ**：PC・タブレット・スマートフォンで適切に機能するWebサイトの設計。
- **Claudeでの扱い**：画面幅ごとの情報優先順位、流動的なレイアウト、文字サイズ、言語・書字方向への配慮を検討する際に参照する。

## 目的別の優先順位

| 目的 | 最初に参照する資料 |
|---|---|
| Webデザインの方向性 | ① Gemini DemoLab |
| ブランド・UIルールの保存 | ② DESIGN.md |
| ガラス質感の参考 | ③ Atmospheric Glass |
| 既存サイトの分析 | ④ extract-design-md |
| 抽象的な依頼の具体化 | ⑤ enhance-prompt |
| モダンCSS・ブラウザ機能 | ⑥ Modern Web Guidance |
| ブラウザ検証・アクセシビリティ | ⑦ Chrome DevTools MCP |
| 画像生成 | ⑧ Nano Banana |
| 動画生成 | ⑨ Veo 3.1 |
| デザイン思想・ブランド表現 | ⑩ Google AI Era |
| レスポンシブ設計 | ⑪ Learn Responsive Design |
