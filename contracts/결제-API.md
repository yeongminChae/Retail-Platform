# 결제 API 계약 (점포 서버 → Payment)

점포 서버(Retail-POS)가 Payment Server를 부르는 동기 API의 형식이다. 승인 · 조회 · 취소 · 취소 조회 · 망취소와 카드 공개키 목록을 다룬다.

- 상태: 초안 (2026-12-09). Payment 현재 코드가 아니라 **결정된 설계 기준**이다. 코드와 다른 곳은 7장의 Payment 과제
- 근거: ADR-0002, 0003, 0005, 0006, 0017, 0021, 0045, 0048, 0050, 0051, 0053, 0058, 0063, 0065
- 보내는 쪽 상세: Retail-POS `docs/P04-결제-연동.md`
- 받는 쪽 상세: PAYMENT-SIMULATOR `docs/phase2/` 01(posTrx) · 06(가맹점 · 터미널) · 09(단말 암호화) · 10(취소 · 망취소 재시도) · 11(미전송 · 결과 불명) · 14(확정기 · 조회)

## 1. API 목록

| API | 메서드 · 경로 | 언제 |
|---|---|---|
| 승인 | `POST /api/v1/payments/approve` | 카드 결제 |
| 승인 조회 | `POST /api/v1/payments/inquiry` | 승인 결과 불명 뒤 1회 (ADR-0003) |
| 취소 | `POST /api/v1/payments/cancel` | 거래 중지 보상 취소, 고객 반품 카드 취소 |
| 취소 조회 | `POST /api/v1/payments/cancel/inquiry` | 취소 결과 불명 뒤 |
| 망취소 | `POST /api/v1/payments/reversal` | 승인 조회 뒤에도 결과 불명일 때 (ADR-0003, 0051) |
| 카드 공개키 목록 | `GET /api/v1/card-keys` | 점포 서버 기동 때 + 하루 1회 (ADR-0050) |

- 운영 조회 · 운영 요청 등 사람이 쓰는 운영 API(`/api/ops/**`)는 이 계약에 넣지 않는다 (PAYMENT-SIMULATOR 03 · 04).
- `/api/v1/pos-trx/issue` · `/eot`는 쓰지 않으며 Payment에서 지운다 (ADR-0002, PAYMENT-SIMULATOR 01).

## 2. 공통 형식

### 2.1 헤더

| 헤더 | 필수 | 설명 |
|---|---|---|
| `Authorization` | ✔ | `Bearer <점포 서버의 Payment용 API 키>` (ADR-0063, 0065) |
| `X-REQUEST-ID` | ✔ | 점포 서버가 만든 추적 ID. Payment는 그대로 쓰고 응답 헤더로 돌려준다 (ADR-0017) |

- **점포 확인:** 요청의 posTrx(`posTrx` · `originalPosTrx`)의 점포가 키의 점포와 다르면 HTTP 403 (ADR-0065).

### 2.2 응답 본문

모든 업무 결과는 **HTTP 200**으로 돌려주고 본문의 `resultCode`로 나눈다.

```json
{
  "resultCode": "OK",
  "reasonCode": null,
  "message": null,
  "data": { "...": "API별" }
}
```

| 필드 | 설명 |
|---|---|
| `resultCode` | 업무 결과. 점포 서버는 이 값으로 다음 행동을 정한다 (2.4) |
| `reasonCode` | 세부 사유 코드 (거절 사유, 검증 실패 항목 등). 없으면 `null`. 모르는 값은 받아서 기록한다 (ADR-0063) |
| `message` | 사람이 읽는 설명. 점포 서버는 이 값으로 판단하지 않는다 |
| `data` | API별 결과. 검증 실패 · 미전송처럼 남은 기록이 없으면 `null` |

### 2.3 HTTP 상태

| HTTP | 언제 | 점포 서버 처리 |
|---|---|---|
| 200 | 업무 결과 (2.4) | `resultCode`로 처리 |
| 401 / 403 | 인증 실패, 키와 다른 점포 (ADR-0065) | **그 결제는 미전송이 확실하다.** 결제 건 실패로 두고 즉시 알림 |
| 404 | 경로 없음 (계약 버전을 지원하지 않음, ADR-0063) | 위와 같음 |
| 5xx · 응답 없음 · 타임아웃 | Payment 장애 | **결과 불명** (ADR-0053). 연결 자체를 못 한 경우만 미전송 |

