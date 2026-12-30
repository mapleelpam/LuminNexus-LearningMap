---
title: "Script 與 CLI 差在哪？以 TheTally 為例"
type: topic
status: active
created: 2026-12-30
updated: 2026-12-30
version: "1.0"
project: LearningMap
author: Dustin
tags:
  - cli
  - script
  - tool-design
  - onboarding
audience:
  - all
related:
  - general/agent-first-cli-design.md
  - general/02_unix-linux-basics.md
  - projects/alchemymind/thetally.md
summary: |
  Script 是可以執行的程式檔，CLI 是用指令操作程式的介面，同一支 script 也可以提供 CLI。
  本篇用 TheTally 從 6 支 script 改成一個 tally 指令的過程，說明一行指令怎麼拆、
  按下 Enter 後發生什麼、需求改變時該改哪一支，以及什麼時候值得把 CLI 做好。
---

# Script 與 CLI 差在哪？以 TheTally 為例

---

## 📋 文檔目的

很多人第一次接觸 CLI 時會想：「兩個都是打指令、背後都是程式，到底差在哪？」

這篇用一個真的改過的專案回答。讀完後，你應該能做到三件事：

- 用一句話跟別人說明 script 和 CLI 的差別。
- 看懂一行指令的每一段在說什麼。
- 需求改變時，知道該改哪一支程式。

不需要會寫程式。

---

## 🎯 一句話總結

> **Script 是可以執行的程式檔。CLI 是用打指令來操作程式的介面。**

CLI 是 Command-Line Interface 的縮寫，中文叫命令列介面。

兩個詞回答的是不同的問題：script 說的是「這是什麼檔案」，CLI 說的是「人怎麼操作它」。所以它們不是二選一，**同一支 script 也可以提供 CLI**。

---

## 1. 一個真的改過的例子

[TheTally](../projects/alchemymind/thetally.md) 在做一份**對照表**。社群上的人說「失眠」，貨架資料把相關的功效叫做「睡眠與放鬆」，它負責把這兩種說法對起來。做出這份表要經過好幾步：抽出兩邊的詞、比對成分、判斷狀態、組成對照表、出報告。

### 1.1 第一版：6 支 script，自己照順序跑

這是 2026-12-14 第一版的用法，現在已經不能這樣跑：

```bash
uv run python scripts/dump_fugue.py
uv run python scripts/dump_shelf.py
uv run python scripts/match_ingredients.py
uv run python scripts/judge_states.py --zone sleep
uv run python scripts/report_zone.py --zone sleep
uv run python scripts/build_tally.py
```

用的人要自己記住檔名和順序，也要記得哪幾支需要多填 `--zone sleep`。

注意，這時有些 script 已經能接收選項，例如 `report_zone.py` 要填 `--zone`。所以第一版不是「沒有 CLI」，而是每支各有各的用法，沒有共同的入口。

### 1.2 中間：把入口合成一個

隔天上午多了一支 `scripts/tally.py`，把 `build` 和 `status` 兩個動作放到同一個入口：

```bash
uv run python scripts/tally.py build
```

這個入口本身也是一支 script。這就是「不是二選一」的意思。

### 1.3 現在：`uv run tally build`

同一天下午，專案把 `tally` 登記成指令名稱，就不用再寫 `python scripts/tally.py`：

```bash
uv run tally build
```

`build` 會照順序準備資料、查找已經有的答案。全部都有答案，才寫出對照表和報告。如果還有題目沒判斷，它會先停下，列出題目和下一步。

---

## 2. 改版後，怎麼查用法、怎麼知道填錯？

2026-12-30 分別對第一版和現在的版本做了同樣的兩件事：

| 你做的事 | 第一版 | 現在 |
|---|---|---|
| 想看說明，加上 `--help` | `match_ingredients.py` 不理會，直接開始跑，接著因為找不到資料檔而出錯 | `tally --help` 列出 5 個動作和用途 |
| 填錯區名，`--zone abc` | `report_zone.py` 照樣往下跑，最後說找不到 `states.abc.json` | 開始做事之前就擋下，並列出能填的區 |

現在填錯區名，會看到：

```
Error: Invalid value for '--zone': 'abc' is not one of 'cardiovascular', 'cognitive', 'digestive', 'metabolic', 'musculoskeletal', 'sleep'.
```

第一版的錯誤，要懂程式的人才猜得出原因。現在的錯誤直接告訴你可以填什麼。

**這些好處來自有人把說明和檢查做好**，不是有了 CLI 就自動會有。

### 三個常見的誤會

| 常聽到的說法 | 實際上 |
|---|---|
| 「script 負責做事，CLI 只是指令」 | CLI 也是程式的一部分。它接收你打的指令，再交給其他程式處理 |
| 「一次做很多件的才是 CLI」 | 跑幾個步驟跟有沒有 CLI 無關。`tally report` 只出一份報告，一樣是用 CLI 操作 |
| 「有 CLI 就不是 script」 | `scripts/tally.py` 兩個都是 |

---

## 3. 一行指令怎麼拆

```
uv run tally report --zone sleep
```

| 這一段 | 叫什麼 | 在說什麼 |
|---|---|---|
| `uv run` | 執行工具 | 請 `uv` 在這個專案的 Python 環境裡執行後面的指令 |
| `tally` | 指令名稱 | 要用哪個工具 |
| `report` | 子命令 | 要做哪一件事：出報告 |
| `--zone` | 選項名稱 | 要補充哪一項資訊：哪一區 |
| `sleep` | 選項的值 | 這次填睡眠區 |

