# 集客媒体 費用対効果チェッカー

個人サロン（美容室・ネイル・まつげ・リラク）向けの無料ツールです。集客媒体ごとに、新規のお客様1人あたりの獲得コスト、何回来店で元が取れるか、1年の粗利を計算します。静的ページだけで動き、入力内容はブラウザの外に送信されません。

公開URL：https://aisocialos.github.io/salon-roi/

## ファイル

- `index.html`：チェッカー本体。計算式はページ内「計算方法」に記載
- `articles/`：解説記事3本
- `privacy.html`：入力データとアクセス解析の扱い
- `assets/config.js`：サイト設定。`goatcounterCode` が空のあいだはアクセス解析を読み込まない
- `assets/analytics.js`：GoatCounter の読み込みと、入力変更イベント `calc-edit` の記録（1ページ表示につき1回）

## アクセス解析を有効にする

1. https://www.goatcounter.com でサイトを作り、サイトコードを控える。
2. `assets/config.js` の `goatcounterCode` に入れてコミット・プッシュする。GitHub Pages が自動で更新される。

## データの出典

世田谷区「環境衛生関係営業施設一覧」美容所一覧（令和8年3月31日時点）、CC BY 4.0。https://www.city.setagaya.lg.jp/02245/3224.html
