# 🔔 한·일 피규어 입고 레이더

한국 오락실(펀시티 · 짱오락실 · 와쿠와쿠 · 피규어던전)과 일본 반프레스토 신상까지 한눈에 보는 **피규어 신상 입고 레이더** 정적 웹앱입니다.

- 빌드·서버·외부 CDN 없이 `index.html` 하나로 동작합니다.
- 사진은 모두 `img/` 폴더의 로컬 파일이며, 상대 경로(`./img/...`)만 사용합니다.
- ⭐ 찜은 브라우저 `localStorage`(`radar_wish_*`)에 저장돼 기기를 떠나지 않습니다.

## 기능

- **🟢 입고됨 (현재 매장)** · **🕒 입고 예정** · **⭐ 찜** · **전체** 탭 전환
- **2단 필터: 체인 → 지점** — 펀시티/짱오락실을 고르면 지점 줄이 펼쳐지고, 각 칩에 현재 조건의 건수가 실시간으로 갱신됩니다
- **작품별 20칩** — 나루토 · 하츠네 미쿠 · 귀멸의 칼날 · 장송의 프리렌 등
- **35장 카드** — 매장 · 입고일 · 가격 · 공식 링크(인스타그램 릴스 · 뽑킹 · 덕아카이브 · 반프레스토)
- **⭐ 찜하기** — 카드의 별을 누르면 `찜` 탭과 상단 KPI에 반영(31개 이미지 카드 + 4개 이미지 없는 카드 포함 35장 전부)
- **다크 모드** 자동 지원 (`prefers-color-scheme`)
- **모바일 우선** 반응형 · 큰 글씨 · 높은 대비

## 바로 보기 (GitHub Pages)

1. 저장소 **Settings → Pages**로 이동
2. **Build and deployment → Source**에서 `Deploy from a branch` 선택
3. **Branch**를 `main` / `/ (root)`로 저장하면 1~2분 뒤
   `https://<계정명>.github.io/figure-radar/`에서 열립니다
4. 저장소를 **Public**으로 바꾸면 누구나 볼 수 있고, **Private** 상태면 저장소 멤버만 볼 수 있습니다

## 로컬에서 열기

```bash
# 저장소 루트에서
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 열기
```

또는 `index.html`을 브라우저로 바로 열어도 됩니다(상대 경로 `./img/...` 사용).

## 데이터 갱신 방법

- 새 입고는 `index.html`의 해당 위치에 `<article class="card">`를 추가/수정합니다.
  - 카드 속성: `data-id`, `data-work`, `data-chain`, `data-branch`, `data-region`, `data-status`(`now`/`soon`)
  - 토큰은 공백으로 구분해 여러 값 동시 매칭 (예: `data-work="kime madoka"`)
  - 새 지점이면 `#branch-row`에 `data-parent="<체인>"` · `data-branch="<체인>-<지점>"` 칩을 추가합니다
- 카드 사진은 `img/`에 넣고 `src="./img/파일명"`으로 연결합니다.

## 폴더 구조

```
figure-radar/
├── index.html      # 정적 웹앱 (HTML + CSS + Vanilla JS)
├── img/            # 카드 사진 31장 (jpg / webp)
├── .nojekyll       # GitHub Pages에서 파일 그대로 서빙
└── README.md
```

## 참고

- 가격·입고일·재고는 매장과 시점에 따라 달라질 수 있습니다. 방문 전 매장 전화 확인을 권해요.
- 외부 링크(인스타그램 · 뽑킹 · 덕아카이브 · 반프레스토 · 요기뽑 · 뽑아보곰 · 디시 갤러리)는 각 서비스의 공식 페이지로 연결됩니다.
