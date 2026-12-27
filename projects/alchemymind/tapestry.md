---
title: "Tapestry - 從 copal 宣稱判讀「給誰、何時、方不方便」"
type: spec
status: active
created: 2026-12-27
updated: 2026-12-27
version: "1.0"
project: LearningMap
author: maple
tags:
  - alchemymind
  - tapestry
  - copal
  - usage
  - taxonomy
  - layer-2
related:
  - 00_overview.md
  - amazoncopal.md
  - lapidary.md
  - theweaver.md
  - spiderweb.md
  - thedistiller.md
  - ../../general/classification-terminology.md
  - ../../general/ai-data-terminology.md
audience:
  - all
summary: |
  Tapestry 用 AI 讀 copal 的宣稱句，判斷每個產品給誰用（或不給誰用）、什麼時候用、方不方便，
  分成 target_audience、usage_occasion、usage_convenience 三個 realm，產出 tapestry.usage.db。
  目前在測試階段：2026-12-27 的 150 顆測試已驗收，還沒有正式回填，也還沒接上 TheTap 和 TheDistiller。
---

# Tapestry - 從 copal 宣稱判讀「給誰、何時、方不方便」

---

## 📋 文檔目的

本文檔介紹 **Tapestry**，幫助新人理解：

- 它回答哪三個問題
- 它讀什麼、產出什麼，中間經過哪幾步
- 它和 TheWeaver、SpiderWeb、Lapidary、TheDistiller 怎麼分工
- 現在做到哪裡、還缺什麼

> **注意**：Tapestry 還在**測試階段**。`/opt/tap/` 上還沒有 `tapestry.usage.db`，下游目前查不到它的資料。

> **完整技術文檔**：Tapestry repo（`LuminNexus-AlchemyMind-Tapestry`）的 `specs/README.md`。該 repo 還沒有任何 commit，目前只在 maple 的電腦上。

---

## 🎯 系統職責

**一句話**：用 AI 讀 copal 的宣稱句，判斷每個產品給誰用、何時用、方不方便，結果做成 `tapestry.usage.db`。

| 項目 | 說明 |
|------|------|
| **輸入** | copal 的 `copal.amazon.db`、`copal.amazon.gb.db`、`copal.iherb.db`、`copal.official.db`，都從 `/opt/tap/` 唯讀開啟 |
| **讀哪些 kind** | `usage`、`attribute`、`warning`、`benefit` |
| **輸出** | 一顆產品一個 JSON 結果檔，再彙整成 `tapestry.usage.db` |
| **產品來源（`source`）** | keepa、keepa_gb、iherb、shopify、official |
| **下游** | 預定是 TheDistiller，還沒接上 |

### 三個 realm

| Realm | 問的是 | 葉節點數 | 例子 |
|-------|--------|------:|------|
| `target_audience` | 給誰用、不給誰用 | 36 | `for pregnant women`、`do not use if pregnant` |
| `usage_occasion` | 什麼時間、哪一餐、哪種場合 | 17 | `take 30 minutes before bed` |
| `usage_convenience` | 好不好帶、好準備、好吞、好吃 | 22 | `easy to swallow` |

- 分類樹現在是 v2，共 75 葉。
- 第四個 realm「Daily Dosage」（一次多少、一天幾次）還沒設計，所以劑量句目前不收。
- 「不給誰用」和「給誰用」放在同一個 realm，分開放在不同分支。警語（warning）不能放進大部分的「給誰用」葉，由程式檢查，避免把「孕婦不要吃」標成「適合孕婦」。

---

## 🔄 流程

```mermaid
graph LR
    C[copal 四個 db<br/>/opt/tap 唯讀] -->|prepare| B[批次快照<br/>working/]
    B -->|Workflow<br/>一個產品一個 agent| J[AI 的答案]
    J -->|assemble<br/>驗證| R[結果 JSON<br/>一顆一檔]
    R -->|forge<br/>查表＋建庫| DB[(tapestry.usage.db)]
    DB -.->|還沒接| D[TheDistiller]

    style J fill:#fff3e0
    style DB fill:#e3f2fd
```

| 步驟 | 做什麼 | 用 AI 嗎 |
|------|--------|:---:|
| `prepare` | 從 copal 取出每個產品的宣稱句，存成這一批的快照 | 否 |
| Workflow | 一個產品一個 agent，一次回答三個 realm（現在用 `claude-sonnet-5-6`） | **是** |
| `assemble` | 驗證答案：引文必須和該產品的 copal 宣稱逐字相同、葉必須在樹上。有錯的產品不寫檔，列入重跑清單 | 否 |
| `forge` | 把結果檔做成 db，並查表算出月齡分段等衍生欄位 | 否 |

**inference 和 derive 分開**：AI 只記錄句子上看得到的事實，歸組、分段、強弱判斷都在 `forge` 查表完成。改查表規則時不必重跑 AI。

---

## 🤝 和其他系統的分工

