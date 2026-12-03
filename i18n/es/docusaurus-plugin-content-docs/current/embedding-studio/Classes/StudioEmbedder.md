---
id: studioembedder
title: StudioEmbedder
---

# StudioEmbedder

La clase `StudioEmbedder` renderiza y calcula embeddings bajo demanda, resueltos a partir de la configuración de Studio: una definición guardada proporciona la frase y el modelo, de modo que el vector que calcula coincide con los almacenados por [Process](Process.md). No se persiste nada. Usos típicos: construir el vector de una consulta de búsqueda, encontrar entidades similares a una entidad dada o previsualizar el texto enviado para una entidad.

Para el pipeline por lotes completo que persiste los vectores en las entidades, consulte [Process](Process.md).

## Propiedades

| Nombre de la propiedad | Tipo                    | Descripción                                                                                                   |
| ---------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------- |
| `settings`             | [Settings](Settings.md) | La configuración (vectores, tamaño de lote, opciones de validación de frases).                                |
| `embedder`             | [Embedder](Embedder.md) | El motor que llama a la API. Sin estado e intercambiable.                                                     |
| `options`              | Object                  | Objeto de opciones de ejecución.                                                                              |

## Class constructor

| Nombre del argumento | Tipo                    | Descripción                                                                                                         |
| -------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------- |
| *settings*           | [Settings](Settings.md) | Opcional. Si se omite, la configuración se carga desde el archivo predeterminado `Settings/embeddings.json`.        |
| *options*            | Object                  | Opciones de ejecución opcionales. Admite `embedder` para la inyección.                                              |

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new($settings)
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new($settings; {embedder: $mockEmbedder})
```

## Funciones

### render()

**render**(*entity* : 4D.Entity ; *definitionOrPhrase* : Variant) : Text

Devuelve el texto que [`embed()`](#embed) envía para una entidad (la frase renderizada con ella). Sin llamada a la API, sin persistencia.

| Parámetro            | Tipo                                                                                        | Descripción                                                                                                                                                                                                                                                             |
| -------------------- | ------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *entity*             | 4D.Entity                                                                                   | La entidad con la que se renderiza.                                                                                                                                                                                                                                     |
| *definitionOrPhrase* | `Null`, [Phrase](Phrase.md), [Definition](Definition.md), Text, u objeto stub simple        | `Null` → resolución automática mediante la configuración (requiere una única coincidencia). Text → compilado como un `cs.EmbeddingStudio.Phrase` desechable. Objeto stub → consulte [resolución de stub](#stub-resolution).                                              |
| Resultado            | Text                                                                                        | El texto renderizado.                                                                                                                                                                                                                                                   |

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $text: Text
$text:=$studioEmbedder.render($student; $def)                        // use def's phrase
$text:=$studioEmbedder.render($student; cs.EmbeddingStudio.Phrase.new("Hi {firstName}"))
$text:=$studioEmbedder.render($student; "Student: {lastName}")       // raw template
$text:=$studioEmbedder.render($student)                              // auto-resolve
$text:=$studioEmbedder.render($student; {vectorName: "student_vector_1"})  // stub → saved definition's phrase
$text:=$studioEmbedder.render($student; {phrase: "Hi {firstName}"})        // ad-hoc stub → inline template
```

### embed()

**embed**(*input* : Variant ; *context* : Variant ; *model* : Text) : [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md)

Calcula un vector para una entrada arbitraria, sin persistir en ningún sitio.

| Parámetro | Tipo                                                                                                           | Descripción                                                                                                                                                 |
| --------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *input*   | Text o 4D.Entity                                                                                               | Text → se calcula el embedding directamente. Entity → se renderiza la frase y luego se calcula el embedding.                                                |
| *context* | Text, [Phrase](Phrase.md), [Definition](Definition.md), plantilla Text, objeto stub simple, o `Null`           | Proporciona la frase y/o el modelo según *input*. Objeto stub → consulte [resolución de stub](#stub-resolution).                                            |
| *model*   | Text                                                                                                           | Nombre de modelo explícito opcional. Se usa cuando *context* no incluye uno.                                                                                |
| Resultado | [EmbedderResult](EmbedderResult.md)                                                                            | El resultado del embedding (use `.vector` para obtener el 4D.Vector).                                                                                       |

Genera un error si no se puede determinar ningún modelo.

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $vector: 4D.Vector

// Text + model
$vector:=$studioEmbedder.embed("some text"; "text-embedding-3-small").vector

// Text + definition (picks up def.modelAlias)
$vector:=$studioEmbedder.embed("some text"; $def).vector

// Entity + definition (uses def.phrase + def.modelAlias)
$vector:=$studioEmbedder.embed($student; $def).vector

// Entity + phrase + explicit model
$vector:=$studioEmbedder.embed($student; $phrase; "text-embedding-3-small").vector

// Entity + ad-hoc template + model
$vector:=$studioEmbedder.embed($student; "Profile: {firstName} {lastName}"; "text-embedding-3-small").vector

// Entity alone (auto-resolve, only when exactly one def matches the dataclass)
$vector:=$studioEmbedder.embed($student).vector

// Entity + stub (deduces phrase + model from the matching saved definition)
$vector:=$studioEmbedder.embed($student; {vectorName: "student_vector_1"}).vector

// Entity + ad-hoc stub (phrase compiled inline, model taken from the stub)
$vector:=$studioEmbedder.embed($student; {phrase: "Hi {firstName}"; modelAlias: "text-embedding-3-small"}).vector

// Text + stub that only supplies the model
$vector:=$studioEmbedder.embed("some text"; {modelAlias: "text-embedding-3-small"}).vector
```

## Resolución de stub {#stub-resolution}

Tanto `render()` como `embed()` aceptan un objeto simple en lugar de un `Phrase`/`Definition`. Un stub se resuelve del mismo modo que [`Process`](Process.md#definition-resolution) resuelve su argumento `definition`, de modo que el comportamiento coincide. Se admiten dos variantes:

| Stub                                                          | Se resuelve en                                                                                                                                                                                                                      |
| ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `{vectorName: "..."}` (opcionalmente `{dataclassName: "..."}`) | La **definición guardada** correspondiente para el dataclass de la entidad, deduciendo su frase (y, para `embed`, su modelo). No se resuelve en nada cuando no hay una única coincidencia.                                          |
| `{phrase: "tpl {field}"}` o `{template: "tpl {field}"}`       | Un `Phrase` **ad-hoc** compilado en línea; no se busca nada. Combínelo con `{modelAlias: "..."}` para proporcionar un modelo a `embed()`.                                                                                           |

Para `embed()`, el modelo se deduce en este orden: un `{modelAlias}` explícito en el stub → el modelo de una definición guardada coincidente con el stub → el argumento *model* → la definición única de la entidad. Un `{modelAlias}` explícito siempre prevalece.

A diferencia de [`Process.process()`](Process.md#process-resolution), un stub **no** se convierte en una `Definition` nueva a partir de sus campos: `StudioEmbedder` no persiste nada, por lo que debe usar `{phrase}`/`{template}` para plantillas puntuales.

## Ver también

- [Process](Process.md)
- [Settings](Settings.md)
- [Definition](Definition.md)
- [Embedder](Embedder.md)
- [EmbedderResult](EmbedderResult.md)
- [Phrase](Phrase.md)
