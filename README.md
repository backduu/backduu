<div align="center">

# Back Du-hyeon
### Backend-Focused Fullstack Developer · Ocean GIS Specialist

**해양공간정보(Ocean GIS) 도메인에서 안정적인 백엔드 아키텍처를 설계하고,<br/>사이드 프로젝트로 커머스 시스템의 A-Z를 직접 구축해보며 확장성을 고민하는 개발자입니다.**

<br>

[![Notion](https://img.shields.io/badge/Learning%20Log-000000?style=for-the-badge&logo=notion&logoColor=white)](https://www.notion.so/2774edaa342180459e20d45d4b605197)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:qorengus532@naver.com)
[![GitHub](https://img.shields.io/badge/Repositories-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/backduu?tab=repositories)

</div>

---

## 👋 Introduction

- **Domain Expertise** — GeoServer / PostGIS 기반 해양공간정보 SI·Solution 구축 경험. Layer Caching, Vector Tile 튜닝으로 대용량 공간 데이터 시각화의 네트워크 부하 개선
- **Backend Architecture** — Spring 생태계(Boot, Security, Data JPA, MyBatis)와 FastAPI 기반 서비스를 함께 다루며, 트래픽/데이터 특성에 맞는 스택을 선택하는 감각을 키우는 중
- **Documentation-Driven Growth** — 트러블슈팅과 설계 고민을 문서로 남기는 습관을 통해, SI 특유의 짧은 프로젝트 사이클 속에서도 학습을 축적하는 방식을 지향

---

## 💼 Experience & Education

### Work Experience

**블루스페이스엠앤디** · SI-Solution팀 과장 `2026.02 – Present`
> Ocean GIS SI/Solution Web Developer
- OpenLayers, Leaflet, GeoServer, PostGIS 기반 해양공간정보 웹 서비스 개발
- Vue.js + TypeScript + Pinia / Spring Boot + PostgreSQL 풀스택 구조 설계 및 개발
- `#GIS` `#Spring Boot` `#FastAPI` `#Vue.js` `#PostGIS`

**교보DTS** · SW개발 1팀 사원 `2022.07 – 2025.03`
> Financial & Public Sector SI/SM Web Developer
- JSP, jQuery, Spring Framework, MyBatis 기반 금융/공공/교육 도메인 웹 서비스 구축 및 유지보수
- `#Spring Framework` `#MyBatis` `#SI`

**지아이티** · SW개발팀 인턴 `2021.04 – 2021.09`
> MFC/WPF 기반 진단통신 프로그램 유지보수

### Education
- 금오공과대학교 컴퓨터공학과 졸업 `2020.03`

---

## 🛠 Tech Stack

**Backend**

<img src="https://skillicons.dev/icons?i=java,spring,py,fastapi&theme=dark" />

Spring Boot · Spring MVC · Spring Data JPA · QueryDSL · Spring Security · MyBatis · FastAPI · SQLAlchemy

**Frontend**

<img src="https://skillicons.dev/icons?i=js,ts,vue,react&theme=dark" />

Vue.js · Pinia · TypeScript · React · Axios

**Database & GIS**

<img src="https://skillicons.dev/icons?i=oracle,postgres&theme=dark" />

Oracle · PostgreSQL · PostGIS · GeoServer

**Infra & Tools**

<img src="https://skillicons.dev/icons?i=docker,git,github,gitlab,jenkins,githubactions&theme=dark" />

Docker · Docker Compose · Git · GitHub Actions · GitLab · SVN · Gradle · Maven

---

## 📊 GitHub Stats

<div align="center">
<img src="https://github-readme-streak-stats.herokuapp.com/?user=backduu&theme=tokyonight&hide_border=true" height="165"/>
</div>

---

## 📂 Featured Projects

### 🎵 MusicNote-Store
**AI 챗봇 기반 음반/악보 전자상거래 플랫폼**
`On Hold` · 애자일 방식으로 점진적으로 기능을 확장하며 안정적인 커머스 인프라를 구축하는 개인 프로젝트

- **Stack**: Spring Boot, Oracle, Vue.js, TypeScript, AI Integration
- **Focus**: 도메인 모델링, 컴포넌트 재사용 설계, Docker 기반 DB 인프라 구성
- [Backend](https://github.com/backduu/MusicNote-Store-Backend) · [Frontend](https://github.com/backduu/MusicNote-Store-Frontend) · [Admin](https://github.com/backduu/MusicNote-Store-admin)

### 🚢 MarineGIS-PORTMIS
**CesiumJS 기반 3D 해양 GIS 웹 (토이 프로젝트)**
`In Progress` · 한국 해역의 해수면 온도를 3D 지구본에서 탐색하고, 향후 PORTMIS 공공 API를 연동해 항만 정보까지 시각화하는 서비스

#### Stack
| 구분 | 기술 | 상태 |
|---|---|---|
| Frontend | Vue 3, TypeScript, CesiumJS, Pinia, Tailwind CSS, Vite | 사용 중 |
| Data | Python (NetCDF 전처리), Node.js (시계열 파일 생성) | 사용 중 |
| Backend | Java, Spring Boot, Spring Security, Spring Batch | 예정 |
| Database / GIS | PostgreSQL + PostGIS, GeoServer | 예정 |
| Infra | Docker, Docker Compose, Nginx | 예정 |
| CI/CD | GitHub Actions | 예정 |

#### Key Features
- 2020–2025년 일별 표층 수온 지도 (날짜 슬라이더, 재생)
- 전일 대비 기준(기본 0.5°C) 이상 변한 해역을 윤곽 영역으로 표시
- 지도 클릭 지점의 수온, 전일 대비, 6년 수온 그래프
- 주요 항만 5곳 마커 표시

#### Implementation
- NetCDF 자료를 월별 Int16 바이너리로 변환해 백엔드 없이 제공
- HTTP Range 요청으로 클릭한 지점의 시계열만 내려받기

#### Planned
- PORTMIS 공공 API 연동: 항만별 입출항 정보 시각화
- 항만 마커 클릭 시 수온과 운영 현황 카드
- 해양 단면 보기, 6년 평균 대비
- 선박 위치·궤적 시각화
- Docker Compose로 전체 서비스를 한 번에 실행

#### Data
Copernicus Marine Service 재분석 자료 (저장소에는 포함하지 않음)
- [Backend](https://github.com/backduu/MarineGIS_PORTMIS_WebService_BE) · [Frontend](https://github.com/backduu/MarineGIS_PORTMIS_WebService_FE)

---

<div align="center">

📧 **Contact**: power4290@gmail.com

**Geospatial × Fullstack 영역에서 의미 있는 문제를 함께 풀어갈 기회를 찾고 있습니다.**

</div>
