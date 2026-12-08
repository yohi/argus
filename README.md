# Argus

AI-powered equity research and financial intelligence platform.

Argus は、日本株・米国株・ETFの証券分析を支援する金融情報源・分析ワークフローの調査プロジェクトです。Oikos（投資戦略の実証・経済性評価）とは役割を分離します。

## 最初の調査

2026-12-08 時点の ChatGPT 金融プラグイン固定母集団 1,362 件（部分確認済み 36 件）を全件調査し、追加費用を抑えた情報源の構成と ChatGPT 証券アナリスト用設定プロンプトを作成します。

- [調査指示](docs/research/finance-plugins/TASK_PROMPT.md)
- [入力ハッシュ](docs/research/finance-plugins/SHA256SUMS)
- [エージェント共通規約](AGENTS.md)
- 固定入力: `data/finance-plugins/input/finance_plugins_2026-12-08_stage3.csv`

入力 CSV は原本をバイト単位で登録します。初期登録が未完了の場合は調査を開始せず、原本登録後にリポジトリルートから `sha256sum -c docs/research/finance-plugins/SHA256SUMS` を実行してください。

## 運用

公開情報のみを扱います。個人資産情報、認証情報、元のアカウント付き HTML、未許諾の転載・生データをコミットしません。調査結果はローカルで生成し、公開可否を Human Owner が判断します。追加費用、実取引、自動的な外部書込みは対象外です。

本プロジェクトは調査・分析を目的とし、利益を保証するものではありません。
