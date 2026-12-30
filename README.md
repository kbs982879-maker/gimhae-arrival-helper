# Gimhae Airport (PUS) Arrival Helper — 프로토타입 README

김해공항(PUS)에 내린 외국인 여행자가 **목적지 · 착륙 시각 · 인원/짐/교통카드**만 고르면, 10초 안에 **지금 탈 수 있는 교통편 · 그룹 총액 · 00:09 경전철 함정 경고 · 택시 기사 제시용 큰 한글 카드**를 보여 주는 단일 HTML 도구입니다.
외부 라이브러리·이미지·폰트·네트워크 요청 0회. 인터넷이 끊겨(비행기 모드) 있어도 파일 하나만 열면 동작합니다.

- 파일: `downloads/gimhae-arrival-helper/index.html` (약 72KB, HTML + CSS + Vanilla JS 한 파일)
- 미리보기 캡처:
  - `preview/01-mobile-light-top.png` — 390×844 라이트, 첫 화면(헤더·Hero·Step 1·Step 2)
  - `preview/02-mobile-late-night-trap.png` — 390×844 다크, 착륙 22:45 + 수하물 50분 → 23:35 출발 가능 → **00:09 함정 배너 + 택시 단독 추천**
  - `preview/03-mobile-taxi-card-modal.png` — 390×844 라이트, 해운대 행 택시 기사 제시용 모달
- 짝 글: K-Wave Guide 48호 `https://kwaveguide.blogspot.com/2026/12/gimhae-airport-to-busan-2026-2027-light-rail-limousine-taxi-fares.html`
- 기준 시점: **Last checked: Dec 2026 (guide data 30 December 2026)**
- 톤: 자매 도구 `downloads/korea-payment-auth-rescue/index.html`와 동일한 라이트/다크 토큰·모바일 우선 560px 컬럼·라운드 카드·pill 배지·큰 한글 모달.

---

## 1. 화면 구성

| 영역 | 내용 |
|---|---|
| **헤더** | 로고·제목(Gimhae Airport (PUS) Arrival Helper)·byline·🌙/☀️ 테마 토글(고정) |
| **Step 1 목적지** | 서면 · 해운대 · 광안리 · 부산역 · 남포동 5개 타일. 각 타일: 이모지, T-money 기준 편도 요금(₩1,600/₩1,800), Line 2/1 역번호 |
| **Step 2 착륙 시각 + 버퍼** | `<input type="time">`(KST) + 버퍼 3종(`25 min No checked bags` / `50 min Checked bags` / `75 min Busy arrival`) → **Ready to leave 시각 자동 계산**(자정 넘으면 "next day" 표시) |
| **Step 3 인원·짐·결제** | Travellers 1–4 · Luggage(`Carry-on only` / `Checked suitcases`) · Transit card(`Have T-money` / `No transit card`) |
| **결과 카드** | ① 상태 배지(Ready HH:MM, 목적지, 인원, 짐, 카드) + 계산식("Landed 14:00 + 50 min … ready to leave at 14:50") ② **함정 배너**(해당 시각대에만) ③ **Your move at HH:MM**(1순위 추천 + 이유 + 🚕 Show the driver card 버튼) ④ **3픽 카드**(🏆 Best overall / 💰 Best value / 😌 Easiest — 같은 교통편이면 라벨을 합쳐 표시) ⑤ **All options**(가능한 교통편은 점수순, 불가 옵션은 뒤에 흐리게) |
| **접이식 정보 3종** | 🕐 Last-ride clock · 🧳 Left luggage(짐보관 요금) · 🧭 Where to stand & how to pay |
| **가이드 박스** | K-Wave Guide 48호 · Start Here · Korea Payment & Auth Rescue · 홈 링크 + 빈 제휴 슬롯 2개 |
| **푸터** | Last checked 문구 + 비제휴 고지 + (est.) 정의 |
| **택시 카드 모달** | 전체화면(100dvh). 큰 한글 → 로마자 → 영문 → 메모. 문구 칩 9개로 큰 카드 교체, `📋 Copy Korean text`(현재 문구), `Copy all key phrases`(5개 묶음 복사), `Close`/`Done`/Esc |

