---
id: embedderresult
title: EmbedderResult
---

# EmbedderResult

Wrapper typé pour les réponses de `Embedder.embed()` et `Embedder.embedBatch()`. Il normalise les clés snake_case de l'API OpenAI (`prompt_tokens`, `total_tokens`) en propriétés camelCase, et aplatit la structure imbriquée de limitation de débit en propriétés directes.

Une seule classe gère à la fois les résultats unitaires et les résultats par lot — `embed()` renseigne `.vector`, `embedBatch()` renseigne `.vectors`.

## Propriétés

### Résultats d'embedding

| Propriété | Type       | Par défaut | Description                                                       |
| --------- | ---------- | ---------- | ----------------------------------------------------------------- |
| `vector`  | 4D.Vector  | Null       | Résultat d'embedding unique. Null pour les appels par lot.        |
| `vectors` | Collection | `[]`       | Résultats d'embedding par lot.                                    |

### Utilisation des tokens

| Propriété      | Type    | Par défaut | Description                                  |
| -------------- | ------- | ---------- | -------------------------------------------- |
| `promptTokens` | Integer | `0`        | Tokens d'entrée consommés.                   |
| `totalTokens`  | Integer | `0`        | Total des tokens consommés (entrée + sortie). |

### État de la limitation de débit

| Propriété           | Type    | Par défaut | Description                                                                              |
| ------------------- | ------- | ---------- | ---------------------------------------------------------------------------------------- |
| `remainingTokens`   | Integer | `-1`       | Tokens restants dans la fenêtre en cours. `-1` = inconnu.                                |
| `remainingRequests` | Integer | `-1`       | Requêtes restantes dans la fenêtre en cours. `-1` = inconnu.                             |
| `limitTokens`       | Integer | `0`        | Plafond TPM du compte.                                                                   |
| `limitRequests`     | Integer | `0`        | Plafond RPM du compte.                                                                   |
| `resetTokens`       | Text    | `""`       | Temps restant avant la réinitialisation du compteur de tokens (par ex. `"6m0s"`).        |
| `resetRequests`     | Text    | `""`       | Temps restant avant la réinitialisation du compteur de requêtes (par ex. `"1s"`).        |

## Constructeur de classe

```4d
// From a real API result (used by Embedder internally)
var $result:=cs.EmbedderResult.new($aikitResult; True)   // batch
var $result:=cs.EmbedderResult.new($aikitResult; False)   // single

// Empty result (no API call — e.g. empty batch)
var $result:=cs.EmbedderResult.new()
```

| Nom de l'argument | Type    | Description                                                                                  |
| ----------------- | ------- | -------------------------------------------------------------------------------------------- |
| *result*          | Object  | Un objet avec `.vector`/`.vectors`, `.usage`, `.rateLimit` (duck-typing).                    |
| *isBatch*         | Boolean | `True` pour lire `.vectors`, `False` pour lire `.vector`.                                    |

Le constructeur accepte n'importe quel objet exposant la structure attendue — il ne requiert pas de classe spécifique. Cela facilite sa construction dans les tests.

## Utilisation

```4d
// Single embedding
var $r:=$embedder.embed("hello world"; "text-embedding-3-small")
$r.vector         // → 4D.Vector
$r.promptTokens   // → 6
$r.totalTokens    // → 6

// Batch embedding
var $r:=$embedder.embedBatch(["hello"; "world"]; "text-embedding-3-small")
$r.vectors.length // → 2
$r.totalTokens    // → 10

// Rate-limit awareness
$r.remainingTokens   // → 148230 (or -1 if not yet known)
$r.resetTokens       // → "6m0s"
```

## Voir également

- [Embedder](Embedder.md) — crée les instances d'EmbedderResult
- [ProcessResult](ProcessResult.md) — rapport au niveau de l'exécution qui cumule l'utilisation d'EmbedderResult
- [Limitation de débit](../rateLimit.md) — comment le pipeline utilise les champs de limitation de débit pour ralentir l'exécution et dimensionner les lots
