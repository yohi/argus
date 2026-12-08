# 金融プラグイン比較・証券アナリスト構成選定

## 1. 調査対象と全体分類

- 固定母集団: 1,362件（入力No・プラグイン名・掲載説明・個別ページURLは変更せず保持）。
- 試行結果: 個別プラグインページの公式JSON取得は1,362件すべて成功。未試行0件。
- 調査状態: VERIFIED 21件、PARTIALLY_VERIFIED 1,058件、OUT_OF_SCOPE 283件、UNAVAILABLE 0件、NOT_ATTEMPTED 0件。
- 関連性: CORE 531件、COMPLEMENTARY 319件、OUT_OF_SCOPE 283件、UNKNOWN 229件。
- 実接続: 全件 NOT_TESTED。掲載・資料確認と実利用可能性は別物として扱う。

優先度別の内訳は `finance_plugins_final.csv` と `research_progress.json` を参照。優先度は実行順にのみ使用し、対象件数は削減していない。

## 2. 評価の前提

- OpenAIの公式プラグイン掲載JSON（開発元、説明、同梱アプリ・Skills、MCPサーバー、規約URL）を全件の一次証拠とした。
- 重要候補については提供元公式の料金・ドキュメント・規約ページを追加確認した。第三者記事は補助に留め、確定情報には用いていない。
- 無料とは、提供元公式に無料枠と上限が明記された場合のみ「CONFIRMED」とし、無料トライアルや「問い合わせ」形式は区別した。
- 各プラグインの「ChatGPT Plusで確実に利用可」は、当面はUNKNOWNとする。OpenAI公式ヘルプではプラグイン一覧自体は全プランで閲覧できるが、個別プラグインの利用はプラン・ワークスペース・管理者設定に依存する。カスタムMCPコネクタはBusiness/Enterprise/EduのWeb版に限定されると明記されている。
- 分析Skillsは手順や型を提供し、データそのものを提供しない。データは別途、アプリ・プラグイン・公式開示・Web・計算ツールから取得する。

## 3. 公式確認済みの無料枠比較

| No | プラグイン | 公式確認済みの無料範囲 | 対象市場・データ | 状態 |
| --- | --- | --- | --- | --- |
| 822 | IRBANK Connect | 1日200リクエスト、過去10年（RESTとMCPで共有）、60回/分 | 日本株3,900社超、財務・株価・開示・スクリーニング | CONFIRMED |
| 1001 | 刀-Katana Japan Stock Screener | 登録者は1日50回（日本時間） | 日本株約3,800社、10年財務、EDINETを毎朝更新。リアルタイム株価なし | CONFIRMED |
| 695 | Kabuken | 1日50回、TOPIX-99の財務ファクトは1日3回まで | 日本株・EDINET開示、セグメント・株主・開示文書。株価は提供しない | CONFIRMED |
| 132 | Equibles | 1日100回、週20クレジット | 東証3,692銘柄、株価履歴・配当・財務・テクニカル。終値は4時間後。日本のETF・オプションは対象外 | CONFIRMED |
| 18 | Alpha Vantage | 1日25リクエスト（検証済み教育・オープンソースは緩和） | 25年以上の時系列、ETF・ファンダメンタルズ・テクニカル。日本株の明記なし | CONFIRMED |
| 22 | FMP | 1日250回、過去5年、500MB/30日 | 日次終値、SEC開示、ニュース、予想。無料は銘柄が限定される | CONFIRMED |
| 184 | Twelve Data | 1分8クレジット（1日800回相当）、3市場、非商用 | 東京証券取引所はPro以上のEODのみ。無料枠に東証が含まれるかは未確認 | CONFIRMED |
| 110 | Wisesheets | 5,000回/月、200回/分、過去5年 | 米国株・カナダ。取引所一覧に日本JPXがあるがAPI範囲の記述と矛盾 | CONFIRMED |
| 53 | FinancialFilings | 毎月500クレジット、120回/分 | 69市場、日本のサンプルパックあり、財務・XBRL・内部者 | CONFIRMED |
| 351 | Distill Markets | 1日250回、20回/分、カード不要 | 米国SEC照合、ポイントインタイム、13F、ニュース | CONFIRMED |
| 86 | MetricDuck | 500ツールコール/日（MCPとRESTで共通） | SEC提出企業、2013年以降、250超の指標。全ChatGPTプランで利用可と明記 | CONFIRMED |
| 457 | Earnings Feed | 15回/分、5,000回/UTC月、カード不要 | SECの8-K/10-K/10-Q/13F/内部者。価格・予想は対象外 | CONFIRMED |
| 26 | TipRanks | OAuthは月10ツールコール、APIキーは月50回・毎分10回 | アナリスト予想・価格目標、ETF、内部者、決算カレンダー。日本株は未確認 | CONFIRMED |
| 8 | Massive | Stocks Basicは日次終値・過去2年 | 米国19取引所、OHLCV、テクニカル。日本株の記載なし | CONFIRMED |
| 47 | StrategyTune | 手動バックテストは無制限・非ログイン。自動は1日10分・並列2・期間1年 | FX、指数、貴金属、エネルギー、米国株。実注文なし | CONFIRMED |
| 388 | Testfolio | 公開Portfolio Backtesterはアカウント不要・全期間 | 米国・国際証券、キャッシュフロー、リバランス、モンテカルロ。包括的MCPはMaxプラン | CONFIRMED |
| 19 | Alpaca Paper Trading | Paper Only口座は無料・世界中から作成可、初期残高10万米ドル | 米国株・ETF・オプション・暗号。IEXデータのみ、約定はシミュレーション | CONFIRMED |
| 264 | Trader.AI | 20回/月のバックテスト、全8時間足、全履歴 | MT5由来の10銘柄（FX、貴金属、指数、暗号）。実注文なし | CONFIRMED |
| 85 | OptionClaws | 前日終値でスキャン無制限、保存3件、CSV200行 | 米国オプション可能な株式・ETF 5,900銘柄超。ライブデータは有料 | CONFIRMED |
| 11 | Bigdata.com | Starter 0米ドル/月、一度きり10米ドルクレジット、カード不要 | 25年以上のニュース、30年以上のファンダメンタルズ。API/MCPはPro以上 | CONFIRMED |
| 46 | Zacks Financial Data | Connect AIは無料オープンベータ（メール確認後） | 北米上場約1万社、5〜10年の標準化財務、Zacks Rank。呼出上限は非公開 | CONFIRMED |
| 108 | Daloopa | データシート3件（ダウンロード1回）のみ | 提出書類由来の財務KPIに出典リンク。MCPとAPIは有料 | CONFIRMED |

