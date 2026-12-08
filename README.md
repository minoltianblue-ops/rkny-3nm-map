# Yangyang International Airport (RKNY) — 3 NM Micro-Voxel Map

양양국제공항(ICAO: `RKNY`, IATA: `YNY`)과 반경 3 NM 영역을 고해상도 단일 판형 마이크로복셀로 구현한 인터랙티브 3D 웹 지도입니다.

- **라이브 보기**: https://minoltianblue-ops.github.io/rkny-3nm-map/
- **주의**: 시각화 전용 산출물이며 실제 항공기 운항, 측량 또는 항법 판단에 사용할 수 없습니다.

## 주요 구성
- **범위 및 해상도**: ARP(`38°03′41″N 128°40′09″E`, 표고 `73 m`) 중심 반경 3 NM(`±5,556 m`), 6 m 네이티브 / 12 m 모션 LOD, 1 m 수직 해상도 (`×1` 기본 / `×2` 전환)
- **공항 배치**: 대한민국 eAIP AIRAC 2026-11-25 (`RKNY AD 2.2–2.19`, `AD CHART 2-1/2-2`) 기준 활주로 15/33(`2,500 × 45 m`), 유도로 A/B, 민항 계류장(Spot 1–7·31–39·41–48), 해경 C1·C2 계류장·격납고, 접근등(`RWY 15 SSALF 420 m`, `RWY 33 ALSF-I 900 m`), 양측 PAPI, 항행안전시설
- **청사 및 공항 시설**: 여객청사, 관제탑, 탑승교, 격납고 및 부속 시설 마이크로복셀 모델
- **주변 지형 및 해안**: 양양남대천·후천·포월천 수계, 동해 해안선·낙산해수욕장·하조대해수욕장, 양양읍 시가지 및 설악·동해안 산지 지형

## 출처 및 라이선스
- 대한민국 항공정보포털시스템(KOCA AIM) eAIP RKNY (AIRAC 2026-11-25)
- 지형 표고: Mapzen / AWS Terrain Tiles (Skadi SRTM 1″)
- 토지피복: ESA WorldCover 2021 v200 (© ESA WorldCover project 2021 / Copernicus Sentinel data, CC BY 4.0)
- 도로·해안·수계: © OpenStreetMap contributors (ODbL 1.0)
- 3D 렌더링: Three.js (MIT License, HTML 번들 내 전문 포함)
