---
id: embedder
title: Embedder
---

# Embedder

La clase `Embedder` es un contenedor ligero alrededor de [4D AIKit](https://developer.4d.com/docs/aikit/Classes/openai) centrado en los embeddings. Expone dos funciones (una para un solo texto y otra para un lote) y gestiona los reintentos con retroceso exponencial (respetando el encabezado `Retry-After` cuando está presente).

No tiene estado más allá de su configuración y se puede compartir de forma segura entre procesos.

## Propiedades

| Nombre de la propiedad | Tipo            | Descripción                                                                                |
| ---------------------- | --------------- | ------------------------------------------------------------------------------------------ |
| `client`               | cs.AIKit.OpenAI | El cliente AIKit subyacente utilizado para las peticiones HTTP.                            |
| `maxRetries`           | Integer         | Número máximo de reintentos en caso de errores transitorios. Por defecto: `3`.             |
| `backoffMs`            | Integer         | Retraso base (ms) entre reintentos. Se duplica en cada intento.                            |

## Class constructor

Crea un embedder. Todas las opciones son opcionales.

| Nombre del argumento | Tipo   | Descripción                                                                      |
| -------------------- | ------ | -------------------------------------------------------------------------------- |
| *options*            | Object | `{client, maxRetries, backoffMs}` — se puede omitir cualquier campo.             |

```4d
// Default — uses cs.AIKit.OpenAI.new() internally
var $proc:=cs.EmbeddingStudio.Embedder.new()

// Provide a pre-configured AIKit client (custom API key, base URL, etc.)
var $client:=cs.AIKit.OpenAI.new({apiKey: "…"; baseURL: "https://server.ai"})
var $proc:=cs.EmbeddingStudio.Embedder.new({client: $client; maxRetries: 5; backoffMs: 1000})
```

> Si el componente 4D AIKit no está cargado (o es demasiado antiguo para proporcionar `OpenAIProviders`), el constructor se ejecuta correctamente con un cliente `Null`, y la primera llamada a `embed()` / `embedBatch()` genera un error cuyo `message` explica lo que falta y cuya propiedad `isAIKitMissing` es `True`.

## Funciones

### embed()

**embed**(*text* : Text ; *model* : Text) : [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md)

Genera el embedding de un solo texto. Devuelve un resultado tipado con el vector de embedding, el uso de tokens y el estado de la limitación de velocidad.

| Parámetro           | Tipo                                                   | Descripción                                                                                                                                                      |
| ------------------- | ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *text*              | Text                                                   | El texto a vectorizar.                                                                                                                                           |
| *model*             | Text                                                   | El modelo de embedding a utilizar (p. ej. `"text-embedding-3-small"`).                                                                                           |
| Resultado de la función | [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md) | Contenedor tipado — `.vector` contiene el embedding, `.promptTokens` / `.totalTokens` contienen el uso, y los campos de limitación de velocidad son camelCase planos. |

Genera un error si se agotan los reintentos o si la API devuelve un error no reintentable.

```4d
var $result:=$proc.embed("it rains cats and dogs"; "text-embedding-3-small")
// $result.vector          → 4D.Vector
// $result.promptTokens    → Integer
// $result.totalTokens     → Integer
// $result.remainingTokens → Integer (-1 if unknown)
```

### embedBatch()

**embedBatch**(*texts* : Collection ; *model* : Text) : [cs.EmbedderResult](EmbedderResult.md)

Genera el embedding de una colección de textos en una sola llamada a la API. Devuelve un resultado tipado con los vectores en el mismo orden que las entradas, el uso de tokens y el estado de la limitación de velocidad.

| Parámetro           | Tipo                                   | Descripción                                                                                                                                                     |
| ------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *texts*             | Collection                             | Colección de Text a vectorizar. Si está vacía o es `Null`, devuelve un resultado vacío.                                                                         |
| *model*             | Text                                   | El modelo de embedding a utilizar.                                                                                                                              |
| Resultado de la función | [cs.EmbedderResult](EmbedderResult.md) | Contenedor tipado — `.vectors` contiene la colección de embeddings, y los campos de tokens y de limitación de velocidad son camelCase planos.                   |

```4d
var $result:=$proc.embedBatch(["hello"; "world"]; "text-embedding-3-small")
// $result.vectors[0]      → 4D.Vector for "hello"
// $result.vectors[1]      → 4D.Vector for "world"
// $result.totalTokens     → Integer (sum for the batch)
// $result.remainingTokens → Integer (after this call)
```

## Política de reintentos {#retry-policy}

Los errores transitorios (HTTP 408, 409, 429, 5xx) se reintentan hasta `maxRetries` veces.

- Si la respuesta incluye un encabezado `Retry-After` o `retry-after-ms`, el embedder espera ese tiempo.
- En caso contrario, espera `backoffMs * 2^attempt`.

Los errores no reintentables se generan inmediatamente — consulte [OpenAIError](https://developer.4d.com/docs/aikit/Classes/openaierror) para conocer la estructura del error generado.

## Ver también

- [EmbedderResult](EmbedderResult.md)
- [Process](Process.md)
- [OpenAIEmbeddingsAPI](https://developer.4d.com/docs/aikit/Classes/openaiembeddingsapi) (AIKit)
