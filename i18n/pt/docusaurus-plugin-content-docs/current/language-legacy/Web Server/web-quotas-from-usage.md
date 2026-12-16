---
id: web-quotas-from-usage
title: WEB Quotas from usage
slug: /commands/web-quotas-from-usage
displayed_sidebar: docs
---

<!--REF #_command_.WEB Quotas from usage.Syntax-->**WEB Quotas from usage** ( *webUsage* : Object ; *safetyMargin* : Real ) : Object<!-- END REF-->
<!--REF #_command_.WEB Quotas from usage.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| webUsage | Object | &#8594; | Objeto `WebUsage` retornado por [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage) |
| safetyMargin | Real | &#8594; | Fator de multiplicação de segurança (deve ser > 0) |
| Resultado da função | Object | &#8592; | Cotas recomendadas |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Adicionado|

</details>
</div>

## Descrição

**WEB Quotas from usage**<!--REF #_command_.WEB Quotas from usage.Summary--> analisa um objeto `WebUsage` e retorna as cotas recomendadas para o servidor web.<!-- END REF--> 

Em *webUsage*, passe um [objeto `WebUsage`](../../WebServer/quotas.md#webusage-object) retornado por [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage).

Para cada cota, o comando pega o valor máximo correspondente encontrado em *webUsage* e o multiplica por *safetyMargin*. Este fator deve ser maior que 0.

O objeto retornado contém as mesmas propriedades que a classe [`4D.QuotaManager`](../../API/QuotaManagerClass.md) utilizada para as [`quotas` do servidor web](../../API/WebServerClass.md#quotas), fornecidas em dois níveis: o nível global do servidor e o nível padrão das sessões:

- `inBytesPerMin`, `inBytesPerHour`, `outBytesPerMin`, `outBytesPerHour`, `nbRequestsPerMin`, `nbRequestsPerHour`, `nbSessions`, `nbGuestSessions`,  
- `inBytesPerMinPerSession`, `inBytesPerHourPerSession`, `outBytesPerMinPerSession`, `outBytesPerHourPerSession`, `nbRequestsPerMinPerSession`, `nbRequestsPerHourPerSession`, 
- `nbEntitySetsPerSession`.

Se *webUsage* contiver apenas valores zero (nenhuma atividade web foi registrada), o comando retorna um objeto vazio. Uma cota Undefined significa que nenhuma cota é aplicada.


## Exemplo

Obter as cotas recomendadas a partir dos últimos 30 dias de uso web, com uma margem de segurança de 20 %:

```4d
var $usage:=WEB Server.getUsage()
var $recommended:=WEB Quotas from usage($usage; 1.2)

var $webServer:=WEB Server
$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbRequestsPerMin:=$recommended.nbRequestsPerMin
$webServer.quotas.nbEntitySetsPerSession:=$recommended.nbEntitySetsPerSession
```

## Veja também

[Uso do servidor web](../../WebServer/quotas.md#recording-web-usage)  
[Cotas e uso](../../WebServer/quotas.md)  
[`WebServer.getUsage()`](../../API/WebServerClass.md#getusage)


## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1871 |
| Thread safe | sim |

