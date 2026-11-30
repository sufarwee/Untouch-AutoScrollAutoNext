<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · **🇭🇰 繁體中文（香港）** · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**喺瀏覽器免手閱讀：漫畫、網上漫畫、網誌、動態消息同網頁文件。**

**作者:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ 功能
- **漫畫模式**：連續捲動，自動搵到「下一話」按鈕並前往下一話。
- **閱讀模式**：適用於網誌、新聞及 AI 聊天頁面。捲到底便停止，不會跳頁，亦不會讀取或傳送你的內容。
- 閱讀期間可隨時調整捲動速度。
- **MiniTool**：顯示於網頁上的小型控制列。
- 可縮放漫畫圖片闊度。
- 擴充功能介面支援 13 種語言。

🌟 正式支援 WEBTOON（`webtoons.com`）及 MANGA Plus（`mangaplus.shueisha.co.jp`），電腦及手機均可使用。

> ⚠️ **只支援直向捲動的閱讀頁面。** 不支援翻頁、橫向或仿書本閱讀模式。如網站可切換為直向閱讀，請先切換再開始播放。

## 🧪 已測試網站
測試日期：2026年11月30日。以桌面版無介面（headless）Chrome 及用戶腳本版本測試，並非已安裝的擴充功能。需要登入或購買的章節未有測試。另外亦已測試：up-manga、go-mangax、niceoppai

| 網站 | 自動捲動 | 自動下一話 |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ 找到下一話按鈕，但未能確認成功跳轉 |
| creative-comic.tw | ✅ | ❔ 找到下一話按鈕，但未能確認成功跳轉 |
| tapas.io | ✅ | ➖ 頁面會自動加長，未能確認章節切換 |
| webcomicsapp.com | ✅ | ➖ 頁面會自動加長，未能確認章節切換 |
| remanga.org | ✅ | ❌ 停在 End of Series |
| mangalib.me | ✅ | ❌ 未能前往下一話 |

**暫不支援（翻頁／橫向閱讀器）：** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**未測試**（設有年齡驗證，或未進入閱讀頁面）： kmanga.kodansha.com, bookwalker.com.tw

*本項目與 WEBTOON 及集英社並無合作關係，亦未獲其認可。網站改版後或需更新擴充功能。*

## 📥 安裝
在 GitHub 按 **Code → Download ZIP**，然後解壓縮。

- **Chrome / Edge / Brave / Opera / Vivaldi**：開啟 `chrome://extensions`（Edge 為 `edge://extensions`）→ 啟用 **Developer mode** → **Load unpacked** → 選擇 `chrome/` 或 `edge/` 資料夾。
- **Firefox** 140 或以上：`about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json`（暫時安裝，重新啟動後需再次載入）。
- **iPhone / iPad（建議）**：在 Orion 瀏覽器由檔案安裝（毋須解壓縮）: [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad（Safari）**：使用 Userscripts App 載入腳本: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**：Mises Browser → Extensions → Developer mode → 由 zip 檔案安裝: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **書籤小程式**（毋須安裝）：複製此檔案內的程式碼 [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ 快捷鍵
| | |
|---|---|
| `Space` / `Alt + S` | 開始／暫停 |
| `Shift + ↑` / `Shift + ↓` | 速度增減 20 px/s |
| `Alt + H` | 顯示／隱藏 MiniTool |
| `Esc` | 停止 |

## ☕ 支持項目
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 授權條款
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
