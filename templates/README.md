# IG 輪播模板目錄

> 本目錄放輪播母版、AI 交接模板與特殊題材模板。

---

## 正式使用

| 檔案 | 用途 |
|---|---|
| `ig-carousel-master-template-browser-v4.0.html` | 目前正式母版。支援身心靈 / 保險主題切換、實底 / 毛玻璃模式切換，並內建配方導航。 |
| `template-v4.css` | v4.0 樣式表。`ig-carousel-master-template-browser-v4.0.html` 會直接引用這份 CSS。 |
| `ig-carousel-ai-handoff-template.md` | 新輪播交接給 AI 時使用。 |
| `ig-carousel-gcard-memory.md` | 大卡版命名與記憶規則。 |
| `gemini-carousel-production-workflow.md` | 定稿型 workflow 範例。 |

---

## 歷史或特殊模板

| 檔案 | 狀態 |
|---|---|
| `_legacy/ig-carousel-master-template-browser.html` | Legacy，舊瀏覽器母版。 |
| `_legacy/ig-carousel-master-template.html` | Legacy / Compact，舊母版或精簡母版。 |
| `ig-carousel-mr-three-insurance-template.html` | Specialized，保險（Mr. Three）專用母版。 |
| `ig-carousel-scene-template-spiritual.html` | Specialized，身心靈場景版專用母版。 |
| `ig-carousel-template-gcard-example.html` | Example，大卡版範例模板。 |
| `ig-carousel-template-mountain-overlay-example.html` | Example，場景版範例模板。 |

---

## 使用原則

- 新專案：優先使用 `ig-carousel-master-template-browser-v4.0.html`。
- 若把 v4.0 複製到專案資料夾，必須同步處理 `template-v4.css`：
  - 一起複製到同資料夾，或
  - 把 `<link rel="stylesheet" href="./template-v4.css">` 改成正確共享路徑。
- 舊檔：已集中到 `_legacy/`，保留但不作新專案入口。
- 若之後要清理更多舊檔，先確認引用，再搬進 `_legacy/`。
