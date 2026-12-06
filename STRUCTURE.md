# STRUCTURE · ninibelle-sample (v0.1 · 원페이지 · Beige Monogram)

```
ninibelle-sample/
├─ index.html                    단일 파일(CSS · JS 인라인) · lang="ko"
├─ wrangler.toml                 name = ninibelle-sample → ninibelle-sample.lgt3232.workers.dev
├─ .assetsignore                 img/ · _old/ · 문서 · _deploy 배포 제외
├─ nb-playfair-v01.woff2         영문 세리프(Playfair Display 400–500 · 라틴만)
├─ nb-playfair-italic-v01.woff2  영문 이탤릭
├─ nb-pretendard-v01.woff2       본문 · 한글(Pretendard 300–600)
├─ nb-mark.png                   NB 모노그램(#59 · 투명 · 먹색)
├─ nb-hero.webp                  히어로 눈매(#19 · 4:5)
├─ nb-card.webp                  명함(#45 · 4:5)
├─ nb-look1–6.webp               Looks(#53 · #16 · #79 · #42 · #9 · #64 · 1:1)
├─ og-nb.jpg · favicon.png
├─ img/                          원본 125장 + _원문.md (배포 제외)
└─ CHANGELOG.md / STRUCTURE.md (레포에 안 올림 · R-38)
```

## 섹션 순서
헤더(모노그램 + NINIBELLE · `.snav`) → 히어로(베이지 · 모노그램 + h1 + 버튼 + 사진) → `#about`(문장 + 3줄 + 명함) → `#looks`(6) → `#menu`(띠 · 연장 / 펌 / 눈썹 등) → `#booking`(문장 + 버튼 3 + 안내 4) → `#visit`(띠 · 정보 + 지도) → 푸터 + `.quick`(네이버 예약 · 카카오 · 길찾기).

## 규칙
- 색: 베이지 #E6DDD6 · 크림 #F4EFEA · 먹 #2B2521 · 보조 #5E544D · 선 #CFC4BB · 포인트 색 없음.
- 템플릿 기본 `figure{margin:0}`(R-84) · 인쇄 리빌 `transition:none`(R-85) · 한글이 든 이탤릭 없음(「belle」만 `<i>`).
- `p:not([class])`(R-62/64) · 헤더 불투명(R-61) · 앵커 112/78(R-60) · `.snav`(R-59) · `is-in`(R-57) · R-25 앵커(R-68) · 899.98(R-70) · 시간 nw(R-74) · 지도 좌표(R-75) · 네이버 예약 = /ticket(R-77 · R-79) · @핸들 nw(R-82) · 모서리 2px.
- 나타나기: 902디자인 방식 · 리빌 안 absolute는 `.points li::before`뿐(li가 relative).

## 링크
- 네이버 예약 m.place.naver.com/place/1755026388/ticket(메인) · 카카오 pf.kakao.com/_AtUMn · 전화 0507-1308-1295 · 주차 안내 블로그 m.blog.naver.com/ninibelle-/223719941608 · 인스타 @ninibelle._ · @ninibelle_brow
