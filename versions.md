# 版本說明 (Versions)

MarkForge Markdown 工具組的版本歷程，最新版本在最前。格式參考 [Keep a Changelog](https://keepachangelog.com/zh-TW/1.1.0/)，
版本依 [語義化版本](https://semver.org/lang/zh-TW/) 命名：`主版號.次版號.修訂號`。

- v2 起為 Rust 版（本資料夾）；v1.x 為 C#／.NET 8 版，完整歷程見 <https://github.com/zon1002/MarkForge> 的 `versions.md`
- 以 Git 管理，每個版本都有對應的標籤（`git tag`）；開發過程依階段提交（`Phase 1`～`Phase 8`）

| 版本 | 日期 | 重點 |
|------|------|------|
| [v2.1.0](#v210--2026-12-06) | 2026-12-06 | 新增 MarkForge Atlas 知識圖鑑：多知識庫全文搜尋、直接定位、自動分類 |
| [v2.0.0](#v200--2026-10-19) | 2026-10-19 | 以 Rust 全面改寫，功能對等 v1.7.0，不再需要 .NET |
| v1.7.0 | 2026-09-24 | 檔案總管預覽窗格直接顯示 .md（C# 版） |
| v1.6.0 | 2026-09-24 | 預設深色、圖片／表格／Mermaid 拖入、Word／ODF 貼上轉 Markdown（C# 版） |
| v1.0.0～v1.5.1 | 2026-08 | 首次發布、同步捲動、預覽寬度等（C# 版） |

---

## [v2.1.0] — 2026-12-06

新增第五支程式 **MarkForge Atlas 知識圖鑑**（`MarkForgeAtlas.exe`）：統一管理多個知識庫裡的 Markdown、PDF 與 Word 文件。
原始碼獨立維護、不在本 repo（只發布執行檔）；只借用 `markforge-core` 的 Markdown 渲染與離線資源，不與 Editor／Viewer 共用程式碼。

### 新增

- **知識庫管理**：建立多個知識庫，每個知識庫加入數個資料夾（含子資料夾）；可改名、移除資料夾、刪除知識庫（只移除索引，不會刪除任何檔案）。
- **全文索引**：掃描 `.md`、`.pdf`（逐頁文字層）、`.docx`；以檔案大小＋修改時間增量更新，資料夾有變動時靜置 2 秒後自動重新索引；略過 `.git`、`.obsidian` 等隱藏資料夾與 Office 暫存檔。索引存於 `%LOCALAPPDATA%\MarkForge\Atlas\index.bin`，下次開啟直接載入。
- **搜尋**：正規化後的子字串比對——中文不需斷詞，詞中任意片段都搜得到；英文不分大小寫、全形半形相同；PDF 字型對應到康熙部首的字（「⼿」→「手」）與被版面折行切開的中文也搜得到。多關鍵字（空白分隔，全部都要出現）、`"整句"`；標題命中優先排序；依檔案類型、知識分類、知識庫篩選。5,000 份文件（65 MB 文字）單次搜尋約 2～6 毫秒。
- **直接定位**：搜尋結果列出每份文件的命中片段與位置（Markdown 第幾行、PDF 第幾頁、Word 第幾段）；點選後在程式內開啟並捲到該處、標示所有關鍵字。Markdown 沿用共用核心的渲染（程式碼上色、Mermaid、相對路徑圖片），Word 轉成 HTML（標題、清單、表格、粗斜體、超連結、內嵌圖片，支援中文版 Word 的在地化樣式 ID），PDF 交給 WebView2 內建檢視器跳頁。`F3`／`Shift+F3` 切換命中、側邊列出本文所有命中；`Esc` 回到搜尋結果（捲動位置不變）。文件中指向其他文件的相對連結直接在 Atlas 內開啟。
- **自動分類**：依標題、檔名與內文的關鍵字規則（Aho-Corasick 一次掃描）分成 13 種知識類型，總覽頁以分類卡片呈現，與知識庫名稱或資料夾無關；命中太少歸為「其他」。規則存於 `%APPDATA%\MarkForge\atlas-categories.json`，可在程式內新增、編輯、還原預設。
- **其他**：深色／淺色主題、以預設程式開啟、在檔案總管中顯示、`Ctrl+K` 搜尋、鍵盤上下選擇結果；`MARKFORGE_ATLAS_HOME` 可把設定與索引改放到指定資料夾；設定檔損毀時先備份成 `.json.bak`，不會被預設值覆蓋。
- **安全**：文件檢視頁套用 Content-Security-Policy，Markdown 內嵌的 `<script>`、`onclick=` 不會執行；文件資料夾內的檔案以沙箱提供、不可跳出該資料夾。
- **安裝程式**：加入 `MarkForgeAtlas.exe` 與開始功能表／桌面捷徑；Atlas 執行中時提示先關閉。`publish.ps1` 在 `crates/atlas` 存在時才建置打包 Atlas，沒有時照常打包其餘元件。

### 測試

- Atlas 40 個單元測試（隨其原始碼維護）：正規化與位置換算、查詢解析、片段標示、Markdown 標題、PDF 文字整理、Word 解析、增量掃描、索引存讀、搜尋排序與篩選、分類規則、資料夾監看過濾、檢視頁 CSP 與路徑限制。
- 以實際程式、兩個範例知識庫（Markdown、Edge 列印的中文 PDF、Word 檔）走過完整流程：索引、分類、搜尋、開啟並定位（三種格式）、上一個／下一個命中、文件內連結、返回、知識庫新增／刪除、規則還原與重新分類、資料夾變動自動重新索引、淺色主題。

---

## [v2.0.0] — 2026-10-19

以 Rust 重寫整個工具組，功能與 v1.7.0 對等。安裝程式沿用相同的 AppId，直接覆蓋升級 v1.x。

### 重大變更

- **不再需要 .NET 8 Desktop Runtime**：只需要 Microsoft Edge WebView2 Runtime（Windows 11 已內建；安裝程式偵測不到時可自動下載）。
- **安裝目錄改為單一資料夾**：`MarkForgeEditor.exe`、`MarkForgeViewer.exe`、`MarkForgePreviewHost.exe`、`MarkForgePreview.dll` 放在 `{app}` 下。
- **直接取代舊版**：安裝前先以舊版（含 v1.7.0）自己的解除安裝程式靜默移除，再刪除舊安裝資料夾內剩下的所有檔案，然後只寫入 Rust 版的檔案；解除安裝記錄一律重新建立（`UninstallLogMode=overwrite`），日後解除安裝可完整移除，不殘留 v1 的檔案或登錄。Editor／Viewer 執行中時會提示先關閉，避免遺失未存檔內容。
- **預覽處理常式改為純 Rust COM**（新 CLSID `{57C7730F-A427-425D-92B1-CE2797C1C9CA}`）；升級時移除 v1.7.0 C++ 處理常式（`{05E77F8A-…}`）的登錄。
- **設定檔**：Editor 設定存於 `%APPDATA%\MarkForge\editor.json`、Viewer 存於 `viewer.json`；v1.x 的設定不會自動移轉。

### 架構

| 元件 | 技術 |
|------|------|
| `markforge-core` | comrak（GFM、表格、工作清單、註腳、提示區塊 `> [!NOTE]`、emoji 短碼、CJK 強調）、HTML 範本、離線資源（highlight.js、Mermaid）、貼上／拖入轉換、附件管理 |
| `markforge-shell` | Editor／Viewer 共用：WebView2 拖入檔案路徑、PrintToPdf、字型列舉、外部連結、診斷記錄 |
| Editor | tao 視窗 + muda 原生選單（深色）+ wry（WebView2）；前端 CodeMirror 6 離線打包 |
| Viewer | 同上，唯讀；notify 監看檔案、200ms 去抖動自動重新載入 |
| 預覽窗格 | `MarkForgePreview.dll`（windows-rs `#[implement]` 的 IPreviewHandler）+ `MarkForgePreviewHost.exe`（純 Win32 子視窗 + WebView2，嚴格 CSP） |

### 功能（對等 v1.7.0）

- **編輯器**：CodeMirror 6 語法上色、搜尋取代、格式工具列與快捷鍵（粗體、斜體、標題、清單、程式碼、連結、表格…），編輯／預覽雙向同步捲動，顯示／隱藏窗格，預覽寬度（含自訂），字型與字級，深色／淺色主題（預設深色）。
- **貼上轉換**：直接讀取 Win32 剪貼簿——Word／LibreOffice／Google 文件的 HTML 依字級與標題樣式轉成 `#`～`######`、粗斜體、清單、表格；Excel／LibreOffice Calc 儲存格轉 Markdown 表格（中英文混排對齊）；截圖（PNG／DIB）存成圖片附件；複製的檔案依類型插入。
- **拖入**：圖片 → `![]()`；`.csv`／`.tsv`／`.xlsx`／`.xls`／`.ods` → 表格（CSV 自動判斷 UTF-8／Big5 等編碼與分隔符號）；`.mmd`／`.mermaid` → Mermaid 程式碼區塊；`.md` → 開啟。插入位置為放開滑鼠的位置。
- **附件**：未存檔前圖片暫存於 `%LOCALAPPDATA%\MarkForge`，存檔時複製到 `.md` 所在資料夾並改寫為相對路徑。
- **匯出**：HTML（資源內嵌，可獨立開啟）、PDF（以淺色版面列印，避免深色背景遺失後文字看不見）。
- **Viewer**：唯讀顯示、自動重新載入且保留捲動位置、匯出 PDF、深淺色切換。
- **檔案總管預覽窗格**：`.md`／`.markdown` 直接顯示渲染結果（表格、程式碼上色、Mermaid、相對路徑圖片），配色跟隨 Windows 應用程式模式；不連網、腳本與事件屬性被 CSP 阻擋，連結交給預設瀏覽器開啟；超過 8 MB 只顯示提示。

### 改善

- **彩色圖示**：工具列按鈕、彈出選單（右鍵、下拉）與原生選單列的項目都改用 MarkForge 自行繪製的彩色圖示（`crates/core/icons/*.svg`，41 個），深色／淺色主題都清楚可辨，取代原本只有白色或黑色線條的單色圖示；原生選單依視窗 DPI 使用對應尺寸（16～48px），搬到不同縮放比例的螢幕時自動更新，不會模糊。Editor 與 Viewer 共用同一組圖示（由 `markforge-core` 的 build.rs 產生 `color-icons.js`）。
- **下拉選單跟著主題變色**：淺色主題時，選單列的下拉選單也改為淺色（原本在 Windows 深色模式下一律是深色）；切換主題立即生效。
- **啟動與體積**：單一原生執行檔，無 .NET 啟動成本；所有網頁資源以 `include_bytes!` 嵌入，透過 `http://markforge.localhost/` 自訂協定提供，不再解壓縮到磁碟。
- **預覽處理常式**：不再需要 C++ 墊片＋.NET 主程式兩段式架構；切換檔案時預覽程式收到 `WM_CLOSE` 即結束，另以計時器偵測父視窗消失，避免殘留程序。
- **原生選單可用鍵盤操作**：WebView2 取得焦點時，`Alt+F/E/I/V/H` 與 `F10` 仍可開啟選單。
- **測試**：`markforge-core` 31 個單元測試＋4 個以真實 Word／LibreOffice／Excel 剪貼簿內容產生的整合測試樣本（`tools/fixtures/make_fixtures.ps1`）。
- **診斷**：設定 `MARKFORGE_DEBUG_LOG=檔案路徑` 可記錄 IPC、貼上判斷與前端錯誤。

### 開發階段

| 階段 | 內容 |
|------|------|
| Phase 1 | 工作區骨架、comrak 渲染、HTML 範本與離線資源 |
| Phase 2 | 貼上／拖入轉換器（HTML→Markdown、表格、試算表）與真實樣本 |
| Phase 3 | 附件管理（DocumentAssets） |
| Phase 4 | CodeMirror 6 離線打包 |
| Phase 5 | MarkForge Editor |
| Phase 6 | MarkForge Viewer 與共用的 markforge-shell |
| Phase 7 | 檔案總管預覽窗格（純 Rust 處理常式＋預覽程式） |
| Phase 8 | 發行腳本、安裝程式、文件 |