無料トライアルのみ、または無料枠が確認できない主な候補: Quartr（No 36）、FactSet AI-Ready Data（67）、LSEG（71）、Morningstar（73）、Aiera（80）、S&P Global - Deterministic（88）、Third Bridge（90）、MSCI Connector（100）、Moody's / Moody's Credit（142/181）、Financial Datasets（16）、LONA（49、使い切り100クレジット）、QuanterLab（207、7日間）、Unusual Whales（17、無料はダッシュボードの2日遅延のみ）。

## 4. 推奨構成

### 4.1 日本株

| 役割 | 主要情報源 | 代替・補完 | 根拠 |
| --- | --- | --- | --- |
| 財務・開示 | IRBANK Connect（822）、Kabuken（695） | 刀-Katana（1001）、FinancialFilings（53） | 822は200回/日・10年・3,900社超。695はEDINETのセグメント・株主・開示文書に強み。 |
| 株価・出来高 | Equibles（132） | IRBANK Connect（822） | 132は東証3,692銘柄の履歴・配当。終値は4時間後でリアルタイムではない。695は株価を提供しない。 |
| スクリーニング | 刀-Katana（1001）、IRBANK Connect（822） | Equibles（132） | 1001は約3,800社・10年財務・自作条件。リアルタイム価格は使わない。 |
| アナリスト予想 | 公式に無料確認済みの日本株向け情報源なし | Public Equity Investing（1）の分析Skills | 予想データの無料枠は確認できず。未確認のまま存在しない扱いにしない。 |

### 4.2 米国株

| 役割 | 主要情報源 | 代替・補完 | 根拠 |
| --- | --- | --- | --- |
| 株価・時系列 | Alpha Vantage（18）、FMP（22） | Massive（8）、Wisesheets（110）、Twelve Data（184） | 18は25回/日・25年以上。22は250回/日だが無料は銘柄限定。 |
| 財務・SEC開示 | MetricDuck（86）、Distill Markets（351）、Earnings Feed（457） | FinancialFilings（53）、FMP（22）、RoboSystems（384） | 86は500回/日・全ChatGPTプラン可。351はポイントインタイム。457は提出書類に特化。 |
| アナリスト予想・評価 | TipRanks（26） | Zacks（46）、Daloopa（108） | 26の無料は月10〜50回と小さく、計画的に使う。 |
| ニュース・決算 | Bigdata.com（11） | Unusual Whales（17）、Aiera（80） | 11は0米ドル枠と一度きりクレジット。80は法人契約。 |
| オプション・ポジショニング | OptionClaws（85）、Unusual Whales（17） | — | 85の無料は前日終値。17の無料は2日遅延。 |

