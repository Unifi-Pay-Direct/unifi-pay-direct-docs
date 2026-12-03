# Unifi Pay Direct

🌐 **Language**: [English](README.md) | [한국어](README.ko.md) | 日本語 | [ไทย](README.th.md) | [繁體中文](README.zh-Hant.md)

単一のHMAC署名REST APIだけで、**事前審査なし**に**ステーブルコイン決済**(USDT、JPYC)を受け付けられます - SDKのインストールは不要です。

Unifi Pay Directは、Unifi Payが提供するスマートコントラクトベースの決済プロダクトです。従来の決済ゲートウェイとは異なり、加盟店はUnifi Payコンソールからセルフサービスで登録でき、手動の審査プロセスを経ずにすぐに決済を受け付けられます。決済代金はUnifi Payが保管することはなく、購入者のウォレットから販売者が登録した精算ウォレットへ、スマートコントラクトを通じて直接移動します。

## Unifi Pay Directを選ぶ理由

- **事前審査なし** - 登録当日から連携を開始できます。決済リンクを作成する前の手動の加盟店審査プロセスはありません。
- **スマートコントラクトによる精算** - 決済資金はUnifi Payが保管しません。スマートコントラクト自体が販売者が登録したウォレットへ直接分配します。
- **シンプルな連携** - HMACリクエスト署名方式のREST APIです。SDKのインストールやクライアントライブラリへの依存はありません。
- **複数資産・複数通貨対応** - 購入者はUSDTまたはJPYCで決済し、販売者はUSD・JPY・KRWで注文価格を設定できます(IDRPは対応予定)。
- **低く透明な手数料** - 精算時に自動で差し引かれる一律1%のProtocol Feeのみです。
- **安全にテスト可能** - KaiaのKairos Testnet上のPreview環境で連携テストができ、Productionは Kaia Mainnet で運用されます。

## Unifi Pay DirectとUnifi Pay Classicの違い

Unifi Payは**Classic**も提供しています。既存のPG方式の連携を維持しながらステーブルコイン決済を受け付け、法定通貨で精算を受けたい加盟店向けの別プロダクトです。両プロダクトは異なる連携スタイルを想定しています:

| | Direct | Classic |
|---|---|---|
| 連携スタイル | 新規REST API、決済リンクベース | 既存のPG方式連携 |
| オンボーディング | セルフサービス、事前審査なし | 別途オンボーディングが必要 |
| 精算 | ステーブルコイン、販売者ウォレットへ直接 | 法定通貨、暗号資産ウォレット不要 |
| 向いている対象 | セルフサービスの決済リンクまたはAPI連携を使う加盟店 | 既存のPG方式連携を使う加盟店 |

