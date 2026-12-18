# Toraki (tree2) — 개인 커미션 사이트

`index.html` 한 파일로 동작하는 정적 사이트입니다. 빌드 도구 없이 그대로 GitHub Pages에 올릴 수 있습니다.

## 구성

```
website/
├── index.html          # 사이트 전체 (HTML + CSS + JS 인라인)
├── assets/works/       # 포트폴리오 9점 (01.jpg ~ 09.jpg, 긴 변 1500px 최적화 JPEG)
├── .nojekyll           # GitHub Pages에서 Jekyll 처리 생략
└── README.md
```

- 폰트: Pretendard (jsDelivr CDN) + 시스템 고딕 폴백
- 이미지: 아트머그 CDN의 9작품 원본을 받아 1500px·JPEG(q86)로 최적화해 포함했습니다.
  원본 주소는 `index.html`의 각 작품 버튼 `data-origin` 속성에 남겨 두었습니다.

## 로컬에서 확인

```bash
python3 -m http.server -d website 8000
# 브라우저에서 http://localhost:8000 접속
```

## GitHub Pages 배포

1. GitHub에 새 저장소를 만듭니다. (예: `commission`)
2. 이 폴더의 내용을 저장소 루트에 push 합니다.
   ```bash
   cd website
   git init
   git add .
   git commit -m "Toraki commission site"
   git branch -M main
   git remote add origin https://github.com/{username}/commission.git
   git push -u origin main
   ```
3. 저장소 **Settings → Pages → Build and deployment**에서 Source를 `Deploy from a branch`, Branch를 `main` / `/ (root)`로 저장합니다.
4. 잠시 뒤 `https://{username}.github.io/commission/` 에서 열립니다.
5. X 프로필 링크와 아트머그 소개란에 이 주소를 넣습니다.

> 커스텀 도메인을 쓸 경우 저장소에 `CNAME` 파일을 추가하고 DNS를 연결합니다.

## 자주 손보는 곳

| 바꾸고 싶은 것 | 위치 |
| --- | --- |
| 기본 단가·옵션 금액 | `index.html` 하단 스크립트의 `TYPES`, `OPTIONS` 객체 + 라디오/체크박스 라벨 문구 |
| 인원 수 최대치 | 스크립트의 `Math.min(4, ...)` 과 `people >= 4` 조건 |
| 연락 가능 시간 | INTRO 정보 카드, CONTACT 하단 `.hours` |
| FAQ·유의사항 | `#faq` 섹션 |
| 작품 추가 | `assets/works/`에 이미지 추가 후 `#worksList` 안에 `.work` 버튼 복사 |
| 환율 기준 | 스크립트의 `USD_KRW`(기본 1344), `JPY_KRW`(기본 8.345) 상수 |
| 번역 문구 | 스크립트의 `I18N` 객체(한국어 원문 → 영어/일본어)와 `LOC` 객체(제목·메타·신청서 양식) |

작품 버튼 형식:

```html
<button type="button" class="work" data-full="assets/works/10.jpg" aria-label="작품 10 크게 보기">
  <span class="work-thumb">
    <img src="assets/works/10.jpg" alt="Toraki(tree2) 일러스트 포트폴리오 10" width="1180" height="700" loading="lazy" decoding="async">
  </span>
  <span class="work-tag">WORK 10</span>
  <span class="work-zoom" aria-hidden="true">크게 보기</span>
</button>
```

## 언어·통화 전환

- 헤더 오른쪽의 `KR` / `EN` / `JP` 버튼으로 전환하며, 선택은 `localStorage`(`toraki-lang`)와 URL 쿼리(`?lang=en`, `?lang=ja`)로 기억됩니다.
- 영어는 USD(`Math.round(krw / 1344)`), 일본어는 JPY(`Math.round(krw / 8.345 / 100) * 100`)로 환산해 표시합니다.
- 세로로 긴 작품(04, 07)은 버튼에 `data-pos="top"`을 주면 썸네일이 위쪽(얼굴) 중심으로 잘립니다.

## 확인이 필요한 숫자

아래 값은 기존 아트머그 페이지에서 가져온 것으로, 실제와 다르면 문구를 고쳐 주세요.

- 문의 답변율 100%, X 팔로워 2.6만, Pixiv 92작품, 평균 작업 기간 7~8일
- JPG 300dpi · 가로 3000px 이상, 수정 2회(러프 1 + 완성 80~90% 1)
- 인원 수 계산: 2인 이상일 때 1인당 기본가를 더하는 규칙으로 구현했습니다. 실제 정책이 다르면 `index.html` 스크립트의 `buildSheet`/`getState` 계산부를 수정하세요.
