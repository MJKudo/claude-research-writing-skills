# 検索技法ガイド

工程2(検索戦略の構築)・工程3(本検索とスクリーニング)の作業手順書。出典は末尾の「出典URL集」を参照。

目次: 1. 検索ブロック方式の手順 / 2. 日英キーワード展開 / 3. 分類の逆引き手順 / 4. 再現率と適合率の調整 / 5. データベース一覧と使い分け / 6. 実在確認の手段とフォールバック順 / 7. J-PlatPat 切り分けタスクの提示要領 / 8. 出典URL集

## 1. 検索ブロック方式の手順

1. 工程1の構成要件分説から検索の「観点」を2〜4個選ぶ(全要件を使うと絞りすぎる。技術分野+中核的特徴の組合せが基本)
2. 観点ごとにブロックを作る: 同一観点内は OR(同義語・類義語・表記ゆれ・上位/下位概念語・英日・略語・旧用語を展開)、観点間は AND
3. キーワードのみ式と分類のみ式を併走させ、OR で合算する(複線化)。分類付与のゆれとキーワード表記のゆれを相互補完する
4. 母集団が過大(スクリーニング不能な件数)なら観点を追加、過小(ベンチマークが漏れる)なら下位概念語の追加や観点の削減で調整する

## 2. 日英キーワード展開

- 日本語: 同義語(例: ねじ/ネジ/螺子)、カタカナ/漢字表記ゆれ、業界略語
- 英語: 同義語(screw/fastener)、米英綴りの差、ハイフン有無
- 上位概念(締結具/fastening means)と下位概念(小ねじ/machine screw)の両方向に展開する
- 近傍演算子が使える DB では活用する

## 3. 分類の逆引き手順

1. 予備検索で近接文献を2〜5件見つける(Google Patents のキーワード検索が手早い)
2. 各文献に付与された分類(IPC/CPC は Google Patents・Espacenet で、FI/Fターム は J-PlatPat で)を一覧化する
3. 複数の近接文献に共通して付与されている分類を主分類候補とし、分類表(Espacenet CPC ブラウザ、J-PlatPat パテントマップガイダンス)で意味と階層を確認する
4. 使い分け: 日本文献の主検索キーは FI/Fターム、欧米調査は CPC(IPC より精緻)。Fタームは目的・材料・構造など多観点の掛け算で絞り込む設計

## 4. 再現率と適合率の調整

- 再現率(漏れの少なさ)と適合率(ノイズの少なさ)はトレードオフ
- モード別の優先: FTO・無効資料調査は再現率優先(母集団を広く取り人手スクリーニングで対応)。技術動向調査は適合率寄りでも許容
- 再現率を上げる手段: 検索フィールドを広く(全文)、上位階層の分類、上位概念語の追加
- 適合率を上げる手段: 観点の追加(AND)、下位分類への限定、クレーム/タイトル・要約へのフィールド限定

## 5. データベース一覧と使い分け

**無料検索 DB(Web UI)**:

| DB | 運営 | URL | 特徴 |
| --- | --- | --- | --- |
| J-PlatPat | INPIT/特許庁 | <https://www.j-platpat.inpit.go.jp/> | 日本公報全文、FI/Fターム検索、経過情報 |
| Espacenet | EPO | <https://worldwide.espacenet.com/> | 世界1.5億件超、CPC 検索、INPADOC ファミリー・リーガルステータス |
| Google Patents | Google | <https://patents.google.com/> | 全文横断・機械翻訳・引用関係。`patents.google.com/patent/{番号}` で番号直接アクセス可 |
| PATENTSCOPE | WIPO | <https://patentscope.wipo.int/> | PCT 全文+各国コレクション、多言語横断検索(CLIR) |
| Lens.org | Cambia | <https://www.lens.org/> | 特許+学術文献の連結。個人・非商用は無料 |
| USPTO Patent Public Search | USPTO | <https://ppubs.uspto.gov/pubwebapp/> | 米国公報の公式検索 |

