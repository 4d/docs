---
id: web-quotas-from-usage
title: WEB Quotas from usage
slug: /commands/web-quotas-from-usage
displayed_sidebar: docs
---

<!--REF #_command_.WEB Quotas from usage.Syntax-->**WEB Quotas from usage** ( *webUsage* : Object ; *safetyMargin* : Real ) : Object<!-- END REF-->
<!--REF #_command_.WEB Quotas from usage.Params-->
<div class="no-index">

| Paramètre | Type |  | Description |
| --- | --- | --- | --- |
| webUsage | Object | &#8594; | Objet `WebUsage` retourné par [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage) |
| safetyMargin | Real | &#8594; | Facteur de multiplication de sécurité (doit être > 0) |
| Résultat | Object | &#8592; | Quotas recommandés |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historique</summary>

|Version|Changements|
|---|---|
|21 R6|Créé|

</details>
</div>

## Description

**WEB Quotas from usage**<!--REF #_command_.WEB Quotas from usage.Summary--> analyse un objet `WebUsage` et retourne les quotas recommandés pour le serveur web.<!-- END REF--> 

Dans *webUsage*, passez un [objet `WebUsage`](../../WebServer/quotas.md#webusage-object) retourné par [`WebServer.getUsage()`](../../API/WebServerClass.md#getusage).

Pour chaque quota, la commande prend la valeur maximale correspondante trouvée dans *webUsage* et la multiplie par *safetyMargin*. Ce facteur doit être supérieur à 0.

L'objet retourné contient les mêmes propriétés que la classe [`4D.QuotaManager`](../../API/QuotaManagerClass.md) utilisée pour les [`quotas` du serveur web](../../API/WebServerClass.md#quotas), fournies à deux niveaux : le niveau global du serveur et le niveau par défaut des sessions :

- `inBytesPerMin`, `inBytesPerHour`, `outBytesPerMin`, `outBytesPerHour`, `nbRequestsPerMin`, `nbRequestsPerHour`, `nbSessions`, `nbGuestSessions`,  
- `inBytesPerMinPerSession`, `inBytesPerHourPerSession`, `outBytesPerMinPerSession`, `outBytesPerHourPerSession`, `nbRequestsPerMinPerSession`, `nbRequestsPerHourPerSession`, 
- `nbEntitySetsPerSession`.

Si *webUsage* ne contient que des valeurs nulles (aucune activité web n'a été enregistrée), la commande retourne un objet vide. Un quota Undefined signifie qu'aucun quota n'est appliqué.


## Exemple

Obtenir les quotas recommandés à partir des 30 derniers jours d'utilisation web, avec une marge de sécurité de 20 % :

```4d
var $usage:=WEB Server.getUsage()
var $recommended:=WEB Quotas from usage($usage; 1.2)

var $webServer:=WEB Server
$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbRequestsPerMin:=$recommended.nbRequestsPerMin
$webServer.quotas.nbEntitySetsPerSession:=$recommended.nbEntitySetsPerSession
```

## Voir aussi

[Utilisation du serveur web](../../WebServer/quotas.md#recording-web-usage)  
[Quotas et utilisation](../../WebServer/quotas.md)  
[`WebServer.getUsage()`](../../API/WebServerClass.md#getusage)


## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 1871 |
| Thread safe | oui |

