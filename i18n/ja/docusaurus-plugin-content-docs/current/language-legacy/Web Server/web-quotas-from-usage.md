---
id: web-quotas-from-usage
title: WEB Quotas from usage
slug: /commands/web-quotas-from-usage
displayed_sidebar: docs
---

<!--REF #_command_.WEB Quotas from usage.Syntax-->**WEB Quotas from usage** ( *webUsage* : Object ; *safetyMargin* : Real ) : Object<!-- END REF-->
<!--REF #_command_.WEB Quotas from usage.Params-->
<div class="no-index">

| 引数 | 型 |  | 説明 |
| --- | --- | --- | --- |
| webUsage | Object | &#8594; | [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage) が返す `WebUsage` オブジェクト |
| safetyMargin | Real | &#8594; | 安全係数 (0 より大きい値) |
| 戻り値 | Object | &#8592; | 推奨クォータ |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>履歴</summary>

|リリース|内容|
|---|---|
|21 R6|追加|

</details>
</div>

## 説明

**WEB Quotas from usage**<!--REF #_command_.WEB Quotas from usage.Summary--> コマンドは `WebUsage` オブジェクトを解析し、Webサーバーの推奨クォータを返します。<!-- END REF--> 

*webUsage* 引数には、[`WebServer.getUsage()`](../../API/WebServerClass.md#getusage) が返す [`WebUsage` オブジェクト](../../WebServer/quotas.md#webusage-object) を渡します。

各クォータについて、コマンドは *webUsage* 内の対応する最大値を取得し、それに *safetyMargin* を掛けます。この係数は 0 より大きい値である必要があります。

返されるオブジェクトには、[Webサーバーの `quotas`](../../API/WebServerClass.md#quotas) に使用される [`4D.QuotaManager`](../../API/QuotaManagerClass.md) クラスと同じプロパティが、サーバー全体のレベルとデフォルトのセッションレベルの 2 つのレベルで格納されます:

- `inBytesPerMin`, `inBytesPerHour`, `outBytesPerMin`, `outBytesPerHour`, `nbRequestsPerMin`, `nbRequestsPerHour`, `nbSessions`, `nbGuestSessions`,  
- `inBytesPerMinPerSession`, `inBytesPerHourPerSession`, `outBytesPerMinPerSession`, `outBytesPerHourPerSession`, `nbRequestsPerMinPerSession`, `nbRequestsPerHourPerSession`, 
- `nbEntitySetsPerSession`.

*webUsage* にゼロの値しか含まれていない場合 (Web アクティビティが記録されていない場合)、コマンドは空のオブジェクトを返します。Undefined のクォータは、クォータが適用されないことを意味します。


## 例題

過去 30 日間の Web 使用状況から、20 % の安全マージンで推奨クォータを取得します:

```4d
var $usage:=WEB Server.getUsage()
var $recommended:=WEB Quotas from usage($usage; 1.2)

var $webServer:=WEB Server
$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbRequestsPerMin:=$recommended.nbRequestsPerMin
$webServer.quotas.nbEntitySetsPerSession:=$recommended.nbEntitySetsPerSession
```

## 参照

[Webサーバーの使用状況](../../WebServer/quotas.md#recording-web-usage)  
[クォータと使用状況](../../WebServer/quotas.md)  
[`WebServer.getUsage()`](../../API/WebServerClass.md#getusage)


## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 1871 |
| スレッドセーフである | はい |

