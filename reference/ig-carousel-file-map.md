# IG 輪播檔案地圖

> 最後更新：2026-05-13
> 用途：這份文件是 IG 輪播製作系統的入口索引。之後不知道要看哪個檔案時，先看這份。

---

## 一句話結論

之後製作 IG 輪播，正式優先參考：

1. `../templates/ig-carousel-master-template-browser-v4.0.html`
2. `../templates/ig-carousel-ai-handoff-template.md`
3. `carousel-production-workflow.md`
4. `carousel-design-system.md`
5. `carousel-layout-recipes.md`
6. `carousel-visual-direction.md`

這份 starter kit 不依賴任何個人本機絕對路徑。

---

## 01｜正式母版與交接檔

| 檔案 | 狀態 | 用途 |
|---|---|---|
| `templates/ig-carousel-master-template-browser-v4.0.html` | 正式母版 | 目前做新輪播的基礎 HTML。支援身心靈 / 保險主題切換、實底 / 毛玻璃模式切換，並內建配方導航。 |
| `templates/template-v4.css` | 正式樣式依賴 | v4.0 母版使用的外部 CSS。複製母版到專案時要一併帶走或改成共享路徑。 |
| `templates/ig-carousel-ai-handoff-template.md` | 正式交接模板 | 把新輪播需求交給 Codex、Gemini 或其他 AI 時使用。 |
| `templates/ig-carousel-gcard-memory.md` | 大卡命名記憶 | 定義大卡01、大卡02 等命名規則。 |
| `templates/gemini-carousel-production-workflow.md` | 範例 workflow | 給 Gemini 或其他 AI 參考的製作流程範例。 |

---

## 02｜設計規格文件

| 檔案 | 用途 |
|---|---|
| `reference/carousel-design-system.md` | 字級、字重、色票、線條、標籤、模組、特效總入口。 |
| `reference/carousel-layout-recipes.md` | 每一頁要用什麼版型，例如封面、情境、對照、金句、收尾。 |
| `reference/carousel-visual-direction.md` | 佛法觀照系 10 組配色與氣質分支。 |
| `reference/carousel-production-workflow.md` | 從文案、Slide Brief、套版到輸出的 SOP。 |
| `reference/carousel-premium-templates.md` | 高級感技法庫，收錄可重複使用的視覺效果。 |

---

## 03｜模板檔狀態

| 檔案 | 建議狀態 | 說明 |
|---|---|---|
| `ig-carousel-master-template-browser-v4.0.html` | Active | 正式優先使用。 |
| `template-v4.css` | Active dependency | v4.0 必要樣式依賴。 |
| `_legacy/ig-carousel-master-template-browser.html` | Legacy | 舊瀏覽器母版，保留作歷史版本，不建議新專案使用。 |
| `_legacy/ig-carousel-master-template.html` | Legacy / Compact | 較小的母版版本，保留作歷史參考。 |
| `ig-carousel-mr-three-insurance-template.html` | Specialized | 保險（Mr. Three）專用母版。 |
| `ig-carousel-scene-template-spiritual.html` | Specialized | 身心靈場景版專用母版。 |

原則：

- 新專案一律從 v4.0 複製。
- 舊版母版已集中到 `templates/_legacy/`，不要刪，避免舊對話或舊專案失去歷史參考。
- 如果未來要移動更多舊檔，先確認引用，再放進對應 `_legacy/`。

---

## 04｜專案區與輸出區

| 位置 | 用途 |
|---|---|
| `examples/` | 真實專案範例，可直接觀察 workflow 與完成版 HTML。 |
| `assets/common/` | 共用背景圖、圖像素材、可重複使用資源。 |
| `templates/_legacy/` | 舊模板區，保留作歷史參考，不是目前正式入口。 |

---

## 05｜新專案標準流程

每次做新 IG 輪播時：

0. 若使用者還沒講清楚是既有專案還是新專案，先做啟動問答分流。
1. 先用 `ig-carousel-ai-handoff-template.md` 建立本次 workflow。
2. 建立同名專案資料夾。
3. 複製 `templates/ig-carousel-master-template-browser-v4.0.html` 到該資料夾。
4. 同步複製 `templates/template-v4.css`，或修正 CSS 連結。
4. 將複製後的 HTML 改成專案同名。
5. 文案定稿後才進入排版，不讓 AI 自行重寫文案。
6. 完成後自行建立 `output/[日期或專案名]/` 存放輸出 PNG。

---

## 06｜命名規則

建議新專案固定：

```text
projects/[project-name]/
  [project-name].md
  [project-name].html
  assets/              # 若有專屬素材才建立

output/[YYYY-MM-DD-project-name]/
  slide-01.png
  slide-02.png
```

避免：

- `final.html`
- `new.html`
- `test.html`
- 把正式檔留在 Desktop/Codex
- 專案 HTML 放在 `projects/` 根目錄但沒有同名資料夾

---

## 07｜目前建議清理但先不自動搬動

以下屬於「可整理候選」，但搬動前要先確認，避免舊引用斷掉：

- `templates/_legacy/` 以外的舊模板散檔
- 深度綁定個人工作流的歷史筆記
- 根目錄下的測試 HTML

舊母版已移入 `templates/_legacy/`。這份 starter kit 已經是可交付的精簡版本。