本リポジトリは**Direct**のみを扱います。DirectとClassicの詳細は[Unifi Payのウェブサイト](https://pay.unifi.me/)を参照してください。

## 主な機能

- SDK不要のAPI連携
- サーバー間リクエストのためのHMAC認証
- 決済リンクの発行・一覧取得・強制失効、リンク単位の取引履歴照会
- 決済ステータス確認API
- 決済履歴照会API(全ステータス照会と精算確定分のみの照会、カーソルによるエクスポート対応)
- 返金API(DIRECT) - 事前確認・専用ステータス照会付き
- ストア一覧照会API
- 決済結果のWebhook通知
- USDT、JPYC決済
- USD、JPY、KRW建ての注文通貨
- 登録済みKaia MainnetウォレットへのImmediate精算
- Kairos Testnet上のPreview環境
- 1%のProtocol Fee

## 連携フロー

1. Unifi Payコンソールに登録します。
2. 販売者情報とストア情報を登録します。
3. Kaia Mainnetの精算ウォレットを登録します。
4. API KeyとAPI Secretを発行します。
5. APIリクエスト用のHMAC署名を生成します。
6. APIで決済リンクの発行をリクエストします。
7. 返却された決済URLを顧客にリダイレクトまたは共有します。
8. `callbackUrl`を登録している場合はWebhookで決済結果を受信し、必要に応じて決済ステータス確認APIで詳細情報を取得します。
9. Protocol Feeを差し引いた決済金額が登録ウォレットへ精算されます。

## API環境

| 環境 | ネットワーク | Base URL |
|---|---|---|
| Preview | Kairos Testnet | `https://app-api-pay.unifi.me` |
| Production | Kaia Mainnet | `https://api-pay.unifi.me` |

## 認証

サーバー間のAPIリクエストには**HMAC認証**を使用します。

必須リクエストヘッダー:

```text
X-API-Key
X-Timestamp
X-Authorization-Hmac
```

HMAC署名:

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

`X-Timestamp`は現在のサーバー時刻から5分以内である必要があり、この範囲外のリクエストはリプレイ攻撃防止のため拒否されます。

本ドキュメントはAPI **v2**(現在のデフォルト)を基準にしています。既存パートナー向けにレガシーv1も当面提供されますが、段階的に廃止される予定のため、新規連携では必ずv2を使用してください。

## 決済リンクの発行

```http
POST /api/seller/v2/payment/link
```

リクエストボディの例:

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

レスポンス:

```json
{
  "linkUrl": "<payment-link-url>",
  "linkId": "<payment-link-id>"
}
```

返却された`linkUrl`を顧客に送付して決済を開始します。`requestId`はべき等キーで、同じ値で再リクエストすると重複発行として拒否されます。

決済リンク方式の取引は、顧客が実際に決済するまで`transactionId`が発行されないため、事前に決済ステータス確認APIをポーリングすることはできません - このフローでは`callbackUrl`が事実上必須です。また、コンソールに事前登録済みのドメインに属している必要があります(下記Webhookの項を参照): リンク発行時にUnifi Payが`callbackUrl`へ空のPOSTリクエストを送信して到達可能性を確認し(リダイレクトは追跡しません)、応答がない場合や404が返された場合は、リンクは発行されず`406 PAYMENT_INVALID_REQUEST`で拒否されます。

## 決済リンク一覧の照会

```http
GET /api/seller/v2/payment/link?status={ACTIVE|EXPIRED}&page={page}&size={size}
```

デフォルトは`status=ACTIVE`です。`size`のデフォルトは20です(以下の他の一覧照会APIのデフォルトは50)。`status=EXPIRED`での照会は失効後30日以内のリンクのみを返し、それより古い失効リンクは除外されます。

## 決済リンクの強制失効

```http
POST /api/seller/v2/payment/link/{linkId}/disable
```

リンクを即座に強制失効させ、新規決済に使用できなくします。この操作は取り消せません。

## 決済リンクの取引履歴照会

```http
GET /api/seller/v2/payment/link/{linkId}/transaction?to={to}&from={from}
```

指定したリンクから発生した全ての取引を、全ステータス(`FAILED`、`CANCELED`を含む)で照会します。リンクがすでに失効していても、その発行時に`callbackUrl`を登録していなくても照会できます。`to`は必須で、`from`を省略するとリンク発行時刻がデフォルトになり、照会可能な期間は最大90日です。`status`、`paymentType`、カーソルベースのページネーション(`cursor`/`size`、`page`はなし)にも対応しています。このAPIはポーリング用であり、Webhookの代替ではありません - Webhookを受信できなかった場合に結果を復旧する用途に使用してください。

## 決済ステータスの確認

```http
GET /api/seller/v2/payment/{transactionId}
```

決済ステータスには以下の値があります:

- `CREATED` - 決済が作成された
- `PENDING` - 決済処理中
- `PAID` - 決済成功
- `CONFIRMED` - 精算完了(確定)
- `FAILED` - 決済失敗(確定)
- `CANCELED` - 決済キャンセル(確定)

## Webhook

コールバックドメインは事前に最大5件まで登録できます。登録は任意ですが、登録するドメインは必ず`https://`である必要があります。ドメインの照合はallowlist方式で、パスやクエリ文字列ではなくドメインのみを確認します。登録されていないドメインを`callbackUrl`に指定すると、リンク発行時点で拒否されます。

決済リンク発行時に`callbackUrl`を指定すると、Unifi Payは同一の`transactionId`で決済結果を非同期送信します。決済が成功した場合は合計2回送信されます - ステータスが`PAID`になった時点で1回目、`CONFIRMED`になった時点で2回目です。決済が成功しなかった場合は、`FAILED`または`CANCELED`ステータスの単発Webhookが代わりに送信されます。送信回数が固定であると想定せず、実際に受信した`status`の値で分岐してください。また再送されることがあるため、受信のたびにべき等に処理してください。1回目(`PAID`)のWebhook受信時点から決済完了画面に切り替えられます。

1回目のWebhook(`PAID`):

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "PAID",
  "type": "PURCHASE"
}
```

2回目のWebhook(`CONFIRMED`):

```json
{
  "transactionId": "<transaction-id>",
  "orderId": "<order-id>",
  "status": "CONFIRMED",
  "type": "PURCHASE"
}
```

`blockchainTxId`と`blockchainNetworkFee`は`PAID`時点ではまだ返却されず、`CONFIRMED`に達して初めて返却されます。決済金額やブロックチェーンの詳細情報は、2回目のWebhook受信後に決済ステータス確認APIで取得してください。

受信サーバーは以下を返却する必要があります:

```http
HTTP 200 OK
```

加盟店サーバーが`5xx`エラーを返した、または応答がなかった場合、Unifi Payは以下のスケジュールで再送します:

| 再送回数 | 遅延時間 |
|---|---|
| 1回目 | 3秒後 |
| 2回目 | 30秒後 |
| 3回目 | 10分後 |
| 4回目 | 1時間後 |
| 5回目 | 3時間後 |

`callbackUrl`を登録している場合、決済結果はWebhookで配信されます。詳細な決済情報が必要な場合は、Webhook受信後に決済ステータス確認APIを使用してください。

## 決済履歴照会

決済と返金の記録を異なる範囲で照会する2つのエンドポイントがあります:

```http
GET /api/seller/v2/payment/transaction
```

全ステータス(`CREATED`、`PENDING`、`PAID`、`CONFIRMED`、`FAILED`、`CANCELED`)の記録を返し、日付(リクエストごとに最大90日の範囲)または決済タイプで絞り込めます。

```http
GET /api/seller/v2/payment/settlement/transaction
```

`CONFIRMED`(精算確定済み)の記録のみを返し、日付・決済タイプ・取引ID・精算明細IDで絞り込めます。

全件を走査する場合(大量エクスポートなど)は、`page`/`size`の代わりにカーソルベースのバージョンを使用してください:

```http
GET /api/seller/v2/payment/settlement/transaction/cursor
```

こちらもリクエストごとに最大90日の範囲に制限され、単一の取引IDや精算明細IDでの絞り込みには対応していません。

## ストア一覧の照会

```http
GET /api/seller/v2/store
```

パートナーが登録しているストア一覧を、`partnerStoreId`、`name`、`status`、`orderCurrencyCodes`、`paymentCurrencyCodes`とともに返します。決済リンクを発行する際は、返却された`partnerStoreId`を`storeId`として使用してください。

## 対応している決済オプション

| 項目 | 対応範囲 |
|---|---|
| 決済資産 | USDT、JPYC |
| 注文通貨 | USD、JPY、KRW |
| Productionネットワーク | Kaia Mainnet |
| Previewネットワーク | Kairos Testnet |
| Protocol Fee | 1% |

IDRPは今後対応予定です。KRW建ての注文は常にUSDTまたはJPYCに換算されて決済され、決済時点で注文金額が決済通貨に換算されます。KRW金額は整数(小数点なし)である必要があります。

## 返金

返金はUnifi Payコンソールの返金メニュー、または返金APIから申請できます。いずれの方法でも、販売者本人が自身のUnifi Walletで署名し、オンチェーンで送金する必要があります - 元の決済を取り消すのではなく新規のオンチェーン送金となるため、元の決済の1%のProtocol Feeは返金されません。

返金は、元の決済が`CONFIRMED`状態であり、かつDIRECT受取の取引である場合にのみ申請できます。同一の元決済に対して同時に進行できる返金は1件のみで、未署名の申請は自動的にキャンセルされます。返金は元の決済完了日から365日以内に申請する必要があります。

返金を申請する前に、可否を確認できます:

```http
GET /api/seller/v2/payment/refund/lookup?transactionId={transactionId}
```

`refundable`(真偽値)と`refundableAmount`を返し、申請できない場合は理由を示す`reason`コード(`ORIGINAL_NOT_CONFIRMED`、`ORIGINAL_NOT_REFUNDABLE`、`FULLY_REFUNDED`、`NOT_DIRECT_PAYOUT`のいずれか)も返します。

```http
POST /api/seller/v2/payment/refund/direct
```

リクエストボディの例:

```json
{
  "requestId": "RFD-20260907-0001",
  "orderId": "LINK-3kQ9xR2mN7pLw8vBc1dEfH-a1B2c3D4e5F6",
  "orderCurrencyCode": "USD",
  "orderAmount": 30.0,
  "isPartial": true
}
```

レスポンス:

```json
{
  "transactionId": "<refund-transaction-id>",
  "startPageUrl": "<refund-signing-page-url>"
}
```

販売者は返金が実行される前に`startPageUrl`で自身のUnifi Walletにより署名する必要があり、その後`transactionId`でステータスを追跡します。

決済ステータス確認/履歴照会APIで見た返金のステータスは、`CREATED`、`PENDING`、`PAID`(署名済み、精算前)、`CONFIRMED`(確定)、`FAILED`(確定)、`CANCELED`(確定 - 例: 未署名申請の自動キャンセル)のいずれかです。返金の結果は決済と同じWebhookで`type: "REFUND"`として配信されます。返金履歴は決済履歴照会APIで`paymentType=REFUND`を指定して絞り込めます。

オンチェーンの精算詳細を含む返金専用の照会が必要な場合は、専用のステータス照会エンドポイントを使用してください:

```http
GET /api/seller/v2/payment/refund/{transactionId}
```

このエンドポイントは、より詳細なライフサイクル(`CREATED`、`REQUESTED`、`SUBMITTED`、`PAID`、`CONFIRMED`、`FAILED`、`CANCELED`)に加え、`failType`、`blockchainTxId`、精算完了時の`blockchainNetworkFee`を返します。`REQUESTED`と`SUBMITTED`は、決済ステータス確認/履歴照会APIではいずれも`PENDING`として表示されます。

## FAQ

詳細は[Unifi Payヘルプセンター](https://pay.unifi.me/help/)でご確認いただけます。連携に関連する主な項目のみ抜粋します:

- **登録料や設定費用はありますか?** ありません。決済時に自動的に差し引かれる1%のProtocol Feeのみが費用です。
- **App IDとは何ですか?** 登録時にシステム内部で自動的に割り当てられる識別子です。販売者情報登録の段階で直接入力する項目ではなく、コンソールにも表示されません。既に発行されたApp IDはそのまま維持されるため、再発行や移行の必要はありません。
- **精算ウォレットはどのように登録しますか?** Kaia Mainnet上の既存の外部/取引所ウォレットアドレスを直接入力するか、Unifi Walletを接続するかのいずれかの方法で登録します。精算ウォレットをどちらの方法で登録していても、返金送金には必ずUnifi Walletが必要です。
- **決済金額に上限・下限はありますか?** はい。注文通貨基準で0.01〜999,999 USD / 1〜999,999,999 JPY / 1〜999,999,999 KRW(整数のみ)、決済通貨基準で0.01〜9,999,999 USDT / 1〜999,999,999 JPYCです。商品価格より決済通貨の最小金額の方が大きい場合、その通貨では決済できないことがあります。
- **テスト環境はありますか?** はい - Kairos Testnet上のPreview環境で、本番公開前に連携テストができます。
- **API Keyを再発行するとどうなりますか?** 以前のキーは新規決済リンクの発行と履歴照会の権限を即座に失いますが、そのキーで既に作成された決済リンクは引き続き正常に動作します。
- **Webhookを受信できなかった場合はどうすればよいですか?** Unifi Pay自体の再送スケジュールに加えて、決済リンクの取引履歴照会APIを使えば、再送を待たずに特定のリンクの取引を直接照会できます。

## ドキュメント

- Unifi Pay Direct
  https://pay.unifi.me/direct/

- Unifi Pay Direct ガイド
  https://pay.unifi.me/guides/

- APIリファレンス
  https://pay.unifi.me/api-reference-direct/

- Unifi Payコンソール
  https://console.unifi.me/

- Previewコンソール
  https://app-console.unifi.me/

- ヘルプセンター / FAQ
  https://pay.unifi.me/help/
