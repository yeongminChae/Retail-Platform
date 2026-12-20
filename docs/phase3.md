# 3단계 구현 계획 · 일정 — Retail-POS · PAYMENT-SIMULATOR

- 작성: 2026-12-20. 상태: **초안** (단계 내용 · 순서 근거. 진행 순서와 일정은 progress.md)
- 범위: Retail-POS · PAYMENT-SIMULATOR를 **병행** 구현한다. Retail-ERP는 구현하지 않고 가짜 서버(WireMock)로 대신한다 (ADR-0068).
- 근거 문서
  - Retail-POS `docs/P01`~`P07`, `docs/pos-grill.md` (1~3라운드)
  - PAYMENT-SIMULATOR `docs/phase2/` 00~15 · README, `docs/phase2/grilling.md` (Q1~Q13)
  - 이 레포 `contracts/`
- 각 단계의 세부 작업 · 테스트는 근거 문서의 "구현 작업" · "테스트" 표가 원본이다. 이 문서는 순서 · 일정 · 맞물리는 곳만 다룬다.
- 실제 진행(상태 · 날짜 · PR)과 우선순위 줄은 [progress.md](progress.md)에 적는다.
- 단계별 구현 명세는 단계 시작 직전에 각 레포 `docs/impl/<단계>-<이름>.md`로 쓴다 (PA1: PAYMENT-SIMULATOR `docs/impl/PA1-PostgreSQL-통일.md`, PO1: Retail-POS `docs/impl/PO1-뼈대.md`).

## 1. 일정 가정 (2026-12-20 폐기, 기록으로 남김)

| 가정 | 내용 |
|---|---|
| 시작 | 2026-12-21 (월). 1주 = 월~일 |
| 작업 방식 | Retail-POS P07 4장. Claude: 명세 · 공개/숨김 테스트 · 리뷰. 사용자: 각 문서의 "직접 구현". Codex: 나머지 코딩 |
| 병행 | 두 트랙이 같은 주에 함께 진행된다. 사람 한 명이 두 트랙의 "직접 구현"을 번갈아 맡는다고 보고 기간을 잡았다 (**가정**, 실제 속도를 보고 4주마다 다시 잡는다) |
| 버퍼 | 설 연휴가 있는 2월 초 다음 주(W8)를 버퍼로 둔다 |
| 단위 | 단계 하나 = 브랜치 하나 = PR 하나 (각 레포 브랜치 규칙). Retail-POS는 단계마다 `docs/eval/단계N-이름.md` |
| DB | Payment는 단계마다 DB를 새로 만든다 (grilling Q3). POS는 Flyway (P07) |

## 2. 모듈별 개발 목록

### 2.1 PAYMENT-SIMULATOR

순서는 Payment README 구현 순서를 따르되, **POS 연동에 필요한 것을 앞으로 당긴다** (3장 "순서 변경 제안").