### 결과 카드에 표시되는 교통편
1. **🚆 Light rail + Line 2**(또는 Lines 2 & 1) — 경전철 공항역→사상역 + 지하철
2. **🚌 Limousine 1(해운대) / Limousine 2(서면)** — 나머지 3개 목적지는 **❌ No limousine** 카드로 "어떤 시간에도 없다"고 명시
3. **🚏 City bus 307**(해운대만) — ₩1,550, 05:15–23:20, Domestic Terminal Platform 2, 캐리어 불가
4. **🚕 Taxi · Regular** — 24시간, KAC 주간 참고요금 + 심야 할증 자동 반영, 카드 모달 버튼 포함

각 카드: 아이콘 · 이름 · 부제 · 상태 pill(✅/⚠️/❌) · 총액(+1인당) · 한 줄 요약 · 근거 메모 2~4줄.

---

## 2. 검증된 데이터 (2026-12-30, 48호 기준)

### 2-1. 경전철(BGL) + 부산 지하철
| 목적지 | 역 | T-money | 현금(1회권, 환승 미결합) | 차내 시간 | 환승 | 마지막 안전 탑승 컷오프 |
|---|---|---|---|---|---|---|
| 서면 | Line 2 · 219 | ₩1,600 | ₩3,400 | 약 22분 | 1 (사상) | **23:30** |
| 해운대 | Line 2 · 203 | ₩1,800 | ₩3,600 | 약 52분 | 1 (사상) | **23:30** |
| 광안리 | Line 2 · 209 | ₩1,800 | ₩3,600 | 약 40분 **(est.)** | 1 (사상) | **23:30** |
| 부산역 | Line 1 · 113 | ₩1,800 | ₩3,600 | 약 32분 | 2 (사상, 서면) | **23:15 (est.)** |
| 남포동 | Line 1 · 111/112 | ₩1,800 | ₩3,600 | 약 36분 | 2 (사상, 서면) | **23:15 (est.)** |

- 경전철: 공항역→사상 **첫차 05:33 / 막차 00:09**(사상 ~00:16 도착), 낮 배차 4–8분. 반대 방향(김해) 막차 23:47.
- 부산 2호선 사상역 장산행 **막차 23:45**, 1호선 서면역 부산역/남포 방향 **막차 23:44**.
- **23:30 컷오프**는 48호의 문장 "Through the doors before 23:30, the light rail plus Line 2 still reaches Seomyeon and Haeundae"을 그대로 사용.
- **23:15 컷오프(2환승)**는 도구가 둔 보수적 추정치(est.): 23:44 서면 1호선 막차를 타려면 23:45 사상 2호선 막차보다 한 편 앞선 2호선에 올라야 함 → 공항역 개찰구를 23:15까지 통과하는 것을 안전선으로 표시.
- 30분 이내 환승 무료(최고 단일요금만 지불), 현금 1회권은 결합 불가(₩1,700 + ₩1,700–1,900). 2025-09-19 기존 ₩500 현금 환승료는 폐지됐지만 현금 무료 환승은 여전히 없음 → 문구에 반영.

### 2-2. 공항 리무진 (2026-01-05 개편, 현금 불가)
| 노선 | 요금 | 운행 | 배차 | 소요 | 정류장 |
|---|---|---|---|---|---|
| 리무진 1 해운대·기장 | ₩9,500 (청소년 ₩7,600 · 어린이 ₩4,800) | 07:10–21:40, 1일 21회 (장산 7 + 기장 16) | — | ~90분(장산), 110분(기장) | 남천동 · 센텀시티 · BEXCO · 해운대해수욕장 · 장산 · 기장 |
| 리무진 2 서면·부전 | ₩6,000 (청소년 ₩4,800 · 어린이 ₩3,000) | 07:20–21:30, 1일 12회 | 70–80분 | ~50분 | 주례 · 동의대 · 서면(롯데) · 부전시장 · 부전역 |

- 탑승: Platform 3 (1F), 국제선 터미널. **카드 전용(현금 X)** — 카드 결제, Bustago 앱 QR, Gate 4 근처 키오스크. 1인 2짐 30kg.
- **부산역·남포동·광안리 가는 리무진은 없음** → 도구가 ❌ 카드로 자동 안내.
- 서면 요금은 2026-01-05 ₩7,500 → ₩6,000 인하분 반영(옛 가격 오정보 교정 문구 포함).

