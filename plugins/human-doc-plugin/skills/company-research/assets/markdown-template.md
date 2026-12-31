# {{COMPANY_NAME}} — 企業調査レポート

| 項目 | 内容 |
| :--- | :--- |
| **調査日** | {{RESEARCH_DATE}} |
| **調査目的（レンズ）** | {{RESEARCH_PURPOSE}}（商談・提案準備 / 競合・市場分析 / 転職・採用調査 / 総合プロファイル） |
| **業界・セクター** | {{INDUSTRY_CATEGORY}} |
| **主要KPIスナップショット** | `📌 事実` 売上高: {{REVENUE_VALUE}}（{{FISCAL_PERIOD}}） ／ 営業利益: {{PROFIT_VALUE}} ／ 従業員数: {{EMPLOYEES_VALUE}} |
| **情報根拠サマリー** | `📌 事実（一次・公開情報）`: **{{FACT_COUNT}}** ／ `🤖 AI推測（AIによる考察・相対評価・仮説）`: **{{AI_GUESS_COUNT}}** |

> **情報根拠ラベルの見方（事実とAI推測の区別）**
> - `📌 事実`: 有価証券報告書・決算短信・公式発表などで直接確認できる事実・公表数値（必ず `[出典N]` を併記）
> - `🤖 AI推測`: 公開事実の組み合わせや業界構造からAIが独自に導いた仮説・課題推測・競合相対評価（公式発表そのものではない箇所）
> - `🔒 非公開`: 公式非開示のためAIが数値を創作せず、公開代替指標のみを提示した箇所

> **エグゼクティブサマリー（3行要約）**
> - **どんな企業か（収益の柱）** `📌 事実`: {{REVENUE_MODEL_SUMMARY}}
> - **注力戦略・変化の方向性** `📌 事実`: {{STRATEGIC_FOCUS_SUMMARY}}
> - **本調査の結論・示唆** `🤖 AI推測`: {{KEY_IMPLICATION_SUMMARY}}

---

## 1. 基本情報・会社概要（`📌 事実`）

| 項目 | 内容 | 出典 |
| :--- | :--- | :--- |
| **正式社名** | {{COMPANY_LEGAL_NAME}} | [1] |
| **設立 / 代表者** | {{FOUNDED_AND_CEO}} | [1] |
| **本社所在地 / 主要拠点** | {{HEADQUARTERS}} | [1] |
| **上場区分 / 資本背景** | {{CAPITAL_AND_LISTING}} | [1] |
| **ミッション・企業理念** | {{COMPANY_MISSION}} | [1] |
| **公式サイト / IRページ** | {{OFFICIAL_URLS}} | [1] |

---

## 2. 事業構造とビジネスモデル

{{BUSINESS_MODEL_TEXT}}

```mermaid
flowchart LR
    A["{{VALUE_CHAIN_1}}"] --> B["{{VALUE_CHAIN_2}}"] --> C["{{VALUE_CHAIN_3}}"]
```

| セグメント / サービス | 提供価値・主な顧客層 | 収益モデル | 売上構成・位置づけ | 情報根拠 |
| :--- | :--- | :--- | :--- | :--- |
| **{{SEG_1_NAME}}** | {{SEG_1_TARGET}} | {{SEG_1_MODEL}} | {{SEG_1_SHARE}} | `📌 事実` [1] |
| **{{SEG_2_NAME}}** | {{SEG_2_TARGET}} | {{SEG_2_MODEL}} | {{SEG_2_SHARE}} | `📌 事実` [1] |

---

## 3. 業績・成長ドライバー（`📌 事実`）

{{FINANCIAL_FACT_SUMMARY}}

