# Payment → ERP 전송 계약

Payment가 아웃박스로 ERP에 보내는 메시지 3종(결제 상태 · 종료 신호 · 매입 결과)의 필드 형식이다. 묶음 · 결과 코드 · HTTP 응답 · 인증 · 계약 버전은 [수신 공통](수신-공통.md)을 따른다.

- 상태: 초안 (2026-12-09). ERP 구현 3단계 기준
- 근거: ADR-0006, 0016, 0025, 0040, 0047, 0051, 0052, 0054, 0055, 0057, 0058, 0059, 0063, 0065
- 보내는 쪽 상세: PAYMENT-SIMULATOR `docs/phase2/` 02(결제 상태) · 04(종료 신호) · 07(매입 결과) · 12(`NOT_PROCESSED` · 대사 편입) · 13(`WAITING_RECON`)
- 받는 쪽 상세: Retail-ERP `docs/` E01(수신 공통) · E03(운영 요청) · E04(이상거래) · E09(정산 대사)

## 1. 메시지와 키

| # | 메시지 | API | 키 | 응답의 `key` | 버전 |
|---|---|---|---|---|---|
| 1 | 결제 상태 (posTrx별 합산) | 결제 상태 | `posTrx` | posTrx 그대로 | posTrx별 변경 순번 |
| 2 | 종료 신호 (운영 요청 결과) | 종료 신호 | `requestId` (ERP 요청 ID) | 요청 ID 그대로 | 1 고정 |
| 3 | 매입 결과 (승인 하나) | 매입 결과 | `posTrx` + `attemptSeq` | `posTrx:attemptSeq` | 승인별 매입 상태 변경 순번 |

- 결제 상태 · 매입 결과는 **바뀌는 메시지**다. Payment가 상태를 바꾸는 트랜잭션에서 버전을 1 올린다 (ADR-0052).
- Payment 아웃박스는 키마다 **최신 1건만** 보낸다 (PAYMENT-SIMULATOR 02 3.2). ERP는 버전을 건너뛰어 받을 수 있다. 그래서 두 메시지는 모두 **그 시점의 전체 스냅샷**이다. 어느 버전 하나만 받아도 ERP가 필요한 값을 모두 갖는다.
- 종료 신호는 바뀌지 않는 메시지다. 충돌로 거부되면 Payment를 고친 뒤 새로 판단한 결과로 보낸다 (ADR-0047, 0052).

## 2. 공통 형식

### 2.1 API

| API | 메서드 · 경로 |
|---|---|
| 결제 상태 | `POST /api/inbound/v1/payment-statuses` |
| 종료 신호 | `POST /api/inbound/v1/ops-request-results` |
| 매입 결과 | `POST /api/inbound/v1/acquisition-results` |

- 인증: `Authorization: Bearer <Payment용 API 키>` (ADR-0065). Payment 키는 점포에 묶이지 않는다.
- 요청 헤더 `X-REQUEST-ID`: 묶음마다 Payment가 만든다 (ADR-0017).
- 한 요청에 한 종류 API의 건만, 최대 100건 (수신 공통 1장).
- 주기: 5분 (ADR-0025). 세 메시지 모두 같은 전송 작업이 보내고, 묶음은 종류별로 나눈다.

### 2.2 요청 본문

```json
{
  "sentAt": "2026-11-26T15:25:00+09:00",
  "items": [ { "...": "건 하나" } ]
}
```

- 계약 버전은 경로의 `v1`이다 (ADR-0063).
- `sentAt`은 전송 정보다. 건의 내용이 아니므로 비교하지 않는다.

### 2.3 값 형식

[점포 서버 → ERP 전송](점포-전송.md) 2.3과 같다 (posTrx · 일시 · 금액 · 코드). 더하는 것:

| 값 | 형식 | 예 |
|---|---|---|
| 시도 순번 `attemptSeq` | 정수, 1부터. posTrx 안의 승인 시도 번호 (ADR-0045, 0058) | `1` |
| 승인번호 | 문자열, VAN이 준 값 그대로 | `"12345678"` |
| ERP 요청 ID | 문자열, ERP가 만든 값 그대로 | `"OPR-20261126-00000123"` |
| 가맹점 번호 | 문자열 (ADR-0048) | `"00987654321"` |
| 날짜 (입금 예정일 등) | `YYYY-MM-DD` | `2026-11-30` |
| 금액 | 원 단위 정수, **항상 양수**. 취소 · 매입 후 취소도 양수로 싣고 뜻은 필드 이름이 정한다 | `15000` |

- 카드 정보(카드번호 · BIN · 끝 4자리 · fingerprint)는 싣지 않는다 (ADR-0006).
- 점포 · 영업일은 따로 싣지 않는다. ERP가 posTrx에서 잘라 쓴다.