| 단계 | 내용 | 설계 | 직접 구현 (어려운 곳) |
|---|---|---|---|
| PA1 | PostgreSQL 통일 (설정 · 스키마 · 의존성 · SQLite 프로파일 제거 · 테스트 이전), Recovery 스케줄러 기본 켜기 | 05 1장, 00 D11 | — |
| PA2 | posTrx 새 형식 `4-8-4-4-2` 검증 (Payment · VAN), 재결제 규칙, 발급 API(`/pos-trx/issue` · `/eot`) 제거 + **응답 봉투 `{resultCode, reasonCode, message, data}` · `resultCode` 9개 · 승인 조회/망취소의 시도 순번 선택 · `approvedAt` · `card{}` · `reasonCode` 플랫폼 코드** | 01, 00 D1~D3 · D20~D24 · D28 | 응답 코드 매핑 (원장 상태는 그대로) |
| PA3 | 트랜잭션 경계: 이벤트 기록을 TX1 · TX2 안으로, VAN 호출 전 실패만 `NOT_SENT` → 확정기 하나로 (`LedgerFinalizer`), 사람 조회 `PROCESSING` 기준 `connect + read + 2초`, 충돌 시 Task `MANUAL_REVIEW` (INSERT 또는 UPDATE) · 이력 | 11, 14, grilling Q6 · Q12 | 장애 주입 테스트, 확정기 이전 후 DESIGN.md 9장 회귀 |
| PA4 | **단말 암호화 (앞당김):** 봉투 복호화(RSA-OAEP + AES-GCM), 검사 순서 (키 → 복호화 → 기존 posTrx면 저장 결과 → 새 시도만 만료 · 재전송), `GET /api/v1/card-keys`, 키 교체, `card-reader-simulator`, `pos-payment-sdk` | 09, grilling Q11 | 봉투 · AAD · 검사 순서, nonce vs 멱등 재요청, 평문 미노출 종단 테스트 |
| PA5 | VAN 전문 v2 필드(`merchantId` · `terminalId` · `reversalSeq` 필드만) → 취소 멱등 · 망취소 재시도(같은 posTrx 최대 3회) → 거절된 취소 뒤 다시 취소 (04 4장 부분 유니크) | 00 D18 · D19 · D4, 10, 04 4장 | 망취소 새 시도 판단 · 부분 유니크 경합, VAN 쪽 독립 구현 |
| PA6 | 결제 상태 전송: `PAYMENT_TRX_STATUS` · 합산기 · 아웃박스 · 전송 스케줄러 · 7일 정리 (가짜 ERP) | 02, 00 D7 · D27 · D29, grilling Q5 · Q9 | 계기별 같은 트랜잭션 갱신, 버전 단조 증가 |
| PA7 | 부분 취소: 금액 컬럼 · CHECK · 부분 유니크, 결과 불명 취소 금액 예약 | 08 | 취소 vs 망취소 불변식 확장 |
| PA8 | Recovery 재시도 정책 · `WAITING_RECON` → Payment ↔ VAN 원장 대사 (`RECON_DAY` 선점, D · D+1 창, 편입). 가맹점 비교 · 운영 확정 해소는 PA9 뒤에 켬 | 13, 12, grilling Q4 · Q7 | 날짜 경계 · "없음" 확정, Recovery와 경합 |
| PA9 | Dockerfile (Payment · VAN · 카드 리더) → **API 키 인증** (`rpk_`, SHA-256, 점포 불일치 403) → 운영 요청(04, 4장 제외) · 가맹점 · 터미널(06) · 매입(07, `ACQUISITION_DAY` · `PARTIAL`) | 00 D25 · D30, 04, 06, 07, grilling Q8 · Q10 · Q13 | 매입 대상 · 이월 판단, 운영 확정 · 취소 실행기 |
| PA10 | 운영 조회(03) · 거래 목록 조회(15), 알림(Slack 웹훅) · 지표 · 백그라운드 추적 ID(05) | 03, 15, 05 | 합산 컬럼 동기 유지 |

### 2.2 Retail-POS

순서는 P07 3장 그대로다. 결제(PO5)는 전송(PO4) 뒤에 둔다.

