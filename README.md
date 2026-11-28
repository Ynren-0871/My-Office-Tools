# 图片型 PDF 水印工具 / Image-PDF Watermark Tool

批量把文档 / 表格 / PDF / 图片转成「图片版 PDF」并烧录平铺水印。纯离线 HTML，双击即用，文件不上传。

Batch-convert documents, spreadsheets, PDFs and images into image-based PDFs with a tiled burnt-in watermark. Single offline HTML file — double-click to use, no uploads.

---

## 快速开始 / Quick Start

把 `图片型PDF水印工具_离线版.html` 拷到任意设备（Windows / macOS / Linux / Android），用浏览器打开即可。无需安装 Python、Office、WPS 或任何依赖；断网可用。

Copy `图片型PDF水印工具_离线版.html` to any device (Windows / macOS / Linux / Android) and open it in a browser. No Python, Office, WPS or dependencies needed. Works offline.

**操作流程 / Workflow**

1. 选文件 / 选文件夹（可拖拽，含子目录）— Select files / folder (drag & drop supported, subdirectories included)
2. 填水印参数，预览自动刷新 — Set watermark options; preview updates automatically
3. 选 DPI，点「开始生成」— Pick DPI, click **Start**
4. 下载 PDF / 打包 ZIP / 存图片 — Download PDF / ZIP / save images

---

## 功能 / Features

- 支持 `doc / docx / xls / xlsx / csv / pdf / jpg / jpeg / png`，多选 + 文件夹递归导入
  Supports `doc / docx / xls / xlsx / csv / pdf / jpg / jpeg / png`; multi-select and recursive folder import
- 逐页栅格化（默认 200 DPI），文字层消失，无法选中 / 复制 / 编辑
  Rasterizes every page (200 DPI default); no text layer, so text cannot be selected, copied or edited
- 水印 45° 斜向平铺烧进像素；文字、字号、间距、透明度、角度、颜色全可调
  Watermark tiled at 45° and burnt into pixels; text, size, spacing, opacity, angle and color are all adjustable
- 文件夹导入保留子目录结构；隐藏文件、Office 临时文件、系统垃圾文件自动过滤
  Folder import preserves subdirectory structure; hidden / temp / system files are auto-skipped
- 打包下载 ZIP，中文文件名不乱码；同名结果自动加 `(2)`，不互相覆盖
  ZIP packaging with correct Chinese filenames; duplicates auto-suffixed `(2)`, never overwritten
- 全程本地运行，文件不上传任何服务器
  Runs entirely locally; files are never uploaded

---

## 保存结果 / Saving Results

| 方式 / Method | 说明 / Description |
|---|---|
| 下载 PDF / Download PDF | 每行单独下载，或点「逐个下载全部」— per-file download, or **Download All** |
| 打包下载 ZIP / Download ZIP | 全部结果打成一个 ZIP，保留子目录 — all results in one ZIP, structure preserved |
| 保存到手机 / Save to phone | 浏览器支持时显示，走系统分享面板 — shown when supported, uses system share sheet |
| 存图片 / Save images | 点结果行「存图片」→ 长按图片存相册 — click **Save Images**, long-press to save to album |

### 下载失败的兜底 / When download fails

国产手机浏览器（UC / QQ / 华为等）在飞行模式下会劫持所有 `<a download>`，自己检查网络后报「当前网络不可用，下载失败」。这是浏览器下载管理器的行为，页面无法绕过任何 URL 方案。

Chinese mobile browsers (UC / QQ / Huawei, etc.) in airplane mode hijack all `<a download>` actions, then check network and show "network unavailable, download failed". This is the browser's download manager — no URL scheme can bypass it.

**解决 / Solution**：点结果行「存图片」→ **长按图片**选「保存到图片 / 相册」。该通道不经下载管理器，飞行模式可用。

Click **Save Images** → **long-press** the image → "Save to Photos / Album". This path bypasses the download manager and works in airplane mode.

> 另：单文件版已验证零外部请求（外部脚本 0 / 外部样式 0 / Service Worker 0），转换全程不联网，无需开启飞行模式也能保证文件不上传。
> The single-file build has zero external requests (0 external scripts / styles / service workers). Conversion never touches the network, so file privacy is guaranteed without airplane mode.

---

## 版本 / Versions

| 文件 / File | 说明 / Note |
|---|---|
| `图片型PDF水印工具_离线版.html` | 当前版本（v1.4）— current |
| `图片型PDF水印工具_离线版_v1.4.html` | 中英双语界面 + 存图片兜底 — bilingual UI + image-save fallback |
| `图片型PDF水印工具_离线版_v1.3.html` | blob 下载 — blob download |
| `图片型PDF水印工具_离线版_v1.2.html` | data URL 下载 — data URL download |
| `图片型PDF水印工具_离线版_v1.1.html` | 文件夹导入 + ZIP — folder import + ZIP |

各版本并存保留，不互相覆盖。All versions are kept side by side, never overwritten.

---

## 已知限制 / Known Limitations

- 网页版不提供 PDF 权限密码（浏览器端 pdf-lib 不支持加密），水印仍是烧进像素的
  No PDF permission password in the web build (browser-side pdf-lib lacks encryption); the watermark is still burnt into pixels
- 不支持老式 `.doc` 二进制格式；`.xls` 由 SheetJS 读取
  Legacy binary `.doc` is unsupported; `.xls` is read via SheetJS
- 个别手机 WebView 渲染大 PDF 可能超时，可先把 PDF 转成图片再导入
  Some mobile WebViews may time out on large PDFs; convert the PDF to images first if needed

---

## 开发者 / Developer

源码在 `pwa/`；所有库、样式、图标均已内联到单文件 HTML，零外部依赖。

Source in `pwa/`; all libraries, styles and icons are inlined into the single HTML file — zero external dependencies.

- 重新生成单文件版 / Rebuild single file: `python build_offline.py`
- 跑 `file://` 验证（静态检查 + 两套离线自检 + 主页面探针 + 端到端导入/生成/下载回读）
  Run `file://` verification (static checks + two offline self-tests + main-page probe + end-to-end import/generate/download round-trip): `python verify_offline_run.py`

> 目标产物 / Target output: `图片型PDF水印工具_离线版.html`，3,755,007 字节，SHA-256 `aad460d09210158ccd2dfb4e03ffc251e0d4af69859ab0f1a423ded8108c3bd5`。界面为中英双语 / The UI is bilingual (Chinese / English).
