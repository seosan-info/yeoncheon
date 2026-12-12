# 연천군 생활정보 — `yeoncheon`

경기도 연천군(2읍 8면) 생활정보를 한 장에 모은 정적 사이트입니다.
`seosan-info` 지역 생활정보 사이트 공통 구조(9개 탭 · 2026-12-12 슬림화 UI)를 그대로 따릅니다.

- 주소(개통 후): `https://seosan-info.github.io/yeoncheon/`
- 상단 허브: `/gyeonggi/?me=1` (경기도 통합생활정보)
- 맨 위 띠배너: `https://seosan-info.github.io/hotdeal/` (`data-hotdeal-topbar="1"`, 모바일 41px · PC 40px)

## 탭과 수록량 (2026-12-12 기준)

| 탭 | 수량 | 출처 |
|---|---|---|
| 🏥 병의원·약국 | 77곳 (약국 25 · 보건기관 15 · 치과 13 · 한의원·한방 7 · 정형외과·외과 6 · 내과·가정의학과 5 · 피부과·비뇨기과·신경과 3 · 병원·요양병원 1 · 안과·기타 1 · 이비인후과 1) | 카카오맵 연천군 전수(군 전체 + 10개 읍·면 교차) + 건강보험심사평가원·E-Gen 진료과목·진료시간 교차(카카오 panel3) |
| 🛒 마트·편의 | 103곳 (편의점 65 · 동네마트·식자재 22 · 대형마트·슈퍼 6 · 전통시장 6 · 생활·편의 4) | 카카오맵 |
| 💪 운동·체육 | 56곳 (골프 18 · 태권도·무예 15 · 헬스·PT 13 · 공공체육·수영 7 · 요가·필라테스 3) | 카카오맵 |
| 🛝 놀이터·키즈 | 23곳 (근린공원·놀이터 23) | 카카오맵 |
| 🚗 나들이 | 567곳 (1시간 189 · 1~2시간 344 · 2~3시간 34) | 카카오맵 여행 카테고리 + OSRM 실제 도로 소요시간(연천군청 출발, ×1.03 보정) · 재인폭포·전곡선사박물관·허브빌리지·태풍전망대·열쇠전망대·고대산·임진강주상절리·동막계곡 포함 |
| 🎉 축제·공연 | 6건 (공연 3 · 축제·행사 2 · 전시 1) | 연천군시설관리공단(수레울아트홀) 공식 공연안내 3건, 전곡선사박물관 교류전 《오스트로네시아의 의복》, 철원 한탄강 얼음트레킹 축제(2027.1.16~2.14), 연천 정월대보름 민속한마당(2027.2.21) — 2026-12-12 ~ 2027-03-01 창 |
| 🎁 내주변할인 | 36개 브랜드 · 60개 지점 | 브랜드 공식 2026년 12월 이벤트 + 카카오맵 연천 매장 실측 |
| 🚌 버스노선표 | 48개 노선 · 정류장 2,565곳 | 국토교통부 TAGO(연천군 `31350`) 노선·정류장 + 경기버스정보 공개자료(노선별 경유 정류소 순서) 교차 |
| 🔥 실시간핫딜 | 12카드 | `hotdeal/deals.json` 실시간 연동, 인피드 `litt.ly/coupanghalin` 유지 |

## 파일

- `index.html` — 빌드 산출물(데이터 내장, 약 0.5MB)
- `data-clinic.js` — 병의원·약국 분리 데이터(`window.YEONCHEON_CLINIC`, 77곳)
- `routes.json` — 노선·정류장(노선도 모달, 48개 노선·2,565개 정류장)
- `guide/` — 주제별·읍·면 정적 SEO 페이지 20개(읍·면 10곳), `sitemap.xml`, `robots.txt`

## 데이터 갱신 방법

`/workspace/yc/build/` 의 수집·조립 스크립트를 씁니다.

```
python3 build/clinic_harvest.py    # 카카오맵 병의원·약국 (군 전체 + 읍·면별)
python3 build/panel_fetch.py       # 진료과목·진료시간(심평원·E-Gen)
python3 build/cat_harvest.py mart big,small,market,cvs,life
python3 build/cat_harvest.py fit public,gym,yoga,golf,martial
python3 build/cat_harvest.py park play,kids
python3 build/tago_fetch.py        # TAGO 노선·정류장 목록(31350)
python3 build/tour_harvest.py      # 나들이 후보(3시간 권역)
python3 build/kids_build.py        # OSRM 실제 소요시간 → kids_selected.json
python3 build/bus_build.py         # 노선·정류장 → routes.json
python3 build/events_build.py      # 축제·공연·전시 → events_final.json
python3 build/clinic_build2.py     # → data-clinic.js
python3 build/data_build.py        # → index.html
python3 tools/gen_guide.py         # → guide/, sitemap.xml
```

## 확인 사항

- 개인 휴대전화(`010`) 번호는 수집 단계에서 지웁니다(화면·검색·가이드 0건).
- 위치 스샷 팝업 3탭(삼성 인터넷·갤럭시 크롬·아이폰 사파리)은 카드의 `📍 가까운순` 칩을 눌러 뜨게 했고, 푸터 제보 폼은 `연천군` 프리필입니다.
- `무료주차` 필터·태그·문구는 쓰지 않습니다(0건).
- 상단 할인정보 링크는 쿠팡 파트너스 활동의 일환으로 수수료를 받을 수 있다는 문구를 1회 표시합니다.
