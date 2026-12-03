# Unifi Pay Direct

🌐 **Language**: [English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | [ไทย](README.th.md) | 繁體中文

透過單一 HMAC 簽章的 REST API，**無需事前審核**即可接受**穩定幣付款**(USDT、JPYC) - 不需要安裝任何 SDK。

Unifi Pay Direct 是 Unifi Pay 推出的智能合約付款產品。與傳統付款閘道不同，商家可以透過 Unifi Pay 主控台自助註冊，無需經過人工審核流程即可立即開始收款。付款資金不會由 Unifi Pay 保管，而是透過智能合約直接從買方錢包轉移到賣方註冊的結算錢包。

## 為什麼選擇 Unifi Pay Direct

- **無需事前審核** - 當天註冊即可開始串接，建立付款連結前不需要經過人工商家審核流程。
- **智能合約結算** - 付款資金不由 Unifi Pay 保管，而是由智能合約本身直接分配給賣方註冊的錢包。
- **串接簡單** - 採用 HMAC 簽署請求的 REST API，不需要安裝 SDK 或依賴任何 client library。
- **多資產、多幣別** - 買方可用 USDT 或 JPYC 付款；賣方可用 USD、JPY 或 KRW 設定訂單價格(規劃支援 IDRP)。
- **費用低且透明** - 僅收取結算時自動扣除的 1% Protocol Fee。
- **可安全測試** - Kaia 的 Kairos Testnet 上提供 Preview 環境供串接測試，Production 則運行於 Kaia Mainnet。

## Unifi Pay Direct 與 Unifi Pay Classic 的差異

Unifi Pay 也提供 **Classic**，這是為想維持現有 PG 式串接、同時接受穩定幣付款並以法幣結算的商家所設計的另一項產品。兩項產品鎖定不同的串接方式：

| | Direct | Classic |
|---|---|---|
| 串接方式 | 全新 REST API，以付款連結為基礎 | 既有的 PG 式串接 |
| 導入流程 | 自助導入，無需事前審核 | 需另行完成導入流程 |
| 結算 | 穩定幣，直接進入賣方錢包 | 法幣，不需要加密貨幣錢包 |
| 適合對象 | 使用自助付款連結或 API 串接的商家 | 已使用既有 PG 式串接的商家 |

本儲存庫僅涵蓋 **Direct**。關於 Direct 與 Classic 的更多資訊，請參閱[Unifi Pay 官網](https://pay.unifi.me/)。

## 主要功能

- 不需 SDK 的 API 串接
- 伺服器對伺服器請求的 HMAC 驗證
- 付款連結的建立、列表查詢、強制失效，以及單一連結的交易紀錄查詢
- 付款狀態查詢 API
- 付款紀錄查詢 API(全狀態查詢與僅結算完成查詢，支援 cursor 匯出)
- 退款 API(DIRECT)，含事前資格查詢與專屬狀態查詢
- 商店列表查詢 API
- 支援付款結果 Webhook 通知
- 支援 USDT、JPYC 付款
- 支援 USD、JPY、KRW 訂單幣別
- 立即結算至已註冊的 Kaia Mainnet 錢包
- Kairos Testnet 上的 Preview 環境
- 1% Protocol Fee

## 串接流程

1. 註冊 Unifi Pay 主控台。
2. 註冊賣方與商店資訊。
3. 註冊 Kaia Mainnet 結算錢包。
4. 核發 API Key 與 API Secret。
5. 為 API 請求產生 HMAC 簽章。
6. 透過 API 請求建立付款連結。
7. 將取得的付款網址導向或分享給顧客。
8. 當已註冊 `callbackUrl` 時，透過 Webhook 接收付款結果，並視需要使用付款狀態查詢 API 取得詳細資訊。
9. 扣除 Protocol Fee 後的付款金額將結算至已註冊的錢包。

## API 環境

| 環境 | 網路 | Base URL |
|---|---|---|
| Preview | Kairos Testnet | `https://app-api-pay.unifi.me` |
| Production | Kaia Mainnet | `https://api-pay.unifi.me` |

## 身分驗證

伺服器對伺服器的 API 請求採用 **HMAC 驗證**。

必要的請求標頭：

```text
X-API-Key
X-Timestamp
X-Authorization-Hmac
```

HMAC 簽章：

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

`X-Timestamp` 必須在目前伺服器時間的 5 分鐘內，超出此範圍的請求會被拒絕，以防止重放攻擊。

本文件以 API **v2**(目前的預設版本)為基準。既有合作夥伴暫時仍可使用舊版 v1，但該版本正逐步淘汰 - 任何新串接都應使用 v2。

## 建立付款連結

```http
POST /api/seller/v2/payment/link
```

請求內容範例：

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

回應內容包含：

```json
{
  "linkUrl": "<payment-link-url>",
  "linkId": "<payment-link-id>"
}
```

將取得的 `linkUrl` 傳給顧客以開始付款。`requestId` 是冪等金鑰 - 以相同值重複送出請求會被視為重複核發而遭拒絕。

付款連結類型的交易在顧客實際完成付款前不會產生 `transactionId`，因此無法事先輪詢付款狀態查詢 API - 在此流程中 `callbackUrl` 實際上是必要項目。此網域也必須是已預先在主控台註冊的網域(參見下方 Webhook 段落)：建立連結時，Unifi Pay 會對 `callbackUrl` 送出一個空的 POST 請求以確認可達性(不會追蹤重新導向)，若沒有回應或收到 404，連結將不會被核發，並以 `406 PAYMENT_INVALID_REQUEST` 拒絕該請求。

## 查詢付款連結列表

```http
GET /api/seller/v2/payment/link?status={ACTIVE|EXPIRED}&page={page}&size={size}
```

預設為 `status=ACTIVE`。`size` 預設值為 20(以下其他列表查詢 API 的預設值為 50)。以 `status=EXPIRED` 查詢時僅會回傳失效後 30 天內的連結，更早失效的連結則不會列出。

## 強制讓付款連結失效

```http
POST /api/seller/v2/payment/link/{linkId}/disable
```

立即強制讓連結失效，使其無法再用於新的付款。此操作無法復原。

## 查詢付款連結的交易紀錄

```http
GET /api/seller/v2/payment/link/{linkId}/transaction?to={to}&from={from}
```

查詢該連結產生的所有交易，涵蓋所有狀態(包含 `FAILED` 與 `CANCELED`)。即使連結已失效，或建立時未註冊 `callbackUrl`，仍可查詢。`to` 為必填，省略 `from` 時預設為連結核發時間，可查詢的範圍上限為 90 天。同時支援 `status`、`paymentType`，以及以 cursor 為基礎的分頁(`cursor`/`size`，無 `page`)。此 API 屬於輪詢用途，並非 Webhook 的替代方案 - 用於在錯過 Webhook 時復原交易結果。

## 查詢付款狀態

```http
GET /api/seller/v2/payment/{transactionId}
```

付款狀態可能包含以下值：

- `CREATED` - 已建立付款
- `PENDING` - 付款進行中
- `PAID` - 付款成功
- `CONFIRMED` - 結算完成(最終狀態)
- `FAILED` - 付款失敗(最終狀態)
- `CANCELED` - 付款取消(最終狀態)

## Webhook

最多可預先註冊 5 個回呼網域；註冊為選擇性項目，但任何已註冊的網域都必須使用 `https://`。網域比對採用白名單方式 - 僅檢查網域本身，不檢查路徑或查詢字串。若指定的 `callbackUrl` 網域尚未註冊，將在建立連結時遭拒。

建立付款連結時若提供 `callbackUrl`，Unifi Pay 會以相同的 `transactionId` 非同步傳送付款結果。若付款成功，總共會傳送 2 次 - 狀態變為 `PAID` 時傳送第 1 次，變為 `CONFIRMED` 時傳送第 2 次。若付款未成功，則會改為傳送單一一次 Webhook，狀態為 `FAILED` 或 `CANCELED`。請勿假設傳送次數固定不變 - 應依實際收到的 `status` 值進行分流處理，並對每次接收都做冪等處理，因為傳送也可能重試。一收到第 1 次(`PAID`)Webhook，即可切換畫面至付款完成頁。

第 1 次 Webhook(`PAID`)：

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "PAID",
  "type": "PURCHASE"
}
```

第 2 次 Webhook(`CONFIRMED`)：

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "CONFIRMED",
  "type": "PURCHASE"
}
```

`blockchainTxId` 與 `blockchainNetworkFee` 在 `PAID` 階段尚未提供，僅在狀態達到 `CONFIRMED` 後才會回傳 - 請在收到第 2 次 Webhook 後，透過付款狀態查詢 API 取得金額與區塊鏈詳細資訊。

接收端伺服器必須回傳：

```http
HTTP 200 OK
```

若因 `5xx` 回應或無回應導致 Webhook 傳送失敗，Unifi Pay 會依下列排程重試：

| 重試次數 | 延遲時間 |
|---|---|
| 第 1 次 | 3 秒後 |
| 第 2 次 | 30 秒後 |
| 第 3 次 | 10 分鐘後 |
| 第 4 次 | 1 小時後 |
| 第 5 次 | 3 小時後 |

當已註冊 `callbackUrl` 時，付款結果會透過 Webhook 傳送。若需要詳細的付款資訊，請在收到 Webhook 後使用付款狀態查詢 API。

## 付款紀錄查詢

有兩個 endpoint 分別以不同範圍涵蓋付款與退款紀錄：

```http
GET /api/seller/v2/payment/transaction
```

回傳所有狀態(`CREATED`、`PENDING`、`PAID`、`CONFIRMED`、`FAILED`、`CANCELED`)的紀錄，可依日期(每次請求最多 90 天範圍)或付款類型篩選。

```http
GET /api/seller/v2/payment/settlement/transaction
```

僅回傳 `CONFIRMED`(已結算)的紀錄，可依日期、付款類型、交易 ID 或結算 ID 篩選。

若需走訪完整歷史資料(例如大量匯出)，請改用 cursor 分頁版本，而非 `page`/`size`：

```http
GET /api/seller/v2/payment/settlement/transaction/cursor
```

此 endpoint 同樣限制每次請求最多 90 天範圍，且不支援以單一交易 ID 或結算 ID 篩選。

## 查詢商店列表

```http
GET /api/seller/v2/store
```

列出合作夥伴已註冊的商店，包含各商店的 `partnerStoreId`、`name`、`status`、`orderCurrencyCodes` 與 `paymentCurrencyCodes`。建立付款連結時，請使用回傳的 `partnerStoreId` 作為 `storeId`。

## 支援的付款選項

| 項目 | 支援範圍 |
|---|---|
| 付款資產 | USDT、JPYC |
| 訂單幣別 | USD、JPY、KRW |
| Production 網路 | Kaia Mainnet |
| Preview 網路 | Kairos Testnet |
| Protocol Fee | 1% |

規劃未來支援 IDRP。KRW 訂單一律會換算為 USDT 或 JPYC 結算，結帳時訂單金額會換算為付款幣別。KRW 金額須為整數(不含小數點)。

## 退款

可透過 Unifi Pay 主控台的退款選單，或透過退款 API 申請退款。無論哪種方式，賣方都必須以自己的 Unifi Wallet 簽署並送出鏈上退款交易 - 由於這是一筆全新的鏈上轉帳，而非原付款的沖銷，因此原付款的 1% Protocol Fee 不會退還。

僅當原付款狀態為 `CONFIRMED` 且屬於 DIRECT 收款方式時，才能申請退款。同一筆原付款同一時間僅能有 1 筆退款進行中，未簽署的申請會自動取消。退款申請須於原付款完成日起 365 天內提出。

送出退款申請前，可先確認是否符合資格：

```http
GET /api/seller/v2/payment/refund/lookup?transactionId={transactionId}
```

回傳 `refundable`(布林值)與 `refundableAmount`；若不符合退款資格，會附上 `reason` 代碼說明原因：`ORIGINAL_NOT_CONFIRMED`、`ORIGINAL_NOT_REFUNDABLE`、`FULLY_REFUNDED` 或 `NOT_DIRECT_PAYOUT`。

```http
POST /api/seller/v2/payment/refund/direct
```

請求內容範例：

```json
{
  "requestId": "RFD-20260907-0001",
  "orderId": "LINK-3kQ9xR2mN7pLw8vBc1dEfH-a1B2c3D4e5F6",
  "orderCurrencyCode": "USD",
  "orderAmount": 30.0,
  "isPartial": true
}
```

回應內容包含：

```json
{
  "transactionId": "<refund-transaction-id>",
  "startPageUrl": "<refund-signing-page-url>"
}
```

賣方必須在 `startPageUrl` 上以自己的 Unifi Wallet 完成簽署，退款才會被執行；可用 `transactionId` 追蹤後續狀態。

透過付款狀態查詢/紀錄查詢 API 所看到的退款狀態可能是 `CREATED`、`PENDING`、`PAID`(已簽署、尚未結算)、`CONFIRMED`(最終)、`FAILED`(最終)或 `CANCELED`(最終，例如未簽署的申請自動取消)。退款結果會透過與付款相同的 Webhook 傳送，並帶有 `type: "REFUND"`。可在付款紀錄查詢 API 中以 `paymentType=REFUND` 篩選取得退款紀錄。

若需要退款專屬的檢視內容(包含鏈上結算細節)，請使用專屬的狀態查詢 endpoint：

```http
GET /api/seller/v2/payment/refund/{transactionId}
```

此 endpoint 會回傳更細緻的生命週期(`CREATED`、`REQUESTED`、`SUBMITTED`、`PAID`、`CONFIRMED`、`FAILED`、`CANCELED`)，以及 `failType`、`blockchainTxId`，並在結算完成後提供 `blockchainNetworkFee`。`REQUESTED` 與 `SUBMITTED` 在付款狀態查詢/紀錄查詢 API 中都會顯示為 `PENDING`。

## 常見問題(FAQ)

更多詳情請參閱 [Unifi Pay 客服中心](https://pay.unifi.me/help/)；以下是與串接相關的幾項重點：

- **是否有註冊費或設定費用？** 沒有。唯一的費用是付款時自動扣除的 1% Protocol Fee。
- **App ID 是什麼？** 這是註冊時由系統內部自動配發的識別碼，並非在賣方資訊註冊階段需要自行輸入的項目，也不會顯示在主控台中。已核發的 App ID 會維持不變，不需要重新核發或遷移。
- **結算錢包如何註冊？** 可直接輸入 Kaia Mainnet 上既有的外部/交易所錢包地址，或連結 Unifi Wallet，兩種方式擇一。無論以哪種方式註冊結算錢包，退款轉帳一律需要 Unifi Wallet。
- **付款金額是否有限制？** 有。以訂單幣別計算，支援範圍為 0.01-999,999 USD / 1-999,999,999 JPY / 1-999,999,999 KRW(僅限整數)；以付款幣別計算，支援範圍為 0.01-9,999,999 USDT / 1-999,999,999 JPYC。若商品價格低於某付款幣別的最低金額，可能無法使用該幣別付款。
- **是否提供測試環境？** 有 - Kairos Testnet 上的 Preview 環境可供正式上線前進行串接測試。
- **重新核發 API key 後會發生什麼事？** 舊 key 會立即失去建立新付款連結與查詢紀錄的權限，但以舊 key 建立的既有付款連結仍會正常運作。
- **如果錯過 Webhook 該怎麼辦？** 除了 Unifi Pay 本身的重試排程外，也可以直接使用單一連結的交易紀錄查詢 API 查詢該連結的交易，不需要等待重試。

## 文件

- Unifi Pay Direct
  https://pay.unifi.me/direct/

- Unifi Pay Direct 使用指南
  https://pay.unifi.me/guides/

- API 參考文件
  https://pay.unifi.me/api-reference-direct/

- Unifi Pay 主控台
  https://console.unifi.me/

- Preview 主控台
  https://app-console.unifi.me/

- 客服中心 / FAQ
  https://pay.unifi.me/help/
