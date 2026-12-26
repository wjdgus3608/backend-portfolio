# Backend Portfolio

**금융 서비스 백엔드 개발자 | Java · Spring · Mainframe · Trading Systems**

은행 금융 거래 시스템 개발·운영 경험을 바탕으로, 대용량 배치 처리와 외부 시스템 연계, 데이터 정합성 개선 및 트레이딩 시스템 구축을 수행해 왔습니다.

<p align="center">
  <img src="https://img.shields.io/badge/Banking_IT-6%2B_Years-1f6feb?style=for-the-badge" alt="Banking IT 6+ years"/>
  <img src="https://img.shields.io/badge/Backend-Java%20%7C%20Spring-239a65?style=for-the-badge" alt="Java Spring"/>
  <img src="https://img.shields.io/badge/Quant-3_Strategies-8250df?style=for-the-badge" alt="3 trading strategies"/>
  <img src="https://img.shields.io/badge/Batch-3_Days_%E2%86%92_1_Hour-d97706?style=for-the-badge" alt="Batch performance"/>
</p>

---

## 👨‍💻 Experience

### KB Kookmin Bank · 2020.07 – Present

| Period | Service / Role | Key Experience |
|---|---|---|
| 2026.10 – Present | **Star Teens** · 병행 | Spring 클라우드 백엔드, API 개발·개선, DB 설계, 배치·배포·운영 |
| 2024.12 – Present | **KB Star Banking** | Java 금융 거래 전문 서버, 회원·미션·참여 이력·혜택 지급 서비스 개발 및 운영 |
| 2023.06 – 2024.12 | **Liiv Next** | 클라우드 MSA 백엔드, 제휴·이벤트 API, 금융 서비스 유지보수 및 장애 분석 |
| 2021.03 – 2023.06 | **Municipal Treasury** | IBM Mainframe COBOL 계정계 거래, 지점 단말 연계, 회계 보고서 및 인터넷 금고 개발 |

## 🚀 Highlights

<details>
<summary><strong>⚡ Batch Performance · 약 3일 → 1시간</strong></summary>

대용량 배치 SQL을 검토해 대용량 테이블의 인덱스 누락을 확인하고 인덱스 추가를 진행했습니다. DBA의 옵티마이저 통계정보 갱신 이후 처리 시간이 약 3일에서 1시간으로 단축됐습니다.
</details>

<details>
<summary><strong>🔄 Transaction & Data Consistency</strong></summary>

중복 요청에 대한 서버 검증, 중요 거래의 트랜잭션 롤백, 외부 파일 연계 결과 로그 및 정정 처리 등 금융 서비스 운영 과정에서 데이터 정합성을 관리했습니다.
</details>

<details>
<summary><strong>🧩 Safe Change in Shared Services</strong></summary>

공통 기능 변경의 영향 범위를 고려해 특정 서비스의 예약 승인 거래에 한정한 대체 로직을 적용했습니다. 예약 승인과 일반 거래를 각각 개발환경에서 검증해 기존 흐름의 영향을 확인했습니다.
</details>

---

## 🛠️ Selected Projects

### 📈 Quant Hunter
**멀티마켓 퀀트 트레이딩 시스템**

| Market | Integration | Strategies |
|---|---|---:|
| 국내 주식 | 한국투자증권 OpenAPI | 2 |
| 가상자산 | OKX API | 1 |

- 총 **3개 전략**의 트레이딩 현황을 기존 대시보드에 통합
- 매일 배치 기반 리밸런싱
- Claude Code · Telegram 연동을 활용한 AI 중심 개발

#### 통합 운영 대시보드

전략별 자산 현황과 손익, 누적 자산 추이 및 전략 성과 지표를 확인할 수 있습니다.

<p align="center">
  <img src="./대시보드1.JPG" alt="Quant Hunter 통합 운영 대시보드" width="100%"/>
</p>

#### OKX 전략 모니터링

OKX 전략의 포지션 상태, 매수·매도 신호와 리밸런싱 이력을 확인할 수 있습니다.

<p align="center">
  <img src="./대시보드2.JPG" alt="Quant Hunter OKX 전략 모니터링" width="100%"/>
</p>

### 💹 Trading & Data Projects

| Project | Description | Key Technologies |
|---|---|---|
| [trade_pro_public](./trade_pro_public/README.md) | Upbit 자동매매 · 실거래/모의거래/로그/웹 모니터링 모듈 분리 | Java, Spring Boot, Batch, MySQL, Docker |
| [star_stock](./star_stock/README.md) | 한국투자증권 API 기반 국내 주식 데이터 수집 및 눌림목 종목 추천 | Java, Spring Boot, JPA, MySQL |
| [esc-project](./esc-project/README.md) | 국내 주식 백테스트·모의투자·실거래 시스템 | Java, WebFlux, JPA, R2DBC |
| [esc2-project](./esc2-project/README.md) | Binance 데이터 수집, 전략 백테스트 및 자동매매 구현 | Java, Spring Boot, MySQL, Redis |
| [feedbot](./feedbot/README.md) | 해외 배당주 데이터 수집, 후보 필터링 및 가상투자 시뮬레이션 | Java, Selenium, Spring Boot |

### 📰 Economic News Telegram Alert

- 경제 주요 기사 및 일정 정보를 수집해 매일 오전 8시 Telegram 알림
- 미국 주요 기사, 주요 인사 발언, 금리 결정 일정 등 시장 정보 정리

---

## 🧰 Technical Skills

| Category | Stack |
|---|---|
| Language | Java, COBOL, JavaScript, SQL |
| Backend | Spring Boot, Spring WebFlux, Spring Batch, JSP |
| Database | DB2, MySQL, Oracle, Redis |
| Infrastructure | Linux, Kubernetes, Docker, Jenkins |
| Integration | 금융 거래 전문, MCI/EAI, 전용망 파일 연계, OpenAPI |
| Tools | Git, Eclipse, IntelliJ, Claude Code |
| Financial API | 한국투자증권, OKX, Upbit, Binance |

## 🔍 Engineering Focus

- **Batch Processing** — 대량 데이터 처리, chunk 기반 실행, 실패 구간 재실행, 체크포인트
- **Database** — 조회 SQL 및 인덱스 검토, 배치 성능 개선
- **Reliability** — 중복 요청 검증, 트랜잭션 처리, 외부 연계 결과 모니터링·정정
- **Trading Platform** — 시계열 데이터 수집, 전략 백테스트, 모의·실거래 구조 분리

---

<sub>개인 프로젝트는 각 프로젝트 README에서 상세 내용과 시스템 구성도를 확인할 수 있습니다.</sub>
