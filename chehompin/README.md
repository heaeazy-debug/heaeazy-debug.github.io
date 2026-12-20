# 체험핀

내 주변 방문형 체험단을 지도에서 찾아보는 모바일 웹앱.

- 지도: Leaflet + OpenStreetMap
- 시·구 경계: southkorea/southkorea-maps, southkorea/seoul-maps (통계청 2013)
- 체험단 공고: `listings.json` — 2026-12-20 07시 기준 경상권(부산·대구·울산·경북·경남) 방문형 전수 스캔 4,182건
  (리뷰노트·포포몬·디너의여왕·모두의체험단·리뷰플레이스·아싸뷰·링블·체리뷰 8개 채널, 모두 블로그 방문형).
  가상 샘플 데이터는 제거했습니다. 좌표는 매장 실좌표 405건, 나머지는 시군구 중심에 분산 배치(추정)입니다.
- 생성기: `work/chehompin-pages-alt/build_listings.py` (`work/status-board-build/visit_data.py` + `geo_gyeongsang.json` → `listings.json`)
- 직접 등록한 공고와 신청 완료·찜 표시는 이 기기 브라우저에만 저장됩니다.
