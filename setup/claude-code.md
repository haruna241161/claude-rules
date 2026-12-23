# Claude Code Setup — Skills & MCP

このファイルはClaude Code用です。Claude ProjectsにMarkdownをアップロードするだけなら、この手順は不要です。

## 0. 導入前チェック

- Claude Codeが利用可能であること
- Node.js / npm等のバージョン要件を各リポジトリで確認
- README、LICENSE、SECURITY、依存関係、権限を確認
- 既存の同名MCPやPluginを二重登録しない
- 必要なものだけ導入し、一括インストールを避ける
- APIキーや秘密情報をGitやプロンプトに書かない

## 1. Gemini DemoLab — gemini-frontend-design

リポジトリ：
https://github.com/google-gemini/demolab

公式READMEのSkill導入例：

```bash
npx skills add google-gemini/demolab --skill gemini-frontend-design
```

注意：GeminiチームのSkillです。Claude Code向けのインストール可否・互換性は、使用するSkills CLIと現在のSkill metadataを確認してください。Gemini固有ツールや指示が含まれる場合はClaude向けに移植・調整します。

## 2. DESIGN.md CLI

```bash
npx @google/design.md lint DESIGN.md
```

必要に応じてトークンを出力：

```bash
npx @google/design.md export --format css-tailwind DESIGN.md
npx @google/design.md export --format json-tailwind DESIGN.md
npx @google/design.md export --format dtcg DESIGN.md
```

CLIはプロジェクトに必要な場合だけ使用します。仕様はAlpha段階なので最新READMEを確認してください。

## 3. Google Labs Stitch Skills

リポジトリ：
https://github.com/google-labs-code/stitch-skills

Claude Code向けに個別Skillを入れる例：

```bash
npx skills add google-labs-code/stitch-skills --skill extract-design-md -a claude-code
npx skills add google-labs-code/stitch-skills --skill enhance-prompt -a claude-code
```

プラグインバンドルを使う場合：

```bash
npx plugins add google-labs-code/stitch-skills --target claude-code
```

Stitch SkillsはStitch MCPとの連携を前提にするSkillが含まれます。Stitchの認証・MCP接続・Skill間依存をREADMEで確認してください。選択的に導入する場合は依存Skillも確認します。

## 4. Modern Web Guidance

Claude Code Pluginの例：

```text
/plugin marketplace add GoogleChrome/modern-web-guidance
/plugin install modern-web-guidance@googlechrome
```

必要に応じてPlugin画面でAutoUpdateを有効化し、次を実行：

```text
/reload-plugins
```

Telemetryを無効にする場合のREADME記載例：

```bash
export DISABLE_TELEMETRY=1
```

導入元：
https://github.com/GoogleChrome/modern-web-guidance

## 5. Chrome DevTools MCP

### Plugin（MCP + Skills）

```text
/plugin marketplace add ChromeDevTools/chrome-devtools-mcp
/plugin install chrome-devtools-mcp@chrome-devtools-plugins
```

Claude Codeを再起動し、`/skills` 等で利用可能か確認します。

### MCPサーバーのみ

```bash
claude mcp add chrome-devtools --scope user npx chrome-devtools-mcp@latest
```

PluginとMCP単独の両方を重複導入しないでください。既存設定がある場合は先に確認します。

`a11y-debugging` はセマンティックHTML、ARIA、フォーカス、キーボード操作、タップターゲット、色のコントラストなどを監査するSkillです。

## 6. Nano Banana / Veo

これらはプロンプトガイドです。Claude CodeにSkillやMCPが自動追加されるわけではありません。

実際に画像・動画を生成するには、対象サービスのアカウント、API、権限、料金、利用地域などを別途確認します。APIキーは環境変数やシークレット管理を利用してください。

## 7. 導入後の動作確認

- `/plugin` や `/skills` で導入状態を確認
- 必要なMCPが接続されているか確認
- 既存のブラウザセッションやChrome接続を確認
- 簡単なテストページでスクリーンショット取得・コンソール確認を行う
- アクセシビリティ監査を試し、実際に結果が返るか確認
- 動作しない場合は最新READMEとTroubleshootingを確認

## 公式ドキュメント

- Gemini DemoLab: https://github.com/google-gemini/demolab
- DESIGN.md: https://github.com/google-labs-code/design.md
- Stitch Skills: https://github.com/google-labs-code/stitch-skills
- Modern Web Guidance: https://github.com/GoogleChrome/modern-web-guidance
- Chrome DevTools MCP: https://github.com/ChromeDevTools/chrome-devtools-mcp