### 2-3. 시내버스 307 (해운대·송정)
- ₩1,550 카드 / ₩1,700 현금 · 05:15–23:20 · 약 25분 간격 · Domestic Terminal Platform 2 · **캐리어 불가(20kg, 50×40×20cm)**.

### 2-4. 택시
| 목적지 | 주간 참고요금 | 종류 | 소요(대략) |
|---|---|---|---|
| 서면 | ~₩18,000 | KAC 추정 | 약 45분 |
| 남포동 | ~₩20,000 | KAC 추정 | 약 60분 |
| 해운대 | ~₩25,000 | KAC 추정 | 약 70분 |
| 광안리 | ~₩25,000 | **(est.)** | 약 70분 |
| 부산역 | ~₩16,000 (₩15,500–16,500) | **(est.)** — KAC 표 없음, 약 16km | 약 50분 |

- 기본요금 ₩4,800(2km), 이후 ₩100 / 132m 또는 33초. 팁 없음. 현금·카드·T-money 모두 가능.
- **심야 할증(타고 있는 시각 기준): 23:00–24:00 +20% · 00:00–02:00 +30% · 02:00–04:00 +20%**.
  도구는 주행 구간 [출발, 출발+소요]이 겹치는 창 가운데 **가장 높은 요율**을 적용하고 ₩500 단위로 반올림(추정치, `≈`, `(est.)` 표기).
  예: 23:00 출발 서면(45분) → 23:00–24:00 창 겹침 → +20% → ≈₩21,500. 23:35 출발 해운대(70분) → 자정 넘김 → +30% → ≈₩32,500.
- 딜럭스/점보: 기본 ₩7,500(3km), 심야 할증 없음, 5–10인승. KAC 딜럭스 추정: 서면 ₩32,400 · 남포 ₩36,000 · 해운대/광안리 ₩45,000 (부산역은 표 없음). 3–4명 + 수하물일 때만 메모로 안내.

### 2-5. 짐보관 (접이식 카드)
- Zimcarry 김해공항(국제선): 06:00–21:00(공항 디렉터리) · 06:00–21:30(Zimcarry) · 겨울(2026-12-01~2027-03-05) 22:00까지. 첫 4시간 S ₩5,000 · M ₩8,000 · L ₩10,000 (일 최대 ₩10,000/18,000/20,000). 예약 불가, 선불·환불 불가.
- Zimcarry 부산역(Exit 5 안, KTX 부산역 1F): 매일 09:00–22:00, 1일 S ₩5,000 · M ₩8,000 · L ₩10,000(소형 ₩3,000~).
- 지하철 1–4호선 사물함: 3시간 기본 ₩2,000–₩6,000(1호선) · ₩2,500–₩6,600(2호선).
- **김해공항 Zimcarry 카운터의 층수/출입구는 자료가 엇갈려 기재하지 않음**(브리프 지시).

---

## 3. 판별 로직

### 3-1. Ready to leave 시각
`ready = (landing + buffer) mod 1440` (24시간 넘으면 "next day" 배지). 모든 판정은 이 `ready`를 기준으로 합니다.

### 3-2. 교통편 상태 규칙
**경전철 + 지하철** (`cut` = 23:30, 2환승 목적지는 23:15(est.))
| 조건 | 상태 | pill |
|---|---|---|
| 05:33 ≤ R ≤ cut−25분 | 가능 | ✅ Running |
| cut−25분 < R ≤ cut | 아슬아슬 | ⚠️ Tight — last connection |
| R > cut 이고 R ≤ 00:09, 또는 R ≤ 00:09(자정 직후) | **함정** | ❌ Trap — strands at Sasang |
| 00:10 ≤ R < 05:33 | 첫차 전 | ❌ First train 05:33 |

**리무진**(서면·해운대만): R < 첫차 → ❌ First bus / R ≤ 막차−15분 → ✅ / 막차−15분 < R ≤ 막차 → ⚠️ Last bus — go now / R > 막차 → ❌ Last bus gone. 나머지 목적지는 ❌ No limousine(비운행).
**버스 307**(해운대만): 같은 시간 규칙 + **짐이 무거우면 ⚠️ Carry-on only**(추천 후보에서 제외).
**택시**: 항상 가능. pill은 할증 창에 따라 `☀️ Day rate — no surcharge` / `🌙 Night +20% (est.)` / `🌙 Late-night +30% (est.)` / `🌅 Early-morning +20% (est.)`.

