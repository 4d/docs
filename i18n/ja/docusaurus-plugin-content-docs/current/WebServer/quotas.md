---
id: quotas
title: Web サーバークォータ
---

Web アプリケーションはたくさんの異なるクライアントからリクエストを受信することで、様々なレベルのトラフィックやリソース消費が発生することが有り得ます。適切な制限なしでは、単一または複数のクライアントからの過剰のアクティビティによってWeb サーバーのパフォーマンスや利用可能性に影響を及ぼす可能性があります。
Web サーバークォータを使用して、トラフィック、リクエスト、アクティブなセッション数、ゲストセッション、そしてREST エンティティセットを制約することで、リソースの使用状況を管理することができます。 Web サーバークォータは、グローバルレベル(全てのセッションに対して)、セッションデフォルトレベル(それぞれの新しいセッションに対して)、あるいはカレントのREST セッションレベルにおいて設定することができます。

:::tip 関連したBlog 記事

[A 4D web server that knows when to say No](https://blog.4d.com/a-4d-web-server-that-knows-when-to-say-no/)

:::

## 要件

クォータの設定のためには、[スケーラブルセッション](./sessions.md#Webセッションの有効化) が有効化されている必要があります。

## クォータの設定方法

### 開始時

開始時に、ホストWeb サーバーまたはコンポーネントのWeb サーバーの[`WebServer.start()`](../API/WebServerClass.md#start) に渡したオブジェクトの`quotas` プロパティ内にてクォータを設定することができます。ホストWeb サーバーの場合に限り、[`Project/Sources`](../Project/architecture.md#sources) フォルダ内に保存された**HTTPQuotas.json** ファイルからクォータをロードすることもできます。

#### `quotas` プロパティの使用

クォータは、[`start()`](../API/WebServerClass.md#start) 関数に渡した*settings* 引数内の`quotas` プロパティを使用して定義することが可能です。

```4d

var $quotas:={}
$quotas.inBytesPerMin:=20000000

WEB Server().start({quotas: $quotas})
```

#### HTTPQuotas.json ファイルを使用して設定する

ホストWeb サーバーの場合、**HTTPQuotas.json** ファイルを作成し、[`Project/Sources`](../Project/architecture.md#sources) フォルダ内に保管しておくことができます。ファイルはホストWeb サーバーによって起動時にロードされます。このファイルは、プロパティが[クォータプロパティ名](../API/QuotaManagerClass.md) であるJSON オブジェクトを格納していなければなりません:

```json title="/Project/Sources/HTTPQuotas.json"
{
    "inBytesPerHour": 100000000,
    "inBytesPerHourPerSession": 10000000,
    "nbRequestsPerMin": 1000,
    "nbRequestsPerMinPerSession": 100
}
```

**HTTPQuotas.json** ファイルの中身が不正な形式のJSON であった場合、Web サーバーは開始されず、エラー*551 - JSON malformed* を返します。

Web サーバー起動時に`settings.quotas` が渡されていた場合、**HTTPQuotas.json** は無視されます。

### ランタイム

実行中のWeb サーバーに対しては、[`WebServer.quotas`](../API/WebServerClass.md#quotas) プロパティを通してクォータを更新することができます。行った変更はその後のWeb サーバーの動作に適用されます。セッションのデフォルトのクォータは、クォータの値が更新された後に作成された新規のセッションに対して適用されます。

### カレントのRESTセッションクォータ

[`Session.quotas`](../API/SessionClass.md#quotas) プロパティは、カレントのREST セッションに対するクォータを設定します。これはカレントの使用状況の値を提供し、セッションのREST エンティティセットの制限とタイムアウトを設定することができます。これらのクォータは[`WebServer.quotas`](../API/WebServerClass.md#quotas) を通して設定されるセッションのデフォルトクォータとは異なります。これらは新しいWeb セッションが作成されたときに適用されます。

### 例題

以下の例では、約20人が時折使用するような内部アプリケーションに対して、その起動時にWeb サーバークォータを設定する場合を考えます:

```4d

var $quotas:={}
var $webServer : Object:=WEB Server

// Web サーバー上で1分間のタイムウィンドウ内で受け入れる入力バイトの最大数
$quotas.inBytesPerMin:=20000000

// セッションに対して1分間のタイムウィンドウ内で送信される出力バイトの最大数
$quotas.outBytesPerMinPerSession:=10000000

// Web サーバー上でアクティブなセッションの最大数
$quotas.nbSessions:=50

// Web サーバー上の認証されていないセッションの最大数
$quotas.nbGuestSessions:=10

// Web サーバー上で1分間のタイムウィンドウ内で受け入れるリクエストの最大数
$quotas.nbRequestsPerMin:=500

// Web サーバー上で1時間のタイムウィンドウ内で受け入れるリクエストの最大数
$quotas.nbRequestsPerHour:=20000

// この設定でWeb サーバーを起動する
$webServer.start({quotas: $quotas})
```

## Quota enforcement

For each incoming request, the Web server checks quotas during preprocessing, before the [`On Web Connection`](./httpRequests.md#on-web-connection) database method is called (if defined):

1. If a session quota is configured, it is checked first.
2. If the request is accepted, the server global quota is checked.
3. If both checks pass, the request is processed.

If either quota is exceeded, the request is rejected with an **HTTP 429 Too Many Requests** response. No web process is created and [`On Web Connection`](./httpRequests.md#on-web-connection) is not called (if defined).

If an output byte quota is exceeded while a response is being sent, the current request is interrupted. The preprocessing rules above apply to the next request in the same time window.

### Rate limiting responses

Rate-limiting quotas use fixed time windows. When a quota is reached, subsequent requests are rejected until the current one-minute or one-hour window ends. The **HTTP 429 Too Many Requests** response includes a `Retry-After` header containing the time to wait before sending another request.

When one of concurrent quotas (`nbSessions`, `nbGuestSessions`, and `nbEntitySetsPerSession`) is reached, the response includes an empty `Retry-After` header until the quota is no longer reached.

The input byte quotas apply to all data received for a request, including its headers and body. The output byte quotas are evaluated against the uncompressed response size, regardless of the Web server compression settings.

## Quota values

Quota limits must be positive integers. An *Undefined* value means that the quota is not configured and is not enforced. Setting a quota value to zero or a negative number raises an error, and the existing quota value remains unchanged.

Quota counters are stored in memory for each 4D Server instance and are not shared between multiple server instances.

## Component Web servers

Quotas configured for a component Web server apply only to that server and are independent of the quotas configured for the host Web server or other component Web servers.

The [**HTTPQuotas.json**](#using-an-httpquotasjson-file) configuration file applies only to the host Web server. Component Web servers must be configured with the Web server [`.quotas`](../API/WebServerClass.md#quotas) property and/or the session [`.quotas`](../API/SessionClass.md#quotas) property.

## 参照

- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)