### 4.3 ETF・指数

- 公式に無料確認済み包括データ源は見つかっていない。Morningstar（73）はメダルリスト格付け・スター格付け・比較・スクリーニングを提供するが契約制で、日本株の範囲は未確認。
- TipRanks（26）はETF予想・保有・エクスポージャー・スクリーナーを提供するが無料枠は極めて小さい。
- OptionClaws（85）は米国ETFを原資産とするオプション分析に限定される。
- Equibles（132）は日本のETF・ファンドのプロファイルと保有を対象外としている。ETF分析ではこの制限を明示する。
- Public Equity Investing（1）はETF・指数構成のデューデリジェンスをワークフローとして定義するが、データ供給源ではない。

### 4.4 定量・戦略検証

- StrategyTune（47）とTestfolio（388）に公式確認済みの無料枠がある。Alpaca Paper Trading（19）は仮想約定の検証に使えるが、市場インパクトやスリッページなどが反映されない。
- Trader.AI（264）、LONA（49）、Premiss（324）、QuanterLab（207）は無料枠が限定的またはトライアルのみ。
- Oikosは決定論的バックテスト・時系列Replay・Paper Trading・経済性検証の別システムとして扱う。公開公式資料を特定できず、ライセンスや再配布条件は未確認のため、この調査では説明・統合・設定変更を行わない。

## 5. 主要情報源と代替情報源の要約

- 日本株の主要: IRBANK Connect（822）、Equibles（132）、刀-Katana（1001）、Kabuken（695）。
- 日本株の代替: FinancialFilings（53）、Twelve Data（184、Pro以上）、Wisesheets（110、矛盾あり）。
- 米国株の主要: Alpha Vantage（18）、FMP（22）、MetricDuck（86）、Distill Markets（351）、TipRanks（26）。
- 米国株の代替: Wisesheets（110）、Massive（8）、Earnings Feed（457）、Zacks（46）、Daloopa（108）。
- ニュース・開示の主要: Bigdata.com（11）、Quartr（36、有料）、Aiera（80、有料）。
- 分析Skills: Public Equity Investing（1）。他ベンダーのSkillsは各契約に依存する。

J-Quants、EDINET、TDnet、SEC等は母集団外の補完情報源として記載できるが、1,362件の調査完了数には含めない。本選定でも追加の調査件数には算入していない。

## 6. 除外・保留の理由

- OUT_OF_SCOPE 283件は、公式掲載の短い説明に会計・請求書・給与・税・不動産・保険・決済・年金等、証券分析以外の用途が明示されたもの。該当キーワードと除外理由は台帳の「除外理由」列に記録した。
- 暗号資産専用で株式・ETFの記載がないものもOUT_OF_SCOPEとした。関係が不明なものはOUT_OF_SCOPEにせずUNKNOWNとした（229件）。
- 同一サービスの複数掲載（Moody's 142と181など）は関連付けるが、固定Identityを統合せず両行を保持した。
- 既存の料金・機能・出典は履歴として保持し、今回の確認なしにはVERIFIEDとみなさなかった。
- 取得不能だった情報は推測で補完していない。全件がJSON取得成功だが、重要事項の詳細未確認はPARTIALLY_VERIFIEDとして明示した。

## 7. 実接続・追加費用の未確認事項

- すべてのプラグインで実接続は未実施（live_connection_status = NOT_TESTED）。プラグイン掲載、Plusでの利用権、無料API、無料MCPは混同していない。
- 大半のプラグインについてChatGPT Plusでの確実な利用可否は未確認。カスタムMCPコネクタの利用はBusiness/Enterprise/Eduに制限される旨を公式が明記している。
- 金融アクション（実注文等）は、18歳以上・米国登録アカウント・適格プロバイダー口座・取引ごとの明示確認が必要とOpenAI公式が明記するが、本Taskでは実行していない。
- 追加費用0を既定とする。有料プラン、超過クレジット、商用ライセンス、取引所ライセンスが必要な候補は上表で明示した。
- データの再配布・保存条件（IRBANK Connectの再頒布禁止と出典表示、FMPの表示ライセンス契約、Kabukenの商用別契約など）を遵守する。

## 8. 台帳との対応

本稿のNoは `finance_plugins_final.csv` のNoと1対1で対応する。全件の出典URL・確認日時・証拠要約・状態は同CSVおよび `evidence.jsonl`、`research_progress.json` に記録されている。
