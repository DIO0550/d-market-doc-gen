# {{PROJECT_TITLE}} — 要件定義書

| 項目 | 内容 |
| :--- | :--- |
| **ステータス** | {{DOC_STATUS}}（例: 初版ドラフト / 合意形成中 / 確定） |
| **更新日** | {{UPDATED_DATE}} |
| **想定読者** | {{TARGET_AUDIENCE}} |
| **入力ソース** | {{INPUT_SOURCE}} |

> **30秒サマリー（全体像）**
> - **Why（解決する課題）**: {{KEY_PROBLEM}}
> - **What（実現する仕組み）**: {{KEY_SOLUTION}}
> - **Outcome（達成ゴール・KPI）**: {{PRIMARY_USERS}} が {{SUCCESS_STATE}} になる（目標: {{KPI_SUMMARY}}）

---

## 1. 背景と課題（現行 As-Is → 導入後 To-Be）

{{BACKGROUND_TEXT}}

| 定量指標 / 観点 | ⚠️ 現行業務（As-Is） | ✨ 導入後（To-Be） | 改善インパクト |
| :--- | :--- | :--- | :--- |
| **{{METRIC_1_TITLE}}** | {{METRIC_1_ASIS}} | {{METRIC_1_TOBE}} | **{{METRIC_1_DELTA}}** |
| **{{METRIC_2_TITLE}}** | {{METRIC_2_ASIS}} | {{METRIC_2_TOBE}} | **{{METRIC_2_DELTA}}** |

---

## 2. スコープ境界（今回やること・やらないこと）

認識ズレを防ぐため、今回の構築範囲（In-Scope）、外部連携のみ行うシステム、今回対象外（Out-of-Scope）を図と一覧で切り分ける。

```mermaid
flowchart LR
    A1["{{ACTOR_1}}"] --> M1["{{IN_SCOPE_BOX_1}}"]
    A2["{{ACTOR_2}}"] --> M3["{{IN_SCOPE_BOX_3}}"]
    subgraph InScope["✅ 今回構築スコープ (Phase 1 MVP)"]
        M1 --> M2["{{IN_SCOPE_BOX_2}}"]
        M2 --> M3
    end
    M2 -->|"API連携のみ"| EXT["🔗 {{EXT_SYSTEM_IN}}"]
    M3 -.->|"CSV受渡（自動連携は対象外）"| OUT["🚫 {{OUT_SCOPE_BOX}}"]
```

| 区分 | 対象項目 | 補足・判断理由 |
| :--- | :--- | :--- |
| ✅ **スコープ内（Phase 1）** | {{IN_SCOPE_1}} | {{IN_SCOPE_1_NOTE}} |
| ✅ **スコープ内（Phase 1）** | {{IN_SCOPE_2}} | {{IN_SCOPE_2_NOTE}} |
| 🚫 **スコープ外（対象外 / Phase 2）** | {{OUT_SCOPE_1}} | {{OUT_SCOPE_1_REASON}} |
| 🚫 **スコープ外（対象外 / Phase 2）** | {{OUT_SCOPE_2}} | {{OUT_SCOPE_2_REASON}} |

---

## 3. 利用者と業務フローの変化

### 利用者（アクター）一覧

| 利用者ロール | 役割・利用シーン | 導入後のメリット |
| :--- | :--- | :--- |
| **{{ACTOR_1}}** | {{ACTOR_1_SCENE}} | {{ACTOR_1_BENEFIT}} |
| **{{ACTOR_2}}** | {{ACTOR_2_SCENE}} | {{ACTOR_2_BENEFIT}} |

### 役割別業務フロー図（As-Is → To-Be）

```mermaid
flowchart LR
    subgraph AsIs["現行（As-Is：手作業・滞留）"]
        A1["{{STEP_A1}}"] --> A2["⚠️ {{STEP_A2}}"] --> A3["⚠️ {{STEP_A3}}"]
    end
    subgraph ToBe["導入後（To-Be：自動判定・一元化）"]
        B1["{{ACTOR_1}}: {{STEP_B1}}"] --> B2["✨ システム自動: {{STEP_B2}}"]
        B2 --> B3["{{ACTOR_2}}: {{STEP_B3}}"] --> B4["✨ システム自動: {{STEP_B4}}"]
    end
```