| 期間 | 売上高 | 営業利益（利益率） | 主要トピック・増減要因 | 根拠・出典 |
| :--- | :--- | :--- | :--- | :--- |
| {{FY_PREV}} | {{FY_PREV_REV}} | {{FY_PREV_OP}} | {{FY_PREV_NOTE}} | `📌 事実` [1] |
| **{{FY_CURR}}** | **{{FY_CURR_REV}}** | **{{FY_CURR_OP}}** | {{FY_CURR_NOTE}} | `📌 事実` [1] |

---

## 4. 強み・リスク（SWOT）と競合比較（`📌 事実` ＋ `🤖 AI推測`）

### SWOT整理

| 区分 | 内容 | 情報根拠 |
| :--- | :--- | :--- |
| 💪 **強み（Strengths）** | {{SWOT_S1}} | `📌 事実` [1] |
| ⚠️ **課題・弱み（Weaknesses）** | {{SWOT_W1}} | `🤖 AI推測`（決算コスト構造・競合動向からの推論） |
| 🚀 **機会（Opportunities）** | {{SWOT_O1}} | `📌 事実` ＋ `🤖 AI推測` |
| 🌩️ **脅威・リスク（Threats）** | {{SWOT_T1}} | `🤖 AI推測`（外部環境リスク推論） |

### 主要競合との比較

| 比較軸 | {{COMPANY_NAME}} | {{COMPETITOR_1}} | {{COMPETITOR_2}} | 情報根拠 |
| :--- | :--- | :--- | :--- | :--- |
| **強み・ポジショニング** | {{COMP_POS_SELF}} | {{COMP_POS_1}} | {{COMP_POS_2}} | `🤖 AI推測`（公開情報からの定性比較） |
| **主要顧客層・公開規模** | {{COMP_SEG_SELF}} | {{COMP_SEG_1}} | {{COMP_SEG_2}} | `📌 事実` |

---

## 5. 注目動向・中期戦略タイムライン（`📌 事実`）

- `📌 事実` **{{NEWS_1_DATE}} — {{NEWS_1_TITLE}}**: {{NEWS_1_DESC}}（出典: [2]）
- `📌 事実` **{{NEWS_2_DATE}} — {{NEWS_2_TITLE}}**: {{NEWS_2_DESC}}（出典: [3]）

---

## 6. {{PURPOSE_SECTION_TITLE}}（`📌 事実` → `🤖 AI推測`）

> **事実とAI推測の分離**: 以下の考察は、公開事実（`📌 事実`）を手がかりにAIが導出した推論・仮説（`🤖 AI推測`）である。商談・面接・投資判断の場では必ず確認質問を通じて検証する。

```mermaid
flowchart LR
    F["📌 公開事実: {{DRIVER_FACT}}"] --> H["🤖 AI推測・仮説: {{DRIVER_HYPOTHESIS}}"] --> A["🎯 検証KPI / アクション: {{DRIVER_ACTION}}"]
```

{{PURPOSE_SPECIFIC_MARKDOWN}}

### 🤖 本レポートにおけるAI推測箇所と推論根拠の一覧

| 該当セクション | AIが推測・評価した内容 | 手がかりにした公開事実（根拠） | 検証・確認のポイント |
| :--- | :--- | :--- | :--- |
| **4章 競合比較** | {{AI_LOG_1_CONTENT}} | {{AI_LOG_1_FACT_BASIS}} | {{AI_LOG_1_VERIFY}} |
| **6章 深掘り仮説** | {{AI_LOG_2_CONTENT}} | {{AI_LOG_2_FACT_BASIS}} | {{AI_LOG_2_VERIFY}} |

---

## 7. 要点まとめ・ネクストアクション

1. **{{TAKEAWAY_1_TITLE}}**（`📌 事実`）: {{TAKEAWAY_1_DESC}}
2. **{{TAKEAWAY_2_TITLE}}**（`🤖 AI推測`）: {{TAKEAWAY_2_DESC}}

---

## 出典・参照ソース一覧（調査日: {{RESEARCH_DATE}}）

1. {{SOURCE_1}}
2. {{SOURCE_2}}
3. {{SOURCE_3}}
