---
id: processerrorcode
title: ProcessErrorCode
---

# ProcessErrorCode

Un `singleton` exposant les codes d'erreur stables et lisibles par une machine portés par [ProcessError](ProcessError.md) `.code`, ainsi qu'une fonction de recherche `meta()` associant à chaque code sa `severity` et son indicateur `retryable` par défaut. Comparez-vous à ces constantes plutôt que d'analyser les messages texte.

Accédez à l'instance partagée via `.me` :

```4d
var $codes:=cs.EmbeddingStudio.ProcessErrorCode.me
If ($error.code=$codes.SAVE_FAILED)
	// …
End if
```

## Codes

| Constante               | Valeur | Gravité par défaut | Réessayable | Levé lorsque…                                                                                  |
| ----------------------- | ------ | ------------------ | ----------- | ---------------------------------------------------------------------------------------------- |
| `NULL_INPUT`            | 100    | error              | Non         | Une entité, une sélection ou une définition requise était `Null`.                              |
| `INVALID_DEFINITION`    | 101    | error              | Non         | Une valeur n'est pas une instance [Definition](Definition.md) utilisable.                      |
| `VALIDATION_FAILED`     | 102    | error              | Non         | `Definition.validate()` a signalé un problème.                                                 |
| `MODEL_UNAVAILABLE`     | 200    | fatal              | Oui         | Une erreur d'API critique a rendu le modèle inutilisable pour le reste de l'exécution.         |
| `MODEL_SKIPPED`         | 201    | error              | Oui         | Une définition a été ignorée car son modèle a déjà échoué de manière critique.                 |
| `EMBED_FAILED`          | 202    | error              | Oui         | Un appel d'embedding non critique a échoué (entité ou segment unique).                         |
| `VECTOR_COUNT_MISMATCH` | 300    | error              | Non         | Le fournisseur a renvoyé un nombre de vecteurs différent de celui demandé.                     |
| `SAVE_FAILED`           | 400    | error              | Oui         | `entity.save()` a échoué (validation, verrou, …).                                              |

Les codes sont regroupés par centaines : `1xx` entrée/configuration, `2xx` modèle/API, `3xx` intégrité des données, `4xx` persistance. Les codes inconnus sont résolus en `{severity: "error"; retryable: False; label: "UNKNOWN"}`.

## Fonctions

### meta()

**meta**( $code : Integer ) : Object

Renvoie la `severity` et l'indicateur `retryable` associés à un code — les mêmes valeurs que celles portées par un [ProcessError](ProcessError.md) ayant ce `code`.

| Nom de l'argument       | Type    | Description                                              |
| ----------------------- | ------- | -------------------------------------------------------- |
| `$code`                 | Integer | L'une des constantes de code ci-dessus.                  |
| Résultat de la fonction | Object  | `{severity : Text; retryable : Boolean; label : Text}`.  |

```4d
var $m:=cs.EmbeddingStudio.ProcessErrorCode.me.meta(cs.EmbeddingStudio.ProcessErrorCode.me.MODEL_UNAVAILABLE)
// $m = {severity: "fatal"; retryable: True; label: "MODEL_UNAVAILABLE"}
```

## Voir également

- [ProcessError](ProcessError.md) — porte un `.code` issu de cette liste.
- [ProcessResult](ProcessResult.md) — `errorsByCode()` filtre les erreurs par code.
