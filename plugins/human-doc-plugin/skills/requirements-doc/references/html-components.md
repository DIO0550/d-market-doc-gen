# HTMLコンポーネントリファレンス（要件定義・図解ファースト左サイドバー型）

`assets/report-template.html` で採用している左サイドバー常時表示＋開閉型レイアウトのUI・図解コンポーネント集。**「文章を読まなくても図を見るだけで合意点がわかる（原則1セクション1図解以上）」** を実現するため、外部ライブラリなしの純粋なインラインSVG・CSS図解を標準搭載している。

## 目次

1. [左サイドバー骨格とライト／ダークテーマ](#1-左サイドバー骨格とライトダークテーマ)
2. [図解ファースト原則（各章に入れるべき8種の図解対応表）](#2-図解ファースト原則各章に入れるべき8種の図解対応表)
3. [システムコンテキスト・スコープ境界図（インラインSVG）](#3-システムコンテキストスコープ境界図インラインsvg)
4. [スイムレーン業務フロー＆画面遷移キャンバス](#4-スイムレーン業務フロー画面遷移キャンバス)
5. [ドーナツ構成比チャート＆横バー比較チャート](#5-ドーナツ構成比チャート横バー比較チャート)
6. [効果×実装負荷 2軸優先度マップ（インラインSVG）](#6-効果実装負荷-2軸優先度マップインラインsvg)
7. [ガントチャート風フェーズロードマップ](#7-ガントチャート風フェーズロードマップ)
8. [事実・AI推測の視覚分離・スポット強調・PDF印刷仕様](#8-事実ai推測の視覚分離スポット強調pdf印刷仕様)

---

## 1. 左サイドバー骨格とライト／ダークテーマ

- **デスクトップ・分割ペイン（`768px` 以上）**: `<html data-sidebar="open">` で左サイドバー（幅 `224px`〜`256px`）を常時表示し、右上のボタン（または `[` キー）で全幅表示に切り替えられる。
- **配色ルール**: `<html data-theme="light|dark">` 切替に対応するため、SVG図解内の塗り・線・文字にも必ずCSS変数（`var(--accent)`, `var(--emerald)`, `var(--amber)`, `var(--rose)`, `var(--sky)`, `var(--fg)`, `var(--fg-muted)`, `var(--surface)`, `var(--border)`）を使う。SVG内の `<text>` は最小 `11.5px`〜`12px` 以上を確保する。

---

## 2. 図解ファースト原則（各章に入れるべき8種の図解対応表）

テキストと表だけの章を一切作らず、全セクション（`00`〜`06`）に対応する図解を常時表示で配置する。

| セクション | 配置する図解コンポーネント | 読み手に伝えること |
| :--- | :--- | :--- |
| **00 サマリー** | Bento 3点テーゼ ＋ メーター付きKPIタイル | プロジェクトの目的（Why/What/Outcome）と定量ゴール |
| **01 背景・課題** | **Fig 01. 複数指標ビフォーアフター比較バー（`.impact-grid` + `.bar-compare`）** | 現行（As-Is）から導入後（To-Be）でリードタイム・工数が何%減るか |
| **02 スコープ境界** | **Fig 02. スコープ境界コンテキスト図（SVG破線境界ボックス）** | どこまでが今回構築範囲（In-Scope）で、どこが外部連携／対象外か |
| **03 業務フロー** | **Fig 03. 役割別スイムレーンSVG図（タブでTo-Be／As-Is切替）** | 現場・システム・承認者の役割分担と、どこが自動化（✨）されるか |
| **04 画面・優先度** | **Fig 04. 画面遷移サイトマップ（SVG）** ＋ **Fig 05. 3色優先度ドーナツ＆効果×負荷4象限マップ（SVG）** | 作る画面の全体像と、なぜその機能をMVP（Must）に絞るかの根拠 |
| **05 権限・非機能** | **Fig 06. ロール別アクセス権限マトリクスSVG図** ＋ 4ガードレールタイル | 誰が何を閲覧・承認・設定できるかと、業務を止めない非機能基準 |
| **06 計画・未決** | **Fig 07. マルチトラックガントバー（`.gantt`）** ＋ **Fig 08. 合意ステータス内訳バー（確定/仮定/未決）** | いつ何がリリースされるかと、仕様FIXまでに残っている意思決定件数 |

---

## 3. システムコンテキスト・スコープ境界図（インラインSVG）

非エンジニアとの認識ズレが最も起きやすい「やること／やらないこと／外部連携」を、破線の境界枠（In-Scope Boundary）を使ったインラインSVGで図解する。

```html
<div class="diagram-card">
  <div class="diagram-caption">Fig. システム境界図（青破線内＝今回構築スコープ ／ 外側＝既存・対象外）</div>
  <div class="svg-box">
    <svg viewBox="0 0 680 220" role="img" aria-label="スコープ境界図">
      <!-- スコープ内境界枠 -->
      <rect x="175" y="18" width="330" height="184" rx="12" fill="var(--accent-bg)" stroke="var(--accent)" stroke-width="2" stroke-dasharray="6 4"/>
      <text x="340" y="40" text-anchor="middle" font-size="12" font-weight="700" fill="var(--accent-fg)">今回スコープ内（Web業務システム）</text>
      <!-- 内部モジュール -->
      <rect x="200" y="60" width="125" height="52" rx="8" fill="var(--surface)" stroke="var(--accent)" stroke-width="1.5"/>
      <text x="262" y="90" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">申請・承認画面</text>
      <rect x="355" y="60" width="125" height="52" rx="8" fill="var(--surface)" stroke="var(--emerald)" stroke-width="1.5"/>
      <text x="417" y="90" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">自動集計・CSV出力</text>
      <!-- 左：利用者 -->
      <rect x="20" y="60" width="115" height="52" rx="8" fill="var(--surface-subtle)" stroke="var(--border-strong)"/>
      <text x="77" y="90" text-anchor="middle" font-size="12" font-weight="600" fill="var(--fg)">現場スタッフ</text>
      <line x1="135" y1="86" x2="198" y2="86" stroke="var(--accent)" stroke-width="1.8"/>
      <!-- 右：対象外システム -->
      <rect x="545" y="60" width="115" height="52" rx="8" fill="var(--rose-bg)" stroke="var(--rose-border)"/>
      <text x="602" y="83" text-anchor="middle" font-size="12" font-weight="600" fill="var(--rose-fg)">既存会計ソフト</text>
      <text x="602" y="100" text-anchor="middle" font-size="11" fill="var(--fg-muted)">(自動連携は対象外)</text>
      <line x1="480" y1="86" x2="543" y2="86" stroke="var(--fg-muted)" stroke-width="1.5" stroke-dasharray="4 3"/>
    </svg>
  </div>
</div>
```

---

## 4. スイムレーン業務フロー＆画面遷移キャンバス

担当者・システムごとの役割分担を見せる場合は `.swimlane`（行＝アクター／システム、列＝ステップ）を使う。単一フローの前後比較には `.tab-group` + `.flow-canvas` を使う。

---

## 5. ドーナツ構成比チャート＆横バー比較チャート

SVG `<circle stroke-dasharray="{割合} {100-割合}" pathLength="100">` を使うと、正確なドーナツチャートを数行のSVGで描画できる（`.donut-grid` 内に配置）。

---

## 6. 効果×実装負荷 2軸優先度マップ（インラインSVG）

横軸に「実装コスト・期間（小 → 大）」、縦軸に「業務インパクト（低 → 高）」をとった4象限SVGマップ（左上＝最優先MVP領域、右上＝次期計画領域）を描画し、主要機能をプロットする。

---

## 7. ガントチャート風フェーズロードマップ

`.gantt` グリッドで列を期間（例: M1〜M6、または Q1〜Q4）に分け、各フェーズや作業ストリームの期間バー（`.gantt-bar`）を視覚的に配置する。

---

## 8. 事実／AI推測の視覚分離・スポット強調・PDF印刷仕様

- **情報根拠バッジ（`.prov`）と `data-prov` 属性**:
  - `📌 事実`（`<span class="prov is-fact">📌 事実</span>` ＋ `data-prov="fact"`）: 議事録・RFP・ヒアリング等で明言された確定事実。
  - `🤖 AI推測`（`<span class="prov is-ai">🤖 AI推測</span>` ＋ `data-prov="ai"`）: 入力に明示がなく、AIが文脈・業務慣行から推測して補完した仕様・閾値・非機能目安。アンバー色の破線枠（`border: 1.5px dashed var(--amber)`）または左アクセント線で通常時でも一目で区別できるようにする。
  - `❓ 未決`（`<span class="prov is-open">❓ 未決</span>`）: AIが決め打ちせず人間の判断を待つ論点。
- **ワンクリック「🤖 AI推測のみ強調表示」トグル（`#ai-spot-btn`）**:
  - 冒頭の `.prov-bar` および左サイドバー下部から `<html data-spot-ai="on">` を切り替えると、`[data-prov="fact"]` 要素が減光（`opacity: 0.32`）し、`[data-prov="ai"]` のカード・表の行・インライン補完箇所だけがアンバー枠で浮き上がる。
- **折りたたみ＆PDF印刷**:
  - 細かい補足は `<details class="fold">` に格納し、サイドバー下部の「PDF / 印刷」押下時はスポット減光を解除して全アコーディオン・全タブを自動展開し、事実／AI推測バッジ付きのA4 PDFを出力する。
