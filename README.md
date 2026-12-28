<div align="center">

# Hosung Yun

### Security Engineering · Application & Cloud Security

**보안 문제를 연구하고, 검증 가능한 시스템으로 구현하며, 실제 서비스 운영으로 연결합니다.**

[![ICOIN 2026 · Published](https://img.shields.io/badge/ICOIN%202026-Published-176D80?style=flat-square&logo=ieee&logoColor=white)](https://doi.org/10.1109/ICOIN68469.2026.11480509)
![ICOIN 2027 · Accepted](https://img.shields.io/badge/ICOIN%202027-Accepted-315B96?style=flat-square&logo=ieee&logoColor=white)
![Patent · Under Examination](https://img.shields.io/badge/Patent-Under%20Examination-596579?style=flat-square)

</div>

---

## Engineering Highlights

| Production Engineering | Cloud Security Research | Application Security |
| :--- | :--- | :--- |
| **360 tests passed**<br>실시간 경매 서비스 · 로컬 최종 검증 | **25 integration checks passed**<br>분리형 저장소 · 로컬 통합 검증 | **ICOIN 2026 · First author**<br>브라우저 공격 분석 및 방어 구현 |

## Featured Projects

### 01 &nbsp; Real-Time Auction Platform

**Client project · Full-stack development · Cloud operations**

실제 방송용 경매와 시청자용 모의 경매를 운영하는 협업 프로젝트. 공통 경매 엔진, 서버 API, 최초 NCP 배포를 담당하고 이후 팀원과 CI/CD를 구성했습니다.

- **정합성:** 공통 엔진을 브라우저·서버·결과 재생 검증에서 공유하고, 트랜잭션과 요청 식별자로 중복 입찰 반영을 방지
- **운영 안정성:** HTTP/SSE 기반 상태 동기화 및 진행 중 경매의 실행 버전을 보존하는 배포 구조
- **접근 통제:** 운영자·팀장·방송 조회의 권한을 분리하고 서버에서 권한과 요청을 검증
- **장애 대응:** SSH 보안 강화 과정에서 접속 재검증과 원복 절차를 적용; 배포 실패 추적 및 백업 무결성 확인

**검증 기록** · Windows에서 365개 시험 중 360개 통과, 실패 0개, Linux 전용 5개 제외. GitHub Actions CI 및 배포 성공 이력 확인.

`Node.js 24` `JavaScript` `HTTP/SSE` `SQLite` `PostgreSQL`  
`Linux` `Nginx` `NCP` `GitHub Actions`

> 소스코드와 운영 정보 비공개 · 전체 VM 복구 및 최대 동시접속 수용량은 별도 검증 과제

### 02 &nbsp; Trust-Decoupled Cloud Storage

**Research prototype · Cloud security · Independent authorization**

저장소와 권한 결정, 복호화에 필요한 자원을 분리하여 중앙 제어 구성 요소 한 곳의 침해가 곧 전체 데이터 복구 권한이 되는 위험을 줄이는 연구입니다.

- **보호 흐름:** 클라이언트 암호화, 데이터·키 분할 보관, 자원별 독립적 인가 검증
- **보안 검증:** 정상 복원 시 원본 일치 확인, 인가 실패·재전송·변경된 기기 권한에 대한 거절 검사
- **재현성:** 역할별 Java 프로세스와 브라우저 기반 통합 테스트, 오류·재시작·복구 시나리오 검증

**검증 기록** · 로컬 통합 검사 25개 통과 (저장된 실행 결과 기준). 단일 Windows 호스트의 논리적 역할 분리로 검증했으며, 물리적으로 독립된 클라우드 운영 환경은 아님.

`Java 21` `JavaScript` `Web Crypto API` `Node.js (test tooling)`

**ICOIN 2027 · Accepted** · 정식 게재 전으로 세부 알고리즘, 원시 실험 결과 및 소스 비공개

### 03 &nbsp; Double-Clickjacking Defense

**Security research · Browser security · Chrome Extension**

연속된 사용자 클릭 사이에서 발생하는 비정상 동작을 분석하는 방어 알고리즘을 설계하고 Chrome 확장 프로그램으로 구현했습니다.

- **공격 분석:** 비정상 다운로드, 강제 클릭, 새 창 및 동일 창 리디렉션의 네 가지 파생 시나리오
- **방어 설계:** 사용자 제스처와 이벤트의 시간 상관관계 분석, 비정상 동작 차단 및 사용자 확인 절차
- **연구 성과:** 국제학회 정규 논문 제1저자 게재, 관련 방어 기술 공동 특허 출원

`JavaScript` `Chrome Extension` `Manifest V3`

[ICOIN 2026 논문](https://doi.org/10.1109/ICOIN68469.2026.11480509)

---

## Technical Skills

| Area | Technologies | Applied in |
| :--- | :--- | :--- |
| **Languages** | Java, JavaScript, HTML/CSS | 연구 프로토타입 및 웹 서비스 |
| **Backend & Web** | Node.js, HTTP API, SSE | 실시간 경매 플랫폼 |
| **Data** | SQLite, PostgreSQL | 실시간 경매 플랫폼 |
| **Cloud & DevOps** | NCP, Linux, Nginx, Git, GitHub Actions, Docker | 경매 플랫폼, 프로토타입 배포 구성 |
| **Security** | Chrome Extension (MV3), Web Crypto API, 암호화·독립 인가·접근 통제 | 웹 보안·클라우드 저장소 연구, 서비스 운영 |
| **Prior Backend Projects** | Spring Boot, Spring Data JPA, Thymeleaf, MySQL | 과거 백엔드 프로젝트 (비공개 보관) |

---

## Research & Publications

| Publication | Details |
| :--- | :--- |
| **ICOIN 2027** &nbsp; `Accepted` | Cloud Storage Security Architecture (연구 분야) · 제1저자<br>정식 게재 후 논문 정보 추가 예정 |
| **ICOIN 2026** &nbsp; `Published` | [Clickjacking and Double-Clickjacking: Attack Mechanisms and Prevention Algorithms](https://doi.org/10.1109/ICOIN68469.2026.11480509)<br>Regular Paper · 제1저자 · pp. 668–673 |
| **Patent** &nbsp; `Under Examination` | Double-Clickjacking 방어 기술 관련 특허 출원 · 공동 발명자 |

## Education & Certifications

| Education | Certifications |
| :--- | :--- |
| 강남대학교 소프트웨어전공 | 정보처리기사<br>프로그래밍기능사 |

<div align="center">

<sub>Security Research &nbsp;·&nbsp; Secure Software Engineering &nbsp;·&nbsp; Cloud Infrastructure</sub>

</div>
