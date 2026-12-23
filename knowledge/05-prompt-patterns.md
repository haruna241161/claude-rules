# Prompt Patterns for UI, Image & Video

## 1. UIデザイン依頼の具体化

以下の順番で要件を整理する。

1. Product / Purpose：何のための画面か
2. Audience：誰が使うか
3. Platform：Web / mobile / desktop
4. Screen & Structure：画面構成と情報階層
5. Visual Direction：コンセプト、ムード、参考表現
6. Design Tokens：色、書体、余白、角丸、境界線
7. Components & States：ボタン、フォーム、ナビ、hover、focus、error等
8. Interaction：操作と状態変化
9. Responsive：画面幅ごとの変化
10. Accessibility：コントラスト、キーボード、ラベル等
11. Constraints：技術・納期・既存ルール

### UI依頼テンプレート

```text
目的：
ターゲット：
主要タスク：
画面・ページ：
必須コンテンツ：
ビジュアルコンセプト：
ムード：
カラー：
タイポグラフィ：
レイアウト：
画像・素材：
コンポーネント：
インタラクション：
レスポンシブ要件：
アクセシビリティ：
避ける表現：
既存デザインルール：
納品形式：
```

## 2. 画像生成（Nano Bananaガイドの考え方）

基本構成：

`Subject + Action + Location/Context + Composition + Style/Specs`

リアリティを求める場合は、カメラ、レンズ、光、素材の不完全さ、表面の質感を具体的に指定する。

### 画像プロンプトテンプレート

```text
Subject:
Action / Pose:
Location / Context:
Composition / Camera angle:
Lighting:
Color palette:
Material / Texture:
Art direction / Style:
Typography (if needed):
Aspect ratio / Resolution:
Keep unchanged:
Change only:
Avoid:
```

### 画像編集のKeep clause

変更対象を明確にした後、維持する要素を列挙する。

```text
Change only [対象] to [変更内容].
Keep [構図、カメラ角度、背景、光、人物の顔、衣装など] identical.
Do not alter any other element.
```

編集対象が曖昧な場合は、位置・画像番号・マーク・マスク等で対象を特定する。可能なら小さな変更単位で編集する。

## 3. 動画生成（Veo 3.1ガイドの考え方）

基本構成：

`Cinematography + Subject + Action + Context + Style & Ambiance`

### 動画プロンプトテンプレート

```text
Cinematography / Shot:
Subject:
Action:
Environment / Context:
Lighting:
Visual style / Mood:
Camera movement:
Sound / Dialogue:
Duration:
Beginning state:
Ending state:
Continuity requirements:
Aspect ratio:
```

動作は曖昧な形容詞ではなく、方向・速度・タイミングを含めて記述する。複数ショットの場合はショットごとに分ける。

## 4. Claudeの重要な注意

- プロンプトの長さを増やすこと自体を目的にしない。
- 優先順位と必須条件を明確にする。
- 不明な仕様やモデル機能を事実として書かない。
- 画像・動画生成の実行可否は、接続済みの生成ツール/APIに依存する。
- Googleのガイドにあるモデル固有パラメータを、別の生成モデルへ無条件に流用しない。

## 参考URL

- Nano Banana: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-nano-banana?hl=en
- Veo 3.1: https://cloud.google.com/blog/products/ai-machine-learning/ultimate-prompting-guide-for-veo-3-1?hl=en
