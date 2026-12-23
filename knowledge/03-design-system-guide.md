# DESIGN.md — Design System Guide

## DESIGN.mdとは

`DESIGN.md` は、Coding Agentに視覚的なアイデンティティを継続的・構造的に伝えるためのフォーマットです。

- YAML：正確なデザイントークン
- Markdown：ブランドの背景、デザイン意図、適用ルール

値だけでなく「なぜその値を使うのか」を説明することで、Claudeがルールを機械的に適用するだけでなく、適切な判断をしやすくします。

## 主なセクション

1. Overview
2. Colors
3. Typography
4. Layout
5. Elevation & Depth
6. Shapes
7. Motion & Micro-interaction
8. Voice & Content Strategy
9. Components
10. Do's and Don'ts

## 作成ルール

- 実際に確認できた値と、提案値を区別する。
- 不明値は `TBD` として残す。
- 色には用途を付ける（primary、surface、text、border等）。
- フォントは利用可能な書体とフォールバックを記録する。
- spacingは単位とスケールを揃える。
- コンポーネントは通常・hover・active・focus・disabled等の状態を定義する。
- モーションにはdurationとtiming functionを記録する。
- Do/Don'tには具体的な例を書く。
- ブランド資料がある場合はそちらを優先する。

## 検証・出力

公式CLIの例：

```bash
npx @google/design.md lint DESIGN.md
npx @google/design.md export --format css-tailwind DESIGN.md
npx @google/design.md export --format json-tailwind DESIGN.md
npx @google/design.md export --format dtcg DESIGN.md
```

フォーマットはAlpha段階のため、最新のREADMEを確認する。

## 公式リポジトリ

https://github.com/google-labs-code/design.md

## Atmospheric Glassの例

https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md

Atmospheric Glassはサンプルの一つです。別案件へ色・透明度・角丸をそのまま流用するのではなく、構造と説明方法を参考にしてください。
