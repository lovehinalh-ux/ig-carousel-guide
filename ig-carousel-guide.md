# 用 Claude Code 製作 IG 輪播圖｜完整流程

> 把這份文件丟給 Claude Code，它會帶你完成所有步驟。

---

## STEP 01｜安裝 Agent Skills

請幫我安裝以下三個 Agent Skills：

```
https://skills.sh/obra/superpowers/brainstorming
https://skills.sh/nextlevelbuilder/ui-ux-pro-max-skill/ui-ux-pro-max
https://skills.sh/anthropics/skills/frontend-design
```

---

## STEP 02｜確認我的品牌設定

在開始製作之前，請先問我以下幾個問題：

1. 這個輪播的主題是什麼？
2. 你的品牌風格偏向哪種感覺？（例如：療癒感、專業感、清新感、神秘感）
3. 你的 IG 帳號 ID 是什麼？
4. 有沒有想用的背景圖？（有的話請提供圖片路徑）

---

## STEP 03｜建立色系

請幫我完成以下色系設定流程：

**第一步：**
「請列出 5 個適合我品牌風格的主視覺色選項，每個附上 HEX 色碼」

**第二步：**
「我選第 X 個，幫我以這個主色延伸出強調色、文字色、背景色，一次輸出 5 個版本的 HTML 色票讓我在瀏覽器比較」

**第三步：**
確認色系後，記錄以下四個顏色：
- 主視覺色（Primary）：
- 強調色（Accent）：
- 基本文字色（Text）：
- 背景色（Background）：

---

## STEP 04｜製作 HTML 輪播圖

請依照以下規格製作 HTML 輪播圖：

### 版面規格
- 尺寸：`405 × 506px`（對應輸出 1080 × 1350）
- 字型：依照我的品牌風格選擇

### 必做項目
- 背景圖一律加遮罩（顏色與透明度依品牌色系決定）
- 先做第 1 張和第 2 張測試版，確認視覺方向後再繼續全部

---

## STEP 05｜預覽確認

請幫我啟動本地預覽伺服器，讓我在瀏覽器確認每一張的視覺效果。

有任何地方看起來不對，直接告訴 Claude 哪裡怪，它會修改後你再重新整理瀏覽器確認。

---

## STEP 06｜截圖輸出

視覺確認沒問題後，請幫我：

「安裝 Playwright 截圖工具，寫一個腳本把所有 HTML 截圖成 1080×1350 的 PNG，輸出到 output 資料夾」

遇到問題直接說：
- 圖片模糊 →「調整 deviceScaleFactor 到清晰為止」
- 版面跑掉 →「修正在 405×506 比例下的跑版問題」
