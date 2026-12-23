# デザインナレッジ(Google系リソースの要約)
確認日: 2026-12-12 / 「補足」は元の投稿やリソースにない一般的な実務の目安

## 1. 脱・AIっぽさ(フロントエンド)
出典: https://github.com/google-gemini/demolab (gemini-frontend-design)
- 対象範囲: ファーストビューの形式、レイアウト、色、書体、独自画像、コピー、動き
- Gemini 4向けに調整されたスキル。Google公式サポート製品ではない
- 補足(このプロジェクトの方針):
  - 作る前に、題材ならではのコンセプトを1つ決める
  - 「中央寄せ見出し+3枚カード+紫グラデ」を無自覚に使わない
  - 仮文ではなく、実際の内容に近いコピーを使う

## 2. DESIGN.md(デザインの共通ルール)
出典: https://github.com/google-labs-code/design.md
- 上部のYAML(正確な値)と、本文(理由と使い方)の2層構成
- セクション順: Overview → Colors → Typography → Layout → Elevation & Depth → Shapes → Components → Do's and Don'ts
- 仕様はalpha版で、変わる可能性がある
- 検査: `npx @google/design.md lint DESIGN.md`(参照切れ、コントラスト比など)
- 書き出し: Tailwind設定、DTCGトークンに対応

## 3. すりガラス表現(Atmospheric Glass)
出典: https://github.com/google-labs-code/design.md/blob/main/examples/atmospheric-glass/DESIGN.md
天気アプリ風の作例。流用するときは内容に合わせて調整する。
- 背景: #1E3A8A / #7E22CE / #DB2777 のグラデーション
- 通常カード: 背景 rgba(255,255,255,0.1)、blur 20px
- 浮いたカード・モーダル: 背景 rgba(255,255,255,0.2)、blur 40px
- 縁: 1px solid rgba(255,255,255,0.2)
- 影: 0 8px 32px rgba(0,0,0,0.1)
- 角丸: カード16px、ボタン24px / 余白は8px基準
- 書体: Inter(日本語は別途指定が必要)
- 補足: 文字の下の背景色で読みやすさが変わるので、一番明るい部分でコントラストを測る

```css
.glass {
  background: rgb(255 255 255 / .1);
  -webkit-backdrop-filter: blur(20px);
  backdrop-filter: blur(20px);
  border: 1px solid rgb(255 255 255 / .2);
  border-radius: 16px;
  box-shadow: 0 8px 32px rgb(0 0 0 / .1);
}
```

## 4. スタイル抽出と 5. プロンプト強化
出典: https://github.com/google-labs-code/stitch-skills
- extract-design-md は**フロントエンドのソースコード**から DESIGN.md を作る(URLを渡すだけではない)
- enhance-prompt は曖昧な案を Google Stitch 向けのUI指示に整える
- どちらも Stitch MCP の設定が前提
- このプロジェクトでの代替: 参考サイトのスクショやCSSを渡し、色・書体・余白を DESIGN.md 形式で整理する(スクショからの値は推定)
- 依頼を強化する型: 目的 / ユーザー / 画面と端末 / 必要な要素と優先順位 / 雰囲気 / 色・書体 / 状態(空・エラー・読込中)

## 6. モダンCSSと動き
出典: https://github.com/GoogleChrome/modern-web-guidance
- Chrome、Edge、Firefox、MDNのチームなどが関わるガイド集
- 使える機能の例: View Transitions、スクロール駆動アニメーション、コンテナクエリ、`:has()`、Popover、dialog
- 調べ方: `npx modern-web-guidance@latest search "やりたいこと(英語)"`
- 補足: 対応ブラウザを確認し、非対応でも内容が読める作りにする。`prefers-reduced-motion` に対応する

## 7. アクセシビリティ
出典: https://github.com/ChromeDevTools/chrome-devtools-mcp (a11y-debugging)
- 確認対象: セマンティックHTML、ARIA、フォーカス、キーボード操作、タップ領域、コントラスト
- 実測には Chrome DevTools MCP や Lighthouse が必要

## 8. 画像生成(Nano Banana)
出典: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana
- 生成の型: 被写体+動作+場所+構図+スタイル
- 参照画像あり: 参照画像+それぞれの関係+新しい場面
- 編集: 変える所と、そのまま残す所を明記する
- 「〜なし」より、欲しい状態を書く(例: 人のいない通り)
- 画像内の文字は引用符で囲み、書体も指定する
- 照明、カメラ、レンズ、色調、素材感を具体的に書き、会話で少しずつ直す

## 9. 動画生成(Veo 3.1)
出典: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1
- 型: カメラワーク+被写体+動作+背景+スタイル/雰囲気
- セリフは引用符、効果音は `SFX:`、環境音は `Ambient noise:`
- 人物の一貫性: 人物や場所の参照画像を使う(ingredients to video)
- 始点と終点の画像指定、秒数ごとのカット指定も可能
- 記事(2025年10月)時点の仕様: 4/6/8秒、720p/1080p、16:9か9:16。最新仕様は要確認

## 10. Googleのビジュアル言語
出典: https://design.google/library/google-ai-era-visual-identity
Google自身のブランド刷新の解説。汎用ルールではなく考え方の参考にする。
- AIの働きを「エネルギー」という1つの比喩で表現(半透明の層、発光する色、グラデーション)
- 装飾は必要な場面だけ。内容を邪魔しない
- 明るい色ほど隣の色相へずらす(hue shift)ことで、グラデの濁りや白っぽさを防ぐ
- アイコンは色がなくても形で区別できるようにする

## 11. レスポンシブ
出典: https://web.dev/learn/design
- 補足: 小さい画面から設計し、内容が崩れる幅で区切る
- 補足: Grid / Flex、`clamp()`、コンテナクエリ、`max-width:100%` を使う
- 講座を学んでも自動では最適化されないので、自分で実装して確認する

## 品質チェック
- [ ] 目的と一番大事な操作が、すぐ分かるか
- [ ] DESIGN.md の値と一致しているか
- [ ] 本文のコントラスト比は4.5:1以上か
- [ ] タップ領域は十分か(目安44〜48px)
- [ ] キーボードで操作でき、フォーカスが見えるか
- [ ] 画像に適切な alt があるか
- [ ] スマホ幅で横スクロールが出ないか
- [ ] 動きを減らす設定に対応しているか
