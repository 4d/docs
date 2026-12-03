---
id: ratelimit
title: Limitation de débit
---

# Limitation de débit

Le pipeline d'embedding intègre une gestion native des limites de débit. Lorsque le fournisseur d'API renvoie des en-têtes de limitation de débit (comme le fait OpenAI), le système ralentit automatiquement les requêtes et adapte la taille des lots pour rester dans le budget. Les fournisseurs qui ne renvoient pas d'en-têtes de limitation de débit (par exemple Ollama) ne sont pas affectés : le pipeline s'exécute à pleine vitesse.

## Principes de fonctionnement

Chaque appel à [`Embedder.embed()`](Classes/Embedder.md) ou [`Embedder.embedBatch()`](Classes/Embedder.md) renvoie un [`EmbedderResult`](Classes/EmbedderResult.md) qui transporte l'état de la limitation de débit en plus des vecteurs d'embedding. Le pipeline utilise ces données dans une boucle en trois étapes :

1. **Ralentissement préalable** : avant d'envoyer un lot, le pipeline vérifie si le budget de tokens restant est suffisant. Si ce n'est pas le cas, il attend l'écoulement de la fenêtre de réinitialisation avant de poursuivre.
2. **Dimensionnement adaptatif des lots** : le pipeline calcule le plus grand lot qui tient dans 80 % du budget de tokens restant. Cela évite d'atteindre le plafond tout en utilisant efficacement le quota.
3. **Mise à jour de l'état** : après chaque réponse de l'API, le pipeline enregistre le nouveau budget restant, calcule une estimation moyenne du nombre de tokens par entité, et injecte les deux dans l'itération suivante.

## Champs de limitation de débit de EmbedderResult

Ces champs sont renseignés à partir des en-têtes de réponse de l'API. Lorsqu'un fournisseur ne les renvoie pas, ils conservent leurs valeurs par défaut et le pipeline n'applique aucun ralentissement.

| Champ               | Par défaut | Description                                                                                          |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------- |
| `remainingTokens`   | `-1`       | Tokens restants dans la fenêtre courante. `-1` = inconnu.                                            |
| `remainingRequests` | `-1`       | Requêtes restantes dans la fenêtre courante.                                                         |
| `limitTokens`       | `0`        | Plafond de TPM (tokens par minute).                                                                  |
| `limitRequests`     | `0`        | Plafond de RPM (requêtes par minute).                                                                |
| `resetTokens`       | `""`       | Délai avant le remplissage du compartiment de tokens (par exemple `"6m0s"`, `"200ms"`).              |
| `resetRequests`     | `""`       | Délai avant le remplissage du compartiment de requêtes.                                              |

## Adaptation de la taille des lots

Le pipeline démarre avec la valeur `batchSize` configurée (depuis [Settings](Classes/Settings.md), 50 par défaut). Après que la première réponse de l'API a fourni les données de limitation de débit, la taille des lots peut diminuer :

```
nextBatchSize = min( floor(remainingTokens × 0.8 / tokensPerEntity), configBatchSize )
```

- `tokensPerEntity` est estimé à partir du dernier segment (`totalTokens / chunkSize`).
- Le résultat est borné par un minimum de 1 et un maximum de `configBatchSize`.
- Lorsque `remainingTokens` est inconnu (`-1`), la taille de lot configurée est utilisée telle quelle.

## Attente préalable

Avant chaque lot, le pipeline vérifie :

- **Budget de tokens** : si `remainingTokens < estimatedTokens × 1.1`, il attend la fenêtre de réinitialisation des tokens.
- **Budget de requêtes** : si `remainingRequests = 0`, il attend la fenêtre de réinitialisation des requêtes.

Les durées de réinitialisation sont analysées à partir du format de chaîne de l'API (`"6m0s"` → 360 secondes, `"200ms"` → 1 seconde).

## Fournisseurs sans limitation de débit

Certains fournisseurs (Ollama, modèles locaux) ne renvoient pas d'en-têtes de limitation de débit. Dans ce cas :

- `remainingTokens` reste à `-1` (inconnu)
- Aucun ralentissement n'a lieu : les lots s'exécutent à `configBatchSize` sans attente
- Le pipeline fonctionne de la même manière qu'avant l'ajout de la prise en charge de la limitation de débit

## Voir également

- [EmbedderResult](Classes/EmbedderResult.md) : transporte les champs de limitation de débit
- [Embedder](Classes/Embedder.md) : encapsule les appels à l'API
- [Process](Classes/Process.md) : orchestre la boucle de traitement des lots
- [Settings](Classes/Settings.md) : configuration de `batchSize`
