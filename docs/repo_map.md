# repo_map: tools
ブラウザだけで動く単体 HTML ツールの置き場。ツールごとにサブディレクトリを作り `index.html` で完結させる。GitHub Pages (main のルート) で公開。

## 入口
- 一覧ページ: ルートの `index.html` (公開 URL https://seishiro-nishioka.github.io/tools/)
- 各ツール: `<tool>/index.html` をブラウザで開く (ビルドなし)
- zip 作成: `scripts/package.sh dist` (出力 `dist/`、gitignore)
- リリース: `v<日付>.<その日の何回目>` のタグを push → `.github/workflows/release.yml` が zip を GitHub Releases に出す

## ディレクトリ構成
- `<tool>/` — 1ツール1フォルダ (`index.html` + `README.md`)。現在: zoom-pip, pdf-split-merge, pdf-text-extract, pdf-unlock, pdf-stamp, et-xlsx, serial-monitor, overlay-camera, cad2d, odb2kicad, panel-yield, gerber-panelize, mlcc-dcbias, mlcc-size-cap, i2c-rc
- `scripts/` — `package.sh`
- `.github/workflows/` — `release.yml`
- ルート直下 — `index.html` (一覧)、`manifest.webmanifest`、`icon*` (PWA 用)

## 主要モジュール
- `index.html` — ツール一覧ページ
- `scripts/package.sh` — `index.html` を持つ各フォルダを自動で zip 化し、`tools-all.zip` と `notes.md` も作る
- `cad2d/slvs.js` — SolveSpace の拘束ソルバー (同梱。`cad2d/LICENSE` あり)

## 触るときの注意
- ツール同士は依存させない。サーバー処理は使わずデータはブラウザ内で完結させる
- 新ツール追加時はルート `index.html` の一覧にも項目を足し、フォルダに `README.md` を置く (README.md のツール一覧表も更新するのが慣例か (未確認))
- 外部ライブラリ (PDF.js、JSZip など) は CDN から読む
- 新フォルダは `package.sh` の対象に自動で入る (`index.html` があれば)