### 3-3. 00:09 함정 배너 (R이 23:15–00:10일 때 자동)
- **edge** (23:15 ≤ R ≤ cut): "⚠️ Last-connection window — HH:MM … 23:15–23:30 danger zone. Be through the Airport station gate before 23:30 … If you miss it, the 00:09 last light rail only reaches Sasang — after the last Line 2 toward Seomyeon & Haeundae (23:45) has gone."
- **hard** (cut < R ≤ 00:09, 또는 자정 직후 00:00–00:09): "🚨 The 00:09 light-rail trap — The last light rail leaves Airport at 00:09 — in N min — but it only gets you to Sasang around 00:16. The last Line 2 … left Sasang at 23:45, and the last Line 1 left Seomyeon at 23:44. You would be stranded at a closed transfer. Take a taxi."
- **gone** (00:09 < R ≤ 00:10): "The 00:09 last light rail has just left — and it only reached Sasang around 00:16 anyway…"
- 배너 하단 줄: `Taxi now: ≈₩XX,XXX total (est.) · ~N min to {dest}. No night bus exists in Busan.`

### 3-4. 추천 3종
가능한 옵션에 점수(낮을수록 좋음)를 매깁니다 (`scoreOption`).
```
점수 = min(1인당금액 / 20,000, 1) × 40          // 비용
     + min(소요분, 120) / 90 × 20               // 시간
     + 환승·승하차 부담 (경전철 1환승 6 · 2환승 12 · 리무진 8 · 307번 10 · 택시 0)
     + 짐 무거움 페널티 (경전철 1환승 30 · 2환승 48 · 307번 30)
     + 아슬아슬 페널티 8
```
- **🏆 Best overall** = 최저 점수
- **💰 Best value** = 가능한 옵션 중 그룹 총액 최저 (동액이면 점수순)
- **😌 Easiest** = Best가 택시가 아니면 택시, Best가 택시면 그다음 점수의 비택시 옵션(없으면 택시)
- 같은 옵션이 여러 라벨을 받으면 카드 하나에 라벨을 합쳐(`🏆 Best overall · 💰 Best value`) 보여 주고, 3개가 모두 같으면(예: 03:30·23:35) 1장 전체폭 카드가 됩니다.
- 비용은 옵션마다 **총액 + (n>1일 때) 1인당**을 함께 표시. 택시는 차량 요금 총액(1인당 = 총액÷인원).

### 3-5. 판단 근거로 남겨 둔 선택 (브리프 재량 범위)
- 2환승 목적지(부산역·남포) 컷오프 **23:15(est.)** — 1호선 서면 23:44 막차를 반영한 보수적 추정.
- 광안리 경전철 **~40분(est.)**, 버스 307 **~60분(est.)** — 공식 표에 없는 값이라 `(est.)` 표기, 307은 점수 계산에만 사용.
- 00:02 사상→전포 2호선(서면 도달, 1호선 미연결)은 접이식 "Last-ride clock" 각주에만 적고 추천에는 반영하지 않음 — 48호의 규칙("23:30 전 통과 아니면 택시") 유지.
- 택시 심야 할증은 주행 중 최고 요율 적용 후 ₩500 반올림(추정).
- 00:00–04:00대에는 택시만 가능하므로 "Best overall·Value·Easiest"가 모두 택시 1장으로 합쳐짐.

---

## 4. 택시 기사 제시 카드 문구 (로마자 전수 점검)