---

## 4. 画面遷移マップ・優先度・機能一覧

### 画面構成・遷移イメージ

```mermaid
flowchart LR
    Auth["{{SCREEN_ENTRY}}"] --> Hub["{{SCREEN_HUB}}"]
    Hub --> S1["{{SCREEN_1}} (Must)"]
    Hub --> S2["{{SCREEN_2}} (Must)"]
    Hub --> S3["{{SCREEN_3}} (Should)"]
    S2 -.->|"Phase 2 拡張候補"| S4["{{SCREEN_4}} (Could)"]
```

### 機能一覧（優先度: `🔴 Must` / `🔵 Should` / `⚪ Could`）

| 領域 / 画面 | 機能名 | 誰が・何のために使うか | 優先度 | 合意状態 |
| :--- | :--- | :--- | :--- | :--- |
| {{FEAT_1_AREA}} | **{{FEAT_1_NAME}}** | {{FEAT_1_DESC}} | 🔴 Must | ✅ 確定 |
| {{FEAT_2_AREA}} | **{{FEAT_2_NAME}}** | {{FEAT_2_DESC}} | 🔴 Must | ✅ 確定 |
| {{FEAT_3_AREA}} | **{{FEAT_3_NAME}}** | {{FEAT_3_DESC}} | 🔵 Should | ⚠️ 仮定 |
| {{FEAT_4_AREA}} | **{{FEAT_4_NAME}}** | {{FEAT_4_DESC}} | ⚪ Could | ❓ 未決 |

---

## 5. ロール別権限・運用・非機能要件

### ロール別アクセス権限マトリクス

| 利用者ロール | 申請・下書き作成 | 承認・差戻し操作 | 集計・CSV出力 | マスタ・権限設定 |
| :--- | :---: | :---: | :---: | :---: |
| **{{ACTOR_1}}** | ● 可 | － 不可 | ▲ 自分の申請のみ | － 不可 |
| **{{ACTOR_2}}** | ● 可 | ▲ 自部門のみ | ▲ 自部門のみ | － 不可 |
| **システム管理者** | ● 可 | ● 全社代行可 | ● 全社出力可 | ● 可 |

### 非機能・運用ガードレール

| 項目 | 要件・方針（業務影響ベース） | 合意状態 |
| :--- | :--- | :--- |
| **利用環境・対応端末** | {{NFR_DEVICES}} | {{NFR_DEVICES_STATUS}} |
| **認証・監査ログ** | {{NFR_SECURITY}} | {{NFR_SECURITY_STATUS}} |
| **稼働時間・性能目安** | {{NFR_PERFORMANCE}} | {{NFR_PERFORMANCE_STATUS}} |
| **外部連携・データ移行** | {{NFR_INTEGRATION}} | {{NFR_INTEGRATION_STATUS}} |

---

## 6. フェーズ計画・仮定・未決事項

### マイルストーン計画

| フェーズ | 期間目安 | ゴール・対象範囲 |
| :--- | :--- | :--- |
| **Phase 1（MVP）** | {{PHASE_1_PERIOD}} | {{PHASE_1_DESC}} |
| **Phase 2（拡張）** | {{PHASE_2_PERIOD}} | {{PHASE_2_DESC}} |

### 合意進捗と未決事項（Open Questions）

- **合意ステータス**: ✅ 確定 `{{CONFIRMED_COUNT}}` ／ ⚠️ 仮定 `{{ASSUMED_COUNT}}` ／ ❓ 未決 `{{UNDECIDED_COUNT}}`

| 種別 | 論点・仮定内容 | 推奨案 / 外れた場合の影響範囲 | 確認先・期限 |
| :--- | :--- | :--- | :--- |
| ⚠️ **仮定** | {{ASSUMPTION_1}} | {{ASSUMPTION_1_IMPACT}} | {{ASSUMPTION_1_OWNER}} |
| ❓ **未決** | {{QUESTION_1}} | {{QUESTION_1_OPTION}} | {{QUESTION_1_OWNER}} |

---

## 7. ネクストアクション

1. **{{TAKEAWAY_1_TITLE}}**: {{TAKEAWAY_1_DESC}}
2. **{{TAKEAWAY_2_TITLE}}**: {{TAKEAWAY_2_DESC}}
