 # Claude Code Legal プラグインのインストール手順             

 ## 目的

 GitHub上の法務向けプラグイン（[knowledge-work-plugins/legal](https://github.com/anthropics/knowledge-work-plugins/tree/main/legal)）をClaude Codeにインストールする。

 ## 実行した手順

 ### 1. マーケットプレイスの追加

 ```bash
 claude plugin marketplace add anthropics/knowledge-work-plugins
 ```

 **理由:** Claude
 Codeのプラグインは「マーケットプレイス」と呼ばれるGitHubリポジトリから配布される。デフォルトでは
 `claude-plugins-official` のみが登録されており、`legal` プラグインは別リポジトリ（`knowledge-work-plugins`）
 にあるため、先にマーケットプレイスとして登録する必要があった。

 ### 2. プラグインのインストール

 ```bash
 claude plugin install legal
 ```

 **理由:** マーケットプレイス登録後、その中にある `legal` プラグインをインストール。

 ### 3. インストール確認

 ```bash
 claude plugin list
 ```

 **結果:**
 ```
 legal@knowledge-work-plugins
 Version: 1.0.0
 Status: ✔ enabled
 ```

 ## 補足：マーケットプレイスの仕組み

 ```
 anthropics/knowledge-work-plugins    ← マーケットプレイス（リポジトリ）
 └── legal/                           ← プラグイン（フォルダ）
 ```

 - **マーケットプレイス** = プラグインを配布するGitHubリポジトリ
 - **プラグイン** = リポジトリ内の各フォルダ

 `plugin install`
 はマーケットプレイスからのみインストール可能なため、デフォルト以外のリポジトリからインストールするには
 `marketplace add` が必須。

 ## インストールしたプラグインの機能

 | コマンド | 機能 |
 |---------|------|
 | `/review-contract` | 契約書レビュー（交渉プレイブックに基づく） |
 | `/triage-nda` | NDA事前スクリーニング（GREEN/YELLOW/RED分類） |
 | `/vendor-check [vendor]` | ベンダー契約状況の確認 |
 | `/brief [type]` | 法務ブリーフィングの作成 |
 | `/respond [type]` | 定型回答の作成 |

 ## 次のステップ

 1. Claude Codeを再起動してプラグインを反映
 2. （任意）`.claude/legal.local.md` を作成して組織の標準ポジションを設定