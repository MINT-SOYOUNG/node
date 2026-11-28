# NODE North Port — Studio SY

부산 북항의 프리미엄 스테이 **NODE North Port** 웹사이트입니다.
프레이머(Framer)로 만든 원본 사이트 `https://turquoise-calls-616054.framer.app/`의
디자인·타이포그래피·섹션 구성·문구·이미지를 그대로 살려 정적 웹(HTML/CSS/JS)으로
다시 구현한 결과물입니다.

- 라이브: https://mint-soyoung.github.io/node/
- 배포: GitHub Pages, `gh-pages` 브랜치 루트 (`.nojekyll`)

## 구성

| 경로 | 페이지 |
| --- | --- |
| `index.html` | 홈 (히어로 영상, 인트로, 서비스, 액티비티, 후기, 객실, 예약 CTA) |
| `hotel.html` | Our Hotel — 호텔 소개, 비전, 후기, 주변 명소, FAQ |
| `rooms.html` | Rooms — 전체 객실 목록 |
| `rooms/tide-penthouse.html` | Tide Penthouse 상세 |
| `rooms/horizon-suite.html` | Horizon Suite 상세 |
| `rooms/north-port-deluxe.html` | North Port Deluxe 상세 |
| `rooms/harbor-standard.html` | Harbor Standard 상세 |
| `restaurant.html` | Restaurant — 운영 시간, 오늘의 메뉴 |
| `events.html` | Events — 정기 이벤트, 프라이빗 이벤트 |
| `experience.html` | Facilities & Services — 부대시설 9종 |
| `contact.html` | Contact — 연락처, 문의 폼 |
| `404.html` | 존재하지 않는 주소 안내 |

```
assets/
  css/style.css      스타일 (디자인 토큰, 반응형, 애니메이션)
  js/main.js         내비게이션·메뉴 오버레이·스크롤 리빌·FAQ 아코디언
  fonts/             DM Serif Display, Zodiak, Hedvig Letters Sans (woff2)
  img/               사이트 이미지 43종 (프레이머 원본 해상도, WebP q92)
  video/hero.mp4     홈 히어로 배경 영상
```

## 브랜드 기준

`assets/css/style.css` 맨 위 `:root`에 모아 둔 값입니다. 색은 크림·샌드·골드 계열로 좁혔습니다.

| 토큰 | 값 |
|---|---|
| `--cream` | `#faf2e6` |
| `--cream-2` | `#f0e7d6` |
| `--off-white` | `#f3efe7` |
| `--paper` | `#ffffff` |
| `--ink` | `#1e1e1e` |
| `--ink-soft` | `#4a4a4a` |
| `--muted` | `#a4a4a4` |
| `--gold` | `#8b6b30` |
| `--sand` | `#d7be8e` |

| 역할 | 서체 |
|---|---|
| 세리프 (제목·인용) | DM Serif Display |
| 디스플레이 (워드마크) | Zodiak 300 · 400 |
| 본문 | Hedvig Letters Sans |

세 서체 모두 `assets/fonts/`에 woff2로 넣어 외부 CDN 없이 같은 화면이 나옵니다.
여백은 `--pad: clamp(20px, 6.8vw, 132px)`, 헤더 높이는 `--nav-h: clamp(72px, 5.6vw, 106px)`로 화면 폭에 따라 따라갑니다.

## 구현 포인트

- 프레이머 원본의 11개 페이지와 404 안내를 정적 HTML로 옮겼습니다. 페이지마다 공통 헤더·메뉴 오버레이·푸터를 같은 마크업으로 두고 CSS 한 장을 공유합니다.
- 이미지 43종을 원본 해상도 그대로 WebP(q92)로 내려받아 11MB 안에 담았습니다. 화면 폭에 따라 다른 컷이 필요하면 같은 이름 규칙으로 교체하면 됩니다.
- 원본 프레이머 사이트에서 객실 카드가 연결하던 `/rooms/{객실}` 주소가 404였습니다. 링크가 깨지지 않도록 같은 디자인 톤으로 객실 상세 4종을 새로 구현했습니다.
- 스크롤 리빌은 `IntersectionObserver`, 모바일 메뉴는 오버레이 + ESC 닫기, 호텔 페이지 FAQ는 한 번에 하나만 열리는 아코디언으로 동작합니다.
- 문의 폼은 정적 사이트라 서버가 없어, 제출하면 화면에서 접수 안내만 보여 줍니다.
- 예약 버튼은 원본과 동일하게 Booking.com으로 연결됩니다.

## 로컬에서 보기

```bash
# 정적 파일이므로 별도 빌드가 필요 없습니다.
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

## 배포

GitHub Pages, `gh-pages` 브랜치 루트를 게시합니다.

- 주소: https://mint-soyoung.github.io/node/
- 현재 설정: **Settings → Pages → Source: Deploy from a branch → Branch: `gh-pages`, Folder: `/ (root)`**
- 내용은 `main`과 동일합니다. 수정 사항을 반영하려면 `main`에 커밋한 뒤
  `git push origin main:gh-pages` 로 배포 브랜치를 갱신하면 됩니다.

## 참고

- 폰트와 이미지는 원본 사이트에서 사용 중인 리소스를 내려받아 `assets/` 안에 두었습니다.
  외부 CDN에 의존하지 않으므로 오프라인에서도 동일하게 보입니다.
- `404.html`은 GitHub Pages가 없는 주소에 자동으로 내보내는 페이지입니다. 홈·Rooms·Contact으로 돌아가는 링크를 두었습니다.
