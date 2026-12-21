# 나경 게임 스튜디오 🕊️

브라우저만 열면 바로 노는, 한입 크기 게임을 모아 두는 작은 게임 스튜디오입니다.

## 라이브 사이트

- 스튜디오 메인: <https://kimnk7014-web.github.io/>
- 🕊️ 비둘기 광장 살아남기: <https://kimnk7014-web.github.io/pigeon-plaza/>
- 🕊️ 비둘기 복복복: <https://kimnk7014-web.github.io/pigeon-pet/>
- 🕊️ 비둘기 간택하기: <https://kimnk7014-web.github.io/pigeon-pick/>

## 들어 있는 것

| 경로 | 설명 |
| --- | --- |
| `index.html` | 스튜디오 메인 페이지 (게임 목록·소개) |
| `pigeon-plaza/index.html` | 🕊️ 비둘기 광장 살아남기 — 순수 HTML/CSS/Canvas 2.5D 생존 게임 (외부 의존성 없음) |
| `pigeon-pet/index.html` | 🕊️ 비둘기 복복복 — 공원 벤치 비둘기 쓰담쓰담 힐링 게임 (외부 의존성 없음) |
| `pigeon-pick/index.html` (+ `park-bg.jpg`, `pigeon-*.webp`) | 🕊️ 비둘기 간택하기 — 공원 산책로에서 멍~한 비둘기를 골라 옆에 앉는 간택 게임 (외부 의존성 없음) |
| `README.md` | 이 문서 |

## 구성

- 정적 사이트입니다. 빌드 과정이나 외부 CDN, 외부 폰트가 없습니다.
- GitHub Pages가 `main` 브랜치의 루트(`/`)에서 바로 서빙합니다.
- 새 게임을 추가할 때는 `pigeon-plaza/`처럼 폴더를 하나 만들고 `index.html`을 넣은 뒤, 메인 `index.html`의 게임 카드 목록에 카드를 하나 더하면 됩니다.

## 로컬에서 보기

```bash
python3 -m http.server 8000
# http://localhost:8000/
```
