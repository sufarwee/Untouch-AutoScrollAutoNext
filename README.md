<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow, auto scroll and next: no mouse needed for reading manga and blogs"></p>

# Untouch Flow

> **Hands-free, buttery-smooth reading in your browser: blogs, manga, feeds, and documents.**  
> Crafted with **Pure Vanilla JavaScript (Zero Build, Zero Dependencies, <100KB)**.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Pure Vanilla JS](https://img.shields.io/badge/Stack-Vanilla%20JS%20(No%20npm)-f7df1e.svg?logo=javascript&logoColor=black)](content.js)
[![60fps Precision](https://img.shields.io/badge/Physics-60fps%20Sub--Pixel-emerald.svg)](content.js)
[![Universal](https://img.shields.io/badge/Platforms-Chrome%20%7C%20Edge%20%7C%20Firefox%20%7C%20Safari%20iOS%20%7C%20Android-orange.svg)](#-universal-platform-support)
[![Languages](https://img.shields.io/badge/i18n-13%20Languages-indigo.svg)](#-multilingual-out-of-the-box)

**Author:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

**[🇬🇧 English](#en)** · **[🇹🇭 ภาษาไทย](#th)**

🌍 **🇬🇧 English** · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

---

<a id="en"></a>

## 🇬🇧 English

### Why this exists
The developer could not find a program that does **both hands-free auto-scrolling and automatic next page/chapter** the way it was needed, so **Untouch Flow** was built.

---

## 📖 Built For Reading In The Browser

Untouch Flow is made for **reading**: long **blog posts**, **manga & webtoons**, **feeds**, and **documents** you open in a browser tab.

Two modes:
- **Manga Mode**: continuous scrolling, finds the *Next chapter* button (many languages, link/button/icon/class signals) and continues by itself.
- **Reader Mode** (blogs, news, Medium, documents shown in the page, **AI chats** such as ChatGPT, Gemini, Claude, Copilot, DeepSeek, Kimi, Qwen): scrolls the page or the chat pane (picked automatically), stops at the end, never navigates away. It only scrolls the page for you. It does not read, collect, or send your content anywhere.

**Good to know**
- **Official support for WEBTOON** (`webtoons.com`, desktop and mobile) **and MANGA Plus** (`mangaplus.shueisha.co.jp`): auto-scroll and automatic next chapter.
- **Vertical-scrolling readers only.** Page-flip, horizontal, and book-style readers are not supported. If a site can switch to vertical reading, switch before pressing play.
- Also tested: up-manga, go-mangax, niceoppai. International sites: see the table below.
- Untouch Flow is not affiliated with or endorsed by WEBTOON or Shueisha. A site redesign may require an update.
- **PDF:** only PDFs shown as a web page work (for example the pdf.js viewer at `mozilla.github.io/pdf.js/web/viewer.html`, then use *Open file*). The built-in PDF viewer of Chrome, Brave and Edge is a protected browser page that extensions cannot scroll.

### 🧪 Tested international sites
Tested 30 Nov 2026 in headless desktop Chrome with the userscript build, not the installed extension. Chapters that need a login or purchase were not tested.

| Site | Auto-scroll | Auto next chapter |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ Next button found, chapter change not confirmed |
| creative-comic.tw | ✅ | ❔ Next button found, chapter change not confirmed |
| tapas.io | ✅ | ➖ page grows by itself near the end, chapter change not confirmed |
| webcomicsapp.com | ✅ | ➖ page grows by itself near the end, chapter change not confirmed |
| remanga.org | ✅ | ❌ stops at End of Series |
| mangalib.me | ✅ | ❌ did not reach the next chapter |

**Not supported (page-flip / horizontal readers):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**Not tested:** kmanga.kodansha.com (age check), bookwalker.com.tw (store page only, reader not opened)

---

## ⚡ The Story Behind Untouch Flow

Most auto-scroll extensions out there feel clunky, laggy, and bloated. They use crude `setInterval` timers, choke your CPU, and break whenever a manga chapter finishes.

We built **Untouch Flow** because we wanted something genuinely **flawless**:
- 🛑 **Zero Bloatware**: No `npm install`, no 500MB `node_modules`, no Webpack/Vite overhead. Pure modern ES2022.
- ⚡ **Instant Execution**: Loads in under `5ms` and consumes virtually zero memory.
- 🎯 **Total Autonomy**: It scrolls smoothly, waits for lazy-loaded images, finds the next chapter button automatically, and navigates without you ever touching your mouse or trackpad.

Grab your coffee, sit back, and just read.

---

## 🧠 Under The Hood: Why It Feels So Good

Here is what makes Untouch Flow technically distinct from anything else:

### 1. 🏎️ Sub-Pixel 60fps Physics Engine
Standard browser scrollers call `window.scrollBy(0, speed)`. But screens don't render fractional pixels evenly, causing micro-stutter and eye strain.
Untouch Flow implements an **internal sub-pixel accumulator** synchronized directly with your display's vertical refresh cycle via `requestAnimationFrame`:
```javascript
// Real 60fps micro-stepping with sub-pixel preservation
const delta = (ts - this.lastTs) / 1000;
this.subPixelAccumulator += this.speed * delta;
const pixelsToScroll = Math.floor(this.subPixelAccumulator);
this.subPixelAccumulator -= pixelsToScroll;
window.scrollBy(0, pixelsToScroll);
```
Result? **Silky-smooth visual fluidity** that feels like watching a movie camera glide down the page.

### 2. 🛡️ Encapsulated Shadow DOM Architecture
The on-page **MiniTool** floating controller lives inside an isolated `attachShadow({ mode: 'open' })` tree with strict CSS resets. No matter how poorly coded or aggressive the host manga site's stylesheet is, it can **never break or bleed into our UI**.

### 3. 🔍 Smart Heuristic Chapter Detection
Scanlation sites use wildly different CMS engines. Untouch Flow embeds a multi-layered heuristic detector:
1. **CMS Internal Runtime**: Hooks into WordPress MangaReader and `ts_reader.run` configurations for 100% exact next-chapter URLs.
2. **Semantic Rel-Tags**: Inspects `link[rel="next"]` and `a[rel="next"]`.
3. **Multilingual Text Analysis**: Evaluates button contexts in Thai, English, Japanese, and Korean.
4. **URL Pattern Fallback**: Increments chapter slugs when buttons are obfuscated.

### 4. 📐 Manga Width Scaling (Page Zoom)
Reading tall webtoon strips on a 27" or 34" ultrawide monitor is painful because panels stretch edge-to-edge. Untouch Flow injects dynamic container constraints to scale manga imagery (`70%`, `85%`, `100%`, `120%`), locking the artwork squarely within your natural field of view.

---

## 🕹️ Keyboard Shortcuts

| Shortcut | Action | What it does |
| :--- | :--- | :--- |
| <kbd>Space</kbd> / <kbd>Alt + S</kbd> | **Play / Pause** | Instantly start or pause smooth scrolling |
| <kbd>Shift</kbd> + <kbd>↑</kbd> | **Speed +20** | Speed up by 20 px/s on the fly (plain <kbd>↑</kbd>/<kbd>↓</kbd> scroll the page by hand) |
| <kbd>Shift</kbd> + <kbd>↓</kbd> | **Speed -20** | Slow down by 20 px/s |
| <kbd>Alt + H</kbd> | **Toggle MiniTool** | Show or hide the on-screen pill controller |
| <kbd>Esc</kbd> | **Stop** | Stop engine and cancel bottom timer |

---

## 📱 Universal Platform Support

Download first: **Code → Download ZIP** on GitHub, then unzip.

### 💻 PC: Mac / Windows / Linux
- **Chrome** (also Brave, Opera, Vivaldi): open `chrome://extensions` → enable **Developer mode** → **Load unpacked** → select the `chrome/` folder.
- **Microsoft Edge**: open `edge://extensions` → enable **Developer mode** → **Load unpacked** → select the `edge/` folder.
- **Firefox** (140+): open `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → pick `firefox/manifest.json`. Temporary: load it again after restarting Firefox.

### 🍎 iPhone / iPad

#### Method 1 (primary, recommended): Orion Browser
1. Install **Orion** from the App Store.
2. Download [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip). **Do not unzip.**
3. In Orion **Settings**, check that extensions are enabled. Turning on **Content Blocker** and **Block YouTube** is also recommended.
4. Open the page you want to read, tap **⋯ (bottom right)** → **Extensions**.
5. Tap **+** → **Install from File** → pick the zip → **Add**.
6. **Refresh** the page and try it.

#### Method 2: User Script (Safari + Userscripts)
1. Install **[Userscripts](https://apps.apple.com/app/userscripts/id1463298887)** from the App Store.
2. In the **Files** app, create a folder (e.g. `scripts`) and put [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js) in it.
3. **Settings → Apps → Safari → Extensions → Userscripts**: turn it on and allow websites (**Always Allow**).
4. In the Userscripts app, choose that folder (**Set Userscripts Directory**).
5. In Safari tap **aA** or the puzzle icon → **Userscripts** and check the script is on.
6. **Refresh** the page and tap play on the MiniTool.

This method has the MiniTool only, not the extension popup.

### 🤖 Android: Mises Browser (uses the Chrome extension)
Recommended for tablets. On phones, an older version of Mises Browser also works.
1. Install **Mises Browser**.
2. Download [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip). **Do not unzip.**
3. Open the menu → **Extensions** (or type `chrome://extensions`) and enable **Developer mode**.
4. Tap **+ (from .zip/.crx/.user.js)** and pick the zip.
5. **Refresh** the page and try it.

Menu labels may differ slightly between versions.

**Alternative:** you can try **Edge Canary** (its extension support is experimental; not formally tested with Untouch Flow).

### ✅ Every Time You Use It
- Check whether the **MiniTool** switch is on (or press `Alt + H` on a keyboard).
- **Play** works from two places: the large button in the middle of the extension popup, and the **MiniTool** on the page.
- After installing or updating, **Refresh** the page first.

### 🔖 Universal Bookmarklet (Any Device, Zero Install)
Copy the code inside [`bookmarklet.txt`](bookmarklet.txt), create a browser bookmark, and paste it as the URL. Tap it on any webpage to immediately launch Untouch Flow!

---

## 🌍 Multilingual Out of the Box

Switch between 13 languages with zero page reload:
- 🇬🇧 English
- 🇹🇭 ภาษาไทย
- 🇯🇵 日本語
- 🇰🇷 한국어
- 🇨🇳 中文
- 🇸🇦 العربية
- 🇷🇺 Русский
- 🇩🇪 Deutsch
- 🇮🇹 Italiano
- 🇪🇸 Español
- 🇻🇳 Tiếng Việt
- 🇲🇾 Bahasa Melayu
- 🇮🇩 Bahasa Indonesia

---

## 🗂️ Clean Project Layout

```text
Untouch-AutoScrollAutoNext/
├── chrome/  edge/  firefox/   # Ready-to-load builds (made by build.sh)
├── android/                   # Zip for Mises Browser (Chrome build)
├── safari-ios/                # Orion zip and Safari userscript
├── manifest.json              # WebExtension Manifest V3
├── content.js                 # 60fps Scroller, Auto-Next Detector & MiniTool
├── content.css                # Scroller styles
├── popup.html                 # Minimal Segmented Popup UI
├── popup.css                  # Modern UI tokens & styles
├── popup.js                   # Profile manager & 13-language i18n
├── manga-flow-scroller.user.js # Standalone script for Safari iOS & Tampermonkey
├── bookmarklet.txt            # Zero-install universal bookmarklet
├── icons/                     # Vector-crisp multi-resolution icons
├── INSTALL_GUIDE.md           # Step-by-step installation walkthrough
├── STORE_SUBMISSION_GUIDE.md  # Official store listing copy & metadata
├── README.md                  # You are here (English + Thai)
└── README_<language>.md       # Short user guides in 14 languages
```

---

## ☕ Support the Project

Untouch Flow is 100% open-source and free. If it saved your fingers from endless scrolling, feel free to buy us a coffee!

- **TrueMoney (Thailand)**: [Donate via TrueMoney](https://tmn.app.link/fJiav8etm8b) · Sufarwee Dunyamat (`sufarweededev`)

---

## 📄 License

Source code: [Apache License 2.0](LICENSE). If you redistribute it, keep the license and the credit in [NOTICE](NOTICE).
The name and logo are not covered: see [TRADEMARKS.md](TRADEMARKS.md).

Copyright 2026 Sufarwee Dunyamat (sufarweededev)

---

<a id="th"></a>

## 🇹🇭 ภาษาไทย

### ทำไมถึงทำโปรแกรมนี้
ปัจจุบันผู้พัฒนายังไม่พบโปรแกรมที่ **เลื่อนอ่านอัตโนมัติและเปลี่ยนเป็นหน้า/ตอนถัดไปอัตโนมัติ** ได้ในตัวเดียวอย่างที่ต้องการ จึงทำ **Untouch Flow** ขึ้นมา

- **Manga Mode**: เลื่อนต่อเนื่อง หาปุ่ม *ตอนถัดไป* แล้วไปตอนต่อไปเอง
- **Reader Mode**: สำหรับบล็อก ข่าว เอกสารบนหน้าเว็บ และแชต AI เลื่อนจนสุดแล้วหยุด ไม่เปลี่ยนหน้า และไม่อ่านหรือส่งข้อมูลของคุณไปที่ใด

### 🌟 รองรับ WEBTOON และ MANGA Plus อย่างเป็นทางการ
Untouch Flow รองรับการเลื่อนอ่านและข้ามไปตอนถัดไปอัตโนมัติบนสองเว็บหลักนี้
- **WEBTOON** (`webtoons.com`): คอมและมือถือ
- **MANGA Plus** (`mangaplus.shueisha.co.jp`): คอมและมือถือ/แท็บเล็ต

> ⚠️ **หมายเหตุ: ใช้ได้กับหน้าอ่านแบบเลื่อนแนวตั้งเท่านั้น** ยังไม่รองรับการอ่านแบบพลิกหน้า (flip), เลื่อนแนวนอน หรือแบบหนังสือจริง ถ้าเว็บมีปุ่มสลับเป็นแนวตั้ง ให้สลับก่อนกดเล่น

### 🧪 เว็บที่ทดสอบแล้ว
ทดสอบเพิ่มเติมแล้ว: up-manga, go-mangax, niceoppai

**เว็บต่างประเทศ** (ทดสอบ 30 พ.ย. 2026 บน Chrome แบบ headless จอคอม โดยใช้ตัว userscript ยังไม่ได้ทดสอบผ่านส่วนขยายที่ติดตั้งจริง ตอนที่ต้องล็อกอินหรือซื้อไม่ได้ทดสอบ)

| เว็บ | เลื่อนอัตโนมัติ | ไปตอนถัดไปอัตโนมัติ |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ เจอปุ่ม Next แต่ยังยืนยันการเปลี่ยนตอนไม่ได้ |
| creative-comic.tw | ✅ | ❔ เจอปุ่มตอนถัดไป แต่ยังยืนยันการเปลี่ยนตอนไม่ได้ |
| tapas.io | ✅ | ➖ หน้าเว็บยาวต่อเองเมื่อใกล้สุด ยังไม่ยืนยันการเปลี่ยนตอน |
| webcomicsapp.com | ✅ | ➖ หน้าเว็บยาวต่อเองเมื่อใกล้สุด ยังไม่ยืนยันการเปลี่ยนตอน |
| remanga.org | ✅ | ❌ หยุดที่ End of Series |
| mangalib.me | ✅ | ❌ ยังไปตอนถัดไปไม่สำเร็จ |

**ยังไม่รองรับ (หน้าอ่านแบบพลิกหน้า/แนวนอน):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**ยังไม่ได้ทดสอบ:** kmanga.kodansha.com (ติดหน้ายืนยันอายุ), bookwalker.com.tw (ทดสอบได้แค่หน้าร้าน ไม่ได้เข้าหน้าอ่าน)

*Untouch Flow ไม่ได้เป็นพันธมิตรกับ WEBTOON หรือ Shueisha และไม่ได้รับการรับรองจากทั้งสองราย ถ้าเว็บเปลี่ยนหน้าตา อาจต้องอัปเดตโปรแกรม*

### 📥 ดาวน์โหลด
กด **Code → Download ZIP** บนหน้า GitHub แล้วแตกไฟล์ จะได้โฟลเดอร์ตามแต่ละแพลตฟอร์ม

### 💻 PC: Mac / Windows / Linux
**Chrome** (รวม Brave, Opera, Vivaldi)
1. เปิด `chrome://extensions`
2. เปิด **Developer mode**
3. กด **Load unpacked** แล้วเลือกโฟลเดอร์ `chrome/`

**Microsoft Edge**
1. เปิด `edge://extensions`
2. เปิด **Developer mode**
3. กด **Load unpacked** แล้วเลือกโฟลเดอร์ `edge/`

**Firefox** (140 ขึ้นไป)
1. เปิด `about:debugging#/runtime/this-firefox`
2. กด **Load Temporary Add-on...** แล้วเลือก `firefox/manifest.json`
3. เป็นการติดตั้งชั่วคราว ปิด Firefox แล้วต้องโหลดใหม่

### 🍎 iPhone / iPad

#### วิธีที่ 1 (วิธีหลัก แนะนำ): Orion Browser
1. ติดตั้ง **Orion** จาก App Store
2. ดาวน์โหลด [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip) ลงเครื่อง **ไม่ต้องแตกไฟล์**
3. เข้า **Settings** ของ Orion ตรวจว่าเปิดใช้งาน Extension แล้ว และแนะนำให้เปิด **Content Blocker** กับ **Block YouTube** ด้วย
4. เปิดหน้าเว็บที่จะอ่าน กดปุ่ม **⋯ มุมขวาล่าง** → **Extensions**
5. กดเครื่องหมาย **+** → **Install from File** → เลือกไฟล์ zip → **Add**
6. **Refresh** หน้าเว็บ แล้วลองใช้งาน

#### วิธีที่ 2: User Script (Safari + Userscripts)
1. ติดตั้งแอป **[Userscripts](https://apps.apple.com/app/userscripts/id1463298887)** จาก App Store
2. ในแอป **Files (ไฟล์)** สร้างโฟลเดอร์ เช่น `scripts` แล้ววางไฟล์ [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js) ไว้ข้างใน
3. ไปที่ **Settings → Apps → Safari → Extensions → Userscripts** เปิดใช้งาน และอนุญาตเว็บไซต์ (**Always Allow**)
4. ในแอป Userscripts เลือกโฟลเดอร์ที่สร้างไว้ (**Set Userscripts Directory**)
5. เปิด Safari กด **aA** หรือไอคอนจิ๊กซอว์ → **Userscripts** ตรวจว่าสคริปต์เปิดอยู่
6. **Refresh** หน้าเว็บ แล้วกดปุ่ม play บน MiniTool

วิธีนี้มีเฉพาะ MiniTool ไม่มีหน้า popup ของ extension

### 🤖 Android: Mises Browser (ใช้ตัว Chrome extension)
แนะนำสำหรับแท็บเล็ต ส่วนมือถือ ใช้ Mises Browser เวอร์ชันเก่าก็ได้
1. ติดตั้ง **Mises Browser**
2. ดาวน์โหลด [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip) ลงเครื่อง **ไม่ต้องแตกไฟล์**
3. เปิดเมนู → **Extensions** (หรือพิมพ์ `chrome://extensions`) แล้วเปิด **Developer mode**
4. กด **+ (from .zip/.crx/.user.js)** แล้วเลือกไฟล์ zip
5. **Refresh** หน้าเว็บ แล้วลองใช้งาน

ชื่อเมนูอาจต่างกันเล็กน้อยตามเวอร์ชัน

**ทางเลือกอื่น:** ลอง **Edge Canary** ได้ (รองรับ extension แบบทดลอง ยังไม่ได้ทดสอบกับโปรแกรมนี้อย่างเป็นทางการ)

### ✅ ทุกครั้งที่ใช้งาน
- สังเกตว่าสวิตช์ **ปุ่ม MiniTool** เปิดอยู่หรือไม่ (กด `Alt + H` บนคีย์บอร์ดก็ได้)
- กด **Play** ได้ 2 ที่: ปุ่มใหญ่ตรงกลางหน้า popup ของ extension และปุ่มบน **MiniTool** บนหน้าเว็บ
- ถ้าเพิ่งติดตั้งหรืออัปเดต ให้ **Refresh** หน้าเว็บก่อน

### 🕹️ ปุ่มลัด
| ปุ่ม | ทำอะไร |
|---|---|
| `Space` | เริ่ม / หยุดเลื่อน |
| `Shift + ↑` / `Shift + ↓` | เพิ่ม / ลดความเร็วครั้งละ 20 px/s |
| `Alt + H` | แสดง / ซ่อน MiniTool |
| `Esc` | หยุด |

### ☕ สนับสนุน / 📄 สัญญาอนุญาต
โปรแกรมนี้ฟรีและเป็นโอเพนซอร์ส สนับสนุนได้ที่ [TrueMoney](https://tmn.app.link/fJiav8etm8b) · สัญญาอนุญาต [Apache 2.0](LICENSE) (ดู [NOTICE](NOTICE) และ [TRADEMARKS.md](TRADEMARKS.md))
