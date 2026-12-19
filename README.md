# Sub Shield Kit · Money Shield — 구독·고정지출 방어 & 현금흐름·비상금·목표저축 방어 키트

구독·고정지출과 현금흐름을 스프레드시트로 관리하는 템플릿의 원페이지 판매 랜딩입니다.

- 한국어 랜딩: `index.html` — https://jisu1989.github.io/sub-shield-kit/
- English landing: `en.html` — https://jisu1989.github.io/sub-shield-kit/en.html
- 무료 계산기 `#calc` — 한국어(원 기준) / English(USD 기준: Netflix · Spotify · ChatGPT Plus · iCloud+ · Amazon Prime · Other)

## 상품과 가격 (Gumroad · USD)

| 상품 | 가격 | 링크 |
|---|---|---|
| 상품 2호 — 구독·고정지출 새는 돈 방어 키트 (SubShield Kit) | $9 | https://jisuoh.gumroad.com/l/sub-shield-kit |
| 상품 3호 — 현금흐름·비상금·목표저축 방어 키트 (Cashflow & Goal Shield Kit) | $9 | https://jisuoh.gumroad.com/l/cashflow-goal-shield-kit |
| All-in-One Money Shield Bundle (상품 2호 + 3호 번들) | $15 (정가 $18) | https://jisuoh.gumroad.com/l/money-shield-bundle |

## 메모

- `index.html`(한국어) 하단 스크립트의 `CHECKOUT_URL` 상수는 상품 2호 구매 버튼에 연결되어 있습니다.
- 번들($15)과 상품 3호($9) 버튼은 각 Gumroad 링크가 직접 연결되어 있습니다.
- `index.html` 상단·하단의 `EN` 링크와 `en.html` 상단·하단의 `한국어` 링크로 서로 이동할 수 있습니다.
- 모든 서비스명·금액·수치는 가상의 더미 데이터입니다.

## SEO · 공유 자산 (v1.4)

- `robots.txt` — 전체 크롤링 허용 + `Sitemap: https://jisu1989.github.io/sub-shield-kit/sitemap.xml`
- `sitemap.xml` — 한국어(`/`)·영어(`en.html`) 2개 URL, `hreflang` ko/en/x-default 상호 지정
- `index.html`·`en.html` `<head>` — description·keywords·canonical·hreflang(ko/en/x-default), Open Graph(og:title·og:description·og:image·og:url 등), Twitter Card(summary_large_image), JSON-LD `Product`/`Offer` (SubShield Kit $9 · Cashflow & Goal Shield Kit $9 · Bundle $15)
- `og-image.png`(한국어)·`og-image-en.png`(English) — 1200×630 Open Graph/Twitter 공유 이미지
- 계산기(`#calc`) 바로 아래 `#after-calc` 전환 브리지 — 계산 결과를 월/연 금액으로 다시 보여주고 `$9` 단품·`$15` 올인원 번들 Gumroad 구매 버튼으로 연결
