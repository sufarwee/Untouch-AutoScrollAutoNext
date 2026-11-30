<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · **🇨🇳 简体中文** · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**在浏览器里解放双手阅读：漫画、条漫、博客、信息流和网页文档。**

**作者:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ 功能介绍
- **漫画模式**：连续滚动，自动找到“下一话”按钮并跳转到下一话。
- **阅读模式**：适用于博客、新闻和 AI 聊天页面。滚动到底部后停止，不会跳转页面，也不会读取或发送你的内容。
- 阅读时可随时调节滚动速度。
- **MiniTool**：显示在网页上的小型控制条。
- 可缩放漫画图片宽度。
- 扩展界面支持 13 种语言。

🌟 正式支持 WEBTOON（`webtoons.com`）和 MANGA Plus（`mangaplus.shueisha.co.jp`），电脑和手机均可使用。

> ⚠️ **仅支持纵向滚动阅读页面。** 不支持翻页、横向滚动或仿书本阅读模式。如果网站可以切换为纵向阅读，请先切换再开始播放。

## 🧪 已测试的网站
测试日期：2026年11月30日。使用桌面版无头 Chrome 和用户脚本版本测试，并非已安装的扩展。需要登录或购买的章节未测试。另外已测试：up-manga、go-mangax、niceoppai

| 网站 | 自动滚动 | 自动下一话 |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ 找到下一话按钮，但未能确认是否成功跳转 |
| creative-comic.tw | ✅ | ❔ 找到下一话按钮，但未能确认是否成功跳转 |
| tapas.io | ✅ | ➖ 页面会自动加长，尚未确认章节切换 |
| webcomicsapp.com | ✅ | ➖ 页面会自动加长，尚未确认章节切换 |
| remanga.org | ✅ | ❌ 停在 End of Series |
| mangalib.me | ✅ | ❌ 未能进入下一话 |

**暂不支持（翻页／横向阅读器）：** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**未测试**（有年龄验证，或未进入阅读页面）： kmanga.kodansha.com, bookwalker.com.tw

*本项目与 WEBTOON、集英社没有合作关系，也未获其认可。网站改版后可能需要更新扩展。*

## 📥 安装
在 GitHub 点击 **Code → Download ZIP**，然后解压。

- **Chrome / Edge / Brave / Opera / Vivaldi**：打开 `chrome://extensions`（Edge 为 `edge://extensions`）→ 开启 **Developer mode** → **Load unpacked** → 选择 `chrome/` 或 `edge/` 文件夹。
- **Firefox** 140 及以上：`about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json`（临时安装，重启后需重新加载）。
- **iPhone / iPad（推荐）**：在 Orion 浏览器中从文件安装（请勿解压）: [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad（Safari）**：使用 Userscripts 应用加载脚本: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**：Mises Browser → Extensions → Developer mode → 从 zip 文件安装: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **书签脚本**（无需安装）：复制此文件中的代码 [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ 快捷键
| | |
|---|---|
| `Space` / `Alt + S` | 开始／暂停 |
| `Shift + ↑` / `Shift + ↓` | 速度增减 20 px/s |
| `Alt + H` | 显示／隐藏 MiniTool |
| `Esc` | 停止 |

## ☕ 支持项目
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 许可证
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
