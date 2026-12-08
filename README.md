# Argus

AI-powered equity research and financial intelligence platform.

Argus は、日本株・米国株・ETFの証券分析を支援する金融情報源・分析ワークフローの調査プロジェクトです。Oikos（投資戦略の実証・経済性評価）とは役割を分離します。Argusは投資リサーチ・仮説形成・評価を担い、Oikosは決定論的バックテスト・時系列Replay・Paper Trading・経済性検証を担います。両者の実装統合・設定変更は行いません。

## 調査結果

2026-12-08 時点の ChatGPT 金融プラグイン固定母集団 1,362 件の全件調査が完了しました（結果: `COMPLETED_WITH_LIMITATIONS`）。固定Identity（No・プラグイン名・掲載説明・個別ページURL）は変更せず保持しています。

| 調査ステータス | 件数 |
| --- | ---: |
| VERIFIED | 21 |
| PARTIALLY_VERIFIED | 1,058 |
| OUT_OF_SCOPE | 283 |
| UNAVAILABLE | 0 |
| NOT_ATTEMPTED | 0 |

- [調査指示](docs/research/finance-plugins/TASK_PROMPT.md)
- [入力ハッシュ](docs/research/finance-plugins/SHA256SUMS)
- [全件台帳](data/finance-plugins/results/2026-12-08/finance_plugins_final.csv)
- [証拠ログ](data/finance-plugins/results/2026-12-08/evidence.jsonl)
- [調査進捗](data/finance-plugins/results/2026-12-08/research_progress.json)
- [プラグイン選定レポート](docs/research/finance-plugins/2026-12-08/analyst_plugin_selection.md)
- [完了レポート](docs/research/finance-plugins/2026-12-08/completion_report.md)
- [ChatGPT設定プロンプト](prompts/chatgpt/equity_intelligence_project_prompt.md)
- [成果物ハッシュ](data/finance-plugins/results/2026-12-08/SHA256SUMS)
- [エージェント共通規約](AGENTS.md)
- 固定入力: `data/finance-plugins/input/finance_plugins_2026-12-08_stage3.csv`

入力 CSV は原本をバイト単位で登録しています。リポジトリルートから `sha256sum -c docs/research/finance-plugins/SHA256SUMS` で検証できます。

### 未確認事項

- 大半のプラグインで ChatGPT Plus での確実な利用可否は未確認です（個別プラグインの利用はプラン・ワークスペース・管理者設定に依存します）。
- 実接続は全件未実施です。掲載・資料上の無料枠と実際の利用可能性は区別します。
- 公式料金・認証の直接確認は重要候補43件に限定しました。残余は公式掲載情報に基づく PARTIALLY_VERIFIED です。
- Oikos の公式仕様・ライセンスは特定できていません。別システムとして扱い、設定変更・統合は行いません。

## 運用

公開情報のみを扱います。個人資産情報、認証情報、元のアカウント付き HTML、未許諾の転載・生データをコミットしません。調査結果はローカルで生成し、公開可否を Human Owner が判断します。追加費用、実取引、自動的な外部書込みは対象外です。

本プロジェクトは調査・分析を目的とし、利益を保証するものではありません。
