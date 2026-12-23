# まるっと予算ナビ＠八潮市（非公式）

八潮市の**令和8年度一般会計当初予算（471.1億円）**が「どこから入り、何に使われるか」を、図やグラフで見られるページです。八潮市が公開している予算書・予算の概要と、総務省が公開している決算統計をもとに、個人が作成しました。

> **このページは八潮市の公式サイトではありません（非公式）。** 数字は当初予算（年度はじめの計画）で、年度途中の補正予算や、実際に使った額（決算）とは異なります。正確な数字は、必ず下の「出典」の資料でご確認ください。

- 公開ページ：https://kagayakuyashio-bit.github.io/budget-navi-yashio/
- 運営者：荒川たかひろ（一般市民。議員・会派・後援会などの立場はありません）
- 数字の誤りを見つけたら：[Issues](https://github.com/kagayakuyashio-bit/budget-navi-yashio/issues) でお知らせください。

---

## 見られる内容

| タブ | 内容 |
|---|---|
| お金の流れ | 歳入（市税・国県支出金・市債など）が、歳出の各款にどう使われるかをサンキー図で表示 |
| 前年度との違い | 令和7年度当初予算と比べた、款ごとの増減 |
| わたしの税金 | 年収などから、個人住民税（市民税・県民税）のめやすを計算 |
| 近隣と比べる | 近隣の5市（草加市・三郷市・越谷市・川口市・吉川市）との決算比較。埼玉県内の市で並べるカードも表示 |
| 似た市と比べる | 全国の似た5市（摂津市・北名古屋市・稲城市・日進市・綾瀬市）との決算比較 |
| 基金と財政 | 基金の残高や財政指標の長期推移（平成29年度〜令和6年度） |
| 説明と出典 | 使った資料の URL、検算の結果、比較先の選び方 |

事業ごとの一覧・補助金一覧は、いまのところ載せていません。令和8年度の予算書の明細部分が、文字を取り出せない画像の PDF で公開されているためです。

---

## 出典

| 資料 | 使った内容 |
|---|---|
| [八潮市 令和8年度当初予算](https://www.city.yashio.lg.jp/shisei/zaiseijokyo/yosan/r8/tosyoyosan/index.html)（当初予算の概要・一般会計予算書） | 歳入・歳出の款・項、前年度予算額、款ごとの財源内訳、繰入金（基金の取り崩し）の内訳 |
| [八潮市 人口・世帯数](https://www.city.yashio.lg.jp/shisei/tokei/jinko_setaisu/jinko_setaisu.html) | 人口（令和8年12月1日現在 93,614人） |
| [市町村別決算状況調（総務省）](https://www.soumu.go.jp/iken/kessan_jokyo_2.html) | 近隣・似た市との比較、基金・財政指標の長期推移 |
| [類似団体別市町村財政指数表（総務省）](https://www.soumu.go.jp/iken/ruiji/ruijiR06.html) | 類似団体区分（八潮市は「都市Ⅱ－３」） |

比較先をどう選んだかは [docs/hikaku.md](docs/hikaku.md) に記録しています。

---

## 数字の作り方と確かめ方

- 令和8年度の予算書の明細部分（第1表・事項別明細書）は画像の PDF です。ページを画像にして目で読み取り、手で転記しました。
- 転記した数字は、「款の合計＝予算の総額」「款ごとの項の合計＝款の額」「財源内訳の4区分の合計＝款の額」などを、プログラム（`tools/check.py`）で自動検算しています。検算を通すために数字を調整することはしていません。
- 公開前には `python3 tools/check.py --release` で、サンプルデータの混入や設定の不整合がないことも確認しています。

---

## 更新するとき

```bash
python3 tools/build_site.py          # 設定とデータを index.html に反映
python3 tools/check.py               # 検算
python3 tools/check.py --release     # 公開前の最終確認
python3 -m http.server 8000          # 手元で確認（http://localhost:8000）
```

詳しい手順は [docs/fork-guide.md](docs/fork-guide.md) にあります。

---

## ライセンス・クレジット

- このページは、[local-budget-navi](https://github.com/bakumon-mirai/local-budget-navi)（汎用ベーステンプレート）を fork して作りました。元をたどると、山田ゆうじ氏が公開している [まるっと予算ナビ@小諸（thunder-19900512/komoro-budget）](https://github.com/thunder-19900512/komoro-budget)（Copyright (c) 2026 Yuji Yamada・MIT License）です。各地域版は有志がそれぞれの責任・名称で公開する独立したサイトで、原著作者や特定政党の公認プロジェクトではありません。
- MIT License の対象範囲（`index.html`・`tools/`）や、テンプレートで新規追加されたファイルの詳細は、[NOTICE](NOTICE) と [LICENSE](LICENSE) を参照してください。
- **Git 履歴上のデータ・ライブラリに関する注意**：fork 関係を保つため、元のコミット履歴には小諸市の公開資料由来のデータ（旧 `data/`・旧 `og.png`）と、以前同梱していた D3.js（ISC License、Copyright 2010-2023 Mike Bostock）が含まれます。データは MIT License の対象外です。現在のテンプレートは D3.js への依存をなくしており、このリポジトリの現在のファイルには D3.js は含まれません。詳細は [NOTICE](NOTICE) を参照してください。
- `data/` の八潮市の予算データと、総務省の統計から作成した比較データは、出典元（八潮市・総務省）の利用条件に従って利用してください。出典は上の表のとおりです。

### fork して再利用する方へ

[LICENSE](LICENSE) の原著作者の著作権表示（`Copyright (c) 2026 Yuji Yamada`）と MIT License 本文、[NOTICE](NOTICE) は削除しないでください。別の自治体版を作るときは、元のテンプレートの手順書 [docs/ai-setup-guide.md](docs/ai-setup-guide.md) が使えます。
