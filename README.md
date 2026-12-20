# Retail-Platform

마트 POS · 카드 결제 · ERP를 하나의 유통 업무 흐름으로 연결하는 리테일 플랫폼의 **상위 레포**다.
각 시스템의 코드는 자기 레포에 두고, 이 레포에는 **두 시스템 이상에 걸치는 것**만 둔다.

> 완성 선언 기준: ERP까지 붙은 상태에서 "실제로 상용화해도 되겠다"는 판단이 들 때.
> 판단 근거는 [상용화 기준](docs/standards.md)과 `e2e/` 시나리오 테스트다.

## 구성 레포

| 레포 | 역할 | 상태 |
|---|---|---|
| [Retail-POS](https://github.com/yeongminChae/Retail-POS) | 점포 서버: 판매 오케스트레이션 (장바구니 · 판매 · 결제 요청 · 반품 · 마감 · 아웃박스) | 2단계 설계 완료 (`docs/` P01~P07), 구현 대기 |
| [PAYMENT-SIMULATOR](https://github.com/yeongminChae/PAYMENT-SIMULATOR) | 결제 중계 서버 (승인 · 조회 · 취소 · 망취소 · Recovery · 매입) + VAN Simulator | 독립 프로젝트로 완성, 플랫폼 연동 설계 완료 (`docs/phase2/` 00~15), 구현 대기 |
| [Retail-ERP](https://github.com/yeongminChae/Retail-ERP) | 기준정보 · 구매 · 입고 · 재고 원장 · 마감 · 대사 · 정산 | 설계 완료 (`docs/` E00~E10), 코드 없음 |

로컬에서는 한 폴더 아래 나란히 clone한다 ([ADR-0001](docs/adr/0001-형제-레포-구조.md)).

```text
~/retail/
├── Retail-Platform/
├── Retail-POS/
├── PAYMENT-SIMULATOR/
└── Retail-ERP/
```

## 이 레포의 구조

```text
docs/
├── summary.md        1단계 설계 요약 (지금 유효한 결정만) ← 처음 읽을 문서
├── phase3.md         3단계 구현 계획 · 일정 (POS · Payment 병행)
├── progress.md       3단계 구현 진행 현황 (단계별 상태 · 실제 날짜 · PR)
├── standards.md      상용화 기준 체크리스트 (모든 설계의 판단 기준)
├── architecture.md   시스템 경계 · 데이터 소유권 · 연계 방식
├── flows/            end-to-end 업무 흐름 (판매 · 반품 · 일마감 · 대사)
├── adr/              시스템 간 결정 기록
└── backlog.md        나중에 설계할 것 (미룬 항목)
contracts/            시스템 간 API 계약 (수신 공통 · 결제 API · 전송 · 기준정보 · 코드 목록)
e2e/                  시스템을 넘나드는 시나리오 테스트 (지금은 시나리오 목록)
```

## 설계 진행 순서

| 단계 | 내용 | 상태 |
|---|---|---|
| 0 | 상용화 기준 확정 | 1차 완료 ([docs/standards.md](docs/standards.md)). 남은 것: 개인정보 법적 요구 확인, 성능 수치 |
| 1 | 플랫폼 설계 — 경계 · 데이터 소유권 · 연계 계약 · 공통 규칙 · 장애 정책 | **완료** (ADR-0001~0067, 요약: [docs/summary.md](docs/summary.md)) |
| 2 | 모듈별 고도화 — POS · Payment Server · ERP 상세, 계약 · 흐름 · e2e 시나리오 | **완료** (2026-12-13). 각 레포 `docs/`, [contracts/](contracts/README.md), [docs/flows/](docs/flows/README.md), [e2e/](e2e/README.md) |
| 3 | OpenAPI · 구현 계획 → 각 레포 구현, e2e 실행 | 계획 초안 ([docs/phase3.md](docs/phase3.md)), 진행 ([docs/progress.md](docs/progress.md)) |
