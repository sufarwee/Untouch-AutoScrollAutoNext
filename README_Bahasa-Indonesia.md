<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · **🇮🇩 Bahasa Indonesia**

**Baca di browser tanpa menyentuh: manga, webtoon, blog, feed, dan dokumen web.**

**Pengembang:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ Fitur
- **Mode Manga**: menggulir terus, menemukan tombol bab berikutnya, lalu pindah otomatis.
- **Mode Pembaca**: untuk blog, berita, dan obrolan AI. Berhenti di akhir, tidak pindah halaman, serta tidak membaca atau mengirim konten Anda.
- Kecepatan bisa diatur sambil membaca.
- **MiniTool**: bilah kontrol kecil di halaman.
- Atur lebar gambar manga.
- Antarmuka tersedia dalam 13 bahasa.

🌟 Dukungan resmi untuk WEBTOON (`webtoons.com`) dan MANGA Plus (`mangaplus.shueisha.co.jp`) di komputer dan ponsel.

> ⚠️ **Hanya untuk pembaca dengan gulir vertikal.** Balik halaman, baca horizontal, atau tampilan seperti buku tidak didukung. Jika situs punya tampilan vertikal, ganti dulu sebelum memulai.

## 🧪 Situs yang diuji
Diuji 30/11/2026 di Chrome headless desktop dengan versi userscript, bukan ekstensi terpasang. Bab yang perlu login atau pembelian tidak diuji. Juga sudah diuji: up-manga, go-mangax, niceoppai

| Situs | Gulir otomatis | Bab berikutnya otomatis |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ tombol ditemukan, perpindahan belum dipastikan |
| creative-comic.tw | ✅ | ❔ tombol ditemukan, perpindahan belum dipastikan |
| tapas.io | ✅ | ➖ halaman memanjang sendiri, pergantian bab belum dipastikan |
| webcomicsapp.com | ✅ | ➖ halaman memanjang sendiri, pergantian bab belum dipastikan |
| remanga.org | ✅ | ❌ berhenti di End of Series |
| mangalib.me | ✅ | ❌ gagal ke bab berikutnya |

**Belum didukung (balik halaman/horizontal):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**Belum diuji** (verifikasi usia atau pembaca tidak dibuka): kmanga.kodansha.com, bookwalker.com.tw

*Proyek ini tidak berafiliasi dengan dan tidak didukung oleh WEBTOON atau Shueisha. Perubahan situs mungkin memerlukan pembaruan.*

## 📥 Instalasi
Di GitHub pilih **Code → Download ZIP**, lalu ekstrak.

- **Chrome / Edge / Brave / Opera / Vivaldi**: buka `chrome://extensions` (Edge: `edge://extensions`) → aktifkan **Developer mode** → **Load unpacked** → pilih folder `chrome/` atau `edge/`.
- **Firefox** 140+: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json` (sementara, muat lagi setelah dimulai ulang).
- **iPhone / iPad (disarankan)**: pasang dari file di browser Orion (jangan diekstrak): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad (Safari)**: aplikasi Userscripts dengan file: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: Mises Browser → Extensions → Developer mode → pasang dari zip: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **Bookmarklet** (tanpa instalasi): salin kode dari [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ Pintasan keyboard
| | |
|---|---|
| `Space` / `Alt + S` | Mulai / jeda |
| `Shift + ↑` / `Shift + ↓` | Kecepatan ±20 px/s |
| `Alt + H` | Tampilkan / sembunyikan MiniTool |
| `Esc` | Berhenti |

## ☕ Dukung proyek
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 Lisensi
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
