# Claudeにデザインのレビューをさせるための指示書

このファイルをClaude（または他のAIエージェント）に渡し、対象のデザイン（スクリーンショット／URL／コード）と一緒にレビューを依頼するためのまとめです。
想定は、個人用スペース（Webアプリ）やWeb UIのレビュー。スマホ幅（390×844pt、iPhone 17e）を基準にします。

## 依頼文テンプレート（コピーして使う）

```text
添付のデザインをレビューしてください。基準はこのファイルの「レビュー手順」と「判定基準」に従ってください。
- 指摘は優先順位（P1: 直すべき / P2: 直した方がよい / P3: 好みの範囲）付きで
- 各指摘に根拠を添えること（どの基準・どの数値・どの事例に反しているか）
- 良い点も最初に挙げること
- 確認できなかったこと（ダークモード実画面、実機表示など）は「未確認」として分けて書くこと
- 修正案は具体的な数値・文言で示すこと（「余白を広げる」ではなく「16px→24px」）
```

## レビュー手順

1. **まず全体を見る** — better-interface の観点で画面全体を点検し、第一印象と構造の問題を掴む。
2. **数値と作法で判定する** — 余白・角丸・影・文字・色・タップ領域は better-* スキルと HIG / WCAG の数値で合否を決める。感想で決めない。
3. **チェックリストで漏れを防ぐ** — Checklist Design の該当ページ／フロー／コンポーネント項目と、Vercel Web Interface Guidelines の細部（フォーカス、ヒットターゲット、ローディング、アニメーション）で照合する。
4. **見た目の基準は事例と比べる** — 近い雰囲気のギャラリー事例（SANKOU!、SiteInspire、Minimal Gallery、Mobbin、60fps）と並べ、引き算・余白・密度が水準に届いているかを見る。真似るためではなく判断の裏取りに使う。
5. **AIっぽさ（AI slop）を点検する** — 紫〜青グラデーション、入れ子のカード、絵文字アイコン、意味のない囲み、均一すぎる角丸・影がないか。参考: Impeccable、Taste Skill、Make Interfaces Feel Better。
6. **優先順位付きで報告する** — P1/P2/P3、根拠、具体的な修正案、未確認事項を分けて書く。

## 判定基準（数値）

### レイアウト・余白
- 余白は8px単位。グループ内は狭く、グループ間は広く（余白の階層で区切る）
- 無駄な囲みを減らす。カード／枠／ピルは役割があるものだけ（検索・入力欄、選択チップ、アイコンタイル、開くボタン、タブバー）。区切りはまず余白・文字の太さ・明度差で
- 入れ子の角丸は同心円：外側の半径 ＝ 内側の半径 ＋ パディング
- 影は階層表現のみ。区切り線と影を両方使わない
- 画像には1pxの半透明アウトライン

### 文字
- 本文は16px前後／行間1.7前後。12px未満の文字は使わない
- 見出しは `text-wrap: balance`、本文は `text-wrap: pretty` で不自然な改行を避ける
- 数字が並ぶ場所は tabular-nums
- ラベルは常に見える状態にする（プレースホルダーで代用しない）

### 色・コントラスト
- 本文コントラスト4.5:1以上、大きな文字3:1以上（WCAG AA）
- 状態（選択／非選択、エラー等）を色だけで伝えない
- ダークモードは背景と面の明度差が十分か、影が消えても階層が読めるか

### 操作
- タップ領域は48px以上（HIG既定44ptを満たす）。見た目より小さい場合はヒットエリアを広げる
- 主要ボタンは1画面に1つ。破壊的操作には確認、できれば取り消し（undo）
- 追加・設定は独立した画面／シートで。入口は1か所だけ（重複ボタンを置かない）
- 二次的な操作は隠すが、状態（絞り込み中など）は件数などで見えるようにする
- タブは1つだけ選択状態になり、切り替えが目で分かること
- フォーカス表示（focus-visible）が見えること。キーボードで全操作できること
- 押下フィードバック（scale 0.96程度）と画面遷移の動きがあること。モーションは0.3秒以内が目安、`prefers-reduced-motion` を尊重

