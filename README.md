# 김정빈 · Backend Developer

직접 만든 서비스를 배포하고, 운영하면서 생긴 성능·장애 문제를 **측정으로 찾아 고치는** Spring Boot 백엔드 개발자입니다.
명지대학교 융합소프트웨어학과 응용소프트웨어전공 (2027. 02 졸업예정) · 프람트테크놀로지 백엔드 인턴 (2026. 09 ~ 12)

**주력** Java · Spring Boot · PostgreSQL · Redis · Kafka · Kubernetes(K3s) · Argo CD

## 대표 프로젝트

### [planmate](https://github.com/cow-planmate) — 실시간 공동편집 여행 플랫폼 · 2025. 07 ~ 현재
여러 명이 한 일정을 동시에 편집하는 서비스를 자체 K3s 클러스터에서 운영하고 있습니다. 백엔드 커밋 460/656(70%).
- 단일 서버를 **Gateway · Backend-v2 · Community · Social · Notification · AI** 6개 서비스로 전환, 서비스 간 이벤트는 Kafka(3노드 KRaft), 규격은 공용 proto
- 외부 API 호출이 트랜잭션 안에서 DB 커넥션을 잡던 구간을 **APM p50/p95**로 찾아 분리 (구글 API p95 730ms vs DB p50 3.3ms)
- 조회수를 Redis에 모아 10초마다 반영해 인기 글 행 락 경합 해소 — k6 부하 테스트에서 10 VU p95 592 → 179ms, 락 대기 9 → 0, 200 VU 에러 0
- 운영 장애 수정: Redis Sentinel 재시작 루프(`ping` 94초 — 동기 DNS가 이벤트 루프를 막음 → tcpSocket probe), Kafka OOMKill(힙 = 컨테이너 limit)

### [SharedSync](https://github.com/cow-planmate/sharedsync) — Spring Boot 실시간 공동편집 라이브러리
planmate의 협업 엔진을 도메인 독립 라이브러리로 분리해 JitPack 배포. STOMP + JSON에 raw WebSocket + protobuf 전송을 추가하고 두 전송이 같은 룸을 공유하게 해 무중단 전환([#5](https://github.com/Shared-Sync/SharedSync/pull/5)). DB 채번 대기를 Redis ID 대기열로 제거.

### [kiosk](https://github.com/bapdodi/kiosk-backend) — 무인 주문 시스템 · 1인 개발
부모님 가게를 위해 4개 서비스를 단독 구축. 로컬 ERP를 MSSQL 서버로 이전해 실시간 연동, AWS 계정 정지 장애 이후 오프사이트 백업 + 매장 로컬 DB 폴백으로 이중화.

### Infra — 하이브리드 K3s 클러스터
물리 서버 2대 + Mac mini + Oracle Cloud + AWS = 5노드를 Tailscale로 묶어 위 서비스들을 직접 운영. Redis Sentinel·CNPG 자동 페일오버, Cloudflare Tunnel, GitOps(Argo CD).

## 연구 · 오픈소스
- **웹툰 흥행 예측** — 웹소설 원작 웹툰 1,225쌍으로 흥행 예측 모델 연구, 제1저자 · KrAIS 2025 (AUC 0.85~0.87)
- **[mlx-serve](https://github.com/ddalcu/mlx-serve)** (Apple Silicon LLM 추론 서버, Zig) — PR 머지 ([#1112](https://github.com/ddalcu/mlx-serve/pull/1112)): OpenAI 호환 API의 `logit_bias`가 조용히 무시되던 버그 수정
- **[rhwp](https://github.com/edwardkim/rhwp)** (Rust/WASM 한글 뷰어) — PR 2건 머지 ([#192](https://github.com/edwardkim/rhwp/pull/192) · [#215](https://github.com/edwardkim/rhwp/pull/215))

📧 arlawjdqls012@naver.com · 🔗 [포트폴리오](https://portfolio.bapdodi.cloud/)