- 401 · 403 · 404는 Payment가 업무 처리 전에 돌려주므로 VAN에 나가지 않았다. 점포 서버 설정이나 배포를 고쳐야 풀린다.

### 2.4 `resultCode`

| `resultCode` | 뜻 | 승인 · 승인 조회 | 취소 · 취소 조회 | 망취소 |
|---|---|---|---|---|
| `OK` | 요청대로 됐다 | 승인됨 | 취소됨 | 되돌려짐 |
| `DECLINED` | 확실히 안 됐다 (VAN 거절, 또는 Payment가 VAN 호출 전에 거부) | 거절. **같은 posTrx로 다시 결제 가능** (ADR-0045) | 취소 거절 | 망취소 거절. `reasonCode`로 갈린다 (4.5) |
| `NOT_SENT` | VAN에 나가지 않은 것이 확실하다 (ADR-0053) | 같은 posTrx로 다시 승인 가능 | 같은 취소 posTrx로 다시 가능 | 같은 posTrx로 다시 가능 |
| `UNKNOWN` | 결과를 모른다. VAN에 나갔을 수 있다 (ADR-0053) | 승인 조회 → 망취소 (ADR-0003) | 취소 조회 | 같은 posTrx로 재시도 (최대 3회, 그 뒤 이상거래) |
| `ALREADY_DONE` | 이미 같은 일이 끝나 있다 (취소 · 망취소 성공이 이미 있음) | — | 취소된 것으로 처리 | 되돌려진 것으로 처리 |
| `NOT_ALLOWED` | 업무 규칙상 할 수 없다 (VAN에 보내지 않음) | — | 취소 안 됨: 카드 불일치, 교차 취소 불허, 원승인 상태 등 | 망취소 안 됨: 다른 터미널, 원승인 상태 등 |
| `NOT_FOUND` | 대상이 없다 | 조회: 그 posTrx의 승인이 Payment에 없음 (4.2) | 원승인 · 취소 없음 | 원승인 없음 |
| `CONFLICT` | 같은 posTrx가 다른 내용으로 이미 쓰였다 (`POS_TRX_ALREADY_USED`) | 번호 재사용 버그. 결제 건 실패 + 즉시 알림 | 같음 | 같음 |
| `INVALID` | 요청 형식이 틀렸다 (VAN에 보내지 않음) | 결제 건 실패 + 즉시 알림 (점포 서버 버그) | 같음 | 같음 |

- 결과를 아는 것은 `OK` · `DECLINED` · `NOT_SENT` · `ALREADY_DONE` · `NOT_ALLOWED` · `NOT_FOUND` · `CONFLICT` · `INVALID`다. **`UNKNOWN`만 결과를 모른다.**
- 같은 posTrx의 요청이 아직 진행 중이면(VAN 응답 대기) `UNKNOWN` + `reasonCode = IN_PROGRESS`다. 점포 서버는 결과 불명과 같이 조회로 이어 간다.
- 승인 조회 결과가 Payment에 저장된 확정과 다르면 `UNKNOWN`이다. 점포 서버는 망취소로 간다. 어느 쪽이 맞아도 고객은 안전하다 (PAYMENT-SIMULATOR 14 3.2).

### 2.5 값 형식

[점포 서버 → ERP 전송](점포-전송.md) 2.3과 같다. 더하는 것:

| 값 | 형식 | 예 |
|---|---|---|
| posTrx | `^\d{4}-\d{8}-\d{4}-\d{4}-\d{2}$`, 영업일은 실제 날짜, 결제순번 `01`~`99` (ADR-0045) | `1000-20261126-0001-0199-01` |
| `attemptSeq` | 정수, 1부터. Payment가 매긴다 | `1` |
| 금액 | 원 단위 정수, 양수 | `15000` |

## 3. 카드 봉투 `encryptedCard` (ADR-0050)

승인 · 취소(고객 반품 · 보상 취소)는 카드 리더 시뮬레이터가 만든 봉투를 싣는다. 점포 서버는 봉투를 **그대로 중계**하고 열지 않는다.

```json
{
  "v": 1,
  "kid": "card-2026-11",
  "alg": "RSA-OAEP-256+A256GCM",
  "ek": "base64url...",
  "iv": "base64url...",
  "ct": "base64url...",
  "bin8": "53275012",
  "nonce": "base64url...",
  "issuedAt": "2026-11-26T20:13:58+09:00"
}
```

