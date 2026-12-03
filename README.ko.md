# Unifi Pay Direct

🌐 **Language**: [English](README.md) | 한국어 | [日本語](README.ja.md) | [ไทย](README.th.md) | [繁體中文](README.zh-Hant.md)

별도의 사전 심사 없이, 단일 HMAC 서명 REST API만으로 **스테이블코인 결제**(USDT, JPYC)를 받을 수 있습니다 - SDK 설치가 필요 없습니다.

Unifi Pay Direct는 Unifi Pay가 제공하는 스마트 컨트랙트 기반 결제 상품입니다. 기존 결제 게이트웨이와 달리, 가맹점은 별도의 심사 절차 없이 Unifi Pay 콘솔에서 직접 가입해 바로 결제를 받을 수 있습니다. 결제 대금은 Unifi Pay에 보관되지 않으며, 구매자 지갑에서 판매자가 등록한 정산 지갑으로 스마트 컨트랙트를 통해 직접 이동합니다.

## Unifi Pay Direct를 선택해야 하는 이유

- **사전 심사 없음** - 가입 당일부터 바로 연동을 시작할 수 있으며, 결제 링크를 만들기 전에 별도의 가맹점 심사 절차가 없습니다.
- **스마트 컨트랙트 정산** - 결제 대금은 Unifi Pay가 보관하지 않습니다. 스마트 컨트랙트가 판매자가 등록한 지갑으로 직접 분배합니다.
- **간단한 연동** - HMAC 요청 서명 방식의 REST API입니다. SDK 설치나 클라이언트 라이브러리 의존성이 없습니다.
- **다중 자산, 다중 통화** - 구매자는 USDT 또는 JPYC로 결제하며, 판매자는 USD·JPY·KRW로 주문 가격을 설정할 수 있습니다(IDRP 지원 예정).
- **낮고 투명한 수수료** - 정산 시 자동 차감되는 단일 1% Protocol Fee뿐입니다.
- **안전한 테스트** - Kaia의 Kairos Testnet 기반 Preview 환경에서 연동 테스트가 가능하며, Production은 Kaia Mainnet에서 운영됩니다.

## Unifi Pay Direct와 Unifi Pay Classic의 차이

Unifi Pay는 **Classic**도 함께 제공합니다. 기존 PG 방식 연동을 유지하면서 스테이블코인 결제를 받고 법정화폐로 정산받고자 하는 가맹점을 위한 별도 상품입니다. 두 상품은 서로 다른 연동 방식을 지향합니다:

| | Direct | Classic |
|---|---|---|
| 연동 방식 | 신규 REST API, 결제 링크 기반 | 기존 PG 방식 연동 |
| 온보딩 | 셀프서비스, 사전 심사 없음 | 별도 온보딩 필요 |
| 정산 | 스테이블코인, 판매자 지갑으로 직접 | 법정화폐, 암호화폐 지갑 불필요 |
| 적합한 대상 | 셀프서비스 결제 링크 또는 API 연동을 사용하는 가맹점 | 기존 PG 방식 연동을 사용하는 가맹점 |

