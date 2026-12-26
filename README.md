# Backend Portfolio

은행·금융 서비스 백엔드 개발과 개인 트레이딩 시스템 구축 경험을 정리한 포트폴리오입니다.

금융 거래 서버 개발 및 운영을 중심으로, 데이터 처리·외부 API 연계·배치 성능 개선·자동매매 시스템 설계 경험을 담았습니다. 업무 프로젝트는 수행한 역할과 기술적 경험을 요약하고, 개인 프로젝트는 각 저장소의 설명과 시스템 구성도를 통해 확인할 수 있도록 구성했습니다.

---

## Profile

- **Backend Developer**
- **Experience:** 6+ years in banking and financial IT
- **Focus:** 금융 거래 서버, 백엔드 서비스 운영, 배치 처리, 데이터 정합성, 외부 시스템 연계
- **Interests:** 국내 주식·가상자산 데이터 분석, 백테스트, 자동매매 시스템

## Core Experience

### Banking & Financial Services

**KB Kookmin Bank | 2020.07 – Present**

- **KB Star Banking (2024.12 – Present)**  
  Java 기반 금융 거래 전문 서버 개발 및 운영. 회원·미션·참여 이력·혜택 지급 등 비금융 콘텐츠 서비스의 거래 처리와 운영 기능을 담당했습니다.
- **Star Teens (2026.10 – Present, 병행)**  
  Spring 기반 클라우드 백엔드 개발. 신규 API 및 기존 API 개선, DB 설계·SQL, 배치와 배포·운영 업무를 수행하고 있습니다.
- **Liiv Next (2023.06 – 2024.12)**  
  클라우드 MSA 기반 모바일 서비스의 서버 개발과 운영. 제휴 쿠폰·이벤트 등 API 개발, 금융 서비스 유지보수 및 장애 분석을 수행했습니다.
- **Municipal Treasury Systems (2021.03 – 2023.06)**  
  IBM Mainframe COBOL 기반 지방세·세외수입 계정계 거래 개발 및 유지보수. 지점 단말과 계정계 거래 연계, 회계 보고서 및 인터넷 금고 기능 개발을 경험했습니다.

> 금융 업무의 상세 화면·거래 전문·고객 데이터 등 내부 정보는 공개하지 않고, 수행 역할과 기술적 경험 중심으로 요약했습니다.

### Selected Technical Improvement

- 대용량 배치 처리 시간이 약 **3일에서 1시간으로 단축**되도록 개선했습니다.
- SQL을 검토해 대용량 테이블의 인덱스 누락을 확인하고 인덱스 추가를 요청했습니다. 이후 DBA의 옵티마이저 통계정보 갱신을 거쳐 처리 시간을 단축했습니다.
- 서비스 운영 중 공통 기능의 영향 범위를 고려해 특정 서비스·거래 경로에 한정한 대체 로직을 적용하고, 일반 거래와 예약 승인 경로를 나누어 검증한 경험이 있습니다.

## Selected Projects

### 1. Quant Hunter — 멀티마켓 퀀트 트레이딩 시스템

**국내 주식 2개 전략과 가상자산 1개 전략을 하나의 대시보드에서 운영하는 개인 프로젝트**

- 국내 주식: 한국투자증권 OpenAPI 기반 전략 2개
- 가상자산: OKX API 기반 전략 1개
- 매일 배치 방식으로 리밸런싱 수행
- 기존 전략 대시보드에 각 전략의 트레이딩 현황 연동
- Claude Code와 Telegram을 연동한 AI 중심 개발 워크플로 활용
- 현재 시스템 및 일일 리밸런싱은 운영 중이며, 실제 매매는 시장 상황에 따라 일시 중단한 상태입니다.

*경제 뉴스 수집·텔레그램 알림 프로젝트는 별도 시스템이며, 해당 뉴스 데이터를 퀀트헌터 매매 로직에 직접 연결하지 않았습니다.*

### 2. [trade_pro_public](./trade_pro_public/README.md) — Upbit 가상자산 자동매매

- Upbit OpenAPI 기반 자동매매 백엔드
- 실거래·모의거래·로그·웹 모니터링 기능을 모듈 단위로 분리
- API 호출 제한과 인증 토큰 관리, 운영 배치 등을 고려한 24시간 서비스 구성
- 시스템 구성도와 모니터링 앱 클래스 다이어그램은 프로젝트 폴더에서 확인할 수 있습니다.

### 3. [star_stock](./star_stock/README.md) — 국내 주식 종목 추천

- 한국투자증권 OpenAPI 기반 국내 주식 추천 시스템
- 과거 시계열 데이터 수집 배치와 추천 로직 배치를 분리
- 시가총액·거래량·캔들 패턴 등을 활용한 눌림목 후보 필터링
- 일별 추천 결과 조회 기능 및 시스템 구성도 포함