- 필드 · 암호 방식 · 검사 순서는 PAYMENT-SIMULATOR `docs/phase2/09-단말-암호화.md` 1장이 원본이다. 이 계약은 그 형식을 그대로 쓴다.
- 점포 서버는 봉투 본문을 로그 · 예외 메시지에 남기지 않는다. `kid` · `bin8`만 남긴다 (Retail-POS P04).
- **평문 카드(`card` · `cardNo`)는 이 계약에 없다.** Payment의 평문 입력 경로는 전환용이며, 플랫폼 실행 환경에서는 끈다 (`PLAINTEXT_CARD_NOT_ALLOWED`).

## 4. API별

### 4.1 승인 `POST /api/v1/payments/approve`

**요청**

```json
{
  "posTrx": "1000-20261126-0001-0199-01",
  "amount": 15000,
  "encryptedCard": { "...": "3장" }
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `posTrx` | ✔ | 결제 건 번호 (ADR-0045) |
| `amount` | ✔ | 승인 금액 |
| `encryptedCard` | ✔ | 카드 봉투 |

- 가맹점 · 터미널은 싣지 않는다. Payment가 posTrx의 점포 · POS로 찾는다 (ADR-0048, PAYMENT-SIMULATOR 06).

**응답 `data`**

```json
{
  "posTrx": "1000-20261126-0001-0199-01",
  "attemptSeq": 1,
  "finalStatus": "APPROVED",
  "approvalNo": "12345678",
  "approvedAt": "2026-11-26T20:14:01+09:00",
  "declineCode": null,
  "card": { "bin8": "53275012", "last4": "1234", "brand": "MASTER" }
}
```

| 필드 | 설명 |
|---|---|
| `attemptSeq` | 이 승인 시도의 순번. 점포 서버는 판매 결제 항목에 싣는다 (ADR-0058) |
| `finalStatus` | `APPROVED` / `DECLINED` / `UNKNOWN_TIMEOUT` / `PROCESSING` |
| `approvalNo` · `approvedAt` | 승인일 때. 판매 메시지에 그대로 싣는다 |
| `declineCode` | 거절일 때 VAN 원래 거절 코드 (참고용, 판단에 쓰지 않음). 플랫폼 코드는 `reasonCode` (ADR-0067) |
| `card` | 마스킹 정보 (BIN8 · 끝 4자리 · 브랜드). 카드번호 원문은 없다 (ADR-0006) |

| `resultCode` | `reasonCode` 예 |
|---|---|
| `OK` | — |
| `DECLINED` | VAN 거절 사유([코드 목록](코드-목록.md) 3장, 예: `ISSUER_DECLINED`), 또는 VAN 호출 전 거부: `TERMINAL_NOT_REGISTERED` · `TERMINAL_INACTIVE` · `MERCHANT_INACTIVE` (06), `CARD_DECRYPT_FAILED` · `CARD_ENVELOPE_EXPIRED` · `CARD_KEY_UNKNOWN` · `CARD_ENVELOPE_REPLAYED` · `INVALID_CARD` (09) |
| `NOT_SENT` | — |
| `UNKNOWN` | `IN_PROGRESS` 또는 없음 |
| `CONFLICT` | `POS_TRX_ALREADY_USED` |
| `INVALID` | `INVALID_POS_TRX` · `INVALID_AMOUNT` · `PLAINTEXT_CARD_NOT_ALLOWED` |

- 봉투 문제(`CARD_ENVELOPE_EXPIRED` 등)로 거부되면 카드를 다시 읽어 같은 posTrx로 다시 승인한다.
- 같은 posTrx · 같은 내용으로 다시 오면 저장된 결과를 다시 준다. 같은 내용은 봉투가 아니라 복호화한 카드의 fingerprint로 판단한다 (PAYMENT-SIMULATOR 09).

### 4.2 승인 조회 `POST /api/v1/payments/inquiry`

**요청**

```json
{ "posTrx": "1000-20261126-0001-0199-01", "attemptSeq": null }
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `posTrx` | ✔ | 조회할 승인의 posTrx |
| `attemptSeq` | | 없으면 그 posTrx의 **마지막 시도**. 승인 응답을 받지 못해(타임아웃 · 5xx) 시도 순번을 모를 때 비운다 |

