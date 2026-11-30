---
id: processerror
title: ProcessError
---

# ProcessError

Un `ProcessError` est une entrée structurée et typée de la collection `errors` d'un [ProcessResult](ProcessResult.md). Ses champs typés permettent aux appelants de réagir par programmation à un mode de défaillance spécifique — relancer les défaillances transitoires, abandonner en cas d'indisponibilité fatale d'un modèle, compter les échecs de sauvegarde — sans analyser les chaînes de message.

Vous lisez ces instances depuis [ProcessResult](ProcessResult.md)`.errors`, directement ou via ses fonctions de requête (`errorsByCode`, `errorsByScope`, `retryableErrors`).

## Propriétés

| Nom de propriété | Type    | Description                                                                                                                                  |
| ---------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `scope`          | Text    | Origine de l'erreur : `"pipeline"`, `"definition"`, `"chunk"` ou `"entity"`.                                                                 |
| `severity`       | Text    | `"warning"`, `"error"` ou `"fatal"`. Déterminé par `code` (voir [ProcessErrorCode](ProcessErrorCode.md)).                                    |
| `code`           | Integer | Code d'erreur exploitable par machine — à comparer aux constantes de [ProcessErrorCode](ProcessErrorCode.md).                                |
| `ref`            | Variant | Référence dépendant de la portée : `"Dataclass.vector"`, une clé primaire d'entité, un alias de modèle ou `Null`.                             |
| `message`        | Text    | Message localisé, lisible par un humain.                                                                                                     |
| `retryable`      | Boolean | `True` lorsque la relance de l'opération pourrait raisonnablement réussir. Déterminé par `code`.                                             |

### Valeurs de scope

| Portée         | Signification                                                                                                              |
| -------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `"pipeline"`   | Défaillance de haut niveau affectant toute l'exécution (sélection nulle, un modèle est devenu indisponible).               |
| `"definition"` | Une [Definition](Definition.md) a échoué à la validation ou a été ignorée.                                                 |
| `"chunk"`      | Un lot entier (chunk) d'entités a échoué lors d'un seul appel d'API.                                                       |
| `"entity"`     | Une seule entité n'a pas pu être vectorisée (embedding) ou sauvegardée.                                                    |

### Valeurs de severity

| Sévérité    | Signification                                                                                                                  |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `"warning"` | Non bloquant — ne rend **pas** [ProcessResult](ProcessResult.md)`.success` faux.                                               |
| `"error"`   | Défaillance récupérable limitée à une entité, un chunk ou une définition. Rend `success` faux.                                 |
| `"fatal"`   | Bloque le reste de l'exécution (par exemple, le modèle est indisponible). Apparaît également via `hasFatal`.                   |

## Propriétés calculées

| Propriété | Type    | Description                           |
| --------- | ------- | ------------------------------------- |
| `isFatal` | Boolean | `True` lorsque `severity = "fatal"`.  |

## Fonctions

### toObject()

**toObject**() : Object

Retourne un objet simple (`{scope, severity, code, ref, message, retryable}`) adapté à la journalisation ou à la sérialisation JSON.

| Argument                | Type   | Description                                          |
| ----------------------- | ------ | ---------------------------------------------------- |
| Résultat de la fonction | Object | Un instantané de l'erreur, compatible avec JSON.     |

## Exemple

Réagir aux défaillances selon leur type plutôt que selon le texte du message :

```4d
var $r:=$p.process()

If (Not($r.success))

	If ($r.hasFatal)
		ALERT("A model became unavailable — aborting until it recovers.")
	End if

	var $codes:=cs.EmbeddingStudio.ProcessErrorCode.me
	var $saveFailures:=$r.errorsByCode($codes.SAVE_FAILED)
	If ($saveFailures.length>0)
		ALERT(String($saveFailures.length)+" entities failed to save.")
	End if

	// Collect entity keys worth retrying later
	var $retry:=$r.retryableErrors().query("scope = :1"; "entity").extract("ref")

End if
```

## Voir également

- [ProcessErrorCode](ProcessErrorCode.md) — le catalogue des valeurs de `code` et de leur sévérité/possibilité de relance.
- [ProcessResult](ProcessResult.md) — possède la collection `errors` et les fonctions de requête (`errorsByCode`, `errorsByScope`, `retryableErrors`).
- [Process](Process.md) — produit ces erreurs.
