# 체험핀

내 주변 방문형 체험단을 지도에서 찾아보는 모바일 웹앱.

- 지도: Leaflet + OpenStreetMap / 위성(Esri World Imagery) / 지형(OpenTopoMap) — 화면 오른쪽 겹친 레이어 버튼(체험핀)과 지도 카드의 지도 유형 버튼(체험수첩)에서 일반·다크·위성·지형 전환(API 키 없이 동작, 선택은 `localStorage`. 체험핀 `chp.maptype`, 체험수첩 `csc.maptype`. 저장값이 없으면 밝은 테마→일반, 어두운 테마→다크로 자동 연동). 다크는 OSM 타일 + 어두운 필터(Carto Dark Matter는 API 키 워터마크가 찍혀 제외).
- 시·구 경계: southkorea/southkorea-maps, southkorea/seoul-maps (통계청 2013)
- 체험단 공고: `listings.json` — 2026-12-20 07시 기준 경상권(부산·대구·울산·경북·경남) 방문형 전수 스캔 4,182건
  (리뷰노트·포포몬·디너의여왕·모두의체험단·리뷰플레이스·아싸뷰·링블·체리뷰 8개 채널, 모두 블로그 방문형).
  가상 샘플 데이터는 제거했습니다. 좌표는 매장 실좌표 405건, 나머지는 시군구 중심에 분산 배치(추정)입니다.
- 생성기: `work/chehompin-pages-alt/build_listings.py` (`work/status-board-build/visit_data.py` + `geo_gyeongsang.json` → `listings.json`)
- 직접 등록한 공고와 신청 완료·찜 표시는 이 기기 브라우저에만 저장됩니다.
