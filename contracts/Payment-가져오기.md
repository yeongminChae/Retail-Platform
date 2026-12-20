# Payment 가져오기 계약 (Payment → ERP)

Payment가 ERP에 **물어서 가져오는** API 3종이다. ERP는 다른 시스템을 호출하지 않으므로(ADR-0024), ERP가 Payment에 알려야 할 것은 Payment가 가져간다. Payment가 ERP로 **보내는** 결제 상태 · 종료 신호 · 매입 결과는 [Payment → ERP 전송](Payment-전송.md)이다.

- 상태: 초안 (2026-12-09)
- 근거: ADR-0024, 0040, 0042, 0047, 0048, 0051, 0057, 0058, 0062, 0063, 0065
- 가져가는 쪽 상세: PAYMENT-SIMULATOR `docs/phase2/` 04(운영 요청) · 06(가맹점 · 터미널) · 07(매입)
- 주는 쪽 상세: Retail-ERP `docs/` E02(일 대사 · 매입 제외 목록) · E03(운영 요청) · E05(연결표)

## 1. API 목록

| API | 메서드 · 경로 | 주기 |
|---|---|---|
| 운영 요청 대기 목록 | `GET /api/payment/v1/ops-requests?limit=100` | 5분 (ADR-0040) |
| 연결표 전체 | `GET /api/payment/v1/terminal-map` | 하루 1회, 기본 03:00 (ADR-0048) |
| 연결표 변경분 | `GET /api/payment/v1/terminal-map/changes?afterVersion=N&limit=500` | 5분, 운영 요청 수집 때 함께 (ADR-0048) |
| 매입 제외 목록 | `GET /api/payment/v1/acquisition-exclusions?storeCode=1000&bizDate=2026-11-26` | 매일 05:00, Payment 자체 검증을 통과한 점포 · 영업일마다 1회 (ADR-0057) |

- 인증: `Authorization: Bearer <Payment의 ERP용 API 키>` (ADR-0065). 점포 서버 키로 부르면 403 (허용되지 않은 API).
- `X-REQUEST-ID`: Payment가 호출마다 만든다 (ADR-0017).
- 응답은 `200` + JSON 본문이다. 오류는 HTTP 상태로 준다 (401 · 403 · 404 · 5xx). 이 API들은 읽기라 Payment는 실패하면 다음 주기에 다시 묻는다.
- 값 형식은 [점포 서버 → ERP 전송](점포-전송.md) 2.3과 같다.

## 2. 운영 요청 대기 목록 `ops-requests` (ADR-0040, 0047)

ERP에서 전산 담당자가 입력한 운영 확정 · 운영 취소 중 **종료 신호를 아직 받지 못한 것**을 요청 시각 순으로 준다 (Retail-ERP E03 4장).

