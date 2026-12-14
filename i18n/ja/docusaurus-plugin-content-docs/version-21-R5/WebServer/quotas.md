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

## クォータの適用

Web サーバーは、受信するリクエストごとに事前処理中にクォータをチェックします。これは[`On Web Connection`](./httpRequests.md#on-web-connection) データベースメソッドが(定義されていたとしても)呼び出される前にチェックします:

1. セッションクォータが設定されていれば、それが最初にチェックされます。
2. リクエストが受け入れられると、サーバーグローバルクォータがチェックされます。
3. 両方のチェックに合格すると、リクエストが処理されます。

いずれかのクォータを超過していた場合、そのリクエストは**HTTP 429 Too Many Requests** レスポンスで拒否されます。 Web プロセスは作成されず、[`On Web Connection`](./httpRequests.md#on-web-connection) は(定義されていたとしても)呼び出されません。

レスポンスが送信中に出力バイトのクォータを超えた場合、カレントのリクエストは中断されます。上記の事前処理ルールは、同じ時間ウィンドウ内の次のリクエストに適用されます。

### レート制限レスポンス

レート制限クォータは固定の時間ウィンドウを使用します。クォータに達した場合、それ以降のリクエストはカレントの1分または1時間のウィンドウが終了されまで拒否されます。 **HTTP 429 Too Many Requests** レスポンスには`Retry-After` ヘッダーが含まれ、さらなるリクエストを送信するまでに待機すべき時間を格納しています。

同時接続クォータ(`nbSessions`、 `nbGuestSessions`、および `nbEntitySetsPerSession`)のいずれかが上限に達した場合、クォータの上限を下回るまで、空の`Retry-After` ヘッダーがレスポンスに含まれます。

入力バイトクォータは、ヘッダーと本文を含めて、リクエストに対して受信された全てのデータに対して適用されます。出力バイトクォータはWeb サーバーの圧縮設定に関わらず、圧縮されていないレスポンスのサイズに基づいて評価されます。

## クォータ値

クォータ制限は正の整数でなければなりません。 *Undefined* 値の場合は、クォータが設定されておらず、適用もされていないことを意味します。クォータの値をゼロまたは負の値に設定した場合にはエラーが生成され、既存のクォータの値は変更されないままとなります。

To reset a quota value, pass *Null* in the property, for example:

```4d
WEB Server.quotas.inBytesPerHour:=Null //resets the quota
```

クォータのカウンターは各4D Server インスタンスごとにメモリに保存され、複数のサーバーインスタンス間で共有されることはありません。

## コンポーネントWebサーバー

コンポーネントのWeb サーバーに対して設定されたクォータはそのサーバーに対してのみ適用され、ホストWeb サーバーや他のコンポーネントのWeb サーバーに対して設定されたクォータとは独立しています。

[**HTTPQuotas.json**](#httpquotasjson-ファイルを使用して設定する) 設定ファイルはホストのWeb サーバーに対してのみ適用されます。コンポーネントWeb サーバーに対しては、Web サーバーの[`.quotas`](../API/WebServerClass.md#quotas) プロパティマッタはセッションの[`.quotas`](../API/SessionClass.md#quotas) プロパティを使用して設定する必要があります。

## 参照

- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)