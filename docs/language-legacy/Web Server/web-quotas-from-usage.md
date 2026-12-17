---
id: web-quotas-from-usage
title: WEB Quotas from usage
slug: /commands/web-quotas-from-usage
displayed_sidebar: docs
---

<!--REF #_command_.WEB Quotas from usage.Syntax-->**WEB Quotas from usage** ( *webUsage* : Object ; *safetyMargin* : Real ) : Object<!-- END REF-->
<!--REF #_command_.WEB Quotas from usage.Params-->
<div class="no-index">

| Parameter | Type |  | Description |
| --- | --- | --- | --- |
| webUsage | Object | &#8594; | `WebUsage` object returned by [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage) |
| safetyMargin | Real | &#8594; | Safety multiplication factor (must > 0) |
| Function result | Object | &#8592; | Recommended quotas |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Added|

</details>
</div>

## Description

**WEB Quotas from usage**<!--REF #_command_.WEB Quotas from usage.Summary--> analyzes a `WebUsage` object and returns recommended web server quotas.<!-- END REF--> 

In *webUsage*, pass a [`WebUsage` object](../../WebServer/quotas.md#webusage-object) returned by [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage).

For each quota, the command takes the maximum corresponding value found in *webUsage* and multiplies it by *safetyMargin*. This factor must be greater than 0.

The returned object contains the same properties as the [`4D.QuotaManager`](../../API/QuotaManagerClass.md) class used for the [web server `quotas`](../../API/WebServerClass.md#quotas), provided at two levels: the server global level and the default session level:

- `inBytesPerMin`, `inBytesPerHour`, `outBytesPerMin`, `outBytesPerHour`, `nbRequestsPerMin`, `nbRequestsPerHour`, `nbSessions`, `nbGuestSessions`,  
- `inBytesPerMinPerSession`, `inBytesPerHourPerSession`, `outBytesPerMinPerSession`, `outBytesPerHourPerSession`, `nbRequestsPerMinPerSession`, `nbRequestsPerHourPerSession`, 
- `nbEntitySetsPerSession`.

If *webUsage* only contains zero values (no web activity was recorded), the command returns an empty object. An Undefined quota means that no quota is applied.


## Example

Get recommended quotas from the last 30 days of web usage, with a 20 % safety margin:

```4d
var $usage:=WEB Server.getUsage()
var $recommended:=WEB Quotas from usage($usage; 1.2)

var $webServer:=WEB Server
$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbRequestsPerMin:=$recommended.nbRequestsPerMin
$webServer.quotas.nbEntitySetsPerSession:=$recommended.nbEntitySetsPerSession
```

## See also

[Web server usage](../../WebServer/quotas.md#recording-web-usage)  
[Quotas & Usage](../../WebServer/quotas.md)  
[`WebServer.getUsage()`](../../API/WebServerClass.md#getusage)


## Properties

|  |  |
| --- | --- |
| Command number | 1871 |
| Thread safe | yes |


