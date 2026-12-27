---
title: "Groundswell - 大眾在搜什麼（groundswell.db）"
type: spec
status: active
created: 2026-12-22
updated: 2026-12-22
version: "1.0"
project: LearningMap
author: maple
tags:
  - atlasvault
  - groundswell
  - search-trends
  - layer-1
related:
  - 00_overview.md
  - ../prismavision/shiftstory.md
  - ../alchemymind/eidos.md
  - ../alchemymind/thetap.md
audience:
  - all
summary: |
  Groundswell 記錄大眾在 Google 上怎麼搜保健相關的詞：搜某個成分的人還搜了什麼字串、
  查了哪些主題，逐筆歸類後做成 groundswell.db，給 Fugue 呈現、給 ShiftStory 找題目。
  說明五個步驟、五個核心概念，以及最容易誤會的一點：數字是相對指數，不是搜尋量。
---

# Groundswell - 大眾在搜什麼（groundswell.db）

---

## 📋 文檔目的

本文檔介紹 **Groundswell**，幫助新人理解：

- 它補上了哪一塊原本看不到的東西
- 資料怎麼從搜尋紀錄變成 `groundswell.db`
- 拿到這份資料，能說什麼、不能說什麼

> 內容整理自 Groundswell 專案的自我介紹，並對照該 repo 的文件與資料庫查證。數字是 2026-12-22 的狀態。

---

## 🎯 系統職責

**Groundswell 記錄大眾在 Google 上怎麼搜保健相關的詞，讓同事拿來和「創作者怎麼講」「貨架上賣什麼」對照。**

原本要看需求端，只有 GoViral：它收集保健類創作者（KOL）的公開內容，也維護全公司共用的詞庫。但創作者在講的，不等於大眾在問的。同一種止痛成分，有人搜 acetaminophen，也有人搜 paracetamol；查甘胺酸鎂的人，會一起搜「幫助睡眠」。這些問法只看創作者內容不一定看得到。

| 項目 | 說明 |
|------|------|
| **職責** | 選詞、抓取、逐筆歸類、接回共用詞庫 |
| **輸入** | GoViral 詞庫、`distiller.db`（品牌原料的使用量）、[Eidos](../alchemymind/eidos.md)（品牌與原料身分）、Google Trends |
| **輸出** | `groundswell.db`（SQLite，不進 git，可以重建） |
| **下游** | Fugue（做成畫面）、[ShiftStory](../prismavision/shiftstory.md)（找刊物題目，試用中） |

**名字的由來**：沒有找到紀錄。英文 groundswell 有「民意從底層湧起」的意思，和它看大眾端的定位相符，但這只是字面上的對照。

---

## 🔄 怎麼運作

```mermaid
graph LR
    GV[GoViral 詞庫] --> S1[1 選詞]
    DI[(distiller.db)] --> S1
    S1 --> S2[2 抓取<br/>Google Trends]
    S2 --> S3[3 逐筆標記<br/>AI 模型]
    S3 --> S4[4 接回詞庫<br/>與品牌]
    EI[Eidos] --> S4
    S4 --> S5[(5 groundswell.db)]
    S5 --> FU[Fugue<br/>畫面]
    S5 -.->|試用中| SS[ShiftStory<br/>找題目]

    style DI fill:#e3f2fd
    style S5 fill:#e3f2fd
    style S3 fill:#fff3e0
    style FU fill:#e8f5e9
```

1. **選詞**：看近 12 個月有多少不同帳號提到，取成分前 1,000 名、健康狀態前 500 名，再加 197 個品牌原料。
2. **抓取**：每個詞問兩件事——搜這個詞的人還搜了哪些**字串**，還查了哪些**主題**。
3. **標記**：AI 模型逐筆判讀每個字串在問什麼，並排除雜訊、食譜、動物用等無關內容。
4. **接回詞庫**：認出字串和主題講的是詞庫裡的哪個詞、哪個品牌，才能和其他資料對起來。
5. **建置**：產出 `groundswell.db`。推上 GitHub 後，由 [TheTap](../alchemymind/thetap.md) 自動建置發佈。

---

## 🔑 五個核心概念

