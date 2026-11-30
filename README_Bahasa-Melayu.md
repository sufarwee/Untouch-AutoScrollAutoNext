<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · **🇲🇾 Bahasa Melayu** · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**Baca dalam pelayar tanpa sentuh: manga, webtoon, blog, suapan dan dokumen web.**

**Pembangun:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ Fungsi
- **Mod Manga**: tatal berterusan, cari butang bab seterusnya dan terus ke bab itu secara automatik.
- **Mod Pembaca**: untuk blog, berita dan sembang AI. Berhenti di hujung, tidak menukar halaman, dan tidak membaca atau menghantar kandungan anda.
- Kelajuan boleh diubah semasa membaca.
- **MiniTool**: bar kawalan kecil pada halaman.
- Laraskan lebar gambar manga.
- Antara muka tersedia dalam 13 bahasa.

🌟 Sokongan rasmi untuk WEBTOON (`webtoons.com`) dan MANGA Plus (`mangaplus.shueisha.co.jp`) pada komputer dan telefon.

> ⚠️ **Hanya untuk paparan tatal menegak.** Selak halaman, bacaan mendatar atau gaya buku tidak disokong. Jika laman ada paparan menegak, tukar dahulu sebelum mula.

## 🧪 Laman yang diuji
Diuji pada 30/11/2026 dalam Chrome headless desktop dengan versi userscript, bukan sambungan yang dipasang. Bab yang perlu log masuk atau pembelian tidak diuji. Turut diuji: up-manga, go-mangax, niceoppai

| Laman | Tatal automatik | Bab seterusnya automatik |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ butang ditemui, pertukaran belum disahkan |
| creative-comic.tw | ✅ | ❔ butang ditemui, pertukaran belum disahkan |
| tapas.io | ✅ | ➖ halaman memanjang sendiri, pertukaran bab belum disahkan |
| webcomicsapp.com | ✅ | ➖ halaman memanjang sendiri, pertukaran bab belum disahkan |
| remanga.org | ✅ | ❌ berhenti pada End of Series |
| mangalib.me | ✅ | ❌ gagal ke bab seterusnya |

**Tidak disokong (selak halaman/mendatar):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**Belum diuji** (pengesahan umur atau pembaca tidak dibuka): kmanga.kodansha.com, bookwalker.com.tw

*Projek ini tidak bergabung dengan dan tidak disahkan oleh WEBTOON atau Shueisha. Kemas kini mungkin diperlukan jika laman berubah.*

## 📥 Pemasangan
Di GitHub tekan **Code → Download ZIP** dan nyahzip.

- **Chrome / Edge / Brave / Opera / Vivaldi**: buka `chrome://extensions` (Edge: `edge://extensions`) → hidupkan **Developer mode** → **Load unpacked** → pilih folder `chrome/` atau `edge/`.
- **Firefox** 140+: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json` (sementara, muat semula selepas mula semula).
- **iPhone / iPad (disyorkan)**: pasang daripada fail dalam pelayar Orion (jangan nyahzip): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad (Safari)**: aplikasi Userscripts dengan fail: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: Mises Browser → Extensions → Developer mode → pasang daripada zip: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **Bookmarklet** (tanpa pemasangan): salin kod daripada [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ Pintasan papan kekunci
| | |
|---|---|
| `Space` / `Alt + S` | Mula / jeda |
| `Shift + ↑` / `Shift + ↓` | Kelajuan ±20 px/s |
| `Alt + H` | Tunjuk / sembunyi MiniTool |
| `Esc` | Henti |

## ☕ Sokong projek
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 Lesen
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