| # | 큰 한글 | 로마자(Revised Romanization) | 영문 |
|---|---|---|---|
| 목적지·서면 | 서면역으로 가 주세요 | Seomyeon-yeok-euro ga juseyo | To Seomyeon Station, please. |
| 목적지·해운대 | 해운대해수욕장으로 가 주세요 | Haeundae haesuyokjang-euro ga juseyo | To Haeundae Beach, please. |
| 목적지·광안리 | 광안리 해수욕장으로 가 주세요 | Gwangalli haesuyokjang-euro ga juseyo | To Gwangalli Beach, please. |
| 목적지·부산역 | 부산역으로 가 주세요 | Busan-yeok-euro ga juseyo | To Busan Station (KTX), please. |
| 목적지·남포동 | 남포동 자갈치시장으로 가 주세요 | Nampo-dong Jagalchi sijang-euro ga juseyo | To Jagalchi Market, Nampo-dong, please. |
| 카드 결제 | 카드로 계산할게요 | Kadeu-ro gyesanhalgeyo | I'll pay by card. |
| 영수증 | 영수증 주세요 | Yeongsujeung juseyo | Please give me a receipt. |
| 트렁크 | 트렁크 열어 주세요 | Teureongkeu yeoreo juseyo | Please open the trunk. |
| 정차 | 여기서 세워 주세요 | Yeogiseo sewo juseyo | Please stop here. |
| 지하철역 하차 | 지하철역에서 내려 주세요 | Jihacheollyeok-eseo naeryeo juseyo | Please drop me at the subway station. |
| 짐 도움 | 짐 좀 도와주시겠어요? | Jim jom dowajusigesseoyo? | Could you help me with my luggage? |
| 잠시 대기 | 잠시만 기다려 주세요 | Jamsiman gidaryeo juseyo | Please wait a moment. |
| 감사 | 감사합니다 | Gamsahamnida | Thank you. |

- 모달 기본 카드 = 선택한 목적지. 칩을 누르면 큰 카드가 바뀌고, `📋 Copy Korean text`는 현재 카드의 한글+로마자+영문을 클립보드로 복사(토스트 표시, `execCommand` 폴백). `Copy all key phrases`는 목적지·카드·영수증·트렁크·감사 5개를 한 번에 복사.
- 접근성: `role=dialog aria-modal`, 열 때 Close로 포커스, 닫을 때 원래 버튼으로 복귀, Esc 닫기, Tab 순환, `lang="ko"`.

---

## 5. 파일 구조 (수정 위치)

`index.html` 안 JS는 주석 `1.`~`10.` 섹션으로 구분되어 있습니다.

| 주석 섹션 | 내용 | 주로 고칠 때 |
|---|---|---|
| `1. LINKS` | K-Wave Guide 48호·Start Here·Rescue·홈 URL (HTML 앵커와 동일) | 링크 변경 |
| `2. DATA` | `CHECKS`(막차·컷오프·버스·할증 창) · `DESTS`(목적지 5종: rail/limo/taxi/card) · `BUFFERS` · `PHRASES` | 요금·시각·문구 |
| `3. STATE & HELPERS` | `state`(기본: 서면·14:00·버퍼 50·1명·Checked suitcases·T-money), `fmt`, `money`, `surchargeFor` | 기본값·표기 |
| `4. ENGINE` | `scoreOption` · `computePlan` (옵션 생성 → 가격/점수 → best/value/easiest → 함정 배너 → why → picks → level) | 정책 변경 시 해당 분기 |
| `5. RENDER inputs` | 타일·버퍼 그리드·칩·문구 칩 생성, `syncInputs` | 입력 UI |
| `6. RENDER result` | 결과 카드 HTML 템플릿 | 결과 마크업 |
| `7. MODAL` | 문구 조회·표시·열기/닫기·복사·토스트 | 카드 문구 동작 |
| `8. THEME` | `prefers-color-scheme` + 토글(`localStorage` `gha-theme`) | 색 토큰 |
| `9. EVENTS` | 클릭 위임(목적지·버퍼·인원·짐·카드·모달·테마), time 입력(input/change), Esc·Tab | 이벤트 |
| `10. INIT` | 렌더·동기화·테스트 훅 `window.__GHA` | — |
| CSS | `<style>` 최상단. 색은 `:root` 변수 + 다크 2곳(`@media` / `[data-theme="dark"]`) | 색·간격 |