| 단계 | 내용 | 설계 | 직접 구현 (어려운 곳) |
|---|---|---|---|
| PO1 | 뼈대: `pos-server/` · `pos-web/` · `compose.yml`, PostgreSQL 17 · Flyway, 기능별 패키지 + ArchUnit, 기존 기능(장바구니 · 현금 결제 · 반품) 이관 · 기존 통합 테스트 통과, `X-REQUEST-ID`, Consul 제거, CLAUDE.md · AGENTS.md 갱신 | P07 1 · 2장 | — |
| PO2 | 기준정보 사본 · 일배치(임시 적재 후 교체) · 긴급 4종 3분 폴링, PIN 로그인 · 한 사번 한 POS, 기기 유형 인터셉터, 기동 점유 (가짜 ERP) | P06, P02 2.7 | 일배치 교체 트랜잭션, 스냅샷 · 긴급 버전 |
| PO3 | 영업일 · POS 개점/마감 · 거래번호 체번 + 거래 행 한 트랜잭션 · 장바구니 DB 이전 · 거래 상태 · 점포 마감 · 자체 검증 | P02 | 체번 동시성, 상태 전이 · 마감 조건, 자체 검증 쿼리 |
| PO4 | 판매 메시지 7종 · 아웃박스(5초 전송 · 건별 재시도 · 격리) · 기간 재전송 (가짜 ERP) | P01, P03 | 마감 요약 집계 = 건별 합, 응답 처리 상태 전이 |
| PO5 | **카드 결제 연동:** 호출 전 `REQUESTED` 커밋 · 승인 → 조회 → 망취소 3회 → 이상거래, 미전송 vs 불명 해석, 재기동 이어 가기, 거래 중지 보상 취소, 공개키 캐시 중계, 결제 중 담기로 복귀, 성인 확인 | P04 (2.6 #4 · 2.7 포함) | 결제 상태 기계 · 트랜잭션 경계, 재기동 이어 가기, 결과 해석 |
| PO6 | 반품 · 원거래 잠금 · 카드 재읽기 취소(여러 장) · 원거래 연결 재판매 | P05 | 원거래 잠금 전이, 카드 여러 장 환불 상태 기계 |
| PO7 | 운영 API(결번 · 복구 모드 · 격리 · 기간 재전송) · 감시 지표 · 백업 복구 리허설 | P02 2.6, P03 | — |
| PO8 | POS 화면(React + `pos-payment-sdk`) · 부하 테스트(POS 30대 피크, VAN 지연 격리) · Dockerfile · 플랫폼 e2e | P07, standards.md 2장 | — |

### 2.3 Retail-Platform (이 레포) · 다른 레포 선행 작업

| 언제까지 | 할 일 | 어디서 |
|---|---|---|
| PO2 시작 전 | Retail-ERP E05 기준정보 그릴미 + `contracts/기준정보-배포.md` 확정, `PRODUCT.adultOnly` 추가 (pos-grill 2-Q1) | Retail-ERP 세션 + 이 레포 |
| PO4 시작 전 | Retail-ERP E01 수신 공통 그릴미 (P01 · P03과 대조) | Retail-ERP 세션 |
| ~~PA9 시작 전~~ | ~~`contracts/Payment-가져오기.md` 4장 "점포 · 영업일마다 1회" → "이월 건이 있으면 다음 날 다시 묻는다" (Payment grilling Q8)~~ → 반영함 (2026-12-20, Q10 포함) | 이 레포 |
| PO8 | `e2e/` compose · 시나리오 실행 (ADR-0068). ERP 이미지가 없으면 가짜 ERP로 | 이 레포 |
| 미정 | 결제 API OpenAPI 문서를 만들지 (README 3단계 "OpenAPI") — 계약 문서 + 계약 예시 테스트로 충분한지 | 이 레포 |

## 3. 순서 변경 (Payment README 대비)

PAYMENT-SIMULATOR `docs/phase2/README.md` 구현 순서에 반영함 (2026-12-20).

| 변경 | 원래 | 제안 | 이유 |
|---|---|---|---|
| 09 단말 암호화 | 9단계 (마지막) | PA4 (3단계 뒤) | POS P04 2.5는 봉투만 받고 평문 경로가 없다. P07 "5단계 전 확인" 항목(리더 시뮬레이터 · SDK · 공개키 API)이 모두 09다. README에 "다른 것과 독립, 언제든 가능"으로 되어 있어 설계는 바뀌지 않는다 |
| 5단계(전문 v2 → 10 → 04 4장) | 4단계(02) 뒤 | 02보다 앞 (PA5) | POS 망취소 3회 재시도 · 취소 멱등 · 반품 재취소가 10 · 04 4장에 기댄다. 02는 ERP 쪽이라 POS 경로에 없다 |
| 08 부분 취소 | 5단계 안 (04 4장 바로 뒤) | PA7 (02 뒤) | POS v1은 전체 반품이라 부분 취소를 쓰지 않는다. 04 4장이 08보다 앞이라는 grilling Q1 조건은 그대로 지켜진다. 02 테스트 중 "부분 취소 뒤 빠짐"은 PA7에서 더한다 |

## 4. 일정 → 우선순위 줄로 바꿈

2026-12-20에 주차 일정(W1 ~ W23)을 버렸다. 코딩을 Codex가 하고 Claude가 검증하는 흐름에서는 주 단위 추정 근거가 없어서다. 진행 순서는 [progress.md](progress.md) 1장 우선순위 줄, 단계 안의 작업은 각 단계 명세의 프로그램 목록을 따른다.

## 5. 맞물리는 지점 → progress.md 2장

마일스톤 M1 ~ M5는 날짜 대신 조건으로 [progress.md](progress.md) 2장에 있다. PO5는 M2(PA2 ~ PA5 완료) 뒤에 시작한다는 규칙은 그대로다.

## 6. 미정

- Retail-ERP 구현 시작 시점과 ERP 이미지가 e2e(PO8)에 맞출 수 있는지.
- 결제 API OpenAPI 작성 여부 (2.3).
