---
title: "啟發式學習（Heuristic Learning）：讓 AI 改程式，而不是訓練神經網路"
type: reference
status: active
created: 2026-12-31
updated: 2026-12-31
version: "1.0"
project: LearningMap
author: maple
tags:
  - heuristic-learning
  - coding-agent
  - computer-vision
  - image-generation
  - ocr
  - reading-list
audience:
  - all
related:
  - general/agent-work-forms.md
  - general/paradigm-shift-task-to-wish.md
  - general/ai-data-terminology.md
summary: |
  資料蒐集。翁家翌（Jiayi Weng）提出的啟發式學習（Heuristic Learning，HL）：不訓練神經網路，讓 coding agent
  看結果、反覆改程式。整理 2026-12-24 的續作〈Beating Neural Nets with Code〉、之後一週出現的影像類專案
  （圖片生成、分類、OCR、表格、人臉定位），以及目前看得到的質疑。數字都是作者自己報的，截至 2026-12-31。
---

# 啟發式學習（Heuristic Learning）：讓 AI 改程式，而不是訓練神經網路

---

## 📋 文檔目的

這是一份**資料蒐集**，整理 2026 年 12 月關於啟發式學習的文章、影像相關專案和討論，讓想了解的人知道從哪裡開始看。

讀完可以回答三個問題：

- 啟發式學習是什麼，和訓練神經網路差在哪
- 有哪些影像類的專案，做到什麼程度
- 目前有哪些限制和質疑

> **使用前注意**：成績都是作者自己報的，除非另外註明有人複查。我們只讀了文章、論文摘要和 README，**沒有執行任何程式**。多數專案才公開幾天，數字以 2026-12-31 看到的為準，之後可能改變。

---

## 1. 啟發式學習是什麼？

**一句話**：把「學到的東西」寫進程式碼，每次學習就是 AI 改一次程式。

| | 訓練神經網路 | 啟發式學習（HL） |
|---|---|---|
| 每次更新改什麼 | 模型的權重 | 程式碼本身 |
| 靠什麼更新 | 梯度下降 | coding agent 看結果、找問題、改寫 |
| 做完之後 | 執行模型 | 執行程式，不必再呼叫 AI |

```mermaid
graph LR
    P[目前的程式] -->|執行| R[成績與失敗案例]
    R -->|agent 分析| E[修改程式]
    E -->|重新測試| K{有沒有變好}
    K -->|有，留下| P
    K -->|沒有，放棄這次修改| P

    style E fill:#fff3e0
    style K fill:#e3f2fd
```

原文舉的例子是打磚塊遊戲。第一版讓擋板追著球跑，結果追不上反彈的球；改成先算落點、提前過去等。接球的方法是「策略」，這樣一輪一輪改的過程就是 HL。

### 容易誤會的一點

**「不用神經網路」不等於「沒有訓練、沒有參數」。** 下一節的 ImageNet 分類器，推理程式只有 237 行，但另外帶著約 62 MiB 的參數，是從約 128 萬張訓練圖算出來的。它用的是統計方法，不是人手寫的規則。

---

## 2. 翁家翌的兩篇文章