- 마지막 시도로 충분한 이유: 같은 posTrx의 새 시도는 직전 시도가 확실히 거절됐을 때만 생긴다 (ADR-0045). 결과를 모르는 시도는 언제나 마지막 시도다.

**응답 `data`**: 승인 응답과 같은 형식. `attemptSeq`에 실제 조회한 시도 순번이 들어간다.

- Payment는 `UNKNOWN_TIMEOUT`과 만든 지 5초 넘은 `PROCESSING`을 VAN에 물어 확정한다. 5초 이하 `PROCESSING`, VAN이 못 찾음, 저장된 확정과 다름은 `UNKNOWN`이다 (PAYMENT-SIMULATOR 14).
- `NOT_FOUND`(그 posTrx의 승인이 Payment에 없음): Payment가 시도를 저장하지 못한 것이므로 **미전송과 같이 다룬다.** 같은 posTrx로 다시 승인한다.
  - 없는 경우: 요청이 Payment에 닿지 않음, 시도 저장(TX1) 실패, VAN에 안 나가서 시도를 지움(request-not-sent 정리), 또는 원래 요청이 아직 시도를 저장하기 전.
  - 마지막 경우에도 안전하다. Payment는 같은 posTrx의 승인을 VAN 호출 전에 한 줄로 세우고(posTrx 행 잠금), 뒤에 온 요청은 앞 요청이 만든 시도를 보고 같은 내용(금액 · 카드 fingerprint)이면 VAN을 다시 부르지 않고 저장된 결과를 준다. 원래 요청과 다시 보낸 요청 중 어느 쪽이 먼저 와도 VAN 승인은 한 번이다.
  - 다른 결제로 넘어간 뒤 원래 요청이 승인되면 ERP 대사가 "판매에 쓰이지 않은 승인"으로 잡는다 (ADR-0057).
  - 확인한 코드: PAYMENT-SIMULATOR `main` `4fa39c2` — `ApprovalPrepareTxService.prepare`(`acquireApprovalSerializationLock` → `findLatestByPosTrx` → `isSameApprovalPayload`면 재응답, 다르면 `POS_TRX_ALREADY_USED`), `PaymentInquiryServiceImpl`(시도 없음 → `NOT_FOUND`).
- `attemptSeq`를 비워 마지막 시도를 조회할 때, 마지막 시도가 request-not-sent 정리로 지워졌으면 그 앞의 `DECLINED` 시도가 나온다. 점포 서버는 거절로 보고 같은 posTrx로 다시 승인하므로 결과는 같다.

### 4.3 취소 `POST /api/v1/payments/cancel`

**요청**

