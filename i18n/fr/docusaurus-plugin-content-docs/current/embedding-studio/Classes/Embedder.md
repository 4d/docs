---
id: embedder
title: Embedder
---

# Embedder

La classe `Embedder` est une fine surcouche autour de [4D AIKit](https://developer.4d.com/docs/aikit/Classes/openai) dédiée aux embeddings. Elle expose deux fonctions — une pour un seul texte, une pour un lot — et gère les nouvelles tentatives avec un backoff exponentiel (en respectant l'en-tête `Retry-After` lorsqu'il est présent).

Elle est sans état en dehors de sa configuration et peut être partagée sans risque entre plusieurs process.

## Propriétés

| Nom de propriété | Type            | Description                                                                                                  |
| ---------------- | --------------- | ------------------------------------------------------------------------------------------------------------ |
| `client`         | cs.AIKit.OpenAI | Le client AIKit sous-jacent utilisé pour les requêtes HTTP.                                                  |
| `maxRetries`     | Integer         | Nombre maximal de nouvelles tentatives en cas d'erreurs transitoires. Par défaut : `3`.                      |
| `backoffMs`      | Integer         | Délai de base (ms) entre les tentatives. Doublé à chaque tentative.                                          |

## Constructeur de classe {#class-constructor}

Crée un embedder. Toutes les options sont facultatives.

| Nom de l'argument | Type   | Description                                                                         |
| ----------------- | ------ | ----------------------------------------------------------------------------------- |
| *options*         | Object | `{client, maxRetries, backoffMs}` — chaque champ peut être omis.                    |

```4d
// Default — uses cs.AIKit.OpenAI.new() internally
var $proc:=cs.EmbeddingStudio.Embedder.new()

// Provide a pre-configured AIKit client (custom API key, base URL, etc.)
var $client:=cs.AIKit.OpenAI.new({apiKey: "…"; baseURL: "https://server.ai"})
var $proc:=cs.EmbeddingStudio.Embedder.new({client: $client; maxRetries: 5; backoffMs: 1000})
```

> Si le composant 4D AIKit n'est pas chargé (ou est trop ancien pour fournir `OpenAIProviders`), le constructeur réussit tout de même avec un client `Null`, et le premier appel à `embed()` / `embedBatch()` génère une erreur dont le `message` explique ce qui manque et dont la propriété `isAIKitMissing` vaut `True`.

## Fonctions

### embed()

**embed**(*text* : Text ; *model* : Text) : [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md)

Génère l'embedding d'un seul texte. Retourne un résultat typé contenant le vecteur d'embedding, la consommation de tokens et l'état de la limitation de débit.

| Argument                | Type                                                   | Description                                                                                                                                                         |
| ----------------------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *text*                  | Text                                                   | Le texte à vectoriser.                                                                                                                                              |
| *model*                 | Text                                                   | Le modèle d'embedding à utiliser (par ex. `"text-embedding-3-small"`).                                                                                             |
| Résultat de la fonction | [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md) | Wrapper typé — `.vector` contient l'embedding, `.promptTokens` / `.totalTokens` contiennent la consommation, les champs de limitation de débit sont à plat en camelCase. |

Génère une erreur si les nouvelles tentatives sont épuisées ou si l'API retourne une erreur non récupérable.

```4d
var $result:=$proc.embed("it rains cats and dogs"; "text-embedding-3-small")
// $result.vector          → 4D.Vector
// $result.promptTokens    → Integer
// $result.totalTokens     → Integer
// $result.remainingTokens → Integer (-1 if unknown)
```

### embedBatch()

**embedBatch**(*texts* : Collection ; *model* : Text) : [cs.EmbedderResult](EmbedderResult.md)

Génère les embeddings d'une collection de textes en un seul appel d'API. Retourne un résultat typé contenant les vecteurs dans le même ordre que les entrées, la consommation de tokens et l'état de la limitation de débit.

| Argument                | Type                                   | Description                                                                                                                                                      |
| ----------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *texts*                 | Collection                             | Collection de Text à vectoriser. Une collection vide ou `Null` retourne un résultat vide.                                                                        |
| *model*                 | Text                                   | Le modèle d'embedding à utiliser.                                                                                                                                |
| Résultat de la fonction | [cs.EmbedderResult](EmbedderResult.md) | Wrapper typé — `.vectors` contient la collection d'embeddings, les champs de consommation de tokens et de limitation de débit sont à plat en camelCase.           |

```4d
var $result:=$proc.embedBatch(["hello"; "world"]; "text-embedding-3-small")
// $result.vectors[0]      → 4D.Vector for "hello"
// $result.vectors[1]      → 4D.Vector for "world"
// $result.totalTokens     → Integer (sum for the batch)
// $result.remainingTokens → Integer (after this call)
```

## Politique de nouvelles tentatives {#retry-policy}

Les erreurs transitoires (HTTP 408, 409, 429, 5xx) sont retentées jusqu'à `maxRetries` fois.

- Si la réponse contient un en-tête `Retry-After` ou `retry-after-ms`, l'embedder attend cette durée.
- Sinon, il attend `backoffMs * 2^attempt`.

Les erreurs non récupérables sont générées immédiatement — voir [OpenAIError](https://developer.4d.com/docs/aikit/Classes/openaierror) pour la forme de l'erreur générée.

## Voir également

- [EmbedderResult](EmbedderResult.md)
- [Process](Process.md)
- [OpenAIEmbeddingsAPI](https://developer.4d.com/docs/aikit/Classes/openaiembeddingsapi) (AIKit)
