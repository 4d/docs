---
id: web-quotas-from-usage
title: WEB Quotas from usage
slug: /commands/web-quotas-from-usage
displayed_sidebar: docs
---

<!--REF #_command_.WEB Quotas from usage.Syntax-->**WEB Quotas from usage** ( *webUsage* : Object ; *safetyMargin* : Real ) : Object<!-- END REF-->
<!--REF #_command_.WEB Quotas from usage.Params-->
<div class="no-index">

| Parámetro | Tipo |  | Descripción |
| --- | --- | --- | --- |
| webUsage | Object | &#8594; | Objeto `WebUsage` devuelto por [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage) |
| safetyMargin | Real | &#8594; | Factor de multiplicación de seguridad (debe ser > 0) |
| Resultado | Object | &#8592; | Cuotas recomendadas |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historial</summary>

|Versión|Cambios|
|---|---|
|21 R6|Creado|

</details>
</div>

## Descripción

**WEB Quotas from usage**<!--REF #_command_.WEB Quotas from usage.Summary--> analiza un objeto `WebUsage` y devuelve las cuotas recomendadas para el servidor web.<!-- END REF--> 

En *webUsage*, pase un [objeto `WebUsage`](../../WebServer/quotas.md#webusage-object) devuelto por [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage).

Para cada cuota, el comando toma el valor máximo correspondiente encontrado en *webUsage* y lo multiplica por *safetyMargin*. Este factor debe ser mayor que 0.

El objeto devuelto contiene las mismas propiedades que la clase [`4D.QuotaManager`](../../API/QuotaManagerClass.md) utilizada para las [`quotas` del servidor web](../../API/WebServerClass.md#quotas), proporcionadas en dos niveles: el nivel global del servidor y el nivel por defecto de las sesiones:

- `inBytesPerMin`, `inBytesPerHour`, `outBytesPerMin`, `outBytesPerHour`, `nbRequestsPerMin`, `nbRequestsPerHour`, `nbSessions`, `nbGuestSessions`,  
- `inBytesPerMinPerSession`, `inBytesPerHourPerSession`, `outBytesPerMinPerSession`, `outBytesPerHourPerSession`, `nbRequestsPerMinPerSession`, `nbRequestsPerHourPerSession`, 
- `nbEntitySetsPerSession`.

Si *webUsage* sólo contiene valores cero (no se registró ninguna actividad web), el comando devuelve un objeto vacío. Una cuota Undefined significa que no se aplica ninguna cuota.


## Ejemplo

Obtener las cuotas recomendadas a partir de los últimos 30 días de uso web, con un margen de seguridad del 20 %:

```4d
var $usage:=WEB Server.getUsage()
var $recommended:=WEB Quotas from usage($usage; 1.2)

var $webServer:=WEB Server
$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbRequestsPerMin:=$recommended.nbRequestsPerMin
$webServer.quotas.nbEntitySetsPerSession:=$recommended.nbEntitySetsPerSession
```

## Ver también

[Uso del servidor web](../../WebServer/quotas.md#recording-web-usage)  
[Cuotas y uso](../../WebServer/quotas.md)  
[`WebServer.getUsage()`](../../API/WebServerClass.md#getusage)


## Propiedades

|  |  |
| --- | --- |
| Número de comando | 1871 |
| Hilo seguro | sí |

