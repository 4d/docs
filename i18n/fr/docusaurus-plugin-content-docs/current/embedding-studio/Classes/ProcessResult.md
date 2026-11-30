---
id: processresult
title: ProcessResult
---

# ProcessResult

La classe `ProcessResult` est la valeur de retour de chaque point d'entrée de traitement par lots de [Process](Process.md) (`process`, `processEntity`, `processEntitySelection`). Elle accumule des statistiques, le détail des erreurs et la durée réelle écoulée.

L'orchestrateur ne lève jamais d'exception depuis son API publique de traitement par lots : les échecs sont enregistrés ici et la tâche se poursuit. C'est à l'appelant de décider quoi en faire.

## Propriétés

| Nom de propriété       | Type       | Description                                                                                                                                                                      |
| ---------------------- | ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `definitionsProcessed` | Integer    | Nombre d'entrées [Definition](Definition.md) traitées.                                                                                                                           |
| `entitiesConsidered`   | Integer    | Nombre d'entités ayant passé le filtre "nécessite un recalcul".                                                                                                                  |
| `entitiesUpdated`      | Integer    | Nombre d'entités dont le vecteur a été écrit et enregistré avec succès.                                                                                                          |
| `entitiesSkipped`      | Integer    | Nombre d'entités qui n'ont pas pu être traitées : erreurs individuelles d'embedding ou d'enregistrement, ou échecs d'API portant sur un lot entier (ces entités restent inchangées pour la prochaine exécution). |
| `apiCalls`             | Integer    | Nombre d'appels à l'API d'embeddings effectués.                                                                                                                                  |
| `promptTokens`         | Integer    | Nombre total de tokens de prompt consommés pour tous les appels d'API de cette exécution.                                                                                        |
| `totalTokens`          | Integer    | Nombre total de tokens consommés pour tous les appels d'API de cette exécution.                                                                                                  |
| `duration`             | Integer    | Durée totale de la tâche en millisecondes.                                                                                                                                       |
| `errors`               | Collection | Liste des entrées [ProcessError](ProcessError.md) enregistrées pendant l'exécution.                                                                                              |

### Propriétés calculées

| Propriété  | Type    | Description                                                                                                         |
| ---------- | ------- | ------------------------------------------------------------------------------------------------------------------- |
| `success`  | Boolean | `True` si aucune entrée `"error"` ou `"fatal"` n'a été enregistrée. Les entrées `"warning"` ne font pas échouer l'exécution. |
| `hasFatal` | Boolean | `True` si au moins une entrée `"fatal"` a été enregistrée (par exemple, un modèle est devenu indisponible).         |

### Entrées d'erreur

Chaque élément de `errors` est un [ProcessError](ProcessError.md) avec `scope`, `severity`, `code`, `ref`, `message` et `retryable`. Voir [ProcessError](ProcessError.md) pour la signification des champs et [ProcessErrorCode](ProcessErrorCode.md) pour le catalogue des valeurs de `code`.

## Fonctions

### errorsByScope()

**errorsByScope**( $scope : Text ) : Collection

Erreurs filtrées par `scope` (`"pipeline"`, `"definition"`, `"chunk"`, `"entity"`).

### errorsByCode()

**errorsByCode**( $code : Integer ) : Collection

Erreurs filtrées par code lisible par machine — voir [ProcessErrorCode](ProcessErrorCode.md).

### retryableErrors()

**retryableErrors**() : Collection

Erreurs marquées `retryable` — relancer l'opération pourrait raisonnablement réussir.

### toObject()

**toObject**() : Object

Retourne un objet simple adapté à la journalisation ou à la sérialisation JSON.

| Nom de l'argument       | Type   | Description                                         |
| ----------------------- | ------ | --------------------------------------------------- |
| Résultat de la fonction | Object | Un instantané du rapport compatible avec JSON.      |

```4d
var $r:=$p.process()
LOG EVENT(Into 4D log file; JSON Stringify($r.toObject()))
```

## Exemple

```4d
var $r:=$p.processEntitySelection(ds.Students.all(); $def)

If ($r.success)
	ALERT("Updated "+String($r.entitiesUpdated)+" students in "+String($r.duration)+" ms")
Else
	var $err : Object
	For each ($err; $r.errors)
		ALERT("[" + $err.scope + "] " + String($err.ref) + " — " + $err.message)
	End for each
End if
```

## Voir également

- [Process](Process.md)
- [ProcessError](ProcessError.md) — la structure typée de chaque entrée de `errors`.
- [ProcessErrorCode](ProcessErrorCode.md) — le catalogue des valeurs de `code`.