### 4. [esc-project](./esc-project/README.md) — 국내 주식 백테스트·트레이딩 시스템

- 한국투자증권 OpenAPI 기반 국내 주식 전략 검증 시스템
- 백테스트·모의투자·실거래 모듈을 분리하고 공통 거래 도메인을 재사용하도록 구성
- 전략 조합별 승률·수익률을 확인할 수 있도록 백테스트 기능 구현
- WebFlux 기반 비동기 처리 구조 적용

### 5. [esc2-project](./esc2-project/README.md) — Binance 가상자산 백테스트·자동매매

- Binance OpenAPI 기반 가상자산 트레이딩 시스템
- 과거 캔들 데이터를 배치로 수집·적재하고 체크포인트 기반으로 수집 진행 상태 관리
- 직접 구현한 전략을 백테스트해 유효한 Edge 여부를 검증
- 백테스트 이후 Binance 거래 기능과 연결해 자동매매까지 구현
- 검증 과정에서 지속적으로 활용할 만한 Edge를 확보하지 못해 현재 실행은 중단한 상태입니다.

### 6. [feedbot](./feedbot/README.md) — 해외 배당주 스윙매매 보조

- Yahoo Finance와 The Rich 데이터를 수집해 종목 정보를 정리
- 후보 종목 필터링 및 가상투자 시뮬레이션 기능 구현
- 현재 미완성 상태이며, 실매매 사전 검증 결과와 서비스 활용성을 고려해 개발을 중단했습니다.

### 7. Economic News Telegram Alert — 경제 뉴스 알림

- 경제 관련 주요 기사와 일정 정보를 수집해 매일 오전 8시 Telegram으로 전송
- 트럼프 발언, 미국 주요 기사, 금리 결정 일정 등 시장 관련 정보 제공
- 퀀트헌터와는 별도로 운영하는 정보 수집·알림 프로젝트입니다.

---

## Technical Skills

| Area | Technologies & Experience |
|---|---|
| Languages | Java, COBOL, JavaScript, SQL |
| Backend | Spring Boot, Spring WebFlux, Spring Batch, JSP |
| Database | DB2, MySQL, Oracle, Redis |
| Infrastructure | Linux, Kubernetes, Docker, Jenkins |
| Integration | 금융 거래 전문, MCI/EAI, 전용망 파일 연계, OpenAPI |
| Development | Git, Eclipse, IntelliJ, Claude Code |
| Trading APIs | 한국투자증권 OpenAPI, OKX API, Upbit OpenAPI, Binance API |

## Engineering Topics

- **Batch processing:** 대량 데이터 처리, chunk 기반 실행, 실패 구간 재실행, 체크포인트 관리
- **Database performance:** 조회 쿼리와 인덱스 검토, 대용량 배치 성능 개선
- **Data consistency:** 중복 요청 검증, 트랜잭션 롤백, 연계 결과 로그 및 정정 처리
- **External integration:** 내부 거래 연계, 외부 기관·관계사 파일 송수신, 결과 모니터링
- **Trading systems:** 시계열 데이터 수집, 전략 백테스트, 모의거래와 실거래 실행 구조 분리

## Repository Guide

| Directory | Description |
|---|---|
| `trade_pro_public/` | Upbit 자동매매 시스템 |
| `star_stock/` | 국내 주식 종목 추천 시스템 |
| `esc-project/` | 국내 주식 백테스트·트레이딩 |
| `esc2-project/` | Binance 백테스트·자동매매 |
| `feedbot/` | 해외 배당주 스윙매매 보조 |
| `images/` | 기존 포트폴리오 발표 자료 이미지 |

각 프로젝트 폴더의 README에는 프로젝트 목적, 주요 기능, 기술 스택 및 시스템 구성도를 정리했습니다. 프로젝트별 상세 내용은 위 링크에서 확인할 수 있습니다.

---

## Previous Portfolio Slides

기존에 작성한 포트폴리오 발표 자료도 참고용으로 유지했습니다.

<details>
<summary>기존 포트폴리오 슬라이드 펼쳐보기</summary>

![Portfolio slide 1](./images/Slide1.PNG)
![Portfolio slide 2](./images/Slide2.PNG)
![Portfolio slide 3](./images/Slide3.PNG)
![Portfolio slide 4](./images/Slide4.PNG)
![Portfolio slide 5](./images/Slide5.PNG)
![Portfolio slide 6](./images/Slide6.PNG)
![Portfolio slide 7](./images/Slide7.PNG)

</details>

---

*이 저장소는 프로젝트 소개와 기술적 경험을 확인하기 위한 포트폴리오입니다. 금융회사 업무 시스템의 내부 소스코드, 고객정보, 인증정보 및 비공개 자료는 포함하지 않습니다.*