```json
{
  "posTrx": "1000-20261126-0009-0012-01",
  "originalPosTrx": "1000-20261126-0001-0199-01",
  "originalAttemptSeq": 1,
  "encryptedCard": { "...": "3장" }
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `posTrx` | ✔ | 취소 posTrx. 보상 취소는 같은 거래 키 + 다음 결제순번, 고객 반품은 반품 거래 키 + 결제순번 (ADR-0051, Retail-POS P04) |
| `originalPosTrx` · `originalAttemptSeq` | ✔ | 취소할 승인. 판매에 저장한 값 |
| `encryptedCard` | ✔ | 카드 확인용. Payment는 원승인 카드와 같은지 본다 |
| `amount` | | 없으면 남은 금액 전부. **v1 플랫폼은 전액 취소만 하므로 싣지 않는다** (부분 반품은 backlog, PAYMENT-SIMULATOR 08) |

**응답 `data`**

```json
{
  "posTrx": "1000-20261126-0009-0012-01",
  "originalPosTrx": "1000-20261126-0001-0199-01",
  "originalAttemptSeq": 1,
  "cancelStatus": "CANCELLED",
  "cancelApprovalNo": "87654321",
  "cancelledAt": "2026-11-26T15:19:58+09:00",
  "declineCode": null
}
```

| 필드 | 설명 |
|---|---|
| `cancelStatus` | `CANCELLED` / `CANCEL_DECLINED` / `PENDING` / `UNKNOWN_TIMEOUT` |
| `cancelApprovalNo` · `cancelledAt` | 취소됐을 때. 반품 메시지에 그대로 싣는다 (점포-전송 3.3) |

| `resultCode` | `reasonCode` 예 |
|---|---|
| `OK` | — |
| `DECLINED` | VAN 거절 코드, 봉투 문제 (4.1과 같음) |
| `ALREADY_DONE` | `ALREADY_CANCELLED` · `ALREADY_REVERSED` |
| `NOT_ALLOWED` | `CARD_MISMATCH` · `MERCHANT_MISMATCH` · `CROSS_TERMINAL_CANCEL_NOT_ALLOWED` · `TERMINAL_NOT_REGISTERED` · `TERMINAL_INACTIVE` · 원승인이 승인 상태가 아님 (06 4.1) |
| `NOT_FOUND` | 원승인 없음 |
| `NOT_SENT` · `UNKNOWN` · `CONFLICT` · `INVALID` | 2.4와 같음 |

- 재시도는 **같은 취소 posTrx**로 한다. 같은 내용이면 저장된 결과를 다시 주고, 진행 중이면 그 상태를 준다 (ADR-0051, PAYMENT-SIMULATOR 10 1장). 내용이 다르면 `CONFLICT`.

### 4.4 취소 조회 `POST /api/v1/payments/cancel/inquiry`

```json
{ "posTrx": "1000-20261126-0009-0012-01" }
```

- 응답은 취소 응답과 같은 형식이다. 이미 `CANCELLED`인 건도 `ALREADY_DONE`이 아니라 `OK` + `CANCELLED`로 준다 (조회이므로).

### 4.5 망취소 `POST /api/v1/payments/reversal`

**요청**

```json
{
  "reversalPosTrx": "1000-20261126-0001-0199-01",
  "originalPosTrx": "1000-20261126-0001-0199-01",
  "originalAttemptSeq": null
}
```

| 필드 | 필수 | 설명 |
|---|---|---|
| `reversalPosTrx` | ✔ | **원승인 posTrx와 같아야 한다** (ADR-0051). 다르면 `INVALID` / `INVALID_POS_TRX` |
| `originalPosTrx` | ✔ | 되돌릴 승인의 posTrx |
| `originalAttemptSeq` | | 없으면 그 posTrx의 마지막 시도 (4.2와 같은 이유) |

- 금액은 싣지 않는다. Payment가 원승인에서 읽는다.

**응답 `data`**

```json
{
  "reversalPosTrx": "1000-20261126-0001-0199-01",
  "originalPosTrx": "1000-20261126-0001-0199-01",
  "originalAttemptSeq": 1,
  "reversalSeq": 1,
  "reversalStatus": "REVERSED",
  "declineCode": null
}
```

| 필드 | 설명 |
|---|---|
| `originalAttemptSeq` | 실제 되돌린 시도. 이상거래 메시지의 `originalAttemptSeq`로 쓴다 (점포-전송 5장) |
| `reversalSeq` | 망취소 시도 순번 (1~3, Payment가 매김) |
| `reversalStatus` | `REVERSED` / `REVERSAL_DECLINED` / `PENDING` |

| `resultCode` | `reasonCode` | 점포 서버 처리 (Retail-POS P04 2.3) |
|---|---|---|
| `OK` | — | 되돌려짐 → 다음 결제순번으로 다시 결제 |
| `ALREADY_DONE` | `ALREADY_REVERSED` · `ALREADY_CANCELLED` | 되돌려짐과 같음 |
| `DECLINED` | `ORIGINAL_NOT_REVERSIBLE` | VAN에서 원승인이 거절됨 → 돈이 빠지지 않음. 되돌려짐과 같음 |
| `DECLINED` | `ORIGINAL_NOT_FOUND` | 같은 posTrx로 재시도 (최대 3회). Payment가 `reversalSeq`를 올린다 |
| `DECLINED` | `ORIGINAL_MISMATCH` · 그 밖 | 이상거래 (`REVERSAL`) |
| `NOT_ALLOWED` | 다른 터미널, 원승인 상태 등 | 이상거래 |
| `UNKNOWN` | — | 같은 posTrx로 재시도, 3회 뒤 이상거래 |
| `NOT_SENT` | — | 같은 posTrx로 재시도 |
| `NOT_FOUND` · `CONFLICT` · `INVALID` | — | 이상거래 + 즉시 알림 |

### 4.6 카드 공개키 목록 `GET /api/v1/card-keys`

```json
{
  "resultCode": "OK", "reasonCode": null, "message": null,
  "data": [
    { "kid": "card-2026-11", "publicKey": "base64(SPKI)...", "notAfter": "2027-11-30T00:00:00+09:00", "active": true }
  ]
}
```

- 공개키는 비밀이 아니지만 바꿔치기를 막으려고 HTTPS + API 키로 받는다 (PAYMENT-SIMULATOR 09 3.2).
- 점포 서버는 받은 목록을 캐시해 카드 리더 시뮬레이터에 준다 (Retail-POS P04 2.5). 새 봉투는 `active = true`인 키로 만든다.

## 5. 타임아웃 (ADR-0003)

- 점포 서버 → Payment 응답 타임아웃 > Payment → VAN 응답 대기(기본 5초). Retail-POS 기본값은 VAN 대기 + 5초, 설정값이다 (P04 2.2).
- 카드 공개키 목록은 응답 10초, 연결 3초 (ADR-0066). 실패하면 가진 목록을 계속 쓴다.
- 응답 p95 목표는 미정 (부하 테스트 때, backlog).

## 6. 멱등 요약

| API | 같은 키로 다시 오면 |
|---|---|
| 승인 | 같은 posTrx · 같은 내용(금액 · 카드 fingerprint): 저장된 결과. 직전이 `DECLINED`면 새 시도. 결과를 모르는 시도 위에 다른 내용: `CONFLICT` |
| 취소 | 같은 취소 posTrx · 같은 내용: 저장된 결과 (진행 중이면 그 상태). 다른 내용: `CONFLICT` |
| 망취소 | 같은 posTrx: 직전이 `ORIGINAL_NOT_FOUND` 거절이고 3회 미만이면 새 시도, 그 밖은 저장된 결과 |
| 조회 · 취소 조회 · 공개키 | 읽기 (조회는 미확정을 VAN에 물어 확정할 수 있음) |

- 같은 봉투가 **다른 posTrx**로 오면 `CARD_ENVELOPE_REPLAYED`로 거부한다 (PAYMENT-SIMULATOR 09).

## 7. 대가와 후속 작업

- PAYMENT-SIMULATOR 과제 (현재 코드와 다른 곳)
  - 응답 봉투: `{ result_code, message, data }` → `{ resultCode, reasonCode, message, data }`. 지금 `message`에 담는 세부 코드는 `reasonCode`로 옮긴다.
  - `resultCode` 정리: `UNKNOWN_TIMEOUT` → `UNKNOWN`, `RETRY_LATER` → `UNKNOWN` + `IN_PROGRESS`, `NOT_SENT` 추가 (11), `ALREADY_CANCELLED` · `ALREADY_REVERSED` → `ALREADY_DONE` + 사유, `CANCEL_DECLINED` · `REVERSAL_DECLINED` → `DECLINED`, `CANCEL_NOT_ALLOWED` · `REVERSAL_NOT_ALLOWED` → `NOT_ALLOWED`. `INTERNAL_ERROR`는 결제 API에서 쓰지 않는다 (VAN 호출 전 / 후로 `NOT_SENT` · `UNKNOWN`, 11).
  - VAN 호출 전 거부(터미널 · 가맹점 · 봉투)의 `resultCode`를 `DECLINED`로.
  - 승인 조회 · 망취소의 `attemptSeq` · `originalAttemptSeq`를 선택으로 (없으면 마지막 시도).
  - 승인 응답에 `approvedAt`, 취소 응답에 `cancelledAt` 추가. `cardSummary` → `card`(`bin8` · `last4` · `brand`).
  - 승인 · 취소 요청의 `encryptedCard` (09), posTrx 새 형식 (01), 시스템 간 API 키 · 점포 확인 (ADR-0065).
- Retail-POS 과제
  - P04 결과 해석을 이 계약의 `resultCode` 표로 맞춘다. 특히 401 · 403 · 404는 미전송, 조회 `NOT_FOUND`는 미전송과 같이.
  - 결과 불명 뒤 조회 · 망취소는 시도 순번 없이 보낸다.
- VAN 거절 사유는 [코드 목록](코드-목록.md) 3장 (ADR-0067). `reasonCode`에 플랫폼 코드, `declineCode`에 VAN 원래 코드를 싣는다. PAYMENT-SIMULATOR 과제: 승인 거절 `D001` → `reasonCode = ISSUER_DECLINED`.
- OpenAPI(YAML)는 구현 단계에서 이 문서를 옮겨 만든다.
