<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · **🇩🇪 Deutsch** · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**Freihändig im Browser lesen: Manga, Webtoons, Blogs, Feeds und Web-Dokumente.**

**Autor:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ Funktionen
- **Manga-Modus**: scrollt durchgehend, findet den Button für das nächste Kapitel und wechselt automatisch.
- **Lesemodus**: für Blogs, Nachrichten und KI-Chats. Stoppt am Ende, wechselt keine Seite und liest oder sendet deine Inhalte nicht.
- Die Geschwindigkeit lässt sich beim Lesen ändern.
- **MiniTool**: kleine Steuerleiste direkt auf der Seite.
- Breite der Manga-Bilder anpassen.
- Die Oberfläche gibt es in 13 Sprachen.

🌟 Offizielle Unterstützung für WEBTOON (`webtoons.com`) und MANGA Plus (`mangaplus.shueisha.co.jp`), am Computer und Smartphone.

> ⚠️ **Nur für Reader mit vertikalem Scrollen.** Umblättern, horizontales Lesen und Buchansicht werden nicht unterstützt. Bietet die Seite eine vertikale Ansicht, stelle sie vor dem Start ein.

## 🧪 Getestete Websites
Getestet am 30.11.2026 in Headless-Chrome am Desktop mit der Userscript-Version, nicht mit der installierten Erweiterung. Kapitel mit Login oder Kauf wurden nicht getestet. Außerdem getestet: up-manga, go-mangax, niceoppai

| Website | Auto-Scroll | Nächstes Kapitel automatisch |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ Button gefunden, Wechsel nicht bestätigt |
| creative-comic.tw | ✅ | ❔ Button gefunden, Wechsel nicht bestätigt |
| tapas.io | ✅ | ➖ Seite verlängert sich selbst, Kapitelwechsel nicht bestätigt |
| webcomicsapp.com | ✅ | ➖ Seite verlängert sich selbst, Kapitelwechsel nicht bestätigt |
| remanga.org | ✅ | ❌ stoppt bei End of Series |
| mangalib.me | ✅ | ❌ Wechsel gelang nicht |

**Nicht unterstützt (Umblättern/horizontal):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**Nicht getestet** (Altersabfrage oder Reader nicht geöffnet): kmanga.kodansha.com, bookwalker.com.tw

*Keine Verbindung zu oder Billigung durch WEBTOON oder Shueisha. Nach einem Website-Umbau kann ein Update nötig sein.*

## 📥 Installation
Auf GitHub **Code → Download ZIP** wählen und entpacken.

- **Chrome / Edge / Brave / Opera / Vivaldi**: `chrome://extensions` (Edge: `edge://extensions`) öffnen → **Developer mode** aktivieren → **Load unpacked** → Ordner `chrome/` oder `edge/` wählen.
- **Firefox** ab 140: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json` (temporär, nach einem Neustart erneut laden).
- **iPhone / iPad (empfohlen)**: im Orion-Browser aus Datei installieren (nicht entpacken): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad (Safari)**: App Userscripts mit der Datei: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: Mises Browser → Extensions → Developer mode → aus ZIP installieren: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **Bookmarklet** (ohne Installation): Code kopieren aus [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ Tastenkürzel
| | |
|---|---|
| `Space` / `Alt + S` | Start / Pause |
| `Shift + ↑` / `Shift + ↓` | Geschwindigkeit ±20 px/s |
| `Alt + H` | MiniTool ein-/ausblenden |
| `Esc` | Stopp |

## ☕ Projekt unterstützen
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 Lizenz
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