`report` 指定要出報告，`--zone` 說明接下來填的是區名，`sleep` 才是指定睡眠區。執行 `report` 時，`--zone` 和它的值都要寫。

有些選項不用填值，寫出來就是打開，像 `judge` 的 `--dry-run`（只印摘要，不寫出題目清單）。

### 3.1 `tally` 的五個子命令

| 子命令 | 做什麼 | 會寫檔嗎 |
|---|---|---|
| `status` | 查看現在做到哪 | 不會 |
| `build` | 準備資料、查找答案，都齊了就做出對照表和報告 | 會 |
| `judge` | 處理一個區，把還沒有答案的題目列成清單 | 會 |
| `ingest` | 檢查 AI 判斷的結果，合格的收進正式紀錄 | 會 |
| `report` | 重出一個區給人看的報告 | 會 |

只想看進度就用 `status`。不確定怎麼用，就在後面加 `--help`，例如 `tally report --help`。

### 3.2 程式怎麼回報結果

除了畫面上的文字，程式結束時還會回報一個數字，叫做**結束代碼**（exit code）。0 是成功，其他數字代表別的結果，例如上面填錯區名那次是 2。

排程或會操作工具的 AI 助理（agent）可以參考結束代碼，有時還要一起看訊息。例如 TheTally 的 2，可能是區名填錯，也可能是 `build` 還有題目沒判斷。

---

## 4. 按下 Enter 之後

以 `tally report --zone sleep` 為例：

```mermaid
flowchart LR
    A["你打的指令"] --> B["cli.py<br/>認出 report<br/>檢查 sleep 能不能選"]
    B -->|"可以"| C["report_zone.py<br/>讀睡眠區的判斷結果<br/>寫出報告"]
    B -->|"不行"| D["停下<br/>列出能選的值"]
    C --> E["review.sleep.md"]
```

`cli.py` 像點餐櫃台：聽懂你要什麼、檢查有沒有填錯，再把單子交給廚房。`report_zone.py` 是廚房，真正把報告做出來。

**能選哪些區，是寫程式的人先設定好的。這次選哪一區，由打指令的人決定。** 同一支 `report_zone.py`，收到 `sleep` 就出睡眠區的報告，收到 `cognitive` 就出認知區的，不用每一區各寫一支。

---

## 5. 需求變了，該改哪一支？

先問：**這個需求的內容，寫在哪一支程式裡？**

| 需求 | 改哪裡 | 為什麼 |
|---|---|---|
| 報告多顯示一欄 | `report_zone.py` | 報告怎麼寫，由它決定 |
| 多一個可以選的區 | `judge_states.py` 的區域設定 | 區名寫在這裡，`cli.py` 會從這裡讀出可以選的值 |
| 多一個子命令，只列出成分候選 | `cli.py` | 子命令在這裡登記，再接到原本就有的程式 |

第二列在 2026-12-23 真的發生過：TheTally 多開了消化和肌肉骨骼兩個區，`cli.py` 沒有改，`--zone` 就多了兩個可以選的值。

**裡面的做法變了，外面的指令可以不變。** 2026-12-22 成分比對整個重寫，從只比名字，改成先列出候選、再由 AI 判斷。使用的人還是打 `tally build`，不用重新學。

---

## 6. 什麼時候值得把 CLI 做好？

| 情況 | 建議 |
|---|---|
| 只跑一次，回答一個問題 | 一支簡單的 script 就夠 |
| 只有自己用，步驟也少 | 簡單的 script，寫一句說明 |
| 同事或 AI 助理會反覆用 | 把操作方式定清楚：打哪個指令、要填什麼、填錯時怎麼修正 |

步驟有固定順序時，讓程式照順序跑，不要靠人記。這件事 script 也做得到，不一定要等到做 CLI。

---

## 7. 自己考自己

先用自己的話講一遍，再看答案。

**Q1. 同事說：「這支 script 一次做 10 件事，所以它才是 CLI。」你怎麼回？**

做幾件事跟 CLI 無關。Script 說的是它是一個可以執行的程式檔，CLI 說的是人怎麼用指令操作它。一支 script 可以跑十個步驟，也可以同時提供 CLI。

**Q2. 想讓報告多顯示一欄，改 `cli.py` 還是 `report_zone.py`？**

改 `report_zone.py`，報告怎麼寫由它決定。使用者一樣打 `tally report --zone sleep`。

**Q3. TheTally 為什麼要從 6 支 script 改成 `tally` 指令？**

讓同事和 AI 助理不用記檔名和順序，也不用讀程式碼，就知道能做什麼、要填什麼，填錯時也知道怎麼改。

---

## 下一步

如果工具也會給 AI 助理用，說明、錯誤訊息和結束代碼還有更多講究。接著讀 [為 Agent 重寫 CLI](./agent-first-cli-design.md)。

---

## 相關文檔

- [TheTally 介紹](../projects/alchemymind/thetally.md)（這篇用來舉例的專案在做什麼）
- [為 Agent 重寫 CLI](./agent-first-cli-design.md)（AI 助理也會用這個工具時，該怎麼設計）
- [Unix/Linux 基礎](./02_unix-linux-basics.md)（終端機的基本操作）

---

## 📝 文檔維護

### 版本歷史

| 版本 | 日期 | 作者 | 變更說明 |
|------|------|------|----------|
| 1.0 | 2026-12-30 | Dustin | 初版建立。用 TheTally 從 6 支 script 改成 `tally` 指令的過程，說明 script 與 CLI 的差別。 |

---

**文檔結束**
