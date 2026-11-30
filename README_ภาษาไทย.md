<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · **🇹🇭 ภาษาไทย** · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**อ่านในเบราว์เซอร์แบบไม่ต้องแตะจอ: การ์ตูน เว็บตูน บล็อก ฟีด และเอกสารบนหน้าเว็บ**

**ผู้พัฒนา:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ ทำอะไรได้บ้าง
- **Manga Mode**: เลื่อนต่อเนื่อง หาปุ่มตอนถัดไป แล้วไปตอนต่อไปเอง
- **Reader Mode**: สำหรับบล็อก ข่าว และแชต AI เลื่อนจนสุดแล้วหยุด ไม่เปลี่ยนหน้า ไม่อ่านหรือส่งข้อมูลของคุณไปที่ใด
- ปรับความเร็วได้ระหว่างอ่าน
- **MiniTool**: แถบควบคุมเล็ก ๆ บนหน้าเว็บ
- ย่อขยายความกว้างภาพการ์ตูน
- หน้าตาโปรแกรมมี 13 ภาษา

🌟 รองรับ WEBTOON (`webtoons.com`) และ MANGA Plus (`mangaplus.shueisha.co.jp`) อย่างเป็นทางการ ทั้งคอมและมือถือ

> ⚠️ **ใช้ได้กับหน้าอ่านแบบเลื่อนแนวตั้งเท่านั้น** ยังไม่รองรับแบบพลิกหน้า (flip) แนวนอน หรือแบบหนังสือจริง ถ้าเว็บสลับเป็นแนวตั้งได้ ให้สลับก่อนกดเล่น

## 🧪 เว็บที่ทดสอบแล้ว
ทดสอบ 30 พ.ย. 2026 บน Chrome แบบ headless จอคอม ด้วยตัว userscript ไม่ใช่ส่วนขยายที่ติดตั้งจริง ตอนที่ต้องล็อกอินหรือซื้อไม่ได้ทดสอบ ทดสอบเพิ่มเติมแล้ว: up-manga, go-mangax, niceoppai

| เว็บ | เลื่อนอัตโนมัติ | ไปตอนถัดไปอัตโนมัติ |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ เจอปุ่มตอนถัดไป แต่ยังยืนยันการเปลี่ยนตอนไม่ได้ |
| creative-comic.tw | ✅ | ❔ เจอปุ่มตอนถัดไป แต่ยังยืนยันการเปลี่ยนตอนไม่ได้ |
| tapas.io | ✅ | ➖ หน้าเว็บยาวต่อเอง ยังไม่ยืนยันการเปลี่ยนตอน |
| webcomicsapp.com | ✅ | ➖ หน้าเว็บยาวต่อเอง ยังไม่ยืนยันการเปลี่ยนตอน |
| remanga.org | ✅ | ❌ หยุดที่ End of Series |
| mangalib.me | ✅ | ❌ ยังไปตอนถัดไปไม่สำเร็จ |

**ยังไม่รองรับ (พลิกหน้า/แนวนอน):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**ยังไม่ได้ทดสอบ** (ติดหน้ายืนยันอายุ หรือไม่ได้เข้าหน้าอ่าน): kmanga.kodansha.com, bookwalker.com.tw

*โปรแกรมนี้ไม่ได้เป็นพันธมิตรและไม่ได้รับการรับรองจาก WEBTOON หรือ Shueisha ถ้าเว็บเปลี่ยนหน้าตา อาจต้องอัปเดต*

## 📥 ติดตั้ง
กด **Code → Download ZIP** บน GitHub แล้วแตกไฟล์

- **Chrome / Edge / Brave / Opera / Vivaldi**: เปิด `chrome://extensions` (Edge: `edge://extensions`) → เปิด **Developer mode** → **Load unpacked** → เลือกโฟลเดอร์ `chrome/` หรือ `edge/`
- **Firefox** 140 ขึ้นไป: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json` (ติดตั้งชั่วคราว เปิดใหม่ต้องโหลดอีกครั้ง)
- **iPhone / iPad (แนะนำ)**: แอป Orion → ติดตั้งจากไฟล์ (ไม่ต้องแตกไฟล์): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad (Safari)**: ใช้แอป Userscripts กับไฟล์: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: Mises Browser → Extensions → Developer mode → ติดตั้งจากไฟล์ zip: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **Bookmarklet** (ไม่ต้องติดตั้ง): คัดลอกโค้ดจาก [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ ปุ่มลัด
| | |
|---|---|
| `Space` / `Alt + S` | เริ่ม / หยุด |
| `Shift + ↑` / `Shift + ↓` | เพิ่ม / ลดความเร็ว 20 px/s |
| `Alt + H` | แสดง / ซ่อน MiniTool |
| `Esc` | หยุด |

## ☕ สนับสนุน
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 สัญญาอนุญาต
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