### 2.4 내용 비교 (ADR-0052)

- 비교 대상은 **건(`items[]`의 원소) 전체**다. 봉투(`sentAt`)는 뺀다.
- 표현 차이는 같은 내용으로 본다: 필드 순서, 숫자 표기, 일시 오프셋 표기. 배열은 자연 키로 정렬해 비교한다 (`approvals` · `chargedApprovals` = `attemptSeq`, `cancels` = `cancelPosTrx`, `reversals` = `originalAttemptSeq`, `unresolved` = `type` + `posTrx` + `attemptSeq`).
- Payment는 저장해 둔 스냅샷을 그대로 다시 보낸다 (재시도 · 기간 재전송, ADR-0054). 결제 상태는 `PAYMENT_TRX_STATUS.SNAPSHOT`, 종료 신호 · 매입 결과는 원장에 남긴 내용이다 (PAYMENT-SIMULATOR 02 5.4).

## 3. 결제 상태 (`payment-statuses`, ADR-0025)

판단 기준은 **"고객 돈이 지금 빠져 있는가"**다. 합산 규칙은 PAYMENT-SIMULATOR 02 1장.

```json
{
  "posTrx": "1000-20261126-0003-0042-01",
  "version": 3,
  "status": "NOT_CHARGED",
  "chargedAmount": 0,
  "chargedApprovals": [],
  "approvals": [
    { "attemptSeq": 1, "finalStatus": "APPROVED", "amount": 15000,
      "approvalNo": "12345678", "approvedAt": "2026-11-26T10:00:01+09:00", "source": "ONLINE" }
  ],
  "cancels": [
    { "kind": "CUSTOMER", "cancelPosTrx": "1000-20261126-0001-0007-01",
      "originalAttemptSeq": 1, "amount": 15000, "cancelStatus": "CANCELLED",
      "cancelledAt": "2026-11-26T15:20:00+09:00" }
  ],
  "reversals": [],
  "unresolved": [],
  "manualReview": false,
  "changedAt": "2026-11-26T15:20:00+09:00"
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `posTrx` | ✔ | 키. 승인 posTrx (ADR-0045) |
| `version` | ✔ | posTrx별 변경 순번. 1부터 |
| `status` | ✔ | `CHARGED` 빠짐 / `NOT_CHARGED` 안 빠짐 / `UNRESOLVED` 미확정 |
| `chargedAmount` | ✔ | 빠진 승인 금액 합. 미확정이어도 이미 빠짐으로 확정된 승인은 넣는다 |
| `chargedApprovals[]` | ✔ (빈 배열 가능) | 빠진 승인 `attemptSeq` · `approvalNo` · `amount`. **2건 이상이면 이중 결제** |
| `approvals[]` | ✔ | 그 posTrx의 승인 시도 전부 |
| `approvals[].finalStatus` | ✔ | `APPROVED` / `DECLINED` / `UNKNOWN_TIMEOUT` / `PROCESSING` / `NOT_PROCESSED` |
| `approvals[].approvalNo` · `approvedAt` | | 승인일 때 |
| `approvals[].source` | ✔ | `ONLINE` 일반 / `RECONCILIATION` 원장 대사로 편입된 승인 (PAYMENT-SIMULATOR 12 3.4). 편입 승인은 카드 정보가 없어 **고객 반품 카드 확인을 할 수 없고, 운영 취소로만** 되돌린다 |
| `cancels[]` | ✔ (빈 배열 가능) | 이 posTrx 승인의 취소. 고객 반품 취소와 운영 취소 모두 **원승인 posTrx에** 싣는다 |
| `cancels[].kind` | ✔ | `CUSTOMER` 고객 반품 / `OPERATION` 운영 취소 (ADR-0040) |
| `cancels[].cancelPosTrx` | ✔ | 취소의 posTrx. 고객 반품은 반품 거래의 posTrx, 운영 취소는 운영 전용 POS 9999의 posTrx (ADR-0047). ERP는 이것으로 반품 판매를 찾는다 |
| `cancels[].originalAttemptSeq` | ✔ | 취소한 승인 시도 |
| `cancels[].cancelStatus` | ✔ | `PENDING` / `UNKNOWN_TIMEOUT` / `CANCELLED` / `CANCEL_DECLINED` / `NOT_PROCESSED` |
| `cancels[].cancelledAt` | | `CANCELLED`일 때 |
| `reversals[]` | ✔ (빈 배열 가능) | 망취소. 망취소는 원승인 posTrx를 같이 쓰므로 posTrx를 따로 싣지 않는다 (ADR-0051) |
| `reversals[].originalAttemptSeq` | ✔ | 망취소한 승인 시도 |
| `reversals[].reversalStatus` | ✔ | `PENDING` / `REVERSED` / `REVERSAL_DECLINED` / `NOT_PROCESSED` |
| `reversals[].reversedAt` | | `REVERSED`일 때 |
| `unresolved[]` | ✔ (빈 배열 가능) | 미확정 건. `type`(`APPROVAL` / `CANCEL` / `REVERSAL`) · `posTrx`(대상 posTrx: 승인 · 망취소는 원승인, 취소는 취소 posTrx) · `attemptSeq` · `status`(현재 상태) |
| `manualReview` | ✔ | 이 posTrx에 `MANUAL_REVIEW` 건이 걸려 있는가. ERP 이상거래 목록에 넣는다 (ADR-0021, Retail-ERP E04). 대사 대기(`WAITING_RECON`)는 미확정 + `false`로 나간다 (PAYMENT-SIMULATOR 13) |
| `changedAt` | ✔ | 이 버전이 만들어진 일시 |

- **`NOT_PROCESSED`(승인 없음):** VAN에 요청 자체가 없었다고 원장 대사가 확정한 것이다. 거절(`DECLINED`)과 다르다. 승인 `NOT_PROCESSED`는 안 빠짐, 취소 · 망취소 `NOT_PROCESSED`는 되돌리기 없음이다 (PAYMENT-SIMULATOR 12 3.2).
- 상태 값 중 `PROCESSING` · `PENDING`은 막 만든 순간에는 보내지 않는다. 같은 posTrx의 다른 계기(`MANUAL_REVIEW` 전환 등)로 스냅샷이 나갈 때 함께 실린다 (PAYMENT-SIMULATOR 02 2장).
- **ERP가 쓰는 곳:** 판매 결제 대사와 매입 제외 목록(posTrx + `attemptSeq`로 판매 결제 항목과 잇기, ADR-0058), 이상거래 목록(`manualReview`), 반품 대사(`cancels[]`의 `CUSTOMER` ↔ 반품 거래의 카드 항목), 운영 요청 화면 옆 표시(Retail-ERP E03).

## 4. 종료 신호 (`ops-request-results`, ADR-0047)

ERP 운영 요청(운영 확정 · 운영 취소, ADR-0040)을 Payment가 처리하고 끝났음을 알린다. 받으면 ERP는 그 요청을 대기에서 뺀다.

```json
{
  "requestId": "OPR-20261126-00000123",
  "version": 1,
  "result": "DONE",
  "reasonCode": null,
  "posTrx": "1000-20261125-0003-0042-01",
  "cancelPosTrx": "1000-20261126-9999-0001-01",
  "processedAt": "2026-11-26T14:05:12+09:00"
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `requestId` | ✔ | 키. ERP 요청 ID |
| `version` | ✔ | 1 고정 |
| `result` | ✔ | `DONE` 요청대로 반영 / `CLOSED_NO_CHANGE` 바꾸지 않고 종료 |
| `reasonCode` | | `DONE`은 보통 `null`, 같은 결과로 이미 확정돼 있었으면 `ALREADY_CONSISTENT`. `CLOSED_NO_CHANGE`는 필수: `TERMINAL_CONFLICT` · `VAN_DECLINED` · `TARGET_NOT_FOUND` · `NOT_UNRESOLVED` · `ALREADY_CANCELLED` · `ALREADY_REVERSED` 등. 목록은 PAYMENT-SIMULATOR 04 3장 |
| `posTrx` | ✔ | 요청 대상 승인 posTrx |
| `cancelPosTrx` | | 운영 취소를 실행했으면 Payment가 체번한 운영 전용 POS의 posTrx (ADR-0047) |
| `processedAt` | ✔ | 처리를 끝낸 일시 |

- 업무 판단(조치가 더 필요한가, 대사)은 종료 신호가 아니라 **결제 상태**로 한다 (ADR-0047). 운영 취소 결과는 같은 5분 전송의 결제 상태 `cancels[]`(`kind = OPERATION`)에도 실린다.
- 모르는 `reasonCode`는 받아서 그대로 보여 준다 (ADR-0052).

## 5. 매입 결과 (`acquisition-results`, ADR-0057)

승인 하나의 매입 상태 스냅샷이다. **현재 상태와 함께 매입 확정 정보 · 매입 후 취소 정보를 항상 싣는다.** 중간 버전을 건너뛰어도 ERP가 마지막 한 건으로 정산 합계(매입 확정 더하기 · 매입 후 취소 빼기, Retail-ERP E09)를 계산할 수 있게 하기 위해서다.

```json
{
  "posTrx": "1000-20261126-0001-0199-01",
  "attemptSeq": 1,
  "version": 3,
  "status": "CANCELLED_AFTER_ACQUISITION",
  "merchantId": "00987654321",
  "batchId": "ACQ-00987654321-20261126",
  "amount": 15000,
  "accepted": {
    "amount": 15000, "fee": 225, "payoutDate": "2026-11-30", "cardCompanyCode": "CARD_A"
  },
  "returned": null,
  "cancelledAfterAcquisition": {
    "amount": 15000, "cancelledAt": "2026-11-28T11:02:00+09:00"
  },
  "changedAt": "2026-11-28T11:02:00+09:00"
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `posTrx` · `attemptSeq` | ✔ | 키. 승인 하나 (ADR-0058) |
| `version` | ✔ | 승인별 매입 상태 변경 순번. 상태가 뒤로도 가므로(반송 → 다시 포함) 상태 값으로는 최신을 가릴 수 없다 |
| `status` | ✔ | `INCLUDED` 매입 요청함 / `EXCLUDED` 매입 제외 / `ACCEPTED` 매입 확정 / `RETURNED` 반송 / `CANCELLED_AFTER_ACQUISITION` 매입 뒤 취소 |
| `merchantId` | ✔ | 가맹점 번호 (ADR-0048) |
| `batchId` | | 매입 묶음 번호. `EXCLUDED`면 `null` |
| `amount` | ✔ | 승인 금액 |
| `accepted` | | 매입 확정 정보. `ACCEPTED`와 `CANCELLED_AFTER_ACQUISITION`에서 필수, 그 밖은 `null` |
| `accepted.amount` · `fee` · `payoutDate` | ✔ | 매입 금액 · 수수료 · 입금 예정일 |
| `accepted.cardCompanyCode` | ✔ | 매입 카드사 (ADR-0059). ERP는 카드사 × 입금 예정일로 묶어 입금 내역과 비교한다 |
| `returned` | | `RETURNED`일 때 `reasonCode`(반송 사유) · `returnedAt`, 그 밖은 `null` |
| `cancelledAfterAcquisition` | | `CANCELLED_AFTER_ACQUISITION`일 때 `amount` · `cancelledAt`, 그 밖은 `null` |
| `changedAt` | ✔ | 이 버전이 만들어진 일시 |

- **스냅샷 규칙:** 매입 확정 뒤 취소되면 `accepted`를 지우지 않고 `cancelledAfterAcquisition`을 더한다. 반송 뒤 다시 매입 요청에 포함되면(`INCLUDED`) `returned` · `accepted`는 `null`로 돌아간다. 이전 회차는 ERP가 받은 버전 이력에 남는다.
- v1의 매입 후 취소는 전액이다 (부분 반품은 backlog). 그래서 `cancelledAfterAcquisition`은 한 건이다.
- ERP는 버전을 받을 때마다 이력 행을 남긴다 (Retail-ERP E09). 이력은 참고용이고, 정산 합계는 **최신 스냅샷**으로 계산한다.

## 6. 대가와 후속 작업

- PAYMENT-SIMULATOR 과제
  - 02 4장 초안: `contractVersion` 제거, `approvals[].source` 추가, 상태 값에 `NOT_PROCESSED` 반영.
  - 04 6장 초안: `contractVersion` 제거, `version: 1` 추가.
  - 07 6장 초안: `contractVersion` 제거, `result` → `status`, `accepted` · `returned` · `cancelledAfterAcquisition` 블록과 `cardCompanyCode`로 바꾸기 (스냅샷 규칙).
  - 02 5.1 결과 처리: 수신 공통의 `REJECTED_CONFLICT` · 건별 `RETRY` · HTTP 404 (Retail-ERP E01에서 이미 과제로 넘김).
- Retail-ERP 과제
  - E09: 매입 결과를 스냅샷으로 받아, 정산 합계를 최신 스냅샷의 `accepted` · `cancelledAfterAcquisition`으로 계산.
  - E03 · E04: `source = RECONCILIATION` 승인은 "대사 편입 · 카드 반품 불가"로 표시.
- 미정
  - 카드사 코드 목록(`cardCompanyCode` 값). 시스템 간 코드 규칙(backlog)과 함께 정한다. 그때까지 예시 값은 자리표시다.
  - 반송 사유 코드 목록(`returned.reasonCode`). PAYMENT-SIMULATOR 07에서 정한다.
- 타임아웃은 [수신 공통](수신-공통.md) 6장 (ADR-0066).
- OpenAPI(YAML)는 구현 단계에서 이 문서를 옮겨 만든다.
