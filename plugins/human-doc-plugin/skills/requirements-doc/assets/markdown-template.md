# {{PROJECT_TITLE}} — 要件定義書

| 項目 | 内容 |
| :--- | :--- |
| **ステータス** | {{DOC_STATUS}}（例: 初版ドラフト / 合意形成中 / 確定） |
| **更新日** | {{UPDATED_DATE}} |
| **想定読者** | {{TARGET_AUDIENCE}} |
| **入力ソース** | {{INPUT_SOURCE}} |

> **3行サマリー（全体像）**
> - **解決したい課題**: {{KEY_PROBLEM}}
> - **誰の何が変わるか**: {{PRIMARY_USERS}} が {{SUCCESS_STATE}} になる
> - **目標・成功指標**: {{KPI_SUMMARY}}

---

## 1. 背景と課題（As-Is → To-Be）

{{BACKGROUND_TEXT}}

| 観点 | ⚠️ 現行業務の課題（As-Is） | ✨ 導入後の理想（To-Be） |
| :--- | :--- | :--- |
| **{{COMPARE_AXIS_1}}** | {{AS_IS_1}} | {{TO_BE_1}} |
| **{{COMPARE_AXIS_2}}** | {{AS_IS_2}} | {{TO_BE_2}} |

---

## 2. スコープ（今回やること・やらないこと）

認識ズレを防ぐため、今回の対象範囲と対象外をシステム境界図と一覧表で明確に分ける。

```mermaid
flowchart LR
    U["{{PRIMARY_USERS}}"] --> S1["{{IN_SCOPE_1}}"]
    subgraph InScope["✅ 今回スコープ内"]
        S1 --> S2["{{IN_SCOPE_2}}"]
    end
    S2 -.->|"今回対象外 / 手運用"| EX["🚫 {{OUT_SCOPE_1}}"]
```

| 区分 | 内容 | 補足・理由 |
| :--- | :--- | :--- |
| ✅ **スコープ内（今回やること）** | {{IN_SCOPE_1}} | {{IN_SCOPE_1_NOTE}} |
| ✅ **スコープ内（今回やること）** | {{IN_SCOPE_2}} | {{IN_SCOPE_2_NOTE}} |
| 🚫 **スコープ外（今回やらないこと）** | {{OUT_SCOPE_1}} | {{OUT_SCOPE_1_REASON}} |
| 🚫 **スコープ外（今回やらないこと）** | {{OUT_SCOPE_2}} | {{OUT_SCOPE_2_REASON}} |

---

## 3. 利用者と業務フローの変化

### 利用者（アクター）一覧

| 利用者 | 役割・利用シーン | 主なメリット |
| :--- | :--- | :--- |
| **{{ACTOR_1}}** | {{ACTOR_1_SCENE}} | {{ACTOR_1_BENEFIT}} |
| **{{ACTOR_2}}** | {{ACTOR_2_SCENE}} | {{ACTOR_2_BENEFIT}} |

### 業務・画面フロー図

```mermaid
flowchart LR
    subgraph AsIs["現行（As-Is）"]
        A1["{{STEP_A1}}"] --> A2["⚠️ {{STEP_A2}}"] --> A3["{{STEP_A3}}"]
    end
    subgraph ToBe["導入後（To-Be）"]
        B1["{{STEP_B1}}"] --> B2["✨ {{STEP_B2}}"] --> B3["{{STEP_B3}}"]
    end
```

---

## 4. 機能・画面の全体像

優先度の目安: `🔴 Must`（初回リリース必須） / `🔵 Should`（重要・優先度高） / `⚪ Could`（余力があれば対応）

| 分類 / 画面 | 機能名 | 誰が・何のために使うか | 優先度 | 状態 |
| :--- | :--- | :--- | :--- | :--- |
| {{FEAT_1_AREA}} | **{{FEAT_1_NAME}}** | {{FEAT_1_DESC}} | 🔴 Must | ✅ 確定 |
| {{FEAT_2_AREA}} | **{{FEAT_2_NAME}}** | {{FEAT_2_DESC}} | 🔵 Should | ⚠️ 仮定 |

---

## 5. 運用・非機能・制約条件

専門用語を避け、業務上の影響がわかる基準で整理する。

| 項目 | 要件・方針 | 状態 |
| :--- | :--- | :--- |
| **利用環境・対応端末** | {{NFR_DEVICES}} | {{NFR_DEVICES_STATUS}} |
| **セキュリティ・権限管理** | {{NFR_SECURITY}} | {{NFR_SECURITY_STATUS}} |
| **性能・利用ピーク時間帯** | {{NFR_PERFORMANCE}} | {{NFR_PERFORMANCE_STATUS}} |
| **既存システム連携・データ移行** | {{NFR_INTEGRATION}} | {{NFR_INTEGRATION_STATUS}} |

---

## 6. スケジュール・前提仮定・未決事項

### 推奨フェーズ計画

| フェーズ | 時期目安 | ゴール・対象範囲 |
| :--- | :--- | :--- |
| **Phase 1（MVP）** | {{PHASE_1_PERIOD}} | {{PHASE_1_DESC}} |
| **Phase 2（拡張）** | {{PHASE_2_PERIOD}} | {{PHASE_2_DESC}} |

### 前提・仮定と未決事項（Open Questions）

| 種別 | 論点・仮定内容 | 推奨案 / 外れた場合の影響 | 確認先・期限 |
| :--- | :--- | :--- | :--- |
| ⚠️ **仮定** | {{ASSUMPTION_1}} | {{ASSUMPTION_1_IMPACT}} | {{ASSUMPTION_1_OWNER}} |
| ❓ **未決** | {{QUESTION_1}} | {{QUESTION_1_OPTION}} | {{QUESTION_1_OWNER}} |

---

## 7. 合意ポイントまとめ（ネクストアクション）

1. **{{TAKEAWAY_1_TITLE}}**: {{TAKEAWAY_1_DESC}}
2. **{{TAKEAWAY_2_TITLE}}**: {{TAKEAWAY_2_DESC}}