| 系統 | 負責什麼 | 和 Tapestry 的關係 |
|------|----------|------------------|
| [AmazonCopal](amazoncopal.md) | 從產品頁抽出宣稱句 | 上游 |
| [Lapidary](lapidary.md) | 只查表、不用 AI；過敏原、飲食法、緩釋歸它 | 同樣讀 copal，兩邊互不讀取 |
| [TheWeaver](theweaver.md) → [SpiderWeb](spiderweb.md) | 功效類 realm：HE、PE、QoL | 同樣用 AI 讀 copal，但問的問題不同；Tapestry 的結果不放 SpiderWeb |
| [TheDistiller](thedistiller.md) | 匯總各份 `.db` | 預定的下游，還沒接上 |

### 和舊的 Usage Context、Usage Convenience 的關係

TheWeaver 以前有 Usage Context、Usage Convenience 兩個 realm，Tapestry 是它們的新線。舊資料還留在 `spiderweb.db`，但 TheDistiller 從 v3.90.0 起刻意不輸出（TheDistiller #105），所以 `distiller.db` 裡這兩組表目前是空的。

舊的 Usage Context 同時問「給誰」和「何時」，現在拆成 `target_audience` 和 `usage_occasion`。分類樹是重訂的，**舊的 taxonomy_id 不能拿來對新線**。

---

## 📍 現況（2026-12-27）

| 項目 | 狀態 |
|------|------|
| 150 顆測試（v1.2：樹 v2、prompt `usage-v1.2`） | ✅ 已驗收 |
| 結果檔和 db 看得出 prompt、分類樹、格式版本 | 🟡 已完成，等驗收 |
| 資料夾結構 | 🟡 maple 還沒驗收 |
| 結果檔改用 `.tapestry.json`、放進同一個 repo 的 `results/` | 🟡 已決定，程式還沒改，`results/` 還沒建立 |
| 第一個 commit | ❌ 還沒有 |
| 正式回填 | ❌ 還沒有；符合條件的產品約 16 萬顆（2026-12-22 統計） |
| `/opt/tap/tapestry.usage.db` | ❌ 還沒有 |
| 接上 TheTap、TheDistiller | ❌ 還沒有 |

v1.2 測試的結果：

- 「不適合」被標成「適合」：0 筆。
- 第一輪有 1 顆被程式擋下（AI 漏填年齡），重跑後通過。
- 平均每顆 80,808 tokens（大部分是快取讀取）、9.6 秒。

這是 150 顆的測試，不代表全部產品的正確率。

---

## 💡 設計原則

| 原則 | 理由 |
|------|------|
| **引文逐字相同** | 舊線曾把 prompt 裡的範例句當成產品文案抄進結果。現在引文對不上就擋下，不放寬比對 |
| **分類樹只有一份** | prompt 裡的樹、驗證規則、db 的 taxonomy 表都從 `taxonomy/usage.v1.json` 產生 |
| **葉的 id 只增不改、不重用** | id 會給下游使用。改樹由 maple 決定，AI 只提建議 |
| **判過但沒有，和沒判過，要分得開** | db 的 `RealmCoverage` 有列＝判過，`items=0`＝判過但沒有，沒有列＝沒跑 |
| **先改規格，再寫測試，最後改程式** | 行為以 `specs/` 為準 |

---

## 📚 相關文檔

### Learning Map 文檔
- [AmazonCopal](amazoncopal.md)：上游，產生宣稱句
- [Lapidary](lapidary.md)：同樣讀 copal 的查表線
- [TheWeaver](theweaver.md)、[SpiderWeb](spiderweb.md)：功效類 realm
- [TheDistiller](thedistiller.md)：預定的下游
- [分類體系術語](../../general/classification-terminology.md)：taxonomy、realm、kind
- [AI 資料術語](../../general/ai-data-terminology.md)：infer、derive

### Tapestry 專案文檔
- `specs/README.md`：規格入口，行為以這裡為準
- `specs/06_database.md`：db 的表和欄位
- `specs/08_versions.md`：各種版本什麼時候升
- `taxonomy/usage.v1.json`：分類樹（檔名是 v1，內容是 v2，版本看檔內的 `version`）
- `docs/20261222_usage_realms_copal_line_design.md`：設計理由（草案，部分內容已被 `specs/` 取代）
- `docs/20261227_foundation_adr.md`：規格先行、結果檔怎麼放的決定
- `docs/20261227_t150_v1.2_result.md`：150 顆測試報告

---

## 📝 文檔維護

### 版本歷史

| 版本 | 日期 | 變更 |
|------|------|------|
| 1.0 | 2026-12-27 | 初版，依 Tapestry agent 提供的資料撰寫 |

### 系統依賴

**上游**：copal 的四個 db（`copal.amazon.db`、`copal.amazon.gb.db`、`copal.iherb.db`、`copal.official.db`）

**下游**：還沒有；預定是 TheDistiller

---

**文檔結束**