### スマホ実寸チェック（390×844pt）
- 横スクロールが出ていないか、文字やボタンが切れていないか
- 1行に要素を詰めすぎていないか（タイトル＋バッジ＋アイコン等の圧迫）
- スクロールしても検索・タブなど主要操作に届くか（sticky等）
- リストが100件規模でも探せるか（検索、カテゴリジャンプ、折りたたみ）

## 参照リソース（レビューで使うもの）

### 数値・作法の基準
- better-* スキル（better-interface / better-ui / better-typography / better-layout / better-colors / better-accessibility / better-writing / better-motion）— https://github.com/jakubkrehel/skills
- Apple Human Interface Guidelines — https://developer.apple.com/jp/design/human-interface-guidelines
- WCAG — https://www.w3.org/WAI/standards-guidelines/wcag/
- デジタル庁デザインシステム — https://www.digital.go.jp/policies/servicedesign/designsystem
- Vercel Web Interface Guidelines — https://vercel.com/design/guidelines
- Checklist Design — https://checklist.design
- Laws of UX — https://lawsofux.com/

### AIっぽさ対策・品質スキル（未導入のものは参照のみ）
- Impeccable — https://impeccable.style （audit/polish、46ルール検出）
- Taste Skill — https://github.com/Leonxlnx/taste-skill （アートディレクションとブラウザ確認）
- Make Interfaces Feel Better — https://github.com/jakubkrehel/make-interfaces-feel-better （細部の原則）
- Emil Kowalski skills — https://github.com/emilkowalski/skills （アニメーションレビュー等）
- ThinkUI — https://thinkui.xyz （実在UIリファレンスをMCPで渡す。有料）
- Uizze — https://uizze.com/ （UIリファレンスをスキル/MCPで渡す。有料）

### 見た目の事例（近いものを選んで比べる）
- SANKOU! — https://sankoudesign.com/ （国内サイトの基準）
- SiteInspire — https://www.siteinspire.com/ （静かで編集的なサイト）
- Minimal Gallery — https://minimal.gallery/ （引き算・囲みの少なさ）
- Mobbin — https://mobbin.com （実在アプリのフロー事例）
- 60fps — https://60fps.design （iOSのモーション事例）
- Dark Mode Design — https://www.darkmodedesign.com/ （ダークモード事例）
- MUUUUU.ORG / I/O 3000 / Web Design Clip / 81-web.com （国内ギャラリー）

### 参考サイトの抽出（レビュー前に数値化したいとき）
- designlang — https://github.com/Manavarya09/design-extract （URLからDESIGN.md生成。ダークサイトは背景・文字色を先に確認）
- Dembrandt — https://github.com/dembrandt/dembrandt （トークン抽出、MCP対応）
- awesome-design-md — https://github.com/VoltAgent/awesome-design-md （ブランドのDESIGN.md集）
- StyleMoth — https://stylemoth.com/ （実在サイトのシステム化。無料は3件のみ、公式ではない）

## 報告フォーマット

```markdown
## 良い点
- ...

## P1（直すべき）
- [場所] 問題 → 根拠（基準・数値・事例）→ 修正案（具体的な数値・文言）

## P2（直した方がよい）
- ...

## P3（好みの範囲）
- ...

## 未確認
- ダークモード実画面 / 実機表示 / フォント描画 など、確認できなかったもの
```

## 注意
- ガイドライン同士が食い違うときは、対象プラットフォーム（iPhoneならHIG）を優先し、数値は better-* で決める。
- 事例は「真似る」ためではなく「判断の裏取り」に使う。
- レビューで終わらせず、承認された修正はバッチ単位で適用し、適用後に390px幅で再確認する。
- 全リソースの一覧（134件）と場面別チートシートは「デザインリソース」スペースで管理し、mdタブから書き出せる。
