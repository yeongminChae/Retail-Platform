# 시스템 간 계약

시스템 간 API 스펙(OpenAPI)과 이벤트 스키마를 둔다. 각 레포의 구현은 여기 계약을 기준으로 맞춘다.

| 계약 | 제공 | 사용 | 상태 |
|---|---|---|---|
| [ERP 수신 공통](수신-공통.md) (묶음 · 건별 결과 코드 · HTTP 응답 · 응답 본문) | ERP | Retail-POS 점포 서버, Payment Server | 결정 (ADR-0052, 0063), 응답 본문 초안 (2026-12-09) |
| [결제 API](결제-API.md) (승인 · 조회 · 취소 · 취소 조회 · 망취소 · 카드 공개키) | Payment Server | Retail-POS | 초안 (2026-12-09, 설계 기준 · 코드와 다른 곳은 Payment 과제), OpenAPI 미작성 |
| [점포 서버 → ERP 전송](점포-전송.md) (판매 · 반품 · 무효 · 결번 · 마감 요약 · 이상거래) | ERP | Retail-POS 점포 서버 | 초안 (2026-12-09), OpenAPI 미작성 |
| [기준정보 배포](기준정보-배포.md) (일배치 전체 · 버전 이후 변경분) | ERP | Retail-POS 점포 서버 | 초안 (2026-12-09), OpenAPI 미작성 |
| [Payment → ERP 전송](Payment-전송.md) (결제 상태 · 종료 신호 · 매입 결과) | ERP | Payment Server | 초안 (2026-12-09), OpenAPI 미작성 |
| [Payment 가져오기](Payment-가져오기.md) (운영 요청 대기 목록 · 연결표 · 매입 제외 목록) | ERP | Payment Server | 초안 (2026-12-09), OpenAPI 미작성 |