## 6. 実在確認の手段とフォールバック順

**無料 API(特許番号→書誌の機械的実在確認)**:

| API | 提供 | 入口 | 無料条件 |
| --- | --- | --- | --- |
| EPO OPS | EPO | <https://ops.epo.org> / <https://developers.epo.org/> | 無料登録+OAuth2。無料枠は週4GBまで(超過は有償契約)。published-data に番号を投げて書誌 XML 取得=実在確認の定番 |
| PatentsView PatentSearch API | USPTO | (旧 search.patentsview.org) | 停止中。2026年3月20日からの USPTO ODP への移行に伴い中断され、再開時期は示されていない。従来の API キーは ODP では使えない |
| USPTO Open Data Portal(ODP) | USPTO | <https://data.uspto.gov/> | PatentsView の移行先。一括データ(Bulk Datasets)は提供済み。利用には USPTO.gov アカウントでのサインイン(多要素認証)と ODP の API キーが要る |
| Google Patents Public Data | Google/IFI | BigQuery 公開データセット <https://cloud.google.com/blog/topics/public-datasets/google-patents-public-datasets-connecting-public-paid-and-private-patent-data> | BigQuery 無料枠内 |
| Lens API | Cambia | <https://www.lens.org/> | 学術・非商用は申請ベース |
| 特許庁 特許情報取得API | JPO | <https://www.jpo.go.jp/system/laws/sesaku/data/api-provision.html> | 試行提供。利用者登録(申込書をメールで送付)が要り、アクセス数に上限がある。対象は国内の特許・意匠・商標の出願情報(実用新案を除く)。五庁の出願情報を取る OPD-API は令和6年8月9日で新規申込の受付を終了。J-PlatPat 自体に公開 API なし |

**特許番号の機械的実在確認の実務手段(無料)**:

1. EPO OPS `published-data/publication/.../biblio` — 世界各国番号に対応、書誌 XML が返れば実在
2. Google Patents URL パターン(HTTP 200/404 で確認。robots.txt は `/patent/` を許可し、他の大半のパスを不許可としている。取得は確認に必要な件数にとどめる)
3. PATENTSCOPE・Espacenet の番号検索(米国公報は USPTO Patent Public Search でも確認できる)
4. WIPO「Manual on Open Source Patent Analytics」第7章 <https://wipo-analytics.github.io/manual/databases.html>

**運用ルール(フォールバック順)**:

- 第1手段: Google Patents URL(`https://patents.google.com/patent/<番号>`)を WebFetch し、書誌(発明の名称・出願人・日付)を取得する
- 第2手段(第1が不達・不明のとき): Espacenet の番号照会
- 第3手段: PATENTSCOPE / Lens.org
- 全滅時: 「実在確認保留」と明示し、ユーザーに J-PlatPat での確認を切り分けタスクとして提示する。保留のまま成果物に載せない(実在ゲート)
- 番号の正規化に注意: 国コード+番号+種別コード(例: JP2020123456A)。DB により区切り・桁の扱いが異なる

## 7. J-PlatPat 切り分けタスクの提示要領

ユーザーに J-PlatPat 検索を依頼するときは、次の様式で提示する:

```text
【J-PlatPat 検索依頼】
1. https://www.j-platpat.inpit.go.jp/ を開く
2. 「特許・実用新案検索」を選択
3. 検索式: (「論理式入力」タブにそのまま貼れる形で全文提示。例: インクジェット/CL*B41J2/14/FI)
4. 検索オプション: (期間・文献種別の指定があれば明記)
5. ヒット件数を教えてください(過大/過小なら式を調整します)
6. 結果を CSV 出力し、docs/patent-search/<案件slug>/sources/ に保存してください
   (CSV 出力は検索結果一覧の「CSV出力」ボタン。事前に CSV 出力の利用申請が要る。要約を含める場合は500件まで)
7. (工程2の網羅性ゲート検証時のみ)検索式にベンチマーク文献の公報番号を AND した式でヒット件数が1件になることを確認してください
```

