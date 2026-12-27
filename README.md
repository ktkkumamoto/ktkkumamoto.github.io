# ktkkumamoto.github.io

個人で作っているアプリの紹介と、各アプリのプライバシーポリシー。
GitHub Pages で `https://ktkkumamoto.github.io/` に公開している。

## 構成

```
/                         ポートフォリオ（アプリ一覧）
/style.css                共通のスタイル（これ 1 枚で全ページ）
/snowdome/                SnowDome の紹介
/snowdome/privacy/        プライバシーポリシー（日本語）
/snowdome/privacy/en/     同（英語）
/snowdome/support/        サポート・よくある質問
/fogwindow/               くもりまど（同じ形）
/jellyfish/               くらげのよる（同じ形）
/hanabi/                  HANABI（同じ形）
/hanabisimple/            花火シンプル（同じ形）
/hanabitext/              打ち上げ花火文字（同じ形）
/koifood/                 鯉に餌（同じ形）
/dondonpower/             ドンドンパワー！（同じ形）
/catdash/                 ねこダッシュ（同じ形）
/teacat/                  お茶ねこ（同じ形）
/tumipotato/              ツミポテト（同じ形）
/hokuro/                  ほくろコレクションの紹介（/hokuro/en/ が英語）
/hokuro/privacy/          プライバシーポリシー（/en/ が英語）
/hokuro/support/          サポート・よくある質問（/en/ が英語）
```

## 方針

- 素の HTML。Jekyll は使わない（`.nojekyll` を置いてある）。
  ビルドが要らないぶん、落ちる要素が減る。
- アプリを足すときは `/<アプリ名>/` のフォルダを作り、
  トップのカードに 1 行足す。
- **ストアに出した URL は変えない。** プライバシーポリシーの URL は
  Google Play と App Store の両方に登録するので、変えると差し替えが要る。
  独自ドメインを使うなら、ストアに出す前に決めること。

## ポリシーを直すとき

アプリが扱う情報が変わったら（SDK を足した、権限が増えたなど）、
必ずポリシーも直して最終更新日を改める。日本語と英語の両方。
