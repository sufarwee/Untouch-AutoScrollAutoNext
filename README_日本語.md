<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · **🇯🇵 日本語** · [🇰🇷 한국어](README_한국어.md) · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**ブラウザでの読書をハンズフリーに。マンガ、ウェブトゥーン、ブログ、フィード、ウェブ上の文書に対応します。**

**作者:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ できること
- **マンガモード**：連続スクロールし、「次の話」ボタンを見つけて自動で次の話へ進みます。
- **リーダーモード**：ブログ、ニュース、AIチャット向け。最後までスクロールすると停止し、ページ移動はしません。内容の読み取りや送信も行いません。
- 読みながら速度を調整できます。
- **MiniTool**：ページ上に表示される小さな操作バーです。
- マンガ画像の表示幅を拡大・縮小できます。
- 拡張機能の画面は13言語に対応しています。

🌟 WEBTOON（`webtoons.com`）と MANGA Plus（`mangaplus.shueisha.co.jp`）に正式対応。パソコンでもスマートフォンでも使えます。

> ⚠️ **縦スクロール表示のビューアのみ対応です。** ページめくり、横読み、本のような表示には対応していません。縦読みに切り替えられるサイトでは、切り替えてから再生してください。

## 🧪 動作確認したサイト
2026年11月30日に、デスクトップ版ヘッドレス Chrome とユーザースクリプト版で確認しました（インストールした拡張機能ではありません）。ログインや購入が必要な話は確認していません。ほかに確認済み：up-manga、go-mangax、niceoppai

| サイト | 自動スクロール | 次の話へ自動移動 |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ 次の話ボタンは検出、移動は未確認 |
| creative-comic.tw | ✅ | ❔ 次の話ボタンは検出、移動は未確認 |
| tapas.io | ✅ | ➖ ページが自動で延長される。話の切り替えは未確認 |
| webcomicsapp.com | ✅ | ➖ ページが自動で延長される。話の切り替えは未確認 |
| remanga.org | ✅ | ❌ End of Series で停止 |
| mangalib.me | ✅ | ❌ 次の話へ移動できない |

**未対応（ページめくり・横読みビューア）：** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**未確認**（年齢確認がある、またはビューアを開いていない）： kmanga.kodansha.com, bookwalker.com.tw

*本プロジェクトは WEBTOON および集英社とは提携しておらず、公認も受けていません。サイトの仕様変更により更新が必要になる場合があります。*

## 📥 インストール
GitHub で **Code → Download ZIP** を選び、解凍します。

- **Chrome / Edge / Brave / Opera / Vivaldi**：`chrome://extensions`（Edge は `edge://extensions`）を開き、**Developer mode** を有効にして **Load unpacked** から `chrome/` または `edge/` フォルダを選びます。
- **Firefox** 140以降：`about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json`（一時的な読み込みのため、再起動後は再度読み込みます）。
- **iPhone / iPad（推奨）**：Orion ブラウザでファイルからインストール（解凍しないでください）: [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad（Safari）**：Userscripts アプリでスクリプトを使用: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**：Mises Browser → Extensions → Developer mode → zip ファイルからインストール: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **ブックマークレット**（インストール不要）：次のファイルのコードをコピー [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ キーボードショートカット
| | |
|---|---|
| `Space` / `Alt + S` | 再生／一時停止 |
| `Shift + ↑` / `Shift + ↓` | 速度を20 px/s 増減 |
| `Alt + H` | MiniTool の表示／非表示 |
| `Esc` | 停止 |

## ☕ 開発を支援
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 ライセンス
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
