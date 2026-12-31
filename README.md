# 日食のシャドウボーラー 公式サイト（GitHub Pages 公開用）

このフォルダの中身が、そのまま公式サイト一式です。`index.html` と `assets/` 配下の素材（画像・アニメーションWebP・同梱フォント）はすべて相対パスでつながっているので、GitHub Pages に置けばそのまま公開できます。外部CDNには依存していません（「試合をはじめる」ボタンだけ、現在のゲーム公開リンクへ飛びます）。

## 公開手順

1. **リポジトリを作る**
   GitHub にログインし、右上の「＋」→「New repository」。Repository name はたとえば `shadowball-official-site`、公開範囲は **Public** にして「Create repository」。
2. **ファイルをアップロードする**
   ZIP を展開し、**中身**（`index.html`、`assets` フォルダ、`README.md`、`.nojekyll`）を、リポジトリ画面の「Add file」→「Upload files」にドラッグ＆ドロップして「Commit changes」。
   ※ ZIP ファイル自体ではなく、展開した中身を上げてください。`.nojekyll` は隠しファイルで見えない場合がありますが、無くても公開はできます。
3. **Pages を有効にする**
   リポジトリの「Settings」→ 左メニューの「Pages」→「Build and deployment」で Source を「Deploy from a branch」、Branch を `main` / `(root)` にして「Save」。
4. **公開URLを確認する**
   数分待って同じ Pages 画面を再読み込みすると、公開URLが表示されます。形式は `https://<ユーザー名>.github.io/shadowball-official-site/` です。

## 更新するとき

新しい ZIP を展開し、手順2と同じ「Upload files」で上書きアップロードして Commit すれば、数分で反映されます。

## 中身

- `index.html` … サイト本体（1ファイル）
- `assets/` … タイトル画像・背景・キャラクター画像、試合映像のアニメーションWebP（4本）とその静止画、favicon
- `assets/fonts.css` と `assets/fonts/` … 同梱フォント（Oswald / Zen Kaku Gothic New、SIL OFL 1.1。ライセンス文同梱）
- `.nojekyll` … GitHub Pages の Jekyll 処理を止めるための空ファイル

© 2026–2027 日食のシャドウボーラー制作 / All rights reserved.