이 저장소는 **Direct**만 다룹니다. Direct와 Classic에 대한 더 자세한 내용은 [Unifi Pay 웹사이트](https://pay.unifi.me/)를 참고하세요.

## 주요 기능

- SDK 없는 API 연동
- 서버 간 요청을 위한 HMAC 인증
- 결제 링크 발급, 목록 조회, 강제 만료, 링크별 거래 내역 조회
- 결제 상태 확인 API
- 결제 내역 조회 API (전 상태 조회 및 정산 전용 조회, cursor 기반 내보내기 지원)
- 환불 API (DIRECT) - 사전 조회 및 전용 상태 조회 포함
- 스토어 목록 조회 API
- 결제 결과 Webhook 지원
- USDT, JPYC 결제 지원
- USD, JPY, KRW 주문 통화 지원
- 등록된 Kaia Mainnet 지갑으로 즉시 정산
- Kairos Testnet 기반 Preview 환경
- 1% Protocol Fee

## 연동 흐름

1. Unifi Pay 콘솔에 가입합니다.
2. 판매자 및 스토어 정보를 등록합니다.
3. Kaia Mainnet 정산 지갑을 등록합니다.
4. API Key와 API Secret을 발급받습니다.
5. API 요청에 사용할 HMAC 서명을 생성합니다.
6. API로 결제 링크 발급을 요청합니다.
7. 반환된 결제 URL을 고객에게 리다이렉트하거나 공유합니다.
8. `callbackUrl`을 등록한 경우 Webhook으로 결제 결과를 수신하고, 필요 시 결제 상태 확인 API로 상세 정보를 조회합니다.
9. Protocol Fee를 제외한 결제 금액이 등록된 지갑으로 정산됩니다.

## API 환경

| 환경 | 네트워크 | Base URL |
|---|---|---|
| Preview | Kairos Testnet | `https://app-api-pay.unifi.me` |
| Production | Kaia Mainnet | `https://api-pay.unifi.me` |

## 인증

서버 간 API 요청은 **HMAC 인증**을 사용합니다.

필수 요청 헤더:

```text
X-API-Key
X-Timestamp
X-Authorization-Hmac
```

HMAC 서명:

```text
BASE64(
  HMACSHA256(
    apiSecret,
    HTTP_METHOD
    + URI
    + X-API-Key
    + X-Timestamp
    + REQUEST_BODY
  )
)
```

`X-Timestamp`는 현재 서버 시각 기준 5분 이내여야 하며, 이 범위를 벗어난 요청은 재전송 공격 방지를 위해 거부됩니다.

이 문서는 API **v2**(현재 기본값) 기준입니다. 기존 파트너를 위한 레거시 v1도 당분간 제공되지만 단계적으로 중단될 예정이므로, 신규 연동은 반드시 v2를 사용하세요.

## 결제 링크 발급

```http
POST /api/seller/v2/payment/link
```

요청 바디 예시:

```json
{
  "requestId": "REQ-20260304-0001",
  "storeId": "123",
  "serviceName": "MyShop",
  "itemName": "Premium Plan",
  "itemPrice": 12.34,
  "orderCurrencyCode": "USD",
  "returnUrl": "https://myshop.com/payment/return",
  "callbackUrl": "https://myshop.com/payment/callback",
  "expiresAt": "2026-08-31T00:00:00Z"
}
```

응답:

```json
{
  "linkUrl": "<payment-link-url>",
  "linkId": "<payment-link-id>"
}
```

반환된 `linkUrl`을 고객에게 전달해 결제를 시작하세요. `requestId`는 멱등키로, 동일한 값으로 재요청하면 중복 발급으로 거부됩니다.

결제 링크 방식의 거래는 고객이 실제로 결제하기 전까지 `transactionId`가 생성되지 않으므로, 결제 상태 확인 API로 사전 폴링이 불가능합니다 - 이 흐름에서는 `callbackUrl`이 사실상 필수입니다. 또한 콘솔에 미리 등록된 도메인에 속해야 합니다(아래 Webhook 항목 참고): 링크 발급 시점에 Unifi Pay가 `callbackUrl`로 빈 POST 요청을 보내 도달 가능 여부를 확인하며(리다이렉트는 따라가지 않습니다), 응답이 없거나 404가 반환되면 링크가 발급되지 않고 `406 PAYMENT_INVALID_REQUEST`로 거부됩니다.

## 결제 링크 목록 조회

```http
GET /api/seller/v2/payment/link?status={ACTIVE|EXPIRED}&page={page}&size={size}
```

기본값은 `status=ACTIVE`입니다. `size` 기본값은 20입니다(아래의 다른 목록 조회 API들은 기본값 50). `status=EXPIRED` 조회는 만료 후 30일 이내의 링크만 반환하며, 그보다 오래된 만료 링크는 제외됩니다.

## 결제 링크 강제 만료

```http
POST /api/seller/v2/payment/link/{linkId}/disable
```

링크를 즉시 강제 만료시켜 더 이상 결제에 사용할 수 없게 만듭니다. 이 작업은 되돌릴 수 없습니다.

## 결제 링크 거래 내역 조회

```http
GET /api/seller/v2/payment/link/{linkId}/transaction?to={to}&from={from}
```

해당 링크로 발생한 모든 거래를 전 상태(`FAILED`, `CANCELED` 포함)로 조회합니다. 링크가 이미 만료되었거나 `callbackUrl`을 등록하지 않았어도 조회할 수 있습니다. `to`는 필수이며, `from`을 생략하면 링크 발급 시각이 기본값으로 적용되고 조회 가능 기간은 최대 90일입니다. `status`, `paymentType`, cursor 기반 페이지네이션(`cursor`/`size`, `page` 없음)도 지원합니다. 이 API는 폴링용이며 Webhook을 대체하지 않습니다 - Webhook을 놓쳤을 때 결과를 복구하는 용도로 사용하세요.

## 결제 상태 확인

```http
GET /api/seller/v2/payment/{transactionId}
```

결제 상태는 다음 값을 가질 수 있습니다:

- `CREATED` - 결제 생성됨
- `PENDING` - 결제 진행 중
- `PAID` - 결제 성공
- `CONFIRMED` - 정산 완료(종결)
- `FAILED` - 결제 실패(종결)
- `CANCELED` - 결제 취소(종결)

## Webhook

콜백 도메인은 최대 5개까지 사전 등록할 수 있습니다. 등록은 선택 사항이지만, 등록하는 도메인은 반드시 `https://`를 사용해야 합니다. 도메인 매칭은 allowlist 방식으로, 경로나 쿼리스트링이 아닌 도메인만 확인합니다. 등록되지 않은 도메인을 `callbackUrl`로 지정하면 링크 발급 시점에 거부됩니다.

결제 링크 발급 시 `callbackUrl`을 지정하면, Unifi Pay는 동일한 `transactionId`로 결제 결과를 비동기 전송합니다. 결제가 성공하면 총 2회 전송됩니다 - 상태가 `PAID`가 될 때 1차, `CONFIRMED`가 될 때 2차. 결제가 성공하지 못하면 `FAILED` 또는 `CANCELED` 상태의 단일 Webhook이 대신 전송됩니다. 수신 횟수를 고정으로 가정하지 말고 실제로 수신한 `status` 값에 따라 분기하며, 재전송될 수 있으므로 매 수신마다 멱등하게 처리하세요. 1차(`PAID`) Webhook을 수신한 시점부터 결제 완료 화면으로 전환할 수 있습니다.

1차 Webhook (`PAID`):

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "PAID",
  "type": "PURCHASE"
}
```

2차 Webhook (`CONFIRMED`):

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "CONFIRMED",
  "type": "PURCHASE"
}
```

