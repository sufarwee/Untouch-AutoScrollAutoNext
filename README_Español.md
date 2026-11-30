<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · **🇪🇸 Español** · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**Lee en el navegador sin usar las manos: manga, webtoons, blogs, feeds y documentos web.**

**Autor:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ Qué hace
- **Modo Manga**: desplazamiento continuo, encuentra el botón de capítulo siguiente y avanza solo.
- **Modo Lectura**: para blogs, noticias y chats de IA. Se detiene al final, no cambia de página y no lee ni envía tu contenido.
- Puedes cambiar la velocidad mientras lees.
- **MiniTool**: una pequeña barra de control sobre la página.
- Ajuste del ancho de las imágenes del manga.
- Interfaz disponible en 13 idiomas.

🌟 Soporte oficial para WEBTOON (`webtoons.com`) y MANGA Plus (`mangaplus.shueisha.co.jp`), en ordenador y móvil.

> ⚠️ **Solo funciona con lectores de desplazamiento vertical.** No admite pasar página, lectura horizontal ni vista tipo libro. Si el sitio ofrece vista vertical, actívala antes de iniciar.

## 🧪 Sitios probados
Probado el 30/11/2026 en Chrome headless de escritorio con la versión userscript, no con la extensión instalada. No se probaron capítulos que requieren iniciar sesión o comprar. También probados: up-manga, go-mangax, niceoppai

| Sitio | Desplazamiento automático | Siguiente capítulo automático |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ botón encontrado, cambio sin confirmar |
| creative-comic.tw | ✅ | ❔ botón encontrado, cambio sin confirmar |
| tapas.io | ✅ | ➖ la página se alarga sola, cambio de capítulo sin confirmar |
| webcomicsapp.com | ✅ | ➖ la página se alarga sola, cambio de capítulo sin confirmar |
| remanga.org | ✅ | ❌ se detiene en End of Series |
| mangalib.me | ✅ | ❌ no logró avanzar |

**No compatibles (pasar página/horizontal):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**Sin probar** (verificación de edad o lector no abierto): kmanga.kodansha.com, bookwalker.com.tw

*Proyecto no afiliado ni avalado por WEBTOON o Shueisha. Si el sitio cambia, puede requerir una actualización.*

## 📥 Instalación
En GitHub pulsa **Code → Download ZIP** y descomprime.

- **Chrome / Edge / Brave / Opera / Vivaldi**: abre `chrome://extensions` (Edge: `edge://extensions`) → activa **Developer mode** → **Load unpacked** → elige la carpeta `chrome/` o `edge/`.
- **Firefox** 140+: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json` (temporal, vuelve a cargarlo tras reiniciar).
- **iPhone / iPad (recomendado)**: instala desde archivo en el navegador Orion (sin descomprimir): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad (Safari)**: app Userscripts con el archivo: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: Mises Browser → Extensions → Developer mode → instalar desde zip: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **Bookmarklet** (sin instalar): copia el código de [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ Atajos de teclado
| | |
|---|---|
| `Space` / `Alt + S` | Iniciar / pausar |
| `Shift + ↑` / `Shift + ↓` | Velocidad ±20 px/s |
| `Alt + H` | Mostrar / ocultar MiniTool |
| `Esc` | Detener |

## ☕ Apoya el proyecto
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 Licencia
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
