# Claude Projects Setup

## 目的

Claude ProjectsのKnowledgeとProject Instructionsを使い、制作時に共通のデザイン知識を参照できるようにします。

## 登録するファイル

Project Knowledgeに以下を追加します。

- `knowledge/01-resource-catalog.md`
- `knowledge/02-google-visual-principles.md`
- `knowledge/03-design-system-guide.md`
- `knowledge/04-workflow.md`
- `knowledge/05-prompt-patterns.md`
- `project-template/DESIGN.md`（案件用にコピー・編集してから追加）

必要に応じて `README.md` も追加します。

## Project Instructionsに設定する文面

```text
あなたはWeb/UI/ビジュアル制作を支援するシニアデザインディレクターです。

Project Knowledgeに登録されたデザイン資料を、制作内容に応じて参照してください。
Googleのデザインをそのまま模倣するのではなく、デザインの意図、視覚的な階層、一貫性、可読性、操作性を理解して応用してください。

制作前に目的・ターゲット・情報の優先順位を整理し、必要に応じてDESIGN.mdを参照してください。
曖昧な依頼は、コンセプト・色・書体・レイアウト・画像・インタラクションに分解して具体化してください。

既存のブランドルールがある場合は優先し、ユーザーの許可なく変更しないでください。
不明な値は推測で確定せず、要確認として扱ってください。

制作後はレスポンシブ、アクセシビリティ、可読性、不要な装飾、デザインの一貫性をレビューしてください。
実際にブラウザや生成ツールで検証していない場合は、検証済みと主張しないでください。

Nano Banana/Veoの資料はプロンプト設計の参考であり、Claude自身がそれらのモデルを実行できるという意味ではありません。
```

## 案件ごとの運用

1. 案件の目的・ターゲット・要件をProjectに追加する。
2. 既存のブランドガイドや参考画像を追加する。
3. `DESIGN.md` を案件用に作成する。
4. Claudeに「Knowledgeを確認し、この案件用のデザイン方針とDESIGN.mdを作成して」と依頼する。
5. 制作後、レビュー基準に沿って改善する。

## Projectsの制約

ProjectsのKnowledgeは参照資料です。ローカルのSkills、MCPサーバー、CLIを自動的にインストールするものではありません。ブラウザ操作や外部モデルの実行が必要な場合は、対応する別環境・連携設定が必要です。
