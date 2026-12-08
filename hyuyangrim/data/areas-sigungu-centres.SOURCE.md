# 시군구 centre points (OpenStreetMap, 2026-11-09)

File: `data/areas-sigungu-centres.csv` (copied from `~/codecat-hq/docs/research/sigungu-centres-osm-20261109.csv`, BOM removed) (230 rows, UTF-8 with BOM). Columns: sido, sigungu, legal_code (from 국토교통부_전국 법정동_20260630.csv), lat, lon (WGS84), basis, osm_ref, note.

- Source: OpenStreetMap, three Overpass API requests on 2026-11-09 (main one, 세종/울산 follow-up, label/place-node fix) (overpass-api.de, data base timestamp 2026-11-09 01:30 UTC): relations boundary=administrative, admin_level 6 or 7, inside KR, plus their admin_centre nodes. No Nominatim, no Naver/Kakao/숲나들e.
- Match: by `ref:KR:mois:legal` = legal_code (exact), not by name.
- Town list: distinct sido+sigungu of the legal-dong CSV, minus the 구 under the 13 cities that also have their own row (230).
- basis (per row, in order of preference): `admin_centre node` 57 rows (OSM centre point of the town); `label node` 168 rows (the point OSM places the name label at, inside the boundary; the node id is in `note`); `place node` 0 rows (same-name place=city/county/town node, would be used next); `bbox centre of boundary` 1 row (last fallback, can be off for long or island-spanning towns). Fixed 11-09 after 차유나's review: the first version used bbox centres for 169 rows, which put 옹진군 and 신안군 in open sea. Third Overpass request, same day (first try got 504, one retry).
- 전남광주통합특별시 (27 rows): OSM still files them under the old 광주/전남 codes; matched by name + old code prefix, noted in `note`.
- 세종시 (admin_centre node) and 울산 남구/동구/북구/울주군/중구 (bbox centre, matched by name inside the 울산 area) came from a second Overpass request, same day, COO-approved.
- 인천 검단구/서해구/영종구/제물포구 (new 2026 districts, no OSM boundary yet): filled with hand estimates, see below.

## Licence line (same as 시골장터 B170, 18fa608)
© OpenStreetMap contributors. Open Database License (ODbL) 1.0: https://opendatacommons.org/licenses/odbl/1-0/ ; copyright page: https://www.openstreetmap.org/copyright
- App About screen: '© OpenStreetMap 기여자' line linking to https://www.openstreetmap.org/copyright (as 시골장터 about.ts).
- Anyone who uses or changes this file credits '© OpenStreetMap contributors' and keeps a changed database under ODbL.

## Added by 마정우 (B250, 11-09)
- The 4 new 인천 districts (검단구, 서해구, 영종구, 제물포구) have no OSM boundary yet: hand estimates of a neighbourhood centre (basis `hand estimate`), good for an order, to be replaced when OSM maps them (BACKLOG B250a).
- build-data joins this file to `data/areas-sigungu.csv` by (sido, sigungu) and writes lat/lon into the bundled `areas`. The app shows every distance from these points as `약 N km` (never as exact).

## B250a (마정우, 2026-12-03)
- The 4 new 인천 districts now have OSM relations (Overpass, 2026-12-03, base 02:58 UTC): 영종구 relation/13349474 (point = its admin_centre/label node, 영종동 행정복지센터 node/6021513816, because the bounding box lies in the sea), 제물포구 relation/14550622, 검단구 relation/15864779, 서해구 relation/19416425 (bounding-box centre of the boundary, inland). No hand estimate is left in the file. © OpenStreetMap contributors, ODbL.
