<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · **🇸🇦 العربية** · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**اقرأ في المتصفح دون استخدام يديك: المانغا والويبتون والمدونات والخلاصات ومستندات الويب.**

**المطوّر:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

<div dir="rtl">

## ✨ ماذا تفعل الإضافة
- **وضع المانغا**: تمرير متواصل، ثم العثور على زر «الفصل التالي» والانتقال إليه تلقائيًا.
- **وضع القارئ**: للمدونات والأخبار ومحادثات الذكاء الاصطناعي. يتوقف عند النهاية ولا ينتقل إلى صفحة أخرى، ولا يقرأ محتواك ولا يرسله.
- يمكنك تغيير سرعة التمرير أثناء القراءة.
- **MiniTool**: شريط تحكم صغير يظهر فوق الصفحة.
- تكبير أو تصغير عرض صور المانغا.
- واجهة الإضافة متوفرة بـ 13 لغة.

🌟 دعم رسمي لموقعي WEBTOON (`webtoons.com`) و MANGA Plus (`mangaplus.shueisha.co.jp`) على الحاسوب والهاتف.

> ⚠️ **تعمل فقط مع صفحات القراءة ذات التمرير العمودي.** لا تدعم تقليب الصفحات أو القراءة الأفقية أو العرض الشبيه بالكتاب. إذا كان الموقع يتيح العرض العمودي فبدّل إليه قبل التشغيل.

## 🧪 المواقع التي تم اختبارها
أُجري الاختبار في 30 نوفمبر 2026 على متصفح Chrome المكتبي بدون واجهة (headless) باستخدام نسخة السكربت، وليس الإضافة المثبتة. لم تُختبر الفصول التي تتطلب تسجيل دخول أو شراء. مواقع أخرى تم اختبارها: up-manga و go-mangax و niceoppai

| الموقع | التمرير التلقائي | الانتقال التلقائي للفصل التالي |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ عُثر على زر الفصل التالي لكن لم يتأكد الانتقال |
| creative-comic.tw | ✅ | ❔ عُثر على زر الفصل التالي لكن لم يتأكد الانتقال |
| tapas.io | ✅ | ➖ تطول الصفحة تلقائيًا، ولم يتأكد تغيير الفصل |
| webcomicsapp.com | ✅ | ➖ تطول الصفحة تلقائيًا، ولم يتأكد تغيير الفصل |
| remanga.org | ✅ | ❌ يتوقف عند End of Series |
| mangalib.me | ✅ | ❌ لم يصل إلى الفصل التالي |

**غير مدعومة (قراءة أفقية أو بتقليب الصفحات):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**لم تُختبر** (تحقق من العمر، أو لم تُفتح صفحة القراءة): kmanga.kodansha.com, bookwalker.com.tw

*هذا المشروع غير تابع لـ WEBTOON أو Shueisha وغير معتمد منهما. قد يلزم تحديث الإضافة إذا تغير تصميم الموقع.*

## 📥 التثبيت
في GitHub اضغط **Code → Download ZIP** ثم فك الضغط.

- **Chrome / Edge / Brave / Opera / Vivaldi**: افتح `chrome://extensions` (في Edge: `edge://extensions`) ← فعّل **Developer mode** ← **Load unpacked** ← اختر المجلد `chrome/` أو `edge/`.
- **Firefox** 140 أو أحدث: `about:debugging#/runtime/this-firefox` ← **Load Temporary Add-on...** ← `firefox/manifest.json` (تثبيت مؤقت يجب إعادته بعد إعادة التشغيل).
- **iPhone / iPad (موصى به)**: التثبيت من ملف في متصفح Orion (دون فك الضغط): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad (Safari)**: استخدم تطبيق Userscripts مع الملف: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: متصفح Mises ← Extensions ← Developer mode ← التثبيت من ملف zip: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **Bookmarklet** (دون تثبيت): انسخ الشيفرة من [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ اختصارات لوحة المفاتيح
| | |
|---|---|
| `Space` / `Alt + S` | تشغيل / إيقاف مؤقت |
| `Shift + ↑` / `Shift + ↓` | زيادة / إنقاص السرعة 20 px/s |
| `Alt + H` | إظهار / إخفاء MiniTool |
| `Esc` | إيقاف |

## ☕ ادعم المشروع
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 الترخيص
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)

</div>
