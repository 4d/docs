---
id: embedderresult
title: EmbedderResult
---

# EmbedderResult

Wrapper tipado para las respuestas de `Embedder.embed()` y `Embedder.embedBatch()`. Normaliza las claves snake_case de la API de OpenAI (`prompt_tokens`, `total_tokens`) en propiedades camelCase y aplana la estructura anidada de limitación de velocidad en propiedades directas.

Una sola clase gestiona tanto los resultados individuales como los de lote: `embed()` rellena `.vector` y `embedBatch()` rellena `.vectors`.

## Propiedades

### Resultados de embedding

| Propiedad | Tipo       | Por defecto | Descripción                                                              |
| --------- | ---------- | ----------- | ------------------------------------------------------------------------ |
| `vector`  | 4D.Vector  | Null        | Resultado de un embedding individual. Null para las llamadas por lotes.  |
| `vectors` | Collection | `[]`        | Resultados de embedding por lotes.                                       |

### Uso de tokens

| Propiedad      | Tipo    | Por defecto | Descripción                                    |
| -------------- | ------- | ----------- | ---------------------------------------------- |
| `promptTokens` | Integer | `0`         | Tokens de entrada consumidos.                  |
| `totalTokens`  | Integer | `0`         | Total de tokens consumidos (entrada + salida). |

### Estado de la limitación de velocidad

| Propiedad           | Tipo    | Por defecto | Descripción                                                                         |
| ------------------- | ------- | ----------- | ----------------------------------------------------------------------------------- |
| `remainingTokens`   | Integer | `-1`        | Tokens restantes en la ventana actual. `-1` = desconocido.                          |
| `remainingRequests` | Integer | `-1`        | Peticiones restantes en la ventana actual. `-1` = desconocido.                      |
| `limitTokens`       | Integer | `0`         | Límite de TPM (tokens por minuto) de la cuenta.                                     |
| `limitRequests`     | Integer | `0`         | Límite de RPM (peticiones por minuto) de la cuenta.                                 |
| `resetTokens`       | Text    | `""`        | Tiempo hasta que se rellene el bucket de tokens (p. ej. `"6m0s"`).                  |
| `resetRequests`     | Text    | `""`        | Tiempo hasta que se rellene el bucket de peticiones (p. ej. `"1s"`).                |

## Class constructor

```4d
// From a real API result (used by Embedder internally)
var $result:=cs.EmbedderResult.new($aikitResult; True)   // batch
var $result:=cs.EmbedderResult.new($aikitResult; False)   // single

// Empty result (no API call — e.g. empty batch)
var $result:=cs.EmbedderResult.new()
```

| Argumento   | Tipo    | Descripción                                                                                      |
| ----------- | ------- | ------------------------------------------------------------------------------------------------ |
| *result*    | Object  | Un objeto con `.vector`/`.vectors`, `.usage`, `.rateLimit` (duck typing).                        |
| *isBatch*   | Boolean | `True` para leer `.vectors`, `False` para leer `.vector`.                                        |

El constructor acepta cualquier objeto que exponga la estructura esperada; no requiere una clase específica. Esto facilita su construcción en las pruebas.

## Utilización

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

## Ver también

- [Embedder](Embedder.md) — crea instancias de EmbedderResult
- [ProcessResult](ProcessResult.md) — informe a nivel de ejecución que acumula el uso de EmbedderResult
- [Limitación de velocidad](../RateLimit.md) — cómo utiliza el pipeline los campos de limitación de velocidad para la regulación y el dimensionamiento de lotes
