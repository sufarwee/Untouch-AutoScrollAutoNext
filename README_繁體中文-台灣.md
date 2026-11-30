<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · **🇹🇼 繁體中文（台灣）** · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**在瀏覽器裡免動手閱讀：漫畫、條漫、部落格、動態消息與網頁文件。**

**作者:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ 功能介紹
- **漫畫模式**：連續捲動，自動找到「下一話」按鈕並前往下一話。
- **閱讀模式**：適用於部落格、新聞與 AI 聊天頁面。捲到底就停止，不會換頁，也不會讀取或傳送你的內容。
- 閱讀時可隨時調整捲動速度。
- **MiniTool**：顯示在網頁上的迷你控制列。
- 可縮放漫畫圖片寬度。
- 擴充功能介面支援 13 種語言。

🌟 正式支援 WEBTOON（`webtoons.com`）與 MANGA Plus（`mangaplus.shueisha.co.jp`），電腦和手機都能使用。

> ⚠️ **僅支援直向捲動的閱讀頁面。** 不支援翻頁、橫向或擬真書本閱讀模式。如果網站可以切換成直向閱讀，請先切換再開始播放。

## 🧪 已測試的網站
測試日期：2026年11月30日。使用桌面版無頭模式 Chrome 與使用者腳本版本測試，並非已安裝的擴充功能。需要登入或購買的章節未測試。另外也已測試：up-manga、go-mangax、niceoppai

| 網站 | 自動捲動 | 自動下一話 |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ 找到下一話按鈕，但無法確認是否成功跳轉 |
| creative-comic.tw | ✅ | ❔ 找到下一話按鈕，但無法確認是否成功跳轉 |
| tapas.io | ✅ | ➖ 頁面會自動加長，尚未確認章節切換 |
| webcomicsapp.com | ✅ | ➖ 頁面會自動加長，尚未確認章節切換 |
| remanga.org | ✅ | ❌ 停在 End of Series |
| mangalib.me | ✅ | ❌ 無法前往下一話 |

**尚未支援（翻頁／橫向閱讀器）：** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**未測試**（有年齡驗證，或未進入閱讀頁面）： kmanga.kodansha.com, bookwalker.com.tw

*本專案與 WEBTOON、集英社沒有合作關係，亦未獲其認可。網站改版後可能需要更新擴充功能。*

## 📥 安裝
在 GitHub 點選 **Code → Download ZIP**，再解壓縮。

- **Chrome / Edge / Brave / Opera / Vivaldi**：開啟 `chrome://extensions`（Edge 為 `edge://extensions`）→ 開啟 **Developer mode** → **Load unpacked** → 選擇 `chrome/` 或 `edge/` 資料夾。
- **Firefox** 140 以上：`about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json`（暫時安裝，重新啟動後要再載入一次）。
- **iPhone / iPad（推薦）**：在 Orion 瀏覽器從檔案安裝（不要解壓縮）: [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad（Safari）**：使用 Userscripts App 載入腳本: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**：Mises Browser → Extensions → Developer mode → 從 zip 檔安裝: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **書籤小工具**（免安裝）：複製這個檔案裡的程式碼 [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ 快速鍵
| | |
|---|---|
| `Space` / `Alt + S` | 開始／暫停 |
| `Shift + ↑` / `Shift + ↓` | 速度增減 20 px/s |
| `Alt + H` | 顯示／隱藏 MiniTool |
| `Esc` | 停止 |

## ☕ 支持專案
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 授權條款
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