論理式の書式(J-PlatPat ヘルプ「論理式の入力形式及び入力例について」による):

- 検索キーワードと構造タグをスラッシュで区切る(請求の範囲は `CL`、全文は `TX`、要約は `AB`、FI は `FI`、Fターム は `FT`)
- 演算子は半角で、`*` が AND、`+` が OR、`-` が NOT。`[ ]` は優先順位の変更に使う
- FI の展開記号の前にはカンマ、分冊識別記号の前には `@` を置く(例: `C22F1/00,601/FI`、`B22F1/00@A/FI`)
- ヒットが3,000件を超えると検索結果一覧が表示されない。その場合は観点を足して式を絞る

持ち帰り結果は(ユーザー提供)として扱い、スクリーニングで公報原文と突合してから(公報記載)に昇格させる。

## 8. 出典URL集

以下は research(`docs/superpowers/specs/2026-07-08-patent-search-research.md`)の各節末尾に記載された出典、および「補足: 特に信頼性の高い一次資料トップ5」の転記である。

### 1章(特許調査の種別と目的)の出典

- 秋山国際特許商標事務所「特許調査の種類」 <https://www.tectra.jp/akiyama-patent/post-2553/>
- 日本アイアール「特許調査の種類と概要」 <https://nihon-ir.jp/service/patentsearch-solution/main/patent-search-main/>
- 日本アイアール「特許侵害予防調査(クリアランス調査・FTO調査)」 <https://nihon-ir.jp/service/patentsearch-solution/purpose/patent-clearance-search/>
- JPDS「調査の種類別調査観点の整理」 <https://www.jpds.co.jp/info/search/003_1.html>
- 日本弁理士会 関西会 Q&A「特許調査の方法」 <https://www.kjpaa.jp/qa/46380.html>
- TMI総合法律事務所「知財DDにおける特許調査の類型と留意点」 <https://www.tmi.gr.jp/eyes/blog/2022/13596.html>
- Spruson & Ferguson: Patentability vs FTO searching の違い <https://www.spruson.com/understanding-the-differences-between-patentability-novelty-and-freedom-to-operate-prior-art-searching/>
- WIPO Toolkit Tool 5: Freedom to Operate <https://www.wipo.int/documents/d/tisc/docs-en-tisc-toolkit-freedom-to-operate-description.pdf>
- WIPO Magazine: Launching a New Product — Freedom to Operate <https://www.wipo.int/en/web/wipo-magazine/articles/ip-and-business-launching-a-new-product-freedom-to-operate-34956>
- WIPO「Guidelines for Preparing Patent Landscape Reports」 <https://www.wipo.int/edocs/pubdocs/en/wipo_pub_946.pdf>
- evort「SDI調査(特許の定期調査)」 <https://evort.jp/article/sdi>
- オンダ国際特許事務所「SDI定期調査」 <https://www.ondatechno.com/jp/search_analysis/sdi/>
- WIPO 研修資料「Basics of Patent Searching」 <https://www.wipo.int/edocs/mdocs/africa/en/wipo_pat_hre_15/wipo_pat_hre_15_t_7.pdf>

### 2章(標準的な調査プロセス)の出典