| 概念 | 白話說明 | 例子 |
|------|---------|------|
| **相關查詢** | 搜某個詞的人，還打了哪些字 | 甘胺酸鎂底下有 `magnesium glycinate for sleep` |
| **相關主題** | Google 歸納的概念，不綁特定寫法 | 綠茶底下有「兒茶素」 |
| **面向** | 這個字串在問哪一類事：用途、安全、劑量、比較、哪裡買…… | `magnesium glycinate vs citrate` 歸在「比較」 |
| **相對指數** | 同一個詞底下，搜最多的那條是 100，其他照比例 | 排第一的是 100，不代表有 100 人搜 |
| **切片** | 同一天、同一組詞、不同地區一起抓，才能並排看 | 英美小樣：同樣 150 個詞，美國、英國各抓一次 |

---

## ⚠️ 能說什麼、不能說什麼

**可以說**：某個詞底下大眾在搜哪些字串、排第幾、屬於哪類問題；哪兩個詞常被一起搜。

**不可以說**：

| 容易誤會成 | 實際上 |
|-----------|-------|
| 「A 比 B 多人搜」 | 指數只在同一個詞底下有意義，**跨詞、跨地區都不能比大小**。這是最常見的誤會 |
| 「從某月開始升溫」 | 每個詞目前只有一次快照，沒有時間序列。「上升」只表示近 12 個月比前 12 個月多 |
| 「標記都有人查證過」 | 標記由 AI 模型判讀，人只做抽查。上升說明裡提到的事件，用之前要自己查證 |
| 「全球大眾都這樣搜」 | 主要是美國的英文搜尋，英國只有小樣，沒有台灣 |

> 資料裡有真實人名，也有自傷、用藥過量等敏感字串，資料庫都有欄位標出。引用前先看標記，不要拿來當公開範例。

---

## 📊 現況（2026-12-22）

| 項目 | 狀態 |
|------|------|
| 選中的詞 | 1,697 個（成分 1,000、狀態 500、品牌原料 197），字串標記全部完成 |
| 已標記的字串 | 約 49,000 筆，其中約三成是要排除的雜訊 |
| 資料庫版本 | schema 0.10.0 |
| 英美小樣 | 150 個詞，剛完成，ShiftStory 正在查 |
| ShiftStory 試用 | 前兩輪得到 0 張關係卡、5 條待補證據的線索，還沒有用法通過複驗 |
| 還沒做 | 過去幾季的時間序列、其他地區、台灣 |

### 一個值得知道的轉折

專案一開始的想法是「創作者先熱，大眾搜尋才跟上」，希望拿前者預測後者。團隊用歷史資料檢驗後，**沒有找到站得住的領先關係**，於是改了目的：不做預測，只老實提供大眾端的對照。先驗證前提、不成立就改方向，這段過程記在該 repo 的 `docs/20261219_adr-0006_purpose_gap_monthly.md`。

---

## 🤝 和其他專案的分工

| 專案 | 負責什麼 |
|------|---------|
| **GoViral** | 創作者在講什麼；維護共用詞庫 |
| **Groundswell** | 大眾在搜什麼 |
| **Fugue** | 把兩者做成畫面，不產生資料 |
| **ShiftStory** | 對照多個角度，寫成給從業者的刊物 |

---

## 📚 相關文檔

想深入，依序讀 `LuminNexus-AtlasVault-Groundswell` repo（內部，需權限）的三份文件：

1. `CLAUDE.md`：專案目的與規則
2. `docs/20261219_adr-0007_groundswell_db_and_term_sync.md`：為什麼要有這個資料庫、詞從哪來
3. `handover/shiftstory/20261222_groundswell_db_for_seeds.md`：寫給使用者的說明，最好懂

本站文檔：[AtlasVault 概覽](00_overview.md)、[ShiftStory](../prismavision/shiftstory.md)

---

## 📝 文檔維護

### 版本歷史

| 版本 | 日期 | 作者 | 變更說明 |
|------|------|------|----------|
| 1.0 | 2026-12-22 | maple | 初版建立，整理自 Groundswell 的自我介紹並查證 |

---

**文檔結束**
