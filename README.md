# tools

ブラウザだけで動く、ちょっとしたHTMLツールの置き場です。ツールごとにサブディレクトリを作り、`index.html`単体で完結させます。

```
tools/
├─ index.html        ← ツール一覧ページ
├─ zoom-pip/          ← ズームPiPメーカー
│   ├─ index.html
│   └─ README.md
├─ pdf-split-merge/   ← PDF分割・結合ツール
│   ├─ index.html
│   └─ README.md
├─ pdf-unlock/        ← PDFパスワード解除
│   ├─ index.html
│   └─ README.md
├─ pdf-stamp/         ← PDFスタンプ
│   ├─ index.html
│   └─ README.md
├─ et-xlsx/           ← .et ⇄ .xlsx 変換
│   ├─ index.html
│   └─ README.md
├─ serial-monitor/    ← シリアル通信モニター
│   ├─ index.html
│   └─ README.md
├─ overlay-camera/    ← 重ね撮りカメラ
│   ├─ index.html
│   └─ README.md
├─ odb2kicad/         ← ODB++ → KiCad 変換
│   ├─ index.html
│   └─ README.md
├─ panel-yield/       ← 基板の取り数計算
│   ├─ index.html
│   └─ README.md
├─ gerber-panelize/   ← ガーバーの面付け
│   ├─ index.html
│   └─ README.md
├─ mlcc-dcbias/       ← MLCC の DC バイアス特性
│   ├─ index.html
│   └─ README.md
├─ mlcc-size-cap/     ← MLCC のサイズと容量の傾向
│   ├─ index.html
│   └─ README.md
├─ i2c-rc/            ← I2C ラインの RC 時定数
│   ├─ index.html
│   └─ README.md
└─ <次のツール>/
    ├─ index.html
    └─ README.md
```

## 運用ルール

- 各ツールは他のツールに依存せず、`index.html`を開くだけで動く単体のページにする
- サーバー処理が必要な機能は原則使わない(データはブラウザ内で完結させる)
- 新しいツールを追加したら、ルートの`index.html`にも一覧項目を追加する
- 各ツールフォルダには簡単な`README.md`(何をするツールか・使い方)を添える

## 公開

GitHub Pagesで公開(`main`ブランチのルートを配信)。

**公開URL: https://seishiro-nishioka.github.io/tools/**

## ダウンロード

各ツールは [GitHub のリリース](https://github.com/seishiro-nishioka/tools/releases/latest) から zip でダウンロードできます。展開して `index.html` をブラウザで開くと使えます。外部ライブラリ (PDF.js、JSZip など) は公開版と同じく CDN から読み込むため、インターネット接続が必要です。

- 最新版の固定リンク: `https://github.com/seishiro-nishioka/tools/releases/latest/download/<ツール名>.zip` (例: [odb2kicad.zip](https://github.com/seishiro-nishioka/tools/releases/latest/download/odb2kicad.zip))
- 全ツールまとめ: [tools-all.zip](https://github.com/seishiro-nishioka/tools/releases/latest/download/tools-all.zip) (展開後の `index.html` が一覧ページ)

### リリースの作り方

`v<日付>.<その日の何回目>` のタグを push すると、GitHub Actions (`.github/workflows/release.yml`) が `scripts/package.sh` で各ツールを zip にしてリリースを作ります。新しいツールのフォルダは自動で対象になります。

```
git tag v2026.11.27.1
git push origin v2026.11.27.1
```

手元で zip だけ作るときは `scripts/package.sh dist` (`dist/` に出力)。

## ツール一覧

| ツール | 内容 |
|---|---|
| [zoom-pip](zoom-pip/) | 動画の一部を枠で囲み、拡大映像をピクチャインピクチャで重ねて書き出すツール |
| [pdf-split-merge](pdf-split-merge/) | PDFをページ単位に分解して並べ替え、PDF/PNG/JPGとして書き出すツール |
| [pdf-text-extract](pdf-text-extract/) | PDFに埋め込まれた文字データだけを抽出するツール(OCRではなくテキスト層の解析、罫線表のCSV化・Excel出力にも対応) |
| [et-xlsx](et-xlsx/) | WPS Spreadsheets の .et と Excel の .xlsx を相互に変換するツール(値・数式・表示形式・結合セル・列幅。.xlsx → .et では数式は値になる) |
| [serial-monitor](serial-monitor/) | マイコンなどのシリアルポートをポート/ボーレート指定で読み書きするツール(Web Serial API) |
| [cad2d](cad2d/) | 点・線分・円を配置し、SolveSpaceの幾何拘束ソルバーで正確に組み立てる簡易2D CAD |
| [overlay-camera](overlay-camera/) | 基準写真をカメラ映像に半透明で重ね、同じ角度・距離・画角で撮り直すカメラ(差分・輪郭表示、前後比較画像の書き出し) |
| [odb2kicad](odb2kicad/) | ODB++ の基板データを KiCad で閲覧できる .kicad_pcb に変換するツール(部品・ネット・パッド・ビア付き、表/裏のプレビュー) |
| [panel-yield](panel-yield/) | 基板単品のサイズから、定尺板あたりの取り数が多くなるワークサイズを逆算するツール(定尺板・ワークのプレビューと比較付き) |
| [gerber-panelize](gerber-panelize/) | KiCad の基板単品のガーバーから、JLCPCB に出す面付けパネルのガーバー zip とずらした CPL を作るツール(レールの向き・回転・行×列の案の一覧、全レイヤーのプレビュー、切り離しチェック付き) |
| [mlcc-dcbias](mlcc-dcbias/) | MLCC の DC バイアスによる容量低下を、電界で正規化した共通曲線とサイズ・容量からの層厚推定で見積もるツール(データシートの1点で補正可) |
| [mlcc-size-cap](mlcc-size-cap/) | MLCC のサイズ × 定格電圧ごとの最大容量 (村田 GRM の量産品) をグラフと表で比較し、DC バイアス後の実効容量も重ねて見るツール |
| [i2c-rc](i2c-rc/) | I2C ラインのプルアップ抵抗・ダンピング抵抗・GND 間コンデンサから時定数と tr/tf を計算し、定常状態の波形と Rp−tr のグラフを描いて I2C 規格 (Standard / Fast / Fast-mode Plus) と比べるツール |