- INPIT 研修テキスト(PDF) <https://www.inpit.go.jp/content/100881807.pdf> (同系: <http://www.kautm.net/data/pds/k_total.pdf> )
- 特許庁 審査基準 第I部第2章第2節(PDF) <https://www.jpo.go.jp/system/laws/rule/guideline/patent/tukujitu_kijun/document/index/01_0202bm.pdf>
- 特許庁「登録調査機関について」 <https://www.jpo.go.jp/system/patent/gaiyo/sesaku/toroku/touroku_chousa.html>
- 日本弁理士会 会誌「特許情報調査のステップ」(PDF) <https://www.jpaa.or.jp/old/activity/publication/patent/patent-library/patent-lib/201401/jpaapatent201401_031-042.pdf>
- INPIT J-PlatPat 講習会テキスト <https://www.inpit.go.jp/j-platpat_info/lecture/patent.html> / <https://www.inpit.go.jp/j-platpat_info/lecture/patent_intermediate.html> / <https://www.inpit.go.jp/j-platpat_info/reference/index.html>
- WIPO PCT ISPE Guidelines <https://www.wipo.int/en/web/pct-system/texts/ispe/index>
- EPO Guidelines Part B 概説 <https://en.wikipedia.org/wiki/Guidelines_for_Examination_in_the_European_Patent_Office>
- 情報管理研究社「特許調査プロセス」 <https://johokanri.co.jp/patentsearch/process/>

### 3章(検索式構築の技法)の出典

- 知財実務情報Lab.「検索式の組み立て方」 <https://chizai-jj-lab.com/2022/10/18/1018/>
- 角渕由英「検索式の基本・再現率と適合率」 <https://note.com/tsunobuchi/n/nbd110dd5513a> /「特許調査の検索式の作り方」 <https://note.com/tsunobuchi/n/ne332b05845bb>
- 秋山国際特許商標事務所「検索式の基本・再現率と適合率」 <https://www.tectra.jp/akiyama-patent/post-2382/>
- 知財タイムズ「特許分類の種類と使い方(IPC/FI/Fターム)」 <https://tokkyo-lab.com/co/info-patentsearch02og>
- JPDS「検索式作成時の望ましくない演算」 <https://www.jpds.co.jp/info/search/005_1.html>
- INPIT 研修テキスト(前掲) <https://www.inpit.go.jp/content/100881807.pdf>
- WIPO「IPC and CPC Basics」 <https://www.wipo.int/edocs/mdocs/africa/en/wipo_ip_pre_16/wipo_ip_pre_16_t_8.pdf>
- Espacenet Classification search <https://worldwide.espacenet.com/help?locale=en_EP&method=handleHelpTopic&topic=classificationsearch> / CPC ブラウザ <https://worldwide.espacenet.com/patent/cpc-browser>
- 審査官のサーチ手法解説(弁理士会誌) <https://www.jpaa.or.jp/old/activity/publication/patent/patent-library/patent-lib/201112/jpaapatent201112_051-059.pdf>

### 4章(主要データベースと無料 API・実在確認手段)のその他出典

- python-epo-ops-client <https://pypi.org/project/python-epo-ops-client/> / <https://github.com/ip-tools/python-epo-ops-client/>
- PatentsView → USPTO ODP 移行ガイド <https://data.uspto.gov/support/transition-guide/patentsview>
- PQAI「Top Patent Search APIs」 <https://projectpq.ai/best-patent-search-apis-2025/>
- EPO「Open Patent Services (OPS)」 <https://www.epo.org/en/searching-for-patents/data/web-services/ops>
- USPTO「PatentsView migrating to USPTO Open Data Portal」 <https://www.uspto.gov/subscription-center/2026/patentsview-migrating-uspto-open-data-portal-march-20>
- J-PlatPat ヘルプ「論理式の入力形式及び入力例について」 <https://www.j-platpat.inpit.go.jp/help/ja/p01/arithmetic.html> /「検索結果一覧(特許・実用新案検索(国内文献))」 <https://www.j-platpat.inpit.go.jp/help/ja/p01/p0107.html>

### 5章(評価・判定の技法)の出典

