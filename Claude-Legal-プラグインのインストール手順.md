 # Claude Legal プラグインのインストール手順

 ## 目的

 法務向けプラグイン（[legal](https://github.com/anthropics/knowledge-work-plugins/tree/main/legal)）をClaude にインストールする。

 ---

 ## Claude Code（CLI）の場合

<img width=100% alt="スクリーンショット 2026-02-04 12 09 02" src="https://github.com/user-attachments/assets/0cff6aa5-a218-4079-beaa-4ceea8626768" />

 ### 1. マーケットプレイスの追加

 ```bash
 claude plugin marketplace add anthropics/knowledge-work-plugins
 ```

 **理由:** Claude Codeのプラグインは「マーケットプレイス」と呼ばれるGitHubリポジトリから配布される。デフォルトでは `claude-plugins-official` のみが登録されており、`legal`
 プラグインは別リポジトリ（`knowledge-work-plugins`）にあるため、先にマーケットプレイスとして登録する必要がある。

 ### 2. プラグインのインストール

 ```bash
 claude plugin install legal
 ```

 ### 3. インストール確認

 ```bash
 claude plugin list
 ```

 ### 4. Claude Codeを再起動してプラグインを反映

 ---

 ## Cowork（Desktop）の場合

 ### 1. プラグインページにアクセス

 [claude.com/plugins/legal](https://claude.com/plugins/legal) を開く。

<img width=100% alt="スクリーンショット 2026-02-04 12 10 32" src="https://github.com/user-attachments/assets/c5b028e6-f5f2-47e4-93d7-3135f4088170" />

 ### 2. インストール

 ページ上のインストールボタンをクリック。

 以上。（CLI版のようなマーケットプレイス登録は不要）

<img width=100% alt="スクリーンショット 2026-02-04 12 10 52" src="https://github.com/user-attachments/assets/87e0259e-ee83-49d1-b03f-0f98c04717b4" />

<img width=100% alt="スクリーンショット 2026-02-04 12 11 25" src="https://github.com/user-attachments/assets/9cf4abe1-4ca1-4cc0-adee-2efb16075b54" />

失敗した

<img width=100% alt="スクリーンショット 2026-02-04 12 12 50" src="https://github.com/user-attachments/assets/80c71991-6223-424e-9fd8-ad886bef06df" />

許可をON
<img width=100% alt="スクリーンショット 2026-02-04 12 16 04" src="https://github.com/user-attachments/assets/3abb2c1b-c7df-4b88-8cbf-f7989be972b0" />


ONにしてリトライ

<img width=100% alt="スクリーンショット 2026-02-04 12 14 52" src="https://github.com/user-attachments/assets/84e67264-e350-43b7-8004-deb014ad90e5" />

インストールできた

<img width=100% alt="スクリーンショット 2026-02-04 12 15 18" src="https://github.com/user-attachments/assets/bf64586a-0a29-4110-b7cb-3d79c601b45f" />

`/legal:triage-nda  NDA.txt` をしてみた

NDA.txt
```
秘密保持契約書

株式会社A（以下「開示者」という）と株式会社B（以下「受領者」という）は、
以下のとおり秘密保持契約（以下「本契約」という）を締結する。

第1条（秘密情報）
本契約において「秘密情報」とは、
本契約に関連して開示者が受領者に開示する、
技術情報、営業情報、業務情報その他一切の非公開情報をいう。

第2条（目的）
受領者は、秘密情報を、
両者間の業務検討および協議の目的にのみ使用するものとする。

第3条（第三者への開示禁止）
受領者は、開示者の事前の書面による承諾なく、
秘密情報を第三者に開示または漏洩してはならない。

第4条（管理義務）
受領者は、秘密情報を善良な管理者の注意をもって管理するものとする。

第5条（有効期間）
本契約は締結日から3年間有効とする。
本契約終了後も、本条に基づく秘密保持義務は存続する。

第6条（損害賠償）
受領者が本契約に違反し、
開示者に損害を与えた場合には、
受領者はその損害を賠償する責任を負う。

以上、本契約成立の証として、
本書2通を作成し、各自署名押印のうえ、各1通を保有する。

2026年◯月◯日

開示者：株式会社A
受領者：株式会社B
```

<img width=100% alt="スクリーンショット 2026-02-04 12 18 01" src="https://github.com/user-attachments/assets/def591e7-a5fc-47b8-bec7-dc165802ed31" />

## 出力結果

ここから
---

<html><head></head><body><p>NDAのトリアージを行います。まずファイルを確認し、ローカル設定があればそちらも確認します。## NDA Triage Report</p>
<p><strong>Classification</strong>: 🔴 <strong>RED — Significant Issues</strong>
<strong>当事者</strong>: 株式会社A（開示者） ↔ 株式会社B（受領者）
<strong>Type</strong>: Unilateral（片務的 — 受領者のみ義務を負う）
<strong>Term</strong>: 3年間（終了後も義務存続、期間不明記）
<strong>Governing Law</strong>: 記載なし
<strong>Review Basis</strong>: Default Standards（ローカル設定なし）</p>
<hr>
<h2>Screening Results</h2>

基準 | Status | Notes
-- | -- | --
相互性 | 🔴 FAIL | 片務契約。株式会社Bのみ義務を負う構造
秘密情報の定義 | 🟡 FLAG | 「一切の非公開情報」は広範すぎる可能性
契約期間 | 🟢 PASS | 3年は市場標準の範囲内
標準除外規定 | 🔴 FAIL | 全て欠如（独自開発、公知情報、正当取得、法的開示義務）
許容される開示 | 🔴 FAIL | 従業員・アドバイザー等への開示規定なし
返還・破棄 | 🔴 FAIL | 契約終了時の取扱い規定なし
残存条項 | 🟡 FLAG | 義務存続の記載あるが期間不明
非勧誘条項 | 🟢 PASS | なし
競業避止 | 🟢 PASS | なし
差止救済 | 🟢 PASS | 予定損害賠償等なし
準拠法 | 🔴 FAIL | 記載なし
譲渡条項 | 🟡 FLAG | 記載なし


<hr>
<h2>Issues Found</h2>
<h3>Issue 1 — RED: 標準除外規定の欠如</h3>
<p><strong>What</strong>: 秘密情報の除外規定（例外事項）が一切ない<br>
<strong>Risk</strong>: 以下の情報も秘密情報として扱われるリスク：</p>
<ul>
<li>受領者が既に知っていた情報</li>
<li>公知となった情報</li>
<li>受領者が独自に開発した情報</li>
<li>正当な第三者から取得した情報</li>
</ul>
<p><strong>Suggested Fix</strong>: 第1条に以下の除外規定を追加：</p>
<blockquote>
<p>「ただし、次の各号に該当するものを除く。(1)開示時に既に公知であったもの (2)開示後、受領者の責によらず公知となったもの (3)開示時に受領者が既に保有していたもの (4)正当な権限を有する第三者から秘密保持義務を負うことなく取得したもの (5)受領者が独自に開発したもの」</p>
</blockquote>
<h3>Issue 2 — RED: 従業員等への開示規定なし</h3>
<p><strong>What</strong>: 第3条で第三者への開示を全面禁止しているが、業務上必要な従業員・アドバイザー・下請業者への開示について規定がない<br>
<strong>Risk</strong>: 実務上、秘密情報を使った業務検討が不可能になる可能性</p>
<p><strong>Suggested Fix</strong>: 第3条に以下を追加：</p>
<blockquote>
<p>「ただし、本契約の目的のために知る必要のある役員、従業員、弁護士、会計士その他のアドバイザーに対しては、当該者に同等の秘密保持義務を課した上で開示することができる。」</p>
</blockquote>
<h3>Issue 3 — RED: 返還・破棄条項の欠如</h3>
<p><strong>What</strong>: 契約終了時の秘密情報の取扱いが未規定<br>
<strong>Risk</strong>: 契約終了後も情報を保持し続けることの是非が不明確</p>
<p><strong>Suggested Fix</strong>: 以下の条項を追加：</p>
<blockquote>
<p>「第◯条（返還・破棄）本契約終了時、受領者は開示者の指示に従い、秘密情報およびその複製物を返還または破棄するものとする。ただし、法令上保管が義務付けられる場合、または社内コンプライアンス目的で保管が必要な場合は、秘密保持義務を遵守した上で保管を継続できる。」</p>
</blockquote>
<h3>Issue 4 — RED: 準拠法・管轄の欠如</h3>
<p><strong>What</strong>: 準拠法および裁判管轄の規定がない<br>
<strong>Risk</strong>: 紛争時の法的不確実性</p>
<p><strong>Suggested Fix</strong>: 以下の条項を追加：</p>
<blockquote>
<p>「第◯条（準拠法・管轄）本契約は日本法を準拠法とし、本契約に関する紛争については東京地方裁判所を第一審の専属的合意管轄裁判所とする。」</p>
</blockquote>
<h3>Issue 5 — YELLOW: 存続期間の不明確さ</h3>
<p><strong>What</strong>: 第5条で義務の存続を規定しているが、期間が明記されていない<br>
<strong>Risk</strong>: 無期限の義務と解釈される可能性</p>
<p><strong>Suggested Fix</strong>: 存続期間を明記：</p>
<blockquote>
<p>「本契約終了後も、秘密保持義務は◯年間存続する。」（通常2〜5年が市場標準）</p>
</blockquote>
<hr>
<h2>Recommendation</h2>
<p><strong>このNDAは署名すべきではありません。</strong> 重大な条項が欠落しており、受領者（株式会社B）に過度に不利な内容です。</p>
<p>以下のいずれかを推奨します：</p>
<ol>
<li><strong>対案提出</strong>: 貴社の標準NDAフォームがあれば、それを相手方に提示</li>
<li><strong>修正交渉</strong>: 上記の修正事項を盛り込んだ修正版を相手方に提示</li>
<li><strong>顧問弁護士への相談</strong>: フルレビューを依頼</li>
</ol>
<hr>
<h2>Next Steps</h2>
<ol>
<li>本トリアージ結果を法務担当者または顧問弁護士に共有</li>
<li>貴社標準NDAフォームの有無を確認</li>
<li>相手方（株式会社A）との関係性・取引の重要度を踏まえ、交渉方針を決定</li>
<li>修正版NDAまたは対案を作成し、相手方に提示</li>
</ol>
<hr>
<p>修正版NDAのドラフト作成、または対案となる相互NDAの作成をご希望であればお知らせください。</p></body></html>

--- 
ここまで

---

 ## 補足：マーケットプレイスの仕組み（CLI版のみ）

 ```
 anthropics/knowledge-work-plugins    ← マーケットプレイス（リポジトリ）
 └── legal/                           ← プラグイン（フォルダ）
 ```

 - **マーケットプレイス** = プラグインを配布するGitHubリポジトリ
 - **プラグイン** = リポジトリ内の各フォルダ

 CLI版の `plugin install` はマーケットプレイスからのみインストール可能なため、デフォルト以外のリポジトリからインストールするには `marketplace add` が必須。

 ---

 ## プラグインの機能

 | コマンド | 機能 |
 |---------|------|
 | `/review-contract` | 契約書レビュー（RED/YELLOW/GREEN分類） |
 | `/triage-nda` | NDA事前スクリーニング |
 | `/vendor-check [vendor]` | ベンダー契約状況の確認 |
 | `/brief [type]` | 法務ブリーフィングの作成 |
 | `/respond [type]` | 定型回答の作成 |

 ---

 ## 次のステップ（任意）

 `.claude/legal.local.md` を作成して組織の標準ポジション（責任制限、補償条項、IP所有権など）を設定すると、レビュー精度が向上する。



# 追記

## プレイブックを更新してみる

`202601_法務に関わる書類/.claude/legal.local.md`

```md
# Legal Playbook Configuration

## Limitation of Liability（責任制限）
- Standard position: capped at $1M
- Yellow (要確認): $1M〜$2M
- Red (エスカレーション): $2M超 または uncapped
```

Claudeも認識している様子

<img width=100% alt="スクリーンショット 2026-02-04 15 48 05" src="https://github.com/user-attachments/assets/336e5c91-3593-4ed5-abcb-c9bad9a4dfd2" />

コマンドを選択して実行してみる

<img width=100% alt="スクリーンショット 2026-02-04 16 17 25" src="https://github.com/user-attachments/assets/8b14762b-eef1-44d3-814d-d72610c343d8" />

プレイブックを根拠に反映されていそう

<img width="1440" height="870" alt="スクリーンショット 2026-02-04 16 18 26" src="https://github.com/user-attachments/assets/fdd832b7-e2c8-43a5-84b3-96fe438ae337" />

## トリアージレポート本文

<html><head></head><body><p><code>triage-nda</code>はスキルではなくコマンドです。コマンドファイルを確認して実行します。コマンドのワークフローに従ってNDAトリアージを実行します。</p>
<hr>
<h2>NDA Triage Report</h2>
<p><strong>Classification</strong>: 🔴 <strong>RED</strong><br>
<strong>Parties</strong>: 株式会社A（開示者） / 株式会社B（受領者）<br>
<strong>Type</strong>: Unilateral (receiving) - 片務的NDA<br>
<strong>Term</strong>: 3年間（終了後も義務存続＝期間不明確）<br>
<strong>Governing Law</strong>: 記載なし<br>
<strong>Review Basis</strong>: Playbook + Default Standards</p>
<hr>
<h2>Screening Results</h2>

Criterion | Status | Notes
-- | -- | --
Mutual Obligations | ⚠️ FLAG | 片務的。業務検討目的なら相互が望ましい
Definition Scope | ❌ FAIL | 「一切の非公開情報」は過広
Term | ⚠️ FLAG | 契約期間3年は標準だが、義務存続が永久
Standard Carveouts | ❌ FAIL | すべて欠如（公知/事前保有/独自開発/第三者取得/法的強制）
Permitted Disclosures | ❌ FAIL | 従業員・アドバイザーへの開示規定なし
Return/Destruction | ❌ FAIL | 規定なし
Residuals | ✅ PASS | 規定なし（問題なし）
Non-Solicitation | ✅ PASS | なし
Non-Compete | ✅ PASS | なし
Injunctive Relief | ✅ PASS | 予定損害賠償なし
Governing Law | ❌ FAIL | 記載なし
Liability Cap | ⚠️ FLAG | $2M（プレイブック: $1M〜$2MはYellow）


<hr>
<h2>Issues Found</h2>
<h3>Issue 1 — RED: 標準除外条項の欠如</h3>
<p><strong>What</strong>: 5つの標準除外条項がすべて欠落<br>
<strong>Risk</strong>:</p>
<ul>
<li>独自開発の除外なし → 自社開発製品が相手方由来と主張されるリスク</li>
<li>法的強制開示の除外なし → 法令順守と契約違反が矛盾する可能性</li>
</ul>
<p><strong>Suggested Fix</strong>:</p>
<pre><code>ただし、以下の情報は秘密情報に含まれない：
(1) 開示時点で既に公知であった情報
(2) 受領者が開示前から適法に保有していた情報
(3) 受領者が秘密情報を使用せず独自に開発した情報
(4) 第三者から守秘義務なく適法に取得した情報
(5) 法令、規則または法的手続により開示が要求される情報
</code></pre>
<h3>Issue 2 — RED: 秘密保持義務の永久存続</h3>
<p><strong>What</strong>: 「本契約終了後も存続」に期限がない<br>
<strong>Risk</strong>: 永久の秘密保持義務は不合理で執行困難<br>
<strong>Suggested Fix</strong>: 「本契約終了後5年間」または「営業秘密については秘密性が維持される期間」</p>
<h3>Issue 3 — RED: 秘密情報の定義が過広</h3>
<p><strong>What</strong>: 「その他一切の非公開情報」<br>
<strong>Risk</strong>: 公知情報や独自開発情報まで含みうる<br>
<strong>Suggested Fix</strong>: マーキング要件を追加、または「合理的に秘密と認識される情報」に限定</p>
<h3>Issue 4 — YELLOW: 損害賠償上限</h3>
<p><strong>What</strong>: $2M<br>
<strong>Risk</strong>: プレイブック基準（$1M標準）を超過<br>
<strong>Suggested Fix</strong>: $1Mへの引き下げ交渉</p>
<hr>
<h2>Recommendation</h2>
<p><strong>署名不可。フル法務レビューが必要です。</strong></p>
<p>自社標準NDAでのカウンタープロポーザルを推奨します。</p>
<hr>
<h2>Next Steps</h2>
<ol>
<li>法務担当者に本レポートを共有し、フルレビューを依頼</li>
<li>自社標準NDAでのカウンタープロポーザルを準備</li>
<li>上記除外条項・期間の修正を交渉ポイントとして提示</li>
<li>相互NDAへの変更を検討</li>
</ol>
<hr>
<p><strong>注意</strong>: 本分析はスクリーニングツールであり、法的助言ではありません。不明な点は法務担当者にご確認ください。</p></body></html>

ここまで

### 所感

- これ「ほんとにプラグインを使用した回答なのか？」気になった。UIからやったので使用されてはいそう
- レポートの内容が毎回変わるのがやりづらい、決まったフォーマットではない印象


