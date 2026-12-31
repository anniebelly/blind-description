# 盲描 Blind Description

一件關於心盲症（aphantasia）的實驗媒體作品，2026 年 12 月 21 日完成正式呈現。這個 repo 是完整的作品檔案：動態簡報（從概念、研究、prototype 到正式呈現的紀錄），以及 **[迭代過程](ITERATIONS.md)**。

> 在 1:1 的生活角落裡，參與者在黑暗中憑記憶刮出剛看過的場景，再對照實景，看見自己記得多少。

<img src="img/space-after.jpg" width="100%" alt="正式呈現的場景：搭建完成的生活角落">

<br>

## 現況

| 項目 | 狀態 |
|---|---|
| 作品 | 已完成，2026-12-21 正式呈現（NYCU 應用藝術研究所「實驗媒體藝術與設計」期末） |
| 一頁式介紹 | 往下捲就能看完，手機也能讀：<https://blind-description.vercel.app/about/> |
| 簡報 | 完整版，共 34 頁，線上版：<https://blind-description.vercel.app> |
| 系統 | TouchDesigner：投影機與鏡頭自動對位、雷射筆追蹤、逐物件刮開 |
| 最後更新 | 2026-12-31 |

<br>

## 作品在做什麼

作品起於一位心盲的朋友在聊天時的反問：「所以你腦中有畫面？」

1. 開燈：參與者看一個真實尺度的生活角落
2. 熄燈，黑幕蓋上：場景被遮住
3. 參與者說出記得的物件，用綠光雷射筆在黑幕上刮；說得出名字、而且光掃到的位置，輪廓才會出現
4. 黑幕拉開：刮出的輪廓疊回真實物件上，亮的是記得的，暗的是沒記得的

簡報最後一章「正式呈現」有空間的 before / after、測量與搭建、prototype 影片與現場紀錄。

<br>

## 研究基礎與出處

本作品建立在下列研究之上，特別是 Bainbridge 等人（2021）的畫圖實驗（第一作者現主持芝加哥大學 Brain Bridge Lab）：

- Bainbridge, W. A., Pounder, Z., Eardley, A. F., & Baker, C. I. (2021). Quantifying aphantasia through drawing: Those without visual imagery show deficits in object but not spatial memory. *Cortex, 135*, 159–172. <https://doi.org/10.1016/j.cortex.2020.11.014>
- Zeman, A., Dewar, M., & Della Sala, S. (2015). Lives without imagery – Congenital aphantasia. *Cortex, 73*, 378–380. <https://doi.org/10.1016/j.cortex.2015.05.019>
- Dance, C. J., Ipser, A., & Simner, J. (2022). The prevalence of aphantasia (imagery weakness) in the general population. *Consciousness and Cognition, 97*, 103243. <https://doi.org/10.1016/j.concog.2021.103243>

**沿用的**：「先看一個場景，再憑記憶重現」的作業結構；以物件為單位判斷記得與否。

**我改變的**：照片 → 1:1 實體空間；畫圖 → 說出名稱並用雷射筆刮開；線上評分 → 現場直接對照實景；比較兩組人 → 每位參與者檢視自己。

**聲明**：這是藝術創作上的轉化，不是該研究的重現（replication）或延伸實驗；現場沒有收集或分析資料，結果不構成科學結論。作品與原作者及其實驗室沒有合作或背書關係。

**圖像**：簡報中的三張室內照片與物件標註（`img/kitchen*`、`img/living*`、`img/bedroom*`）取自 Bainbridge 等人公開於 OSF 的資料（<https://osf.io/cahyd>），著作權屬原作者，此處僅為說明與評論而引用。其餘照片與影片為作者拍攝。

<br>

## 怎麼看簡報

打開 <https://blind-description.vercel.app>，或下載這個 repo 後用瀏覽器開 `index.html`（`img` 資料夾要放在一起）。

| 操作 | 按鍵 |
|---|---|
| 下一頁、下一步 | `→`、空白鍵、點畫面右側 |
| 上一頁 | `←`、點畫面左側四分之一 |
| 全螢幕 | `F` |
| 跳到指定頁 | 網址後面加 `#頁碼` |
| 跳到某個主題 | 在封面以外的任一頁點頂端的導覽列 |

<br>

## 想深入了解

| 我想看 | 去這裡 |
|---|---|
| 概念和簡報是怎麼一步步改過來的 | [迭代紀錄](ITERATIONS.md) |
| 目前的設定、流程、器材、未決事項（Markdown、JSON） | [作品規格](project_spec/PROJECT.md) |
| 簡報本體 | [index.html](index.html) |

<br>

## 來源與致謝

- 研究依據：Zeman 等人 2015 年提出 aphantasia 一詞的論文，以及 Bainbridge、Pounder、Eardley、Baker 2021 年用憑記憶畫圖量化心盲的研究。
- `img` 裡的廚房、客廳、臥室三張照片與公開畫作資料來自上述 2021 年研究的公開資料，權利屬於原作者。
- 生活角落的示意圖由作者以 SketchUp 建模，輪廓圖與螢幕錄影出自作者的 TouchDesigner 原型。
