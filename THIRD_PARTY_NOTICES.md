# 第三方元件授權聲明

MarkForge 隨附或編譯進以下第三方元件，各元件的著作權屬於其原作者，依各自授權條款使用。

## 內嵌的前端資源

| 元件 | 版本 | 授權 | 來源 |
|------|------|------|------|
| CodeMirror 6（@codemirror/*、@lezer/*） | 6.x | MIT | <https://codemirror.net/> |
| Mermaid | 11.17 | MIT | <https://mermaid.js.org/> |
| highlight.js | 11.9 | BSD-3-Clause | <https://highlightjs.org/> |

## 圖示

工具列、彈出選單與原生選單的彩色圖示（`crates/core/icons/*.svg`）、Atlas 的程式圖示與介面線條圖示為 MarkForge 自行繪製，隨本專案以相同條款發布，未使用第三方圖示集。

## 建置工具（不會編譯進執行檔）

| crate | 授權 | 用途 |
|-------|------|------|
| resvg | Apache-2.0 OR MIT | Editor 建置時把 SVG 圖示轉成各 DPI 尺寸的選單 PNG；Atlas 建置時產生多尺寸 .ico |

## Rust crate（編譯進執行檔）

| crate | 授權 |
|-------|------|
| comrak | BSD-2-Clause |
| scraper、ego-tree | ISC |
| calamine | MIT |
| encoding_rs | (Apache-2.0 OR MIT) AND BSD-3-Clause |
| tao | Apache-2.0 |
| wry | Apache-2.0 OR MIT |
| muda | Apache-2.0 OR MIT |
| rfd | MIT |
| webview2-com | MIT |
| windows、windows-core | MIT OR Apache-2.0 |
| notify | CC0-1.0 |
| image、png | MIT OR Apache-2.0 |
| serde、serde_json、regex、base64、chrono、unicode-width | MIT OR Apache-2.0 |
| raw-window-handle | MIT OR Apache-2.0 OR Zlib |
| pdf-extract、lopdf、adobe-cmap-parser、type1-encoding-parser（Atlas 的 PDF 文字抽取） | MIT |
| cff-parser、postscript、euclid | MIT OR Apache-2.0 |
| zip、quick-xml（Atlas 的 Word 解析） | MIT |
| aho-corasick、memchr、walkdir | Unlicense OR MIT |
| unicode-normalization | (MIT OR Apache-2.0) AND Unicode-3.0 |
| postcard | MIT OR Apache-2.0 |

完整的相依清單（含間接相依）可用 `cargo tree` 檢視；各 crate 的授權全文隨其原始碼發布於 <https://crates.io/>。

## 執行階段相依

- Microsoft Edge WebView2 Runtime：由 Microsoft 依其授權條款散布，不隨本安裝程式附帶。