`blockchainTxId`와 `blockchainNetworkFee`는 `PAID` 시점에는 아직 반환되지 않으며, `CONFIRMED`에 도달해야 반환됩니다. 결제 금액과 블록체인 상세 정보는 2차 Webhook 수신 후 결제 상태 확인 API로 조회하세요.

수신 서버는 다음을 반환해야 합니다:

```http
HTTP 200 OK
```

가맹점 서버가 `5xx` 오류를 반환하거나 응답이 없으면, Unifi Pay는 아래 정책에 따라 재전송합니다:

| 재시도 | 지연 시간 |
|---|---|
| 1차 | 3초 |
| 2차 | 30초 |
| 3차 | 10분 |
| 4차 | 1시간 |
| 5차 | 3시간 |

`callbackUrl`을 등록한 경우 결제 결과는 Webhook으로 전달됩니다. 상세한 결제 정보가 필요하면 Webhook 수신 후 결제 상태 확인 API를 사용하세요.

## 결제 내역 조회

결제와 환불 내역을 서로 다른 범위로 조회하는 두 개의 엔드포인트가 있습니다:

```http
GET /api/seller/v2/payment/transaction
```

전 상태(`CREATED`, `PENDING`, `PAID`, `CONFIRMED`, `FAILED`, `CANCELED`)의 기록을 반환하며, 날짜(요청당 최대 90일 범위) 또는 결제 타입으로 필터링할 수 있습니다.

