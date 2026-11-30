<!-- Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee -->
<p align="center"><img src="images/cover.webp" width="520" alt="Untouch Flow"></p>

# Untouch Flow

[🇬🇧 English](README.md) · [🇹🇭 ภาษาไทย](README_ภาษาไทย.md) · [🇨🇳 简体中文](README_简体中文.md) · [🇭🇰 繁體中文（香港）](README_繁體中文-香港.md) · [🇹🇼 繁體中文（台灣）](README_繁體中文-台灣.md) · [🇯🇵 日本語](README_日本語.md) · **🇰🇷 한국어** · [🇸🇦 العربية](README_العربية.md) · [🇷🇺 Русский](README_Русский.md) · [🇩🇪 Deutsch](README_Deutsch.md) · [🇮🇹 Italiano](README_Italiano.md) · [🇪🇸 Español](README_Español.md) · [🇻🇳 Tiếng Việt](README_Tiếng-Việt.md) · [🇲🇾 Bahasa Melayu](README_Bahasa-Melayu.md) · [🇮🇩 Bahasa Indonesia](README_Bahasa-Indonesia.md)

**브라우저에서 손대지 않고 읽기: 만화, 웹툰, 블로그, 피드, 웹 문서.**

**개발자:** Sufarwee Dunyamat AKA SufarweeDeDev — Full Stack Developer, SEO Expert, SEM Specialist, DevOps — https://github.com/sufarwee

## ✨ 주요 기능
- **만화 모드**: 계속 스크롤하다가 '다음 화' 버튼을 찾아 자동으로 다음 화로 넘어갑니다.
- **리더 모드**: 블로그, 뉴스, AI 채팅용입니다. 끝까지 스크롤하면 멈추며 페이지를 이동하지 않습니다. 내용을 읽거나 전송하지 않습니다.
- 읽는 중에도 속도를 조절할 수 있습니다.
- **MiniTool**: 웹페이지 위에 표시되는 작은 컨트롤 바입니다.
- 만화 이미지 너비를 확대하거나 축소할 수 있습니다.
- 확장 프로그램 화면은 13개 언어를 지원합니다.

🌟 WEBTOON(`webtoons.com`)과 MANGA Plus(`mangaplus.shueisha.co.jp`)를 공식 지원합니다. PC와 모바일에서 사용할 수 있습니다.

> ⚠️ **세로 스크롤 뷰어만 지원합니다.** 페이지 넘김, 가로 보기, 책처럼 보는 방식은 지원하지 않습니다. 세로 보기로 바꿀 수 있는 사이트는 바꾼 뒤 재생하세요.

## 🧪 테스트한 사이트
2026년 11월 30일, 데스크톱 헤드리스 Chrome에서 사용자 스크립트 버전으로 테스트했습니다(설치한 확장 프로그램이 아님). 로그인이나 구매가 필요한 화는 테스트하지 않았습니다. 추가로 테스트한 사이트: up-manga, go-mangax, niceoppai

| 사이트 | 자동 스크롤 | 다음 화 자동 이동 |
|---|---|---|
| comikey.com | ✅ | ✅ |
| tappytoon.com | ✅ | ❔ 다음 화 버튼은 찾았으나 이동은 미확인 |
| creative-comic.tw | ✅ | ❔ 다음 화 버튼은 찾았으나 이동은 미확인 |
| tapas.io | ✅ | ➖ 페이지가 스스로 길어짐, 화 전환은 미확인 |
| webcomicsapp.com | ✅ | ➖ 페이지가 스스로 길어짐, 화 전환은 미확인 |
| remanga.org | ✅ | ❌ End of Series에서 멈춤 |
| mangalib.me | ✅ | ❌ 다음 화로 넘어가지 못함 |

**미지원(페이지 넘김/가로 뷰어):** shonenjumpplus.com, comic-walker.com, ganganonline.com, pocket.shonenmagazine.com, globalcomix.com, reader.mangaplaza.com

**미테스트**(연령 확인이 있거나 뷰어에 들어가지 않음): kmanga.kodansha.com, bookwalker.com.tw

*이 프로젝트는 WEBTOON 및 슈에이샤와 제휴 관계가 없으며 승인을 받지 않았습니다. 사이트가 개편되면 업데이트가 필요할 수 있습니다.*

## 📥 설치
GitHub에서 **Code → Download ZIP**을 누른 뒤 압축을 풉니다.

- **Chrome / Edge / Brave / Opera / Vivaldi**: `chrome://extensions`(Edge는 `edge://extensions`) → **Developer mode** 켜기 → **Load unpacked** → `chrome/` 또는 `edge/` 폴더 선택.
- **Firefox** 140 이상: `about:debugging#/runtime/this-firefox` → **Load Temporary Add-on...** → `firefox/manifest.json` (임시 설치이므로 다시 시작하면 다시 불러와야 합니다).
- **iPhone / iPad(권장)**: Orion 브라우저에서 파일로 설치(압축을 풀지 마세요): [`untouch-flow-orion.zip`](safari-ios/method-1-orion/untouch-flow-orion.zip)
- **iPhone / iPad(Safari)**: Userscripts 앱에서 스크립트 사용: [`manga-flow-scroller.user.js`](manga-flow-scroller.user.js)
- **Android**: Mises Browser → Extensions → Developer mode → zip 파일로 설치: [`untouch-flow-android-mises.zip`](android/untouch-flow-android-mises.zip)
- **북마클릿**(설치 불필요): 다음 파일의 코드를 복사 [`bookmarklet.txt`](bookmarklet.txt)

## 🕹️ 단축키
| | |
|---|---|
| `Space` / `Alt + S` | 재생 / 일시정지 |
| `Shift + ↑` / `Shift + ↓` | 속도 20 px/s 증감 |
| `Alt + H` | MiniTool 표시 / 숨기기 |
| `Esc` | 정지 |

## ☕ 후원
[TrueMoney](https://tmn.app.link/fJiav8etm8b)

## 📄 라이선스
[Apache 2.0](LICENSE) · [NOTICE](NOTICE) · [TRADEMARKS.md](TRADEMARKS.md)