### 자주 하는 수정 3가지
1. **요금·막차 바뀌면** — `CHECKS`의 `firstBGL/lastBGL/tightMin/trapFrom/trapTo/surcharge` 와 `DESTS[].rail.card/cash/cut`, `DESTS[].limo.first/last/fare`, `DESTS[].taxi.day`만 고칩니다. 배너·추천·픽·모달이 자동 반영됩니다.
2. **문장 바꾸려면** — 경전철/리무진/307/택시 상태 문구는 `computePlan` 안 각 블록의 `railWhen / lWhen / bWhen / tLines`, 추천 이유는 `whyFor()`, 배너는 `trapKind` 분기에서 수정.
3. **택시 카드 문구 추가** — `PHRASES`에 `{id, chip, ko, rom, en, note}` 한 개 추가하면 칩·큰 카드·복사가 자동 연결됨(목적지 카드는 `DESTS[].card`).

---

## 6. 제휴 슬롯 (가짜 제휴 코드 없음)

가이드 박스 안의 점선 박스 `div[data-affiliate-slot]`가 교체 지점입니다. 프로토타입에는 링크·코드가 전혀 없습니다.

| 슬롯 키 | 위치 | 예정 파트너(제안 단계) |
|---|---|---|
| `airalo-esim` | 가이드 박스 | Airalo eSIM (Travelpayouts 경유, 데이터 전용) |
| `trip-com-transit` | 가이드 박스 | Trip.com 공항 픽업·교통 패스 |

**연결 방법**: `index.html`의 `data-affiliate-slot="…"` 박스를 `<a class="deep" href="실제_링크" target="_blank" rel="sponsored noopener">…</a>`로 바꾸고, 같은 박스 또는 푸터에 제휴 고지(Disclosure)를 추가합니다.
> 주의: `airalo-esim`은 데이터 전용 eSIM(한국 번호 없음)입니다. 010 번호가 필요한 사용자는 음성/SMS 가능 상품으로 연결하세요.

---

## 7. 검증 결과 (2026-12-30, Playwright + Chromium headless, file://)

| 검증 | 방법 | 결과 |
|---|---|---|
| 로딩·런타임 | 390×844 로드, `pageerror`/`console.error` 수집 | **0건** |
| 외부 요청 | `request` 이벤트 전수 기록 | 파일 자신(`file://…index.html`) **1건 외 0건** (favicon은 `data:`로 차단, 외부 script/link/img 0) |
| 엔진 전수 스윕 | 1분 단위 1,440분 × 목적지 5 × 설정 4(1명·캐리·T-money / 2명·수하물 / 4명·캐리 / 1명·수하물·카드없음) = **28,800 케이스** | 불변식 위반 0 (가능 옵션 존재, best/value/easiest ∈ 가능, value=최저 총액, 택시 ₩500 반올림, 배너 창 일치, 배너 문구에 00:09·23:45·23:44 포함, 픽 라벨 3종, total=pp×n) |
| 경계 시각 DOM 검증 | **14:00 · 21:20 · 21:50 · 23:00 · 23:35 · 00:05 · 03:30 × 5 목적지 = 35 조합**을 실제 UI(착륙 시각 입력+버퍼 50분)로 조작, 경전철 pill·배너 유무 기대값과 대조 | **35/35 일치**, 결과 HTML에 `undefined`/`NaN` 없음 |
| 세부 경계 | 05:32/05:33, 22:50/22:51, 23:05/23:06, 23:15/23:16, 23:30/23:31, 00:09/00:10/00:11, 리무진 21:15/21:30·21:25/21:40, 307번 23:05/23:20, 할증 22:15/22:16·23:15/23:16·00:00·02:00·04:00 | 모두 설계대로 (23:15~00:10만 배너, 23:30(1환승)/23:15(2환승) 컷오프, 자정 넘는 주행 +30%) |
| 반응형 | 320 · 360 · 390 · 430 · 768 · 1200px × 상태 6종 + 모달 | 가로 넘침 0 (`scrollWidth ≤ innerWidth`) |
| 라이트/다크 | 시스템 다크 자동 + 토글(클릭 → `data-theme=dark`, `localStorage.gha-theme=dark`) | 정상 |
| 모달 | 열기(포커스 Close) → 문구 칩 교체 → 복사(클립보드 실제 값 확인: `트렁크 열어 주세요\nTeureongkeu yeoreo juseyo\nPlease open the trunk.`) → 묶음 복사 5문구 → Esc 닫기(포커스 버튼 복귀) | 정상 |
| 자정 넘김 | 착륙 23:40 + 50분 → ready 00:30 "(next day)" 표시 | 정상 |
| 정적 점검 | id 27개 중복 0, aria/for 참조 누락 0, `type` 없는 button 0, `node --check` 통과 | 통과 |
| 스크린샷 | `preview/01…03` (390×844, DPR 2) + 검증용 320/1200/다크/접이식 캡처 | 확인 |