```http
GET /api/seller/v2/payment/settlement/transaction
```

`CONFIRMED`(정산 완료) 기록만 반환하며, 날짜·결제 타입·거래 ID·지급 명세서 ID로 필터링할 수 있습니다.

전량 순회(예: 대량 내보내기)가 필요하면 `page`/`size` 대신 cursor 기반 버전을 사용하세요:

```http
GET /api/seller/v2/payment/settlement/transaction/cursor
```

이 역시 요청당 최대 90일 범위로 제한되며, 단건 거래 ID나 지급 명세서 ID로는 필터링할 수 없습니다.

## 스토어 목록 조회

```http
GET /api/seller/v2/store
```

파트너가 등록한 스토어 목록을 `partnerStoreId`, `name`, `status`, `orderCurrencyCodes`, `paymentCurrencyCodes`와 함께 반환합니다. 결제 링크를 발급할 때는 반환된 `partnerStoreId`를 `storeId`로 사용하세요.

## 지원하는 결제 옵션

| 항목 | 지원 범위 |
|---|---|
| 결제 자산 | USDT, JPYC |
| 주문 통화 | USD, JPY, KRW |
| Production 네트워크 | Kaia Mainnet |
| Preview 네트워크 | Kairos Testnet |
| Protocol Fee | 1% |

IDRP는 향후 지원 예정입니다. KRW 주문은 항상 USDT 또는 JPYC로 환산되어 결제되며, 결제 시점에 주문 금액이 결제 통화로 환산됩니다. KRW 금액은 정수(소수점 없음)여야 합니다.

## 환불

환불은 Unifi Pay 콘솔의 환불 메뉴 또는 환불 API를 통해 요청할 수 있습니다. 어느 경로든 판매자가 본인의 Unifi Wallet로 직접 서명해 온체인으로 송금해야 합니다 - 원결제를 취소하는 것이 아니라 새로운 온체인 송금이므로, 원결제의 1% Protocol Fee는 환불되지 않습니다.

환불은 원결제가 `CONFIRMED` 상태이고 DIRECT 수취 건일 때만 요청할 수 있습니다. 같은 원결제에 대해 동시에 진행 중인 환불은 1건만 허용되며, 서명하지 않은 접수 건은 자동으로 취소됩니다. 환불은 원결제 완료일로부터 365일 이내에 요청해야 합니다.

환불을 접수하기 전에 가능 여부를 확인할 수 있습니다:

```http
GET /api/seller/v2/payment/refund/lookup?transactionId={transactionId}
```

`refundable`(boolean)과 `refundableAmount`를 반환하며, 접수할 수 없는 경우 사유를 설명하는 `reason` 코드를 함께 반환합니다: `ORIGINAL_NOT_CONFIRMED`, `ORIGINAL_NOT_REFUNDABLE`, `FULLY_REFUNDED`, `NOT_DIRECT_PAYOUT` 중 하나입니다.

```http
POST /api/seller/v2/payment/refund/direct
```

요청 바디 예시:

```json
{
  "requestId": "RFD-20260907-0001",
  "orderId": "LINK-3kQ9xR2mN7pLw8vBc1dEfH-a1B2c3D4e5F6",
  "orderCurrencyCode": "USD",
  "orderAmount": 30.0,
  "isPartial": true
}
```

응답:

```json
{
  "transactionId": "<refund-transaction-id>",
  "startPageUrl": "<refund-signing-page-url>"
}
```