| 時間 | 文章 | 重點 |
|---|---|---|
| 2026-05 | [Learning Beyond Gradients](https://trinkle23897.github.io/learning-beyond-gradients/) | 提出 HL，用在 Atari 遊戲和機器人控制。當時認為 ImageNet 這種影像分類做不到 |
| 2026-12-24 | [Beating Neural Nets with Code](https://trinkle23897.github.io/beating-neural-nets/)（中英雙語，[程式與數據](https://github.com/Trinkle23897/beating-neural-nets)） | 用更新的模型重試，做出 ImageNet 分類器 |

### 12 月續作的影像結果

ImageNet 是一個把照片分成 1,000 類的標準測驗。Top-1 是第一個答案就答對的比例。

| 方法 | Top-1 | Top-5 |
|---|---:|---:|
| AlexNet（TorchVision 版） | 56.5% | 79.1% |
| **HL（GPT-6.3 Astra 寫的程式）** | **66.0%** | **83.9%** |
| ResNet-18（TorchVision 版） | 69.8% | 89.1% |

- **做法**：把照片縮放成 9 個尺寸，統計各圖塊和 992 種常見圖案的差異（Fisher Vector），再用 ridge regression 分類。這兩項都是既有的統計方法，2012 年 ImageNet 比賽的第二名也用 Fisher Vector。
- **換到其他任務就輸了**：同一套做法在四項影像任務都不如從零訓練的 CNN。

| 任務 | HL | CNN |
|---|---:|---:|
| 服飾分類（Fashion-MNIST，越高越好） | 93.61% | 94.77% |
| 看一個範例認字（Omniglot，越高越好） | 90.00% | 93.25% |
| 街景分割（CamVid mIoU，越高越好） | 45.1 | 55.2 |
| 深度估計（NYU Depth V2 誤差，公尺，越低越好） | 0.83 | 0.71 |

文章另外有 Atari、MuJoCo、圍棋和機器手轉筆的實驗。作者更大的主張是：神經網路可能只是通往 AGI 的中間階段，AI 最後會回到程式碼。這是**個人觀點和預測**，不是實驗結論；文末也聲明不代表所屬公司立場。

---

## 3. 影像相關的專案

以下專案的 README 都提到翁家翌的文章；唯一例外是 heuristic-code-field，它做法相近，但沒有寫明受誰啟發。

### 3.1 圖片生成

| 專案 | 做什麼 | 作者報告的結果 |
|---|---|---|
| [beating-neural-nets-in-generation](https://github.com/a-little-hoof/beating-neural-nets-in-generation)（[部落格](https://nicholas0228.github.io/blog/coding-agents/)） | 存 9,000 張「平均圖」，隨機挑一張，彎曲、改光線和顏色、補細節，得到新圖 | CIFAR-10（32×32 小圖）FID 17.23。一個 CPU 核心約 0.03 秒一張 |

FID 衡量生成圖和真實圖的差距，**越低越好**。同一份測試裡，真實圖片是 10.25，擴散模型 EDM 是 10.83、DDPM（DDIM 100 步）是 14.47、DDPM（100 步）是 19.11。所以它贏過其中一種 DDPM 設定，但離較好的擴散模型還有距離。作者也說明這是用 5,000 張算的 FID，不能和論文常見的 50,000 張版本直接比；生成的圖也比沒看過的真實圖片更接近訓練圖一些。

### 3.2 圖片分類

| 專案 | 做什麼 | 作者報告的結果 |
|---|---|---|
| [heuristic-learning-imagenet](https://github.com/shentonyan/heuristic-learning-imagenet) | 獨立複現 ImageNet 結果，再加強 | 複現得到 65.98%，和原文相符。放寬模型大小等限制後 68.25%，仍低於 ResNet-18 |
| [few-shot-imagenet](https://github.com/dangxingyu/few-shot-imagenet) | 每類只給 5～50 張圖 | 每類 5 張時 22.8%，ResNet-18 是 14.8%。每類 50 張時 50.6%，被 ResNet-34 的 51.3% 反超 |
| [InkMatch](https://github.com/ArtificialZeng/InkMatch) | 看一個範例認新字 | 原本的 400 題 97%；換成沒用過的字，降到約 89% |

### 3.3 文件、OCR 與人臉

| 專案 | 做什麼 | 作者報告的結果 |
|---|---|---|
| [ocr-without-neural-nets](https://github.com/YesianRohn/ocr-without-neural-nets)（[論文](https://arxiv.org/abs/2612.47867)、[線上試用](https://huggingface.co/spaces/Yesianrohn/ocr-without-neural-nets)） | 找出文字並辨識，核心 797 行 Python | 35 項中 16 項贏 Tesseract，但總分較低（20.63 比 23.50） |
| [table-extract-hl](https://github.com/Saidgurbuz/table-extract-hl) | 從表格圖片還原列、欄和合併格，不讀文字 | 程式約 16 KB，含 255 棵小決策樹 |
| [tiny-face-landmarks](https://github.com/XiaobenLi00/tiny-face-landmarks) | 標出人臉 68 個定位點 | 4 KB，誤差 7.26%；2013 年的 SDM 是 7.50% |

### 3.4 3D 與影片

| 專案 | 做什麼 | 作者報告的結果 |
|---|---|---|
| [heuristic-code-field](https://github.com/henry123-boy/heuristic-code-field) | 用一小段程式表示一個 3D 場景 | 496 bytes 到約 30 KB，共九個版本 |
| [heuristic-learning（南京大學）](https://github.com/giogio444/heuristic-learning)（[論文](https://arxiv.org/abs/2612.48653)） | 相機運動估計、多目標追蹤，另有兩項機器人任務 | 相機運動：在 17 支室內影片上，平均誤差比 WildPose 低 34% |

---

## 4. 質疑與限制

| 質疑 | 依據 |
|---|---|
| **換一批新照片，掉分略多** | 有[報導](https://wpnews.pro/news/an-ai-wrote-an-image-sorter-with-no-neural-net-we-recounted-60000-of-its-answers)重數了公開的答案，確認 66.0% 無誤。但在較新的一萬張照片上只有 52.1%，掉 13.9 分；ResNet-18 掉 12.6 分 |
| **看紋理多於看形狀** | [cat-or-elephant](https://github.com/ChannelMinusOne/cat-or-elephant) 給它「大象皮的貓」這類圖。在認出形狀或紋理的圖裡，它有 85% 是照紋理回答，ResNet-50 是 77% |
| **改好一批，也弄壞一批** | [一篇分析](https://github.com/Quriosity-agent/articles/blob/main/2026-12-29/2026-12-29-heuristic-learning-code-as-model-en.md)比對原文的 CIFAR-100 分類器：一次改版修好 1,216 張，也讓 656 張原本對的變錯。版本控制看得出程式改了哪裡，看不出行為變了哪裡 |
| **環境改變時各有輸贏** | [hl-policy-audit](https://github.com/EZfan/hl-policy-audit) 測機器人控制：改變重量、摩擦力或加入雜訊後，程式和神經網路各在不同情況較好 |
| **成本沒有交代** | 上述報導指出，原文沒有說明用 AI 寫出這些程式花了多少錢 |

---

## 5. 和我們的工作有什麼關係？

以下是整理時的想法，**還沒有驗證，也不是決定**。

- **「AI 寫程式，程式做事」適合答案穩定、量很大的工作**：寫好之後每筆不必再花 AI 費用。這和 [Lapidary](../projects/alchemymind/lapidary.md) 用對照表、不逐筆呼叫 AI 的理由相近。
- **OCR 和表格還原最接近我們的需求**：[Factum](../projects/alchemymind/factum.md) 要從標籤圖讀出成分表。不過 OCR 專案的總分還不如 Tesseract，目前適合參考做法，不適合直接換上。
- **最值得借用的是測試方法**：每次改規則，除了看總分，也要列出「原本對、現在錯」的項目，並保留一份平常不看的測試資料。

---

## 6. 建議閱讀順序

1. **只有十分鐘**：看[原文](https://trinkle23897.github.io/beating-neural-nets/)的 ImageNet 一節，再看本文第 4 節。
2. **想看圖片生成**：看 [Coding Agents Are Capable Generative Models](https://nicholas0228.github.io/blog/coding-agents/)。
3. **想看中文報導**：[量子位](https://www.qbitai.com/2026/12/519778.html)（12-27）、[雷峰網](https://www.163.com/dy/article/LFE6CDN305118HA4.html)（12-30），兩篇都有提到輸給 CNN 的部分。
4. **想持續追蹤**：[Sonder4 的索引](https://github.com/Sonder4/Awesome-Heuristic-Learning)分類較細，也收了 X 討論串；[LV-Robotics-Lab 的索引](https://github.com/LV-Robotics-Lab/awesome-heuristic-learning)有可以在瀏覽器操作的示範。

### 這次沒查到的

- X 的貼文無法讀取內容，只透過索引知道有哪些討論串。
- 沒有搜到知乎、Reddit 或 Hacker News 的討論串，所以社群意見這部分不完整。

---

## 相關文檔

- [與 Agent 協作的形態](./agent-work-forms.md)——HL 屬於其中的自主 loop，停止條件和驗收方式是關鍵。
- [範式轉移：從描述任務到許願](./paradigm-shift-task-to-wish.md)——人的工作從寫步驟，移到定目標和驗收。
- [AI 資料術語](./ai-data-terminology.md)——Infer 與 Derive 的差別。

---

## 📝 文檔維護

### 版本歷史

| 版本 | 日期 | 作者 | 變更說明 |
|------|------|------|----------|
| 1.0 | 2026-12-31 | maple | 初版。整理 2026 年 12 月的文章、影像類專案與質疑 |

---

**文檔結束**