검증 스크립트: `tool-results/gha-checks/` (`test_eng.py` · `test_matrix.py` · `test_ui.py` · `test_layout.py` · `test_boundary_dom.py` · `shots.py` — 7일 후 자동 정리됨).

### 경계 시각 결과 요약 (n=1 · 캐리어 · T-money, 1환승 목적지 / 2환승 목적지)
| Ready | 1환승(서면·해운대·광안리) | 2환승(부산역·남포) | 배너 |
|---|---|---|---|
| 14:00 | 경전철 ✅ · 리무진 ✅ · 307 ✅ · 택시 주간 | 동일 | — |
| 21:20 | 경전철 ✅ · 리무진 서면 ⚠️/해운대 ✅ · 307 ✅ | 동일 | — |
| 21:50 | 경전철 ✅ · 리무진 ❌ · 307 ✅ | 동일 | — |
| 23:00 | 경전철 ✅ (23:05 전) · 리무진 ❌ · 307 ✅ · 택시 +20%(자정 넘으면 +30%) | 경전철 ⚠️ Tight | — |
| 23:35 | 경전철 ❌ Trap · 택시만 (≈₩23,500 서면 / ₩32,500 해운대 · +30%) | 경전철 ❌ Trap · 택시만 | 🚨 hard |
| 00:05 | 경전철 ❌ Trap (00:09 4분 후) · 택시만 | 동일 | 🚨 hard |
| 03:30 | 경전철 ❌ 첫차 05:33 · 리무진 ❌ · 307 ❌ · 택시만 (+20%) | 동일 | — |

---

## 8. 월 1회 확인 체크리스트 (Last checked 갱신용)

- [ ] BGL 공항→사상 첫차 05:33 / 막차 00:09(사상 ~00:16), 배차 4–8분
- [ ] 2호선 사상 장산행 막차 23:45 / 1호선 서면 막차 23:44
- [ ] T-money 1,600(서면)·1,800(그 외) / 현금 3,400·3,600 / 30분 무료 환승 유지
- [ ] 리무진 1: ₩9,500, 07:10–21:40, 21회 / 리무진 2: ₩6,000, 07:20–21:30, 12회 / 카드 전용 / 부산역·남포·광안리 노선 없음
- [ ] 307번: ₩1,550(카드)·₩1,700(현금), 05:15–23:20, 캐리어 규정
- [ ] 택시 기본 ₩4,800, 심야 23–24 +20% · 00–02 +30% · 02–04 +20%, KAC 주간 참고요금(18,000/20,000/25,000)
- [ ] Zimcarry 공항·부산역 영업시간·요금 (겨울 22:00 마감은 2027-03-05까지)
- [ ] 바뀐 값이 생기면 `CHECKS`/`DESTS`만 고치고 이 README의 표와 푸터의 "Last checked"를 갱신

---

## 9. 남은 작업 (메인 에이전트 전달용)

1. **배포·상호 링크**: 이 도구는 아직 정적 호스팅에 올라가 있지 않습니다. `korea-payment-auth-rescue`처럼 GitHub Pages에 올리면(예: `https://kbs982879-maker.github.io/gimhae-arrival-helper/`) ① 48호 글 본문에 도구 링크, ② Rescue 도구 푸터/추천 박스에 역링크를 추가하면 "상호 링크"가 완성됩니다. 도구 안에는 이미 기존 3개 URL(48호·Start Here·Rescue)이 연결되어 있습니다.
2. **제휴 슬롯**: 파트너 코드가 준비되면 `data-affiliate-slot` 두 곳(airalo-esim, trip-com-transit)을 실제 링크+고지로 교체.
3. 새해 전날(12/31) 광안리·해운대 택시 품귀는 도구에 넣지 않았고 48호 본문에만 있음 — 필요하면 `whyFor`/배너에 1~2줄 추가 가능.