- EPO Guidelines B-X 9.2 <https://xepc.eu/node/b_x_9_2>
- How to Interpret EPO Search Reports(PDF) <https://people.unica.it/liaisonoffice/files/2014/05/How-to-Interpret-EPO-Search-Reports.pdf>
- USPTO MPEP 1844 <https://www.uspto.gov/web/offices/pac/mpep/s1844.html>
- WIPO「Interpreting and using search and examination reports」 <https://www.wipo.int/edocs/mdocs/aspac/en/wipo_ip_bkk_12/wipo_ip_bkk_12_www_238945.pdf>
- 知財管理 Vol.69 No.6 (2019)「クレームチャートを作成するための留意事項について」 <http://www.jipa.or.jp/kaiin/kikansi/honbun/2019_06_849.pdf>
- 知財実務情報Lab.「侵害予防調査 ⑩オールエレメントルールの具体例」 <https://chizai-jj-lab.com/2023/11/21/1121/>
- 知財実務のTips「オールエレメントルールとシングルエンティティルール」 <https://ip-tips.com/all_emement_rule_single_entity_rule/>

### 6章(報告書の標準構成)の出典

- INPIT「検索の考え方と報告書の作成」 <https://www.inpit.go.jp/content/100881807.pdf> / <http://www.kautm.net/data/pds/k_total.pdf>
- 角渕由英「特許調査報告書作成」 <https://note.com/tsunobuchi/n/nee062f8cbf16> /「生成AI時代の特許調査報告書の作成」 <https://note.com/tsunobuchi/n/nbe464973b68a>
- WIPO Patent Landscape Report ガイドライン <https://www.wipo.int/edocs/pubdocs/en/wipo_pub_946.pdf>

### 7章(調査の限界と品質管理)の出典

- 特許庁「公報に関するFAQ」 <https://www.jpo.go.jp/system/laws/koho/general/koho_faq.html>
- 創英国際特許法律事務所「公報発行日に関するトリビア」 <https://www.soei.com/%EF%BC%BB%E7%89%B9%E8%A8%B1%EF%BC%8Fip5%E3%80%81wipo%EF%BC%BD%EF%BC%9C%E3%82%B3%E3%83%A9%E3%83%A0%EF%BC%9E%E5%85%AC%E5%A0%B1%E7%99%BA%E8%A1%8C%E6%97%A5%E3%81%AB%E9%96%A2%E3%81%99%E3%82%8B%E3%83%88/>
- パテント誌「特許出願の公開時期について」 <https://jpaa-patent.info/patent/viewPdf/4576>
- ロジック・マイスター「効率性、網羅性、再現性」 <https://logic-meister.com/pages/74/>
- IP調査塾「特許調査の種類と網羅性について」 <https://www.ip-searcher.co.jp/archives/kensakukouza/more1>
- 日本弁理士会 会誌(前掲) <https://www.jpaa.or.jp/old/activity/publication/patent/patent-library/patent-lib/201401/jpaapatent201401_031-042.pdf>

### 補足: 特に信頼性の高い一次資料トップ5

1. INPIT 調査業務実施者育成研修テキスト <https://www.inpit.go.jp/content/100881807.pdf>
2. 特許庁 審査基準 第I部第2章第2節 <https://www.jpo.go.jp/system/laws/rule/guideline/patent/tukujitu_kijun/document/index/01_0202bm.pdf>
3. WIPO PCT ISPE Guidelines <https://www.wipo.int/en/web/pct-system/texts/ispe/index>
4. WIPO Patent Landscape Report Guidelines <https://www.wipo.int/edocs/pubdocs/en/wipo_pub_946.pdf>
5. WIPO Manual on Open Source Patent Analytics <https://wipo-analytics.github.io/manual/databases.html>

留意点: 5章・6章のデータベースと API の提供条件は 2026年12月に各公式ページで確認した内容である。提供条件は変わるので、案件で使う前に公式ページで確かめる。特許庁「特許情報取得API」のうち新規申込の受付を終えたのは、五庁の出願情報を取る OPD-API である(2024年8月9日)。国内の出願情報を取る API は利用者登録のうえで使える。PatentsView の API は停止中のため、新規に機械アクセスするなら EPO OPS(無料枠 週4GB)+ USPTO ODP + Google Patents Public Data(BigQuery)の組み合わせになる。
