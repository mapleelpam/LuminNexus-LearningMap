---
title: "TheTally - 社群說法與貨架說法的對照表"
type: spec
status: active
created: 2026-12-30
updated: 2026-12-30
version: "1.0"
project: LearningMap
author: Dustin
tags:
  - alchemymind
  - thetally
  - fugue
  - astraline
  - mapping
  - cli
  - layer-2
related:
  - 00_overview.md
  - thedistiller.md
  - thewatershed.md
  - ../../general/script-vs-cli.md
audience:
  - all
summary: |
  TheTally 把社群的用詞（Fugue）對到貨架上的成分和功效，整理成一份 JSON 對照檔，預計給 Fugue 和 Astraline 使用。
  程式先處理能按規則配對的，其餘交給 AI 判斷，部分結果會標給人確認。
  截至 2026-12-23，成分和六個狀態區都跑完判斷，對照檔還是未經人審的草稿，尚未發佈。
---

# TheTally - 社群說法與貨架說法的對照表

---

## 📋 文檔目的

這篇介紹 **TheTally**，幫助新同事理解它解決什麼問題、讀取哪些資料、怎麼產出對照檔、哪些步驟用 AI，以及目前做到哪裡。

> **注意**：截至 2026-12-23，對照檔還是未經人審的**草稿**，尚未發佈。

> **完整技術文檔**：[TheTally repo](https://github.com/mapleelpam/LuminNexus-AlchemyMind-TheTally) 的 `README.md` 和 `specs/`。

---

## 🎯 系統職責

**一句話**：把社群的用詞對到貨架上的成分和功效，整理成一份 JSON 對照檔（JSON 是一種程式容易讀的文字格式），預計給 Fugue 和 Astraline 兩個產品使用。畫面怎麼呈現，由它們自己決定。

同一件事，兩個產品的說法不一樣：

| 產品 | 看的是什麼 | 睡不好這件事怎麼說 |
|---|---|---|
| **Fugue** | 社群上大家怎麼談 | `insomnia`（失眠） |
| **Astraline** | 貨架上有什麼商品 | 「睡眠與放鬆」這個功效 |

在 Fugue 看到「失眠」的人，想知道貨架上有哪些相關商品，中間沒有路可走。TheTally 就是補上這條路的**對照表**。

名字來自「契木」：把一塊刻了痕的木頭劈成兩半，雙方各拿一半，合得起來才算數。

---

## 📖 對照表裡有什麼

一筆對照是「一個 Fugue 的詞，對到貨架的哪些東西」。分兩種：

- **成分**：例如 `creatine`（肌酸）。兩邊名字常常一樣，比較好對。
- **狀態**：例如 `insomnia`（失眠）。兩邊用詞不同，多半要靠判斷。

同一個詞可以連到好幾個貨架項目，每個連結都會註明兩邊的關係。例如 `tmg` 和 `betaine` 指同一種成分，`methylfolate` 則是 `folate` 底下比較具體的一種。

---

## 🔄 流程

```mermaid
graph LR
    F[Fugue 的詞<br/>社群] --> S[抽出兩邊的詞]
    D[(distiller.db<br/>貨架)] --> S
    S --> P[程式先配對<br/>能按規則處理的]
    P -->|剩下的| A[AI 判斷<br/>必要時複核]
    P --> J[JSON 對照檔<br/>草稿]
    A -->|部分結果標記<br/>等人確認| J

    style A fill:#fff3e0
    style D fill:#e3f2fd
    style J fill:#e3f2fd
```

1. **抽出兩邊的詞**：只讀上游資料，不改它們。
2. **程式先配對**：能按規則直接配對的先處理，例如兩邊名字相同，或只差開頭的 `l-`（`l-theanine` 和 `theanine`）。
3. **AI 判斷剩下的**：先用小模型。符合複核條件的，再交給另一個模型看。
4. **標給人確認**：答案照樣收進對照檔，但標明需要人看。

判斷過的答案會存下來。重跑時，如果題目、候選和判斷設定都沒變，就沿用之前的答案。

---

## 🚀 怎麼用

TheTally 是一個 CLI。看不懂下面的指令，先讀 [Script 與 CLI 差在哪？](../../general/script-vs-cli.md)

| 指令 | 用途 |
|---|---|
| `uv run tally status` | 看現在做到哪，不改檔案 |
| `uv run tally build` | 準備資料、查找已有的答案。都齊了就寫出對照檔和報告；有缺就先停下，列出題目 |
| `uv run tally judge --zone <區>` | 處理一個狀態區，把還沒有答案的題目列成清單 |
| `uv run tally ingest --zone <區> <執行紀錄資料夾>` | 讀 Claude Code 判斷時留下的執行紀錄，檢查後收進合格的答案。成分的 `--zone` 填 `ingredients` |
| `uv run tally report --zone <區>` | 重出一個區給人看的報告 |

**區**是判斷狀態時的一個範圍，例如睡眠、消化。一次判一區，AI 要比對的選項才不會太多。

`tally` 不會自己呼叫 AI。它把題目列出來，由 Claude Code 執行判斷，再用 `ingest` 收回答案。

> 除了 `status`，其他四個都會寫檔，其中 `ingest` 會寫進正式的判斷紀錄。第一次接觸，先用 `--help` 和 `status`。

---

## 📍 現況（2026-12-23）

| 項目 | 狀態 |
|---|---|
| 成分 | ✅ 1,633 個詞跑完判斷，其中 44 個標給人看 |
| 狀態 | ✅ 睡眠、認知、心血管、代謝、消化、肌肉骨骼六區跑完判斷 |
| 人審 | ❌ 還沒開始 |
| 發佈 | ❌ 還沒有；檔案格式是 `0.3.0-draft` |

「跑完判斷」不等於有人確認過，也不代表每一筆都對。

---

## 🤝 和其他系統的關係

| 系統 | 關係 |
|---|---|
| Fugue | 上游，提供社群的詞；也是預定的讀者 |
| [TheDistiller](thedistiller.md) | 上游，提供貨架的成分和功效（`distiller.db`） |
| [TheWatershed](thewatershed.md) | 貨架功效的分法由它決定，經 `distiller.db` 傳過來 |
| Astraline | 預定的讀者 |

TheTally 發現上游資料有問題時只記錄，不會去改。

---

## 📚 相關文檔

### Learning Map 文檔

- [Script 與 CLI 差在哪？](../../general/script-vs-cli.md)：用 TheTally 的改版過程當例子
- [AlchemyMind 概覽](00_overview.md)：這一層有哪些系統

### TheTally 專案文檔

- `specs/glossary.md`：正式用詞
- `specs/matching.md`：完整的判斷規則
- `specs/tally-json.md`：產物的格式

---

## 📝 文檔維護

### 版本歷史

| 版本 | 日期 | 變更 |
|------|------|------|
| 1.0 | 2026-12-30 | 初版，依 TheTally 2026-12-23 的版本（`2be5cdc`）撰寫。 |

### 系統依賴

**上游**為 Fugue 的社群詞彙和 TheDistiller 的 `distiller.db`。

**預定下游**為 Fugue 和 Astraline，目前對照檔尚未發佈。

---

**文檔結束**