```json
{
  "items": [
    {
      "requestId": "OPR-20261126-00000123",
      "kind": "CANCEL",
      "requestedAt": "2026-11-26T13:58:00+09:00",
      "requesterId": "E9001",
      "reason": "이중 결제 고객 문의",
      "target": { "type": "APPROVAL", "posTrx": "1000-20261125-0003-0042-01", "attemptSeq": 1 },
      "amount": 15000,
      "confirmation": null
    },
    {
      "requestId": "OPR-20261126-00000124",
      "kind": "CONFIRM",
      "requestedAt": "2026-11-26T14:02:00+09:00",
      "requesterId": "E9001",
      "reason": "VAN 확인 결과 승인",
      "target": { "type": "APPROVAL", "posTrx": "1000-20261126-0001-0201-01", "attemptSeq": 1 },
      "amount": null,
      "confirmation": {
        "status": "APPROVED", "approvalNo": "12345678", "vanTrxNo": "V202611260001", "amount": 23000,
        "cancelApprovalNo": null,
        "evidence": { "contact": "VAN 고객센터", "confirmedAt": "2026-11-26T13:50:00+09:00" }
      }
    }
  ]
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `requestId` | ✔ | ERP 요청 ID. Payment는 이 값으로 한 번만 실행하고(`OPS_REQUEST` 유니크), 종료 신호의 키로 돌려준다 |
| `kind` | ✔ | `CANCEL` 운영 취소 / `CONFIRM` 운영 확정 |
| `requestedAt` · `requesterId` · `reason` | ✔ | 요청 시각 · 요청자 사번 · 사유. Payment 감사 로그에 남긴다 |
| `target.type` | ✔ | `APPROVAL` 승인 / `CANCEL` 취소 / `REVERSAL` 망취소. 운영 취소는 늘 `APPROVAL` |
| `target.posTrx` · `target.attemptSeq` | ✔ | `APPROVAL`: 승인 posTrx + 시도 순번 (ADR-0058). `REVERSAL`: 되돌리려던 **원승인** posTrx + 시도 순번 (망취소 posTrx = 원승인 posTrx, ADR-0051). 원승인당 진행 중 망취소는 1건이라 이것으로 정해진다 (PAYMENT-SIMULATOR 10 2.3) |
| `target.cancelPosTrx` | | `CANCEL`일 때 취소 posTrx (이때 `posTrx` · `attemptSeq`는 `null`) |
| `amount` | 운영 취소 ✔ | 취소할 금액 = 원승인 금액 (v1 전액) |
| `confirmation` | 운영 확정 ✔ | 담당자가 확인한 결과 (아래) |

**`confirmation`** (PAYMENT-SIMULATOR 04 2.1)

| 대상 | `status` | 필수 값 |
|---|---|---|
| 승인 | `APPROVED` | `approvalNo` · `vanTrxNo` · `amount`(원승인 금액과 같아야 함) |
| 승인 | `DECLINED` | — |
| 취소 | `CANCELLED` | `cancelApprovalNo` |
| 취소 | `CANCEL_DECLINED` | — |
| 망취소 | `REVERSED` / `REVERSAL_DECLINED` | — |

- `evidence`(문의처 · 확인 일시)는 운영 확정에 필수다 (Retail-ERP E03 3장).
- **검사 분담:** ERP는 결과별 필수 값 · 근거 · 사유 · 운영 취소 허용 조건(빠짐 + 판매 미연결 + 판정 끝, E03 1장)만 본다. 원장 상태와 맞는지는 Payment가 최종 판단하고, 안 맞으면 `CLOSED_NO_CHANGE` + 사유로 종료 신호를 보낸다 (PAYMENT-SIMULATOR 04 3장).
- 종료 신호가 올 때까지 같은 요청이 계속 나온다. Payment는 이미 처리한 요청이면 실행하지 않고 저장된 결과로 종료 신호를 다시 낸다.
- 한 번에 최대 100건 (`limit` 최대 100).

## 3. 가맹점 · 터미널 연결표 `terminal-map` (ADR-0048)

ERP 기준정보 변경 로그를 그대로 쓴다 (Retail-ERP E05 7장). 버전은 기준정보와 같은 전사 공통 번호라 사이가 빈다.

**전체**

```json
{
  "version": 120345,
  "merchants": [
    { "merchantId": "00987654321", "storeCode": "1000", "crossTerminalCancelAllowed": true, "active": true }
  ],
  "terminals": [
    { "terminalId": "T1000000001", "merchantId": "00987654321", "storeCode": "1000", "posNo": "0001", "active": true }
  ]
}
```

| 레코드 | 키 | 필드 |
|---|---|---|
| 가맹점 `MERCHANT` | `merchantId` | `storeCode`, `crossTerminalCancelAllowed`(교차 취소 허용), `active` |
| 터미널 `TERMINAL` | `terminalId` | `merchantId`, `storeCode`, `posNo`, `active`. (`storeCode`, `posNo`)는 유일 |

- 터미널은 판매 POS · 고객센터 POS에만 있다. 운영 전용 POS(9999)는 터미널이 없다 (ADR-0047, E05 7장).
- Payment는 받은 전체로 사본을 한 번에 바꾼다. `version`을 다음 변경분 요청의 시작점으로 쓴다.
- 규모가 작아(점포 50 × POS 30 가정) 스트리밍하지 않는다.

**변경분**: [기준정보 배포](기준정보-배포.md) 5장과 같은 형식이다 (`afterVersion` · `toVersion` · `hasMore` · `items[]`의 `version` · `op` · `record`). `record.type`은 `MERCHANT` / `TERMINAL`, `urgent`는 싣지 않는다.

- ERP에 닿지 못하면 Payment는 가진 사본으로 계속 처리하고, 30분 넘게 실패하면 알린다 (PAYMENT-SIMULATOR 06 2.1).

## 4. 매입 제외 목록 `acquisition-exclusions` (ADR-0057, 0058)

Payment가 그 점포 · 영업일 승인들의 결제 상태 전송이 모두 ERP 확인을 받았고 격리가 0건인지 스스로 확인한 뒤, 점포 · 영업일마다 **하루 1회** 묻는다. 그 점포 · 영업일에 다음 날로 미룬 승인(이월 건)이 남아 있으면 **다음 날 같은 점포 · 영업일을 다시 묻는다** (PAYMENT-SIMULATOR 07, grilling Q8).

**요청**: `storeCode`(4자리), `bizDate`(`YYYY-MM-DD`, posTrx의 영업일 자리)

**응답**

```json
{
  "storeCode": "1000",
  "bizDate": "2026-11-26",
  "ready": true,
  "judgedAt": "2026-11-27T03:00:12+09:00",
  "excluded": [
    { "posTrx": "1000-20261126-0003-0042-01", "attemptSeq": 2 }
  ]
}
```

| 필드 | 설명 |
|---|---|
| `ready` | 점포 마감 **그리고** 판매 수신 완료 **그리고** 그 영업일 판정 끝. 결제 쪽 불일치는 막지 않는다 (ADR-0057) |
| `judgedAt` | 판정 기준 시각 (마지막 판정 · 수동 재판정의 시작 시각). `ready = false`면 `null` |
| `excluded[]` | 빠진 승인 중 어떤 확정 판매의 카드 결제 항목에도 이어지지 않은 것 (posTrx + 시도 순번). 무효 거래의 승인, **반품된 판매의 승인**(ADR-0062) 포함. 미확정은 넣지 않는다. `ready = false`면 빈 배열 |

- **Payment 처리** (PAYMENT-SIMULATOR 07 3장)
  - `ready = false`: 다음 날 다시 묻는다. 3일 연속이면 알린다.
  - 결제 상태가 `judgedAt` 10분 전(설정값) 이후에 바뀐 승인은 이번 매입에서 빼고 다음 날로 미룬다.
  - 이월 건이 남으면 그 점포 · 영업일의 매입은 끝나지 않은 것(`PARTIAL`)으로 두고 다음 날 다시 묻는다. 다시 물었는데 `judgedAt`이 지난번과 같으면 이월 건을 계속 보류하고, 3일 연속이면 알린다. Payment가 판정을 건너뛰지 않는다 (grilling Q10). 풀려면 담당자가 ERP에서 수동 재판정한다.
  - `excluded`에 Payment가 모르는 승인이 있으면 무시하고 경고 로그를 남긴다.
  - 제외된 승인은 자동 취소하지 않는다. 매입 결과 `EXCLUDED`로 ERP에 알린다 ([Payment → ERP 전송](Payment-전송.md) 5장).
- 같은 점포 · 영업일을 여러 날 다시 물을 수 있다. ERP는 그때마다 그 시점의 판정 결과를 준다 (읽기). ERP의 03:00 재판정은 열린 불일치가 있는 점포 · 영업일만 하므로, 불일치가 없으면 `judgedAt`은 바뀌지 않는다 (Retail-ERP E02 3장).

## 5. 대가와 후속 작업

- PAYMENT-SIMULATOR 과제
  - 04: 운영 요청 입력 형식을 2장으로 맞춘다. 망취소 대상은 원승인 posTrx + 시도 순번.
  - 06: 연결표 사본 동기화를 3장 형식으로 (전체 + 변경분, 기준정보와 같은 변경 로그 버전).
  - 07: 매입 제외 목록 조회를 4장 형식으로.
- Retail-ERP 과제
  - E03: 대기 목록 응답 형식, 운영 확정의 망취소 대상 입력(원승인 posTrx + 시도 순번).
  - E05: 연결표 전체 · 변경분 API.
  - E02: 매입 제외 목록 응답 (점포 · 영업일 단위).
- 타임아웃 (ADR-0066): 대기 목록 · 연결표 변경분 · 매입 제외 목록은 응답 10초(ERP 목표 2초), 연결표 전체는 30초(목표 10초). 실패하면 다음 주기에 다시 묻는다.
- 미정: 재매입 운영 요청(반송 건, backlog), VAN 거래번호(`vanTrxNo`) 형식.
- OpenAPI(YAML)는 구현 단계에서 이 문서를 옮겨 만든다.
