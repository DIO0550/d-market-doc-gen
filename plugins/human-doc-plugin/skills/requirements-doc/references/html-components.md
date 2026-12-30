# HTMLコンポーネントリファレンス（要件定義・図解ファースト左サイドバー型）

`assets/report-template.html` で採用している左サイドバー常時表示＋開閉型レイアウトのUI・図解コンポーネント集。**「文章を読まなくても図を見るだけで合意点がわかる（原則1セクション1図解以上）」** を実現するため、外部ライブラリなしの純粋なインラインSVG・CSS図解を標準搭載している。

## 目次

1. [左サイドバー骨格とライト／ダークテーマ](#1-左サイドバー骨格とライトダークテーマ)
2. [図解ファースト原則（各章に入れるべき図の対応表）](#2-図解ファースト原則各章に入れるべき図の対応表)
3. [システムコンテキスト・スコープ境界図（インラインSVG）](#3-システムコンテキストスコープ境界図インラインsvg)
4. [スイムレーン業務フロー＆画面遷移キャンバス](#4-スイムレーン業務フロー画面遷移キャンバス)
5. [ドーナツ構成比チャート＆横バー比較チャート](#5-ドーナツ構成比チャート横バー比較チャート)
6. [効果×実装負荷 2軸優先度マップ（インラインSVG）](#6-効果実装負荷-2軸優先度マップインラインsvg)
7. [ガントチャート風フェーズロードマップ](#7-ガントチャート風フェーズロードマップ)
8. [テーブル・ピル・アコーディオン・PDF印刷仕様](#8-テーブルピルアコーディオンpdf印刷仕様)

---

## 1. 左サイドバー骨格とライト／ダークテーマ

- **デスクトップ・分割ペイン（`768px` 以上）**: `<html data-sidebar="open">` で左サイドバー（幅 `224px`〜`256px`）を常時表示し、右上のボタン（または `[` キー）で全幅表示に切り替えられる。
- **配色ルール**: `<html data-theme="light|dark">` 切替に対応するため、SVG図解内の塗り・線・文字にも必ずCSS変数（`var(--accent)`, `var(--emerald)`, `var(--amber)`, `var(--rose)`, `var(--sky)`, `var(--fg)`, `var(--fg-muted)`, `var(--surface)`, `var(--border)`）を使う。SVG内の `<text>` は最小 `11.5px`〜`12px` 以上を確保する。

---

## 2. 図解ファースト原則（各章に入れるべき図の対応表）

テキストと表だけの章が連続しないよう、各セクションに対応する図解を最低1つ配置する。

| セクション | 配置する図解コンポーネント | 読み手に伝えること |
| :--- | :--- | :--- |
| **00 サマリー** | Bento 3点テーゼ ＋ メーター付きKPIタイル | プロジェクトの目的と定量ゴール |
| **01 背景・課題** | **前後比較バーチャート（`.bar-compare`）** ＋ 左右対比カード | 現行（As-Is）から導入後（To-Be）でどれだけ負荷が減るか |
| **02 スコープ境界** | **スコープ境界コンテキスト図（SVG破線境界ボックス）** | どこまでが今回作る範囲で、どこが外部／対象外か |
| **03 業務・画面フロー** | **役割別スイムレーン図 / 画面遷移マップ（`.swimlane` / `.flow-canvas`）** | 誰が・どの画面で・どう動くか、どこが自動化されるか |
| **04 機能・優先度** | **優先度ドーナツ図（SVG）** ＋ **効果×負荷 4象限マップ（SVG）** | なぜその機能をMVP（Must）に入れ、他を次期送りにするか |
| **06 計画・ロードマップ** | **ガントチャート風フェーズバー（`.gantt-grid`）** | いつ・どのフェーズで何がリリースされるか |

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

## 8. テーブル・ピル・アコーディオン・PDF印刷仕様

- 細かい受入条件や議事録引用は `<details class="fold">` に格納し、メイン画面は「図と要約と一覧表」でテンポよく読める状態を保つ。
- サイドバー下部の「PDF / 印刷」ボタン押下時は、全アコーディオンと全タブが自動展開されて欠落のないA4 PDFが出力される。