판매자는 환불이 실행되기 전에 `startPageUrl`에서 본인의 Unifi Wallet로 서명해야 하며, 이후 `transactionId`로 상태를 추적합니다.

결제 상태 확인/내역 조회 API로 본 환불 상태는 `CREATED`, `PENDING`, `PAID`(서명 완료, 정산 전), `CONFIRMED`(종결), `FAILED`(종결), `CANCELED`(종결 - 예: 서명하지 않은 접수 건의 자동 취소) 중 하나입니다. 환불 결과는 결제와 동일한 Webhook으로 `type: "REFUND"`와 함께 전달됩니다. 환불 내역은 결제 내역 조회 API에서 `paymentType=REFUND`로 필터링해 조회할 수 있습니다.

온체인 정산 상세를 포함한 환불 전용 조회가 필요하면 전용 상태 조회 엔드포인트를 사용하세요:

```http
GET /api/seller/v2/payment/refund/{transactionId}
```

이 엔드포인트는 더 세분화된 생명주기(`CREATED`, `REQUESTED`, `SUBMITTED`, `PAID`, `CONFIRMED`, `FAILED`, `CANCELED`)와 함께 `failType`, `blockchainTxId`, 정산 완료 시 `blockchainNetworkFee`를 반환합니다. `REQUESTED`와 `SUBMITTED`는 결제 상태 확인/내역 조회 API에서는 모두 `PENDING`으로 표시됩니다.

## FAQ

더 자세한 내용은 [Unifi Pay 고객센터](https://pay.unifi.me/help/)에서 확인할 수 있습니다. 연동과 관련된 주요 항목만 정리하면:

- **가입비나 설정 비용이 있나요?** 없습니다. 결제 시점에 자동으로 차감되는 1% Protocol Fee가 유일한 비용입니다.
- **App ID란 무엇인가요?** 가입 시 시스템 내부에서 자동으로 부여되는 식별자입니다. 판매자 정보 등록 단계에서 직접 입력하는 항목이 아니며 콘솔에도 표시되지 않습니다. 이미 발급된 App ID는 그대로 유지되므로 재발급이나 이전이 필요 없습니다.
- **정산 지갑은 어떻게 등록하나요?** Kaia Mainnet의 기존 외부/거래소 지갑 주소를 직접 입력하거나, Unifi Wallet을 연결하는 두 가지 방법 중 하나로 등록합니다. 정산 지갑을 어느 방식으로 등록했든, 환불 송금은 항상 Unifi Wallet이 필요합니다.
- **결제 금액에 한도가 있나요?** 네. 주문 통화 기준 0.01~999,999 USD / 1~999,999,999 JPY / 1~999,999,999 KRW(정수만)이고, 결제 통화 기준 0.01~9,999,999 USDT / 1~999,999,999 JPYC입니다. 상품 가격보다 결제 통화의 최소 금액이 더 큰 경우 해당 통화로는 결제할 수 없을 수 있습니다.
- **테스트 환경이 있나요?** 네 - Kairos Testnet 기반 Preview 환경에서 실제 출시 전 연동 테스트를 할 수 있습니다.
- **API 키를 재발급하면 어떻게 되나요?** 이전 키는 신규 결제 링크 발급과 내역 조회 권한을 즉시 잃지만, 이전 키로 이미 생성된 결제 링크는 계속 정상 작동합니다.
- **Webhook을 놓치면 어떻게 하나요?** Unifi Pay 자체 재전송 정책 외에도, 링크별 거래 내역 조회 API로 재전송을 기다리지 않고 바로 특정 링크의 거래를 조회할 수 있습니다.

## 문서

- Unifi Pay Direct
  https://pay.unifi.me/direct/

- Unifi Pay Direct 가이드
  https://pay.unifi.me/guides/

- API 레퍼런스
  https://pay.unifi.me/api-reference-direct/

- Unifi Pay 콘솔
  https://console.unifi.me/

- Preview 콘솔
  https://app-console.unifi.me/

- 고객센터 / FAQ
  https://pay.unifi.me/help/
