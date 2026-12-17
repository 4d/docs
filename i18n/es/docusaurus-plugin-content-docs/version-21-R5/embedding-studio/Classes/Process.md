---
id: process
title: Process
---

# Process

La clase `Process` orquesta el pipeline completo de embedding: recorre las entidades 4D, genera texto a partir de sus campos utilizando una [Definition](Definition.md), llama a la API de embeddings a través de un [Embedder](Embedder.md) y almacena el `4D.Vector` resultante en cada entidad.

Para generar texto o calcular embeddings bajo demanda sin persistencia (vectores de consultas de búsqueda, vistas previas de frases), consulte [StudioEmbedder](StudioEmbedder.md).

## Propiedades

| Nombre de la propiedad | Tipo                    | Descripción                                                                                         |
| ---------------------- | ----------------------- | --------------------------------------------------------------------------------------------------- |
| `settings`             | [Settings](Settings.md) | Los ajustes (definiciones, tamaño de lote, opciones de validación de frases).                       |
| `embedder`             | [Embedder](Embedder.md) | El motor que llama a la API. Sin estado e intercambiable.                                           |
| `options`              | Object                  | Objeto de opciones de ejecución (ver [Objeto Options](#options-object) más abajo).                  |

### Objeto Options {#options-object}

| Clave            | Tipo                        | Descripción                                                                                                                                                                                                                                                                                                  |
| ---------------- | --------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `onProgress`     | 4D.Function                 | Se llama después de cada chunk procesado con `{definition, report}`.                                                                                                                                                                                                                                         |
| `onSuccess`      | 4D.Function                 | Se llama una vez al final cuando `report.success = True`, con `{report, success, errors}`.                                                                                                                                                                                                                   |
| `onError`        | 4D.Function                 | Se llama una vez al final cuando `report.success = False`, con `{report, success, errors}`.                                                                                                                                                                                                                  |
| `onTerminate`    | 4D.Function                 | Se llama una vez al final en todos los casos (después de `onSuccess`/`onError`), con `{report, success, errors}`.                                                                                                                                                                                            |
| `dryRun`         | Boolean                     | Si es `True`, ejecuta la lógica de selección/filtrado pero omite las llamadas a la API y el guardado de entidades.                                                                                                                                                                                           |
| `force`          | Boolean                     | Si es `True`, recalcula todas las entidades ignorando el filtro de vector nulo / dirty flag.                                                                                                                                                                                                                 |
| `debug`          | Boolean                     | Si es `True`, emite entradas de registro de diagnóstico adicionales.                                                                                                                                                                                                                                         |
| `pauseIndexes`   | Boolean                     | Si es `True`, el mantenimiento de los índices de la tabla de destino se pausa durante la ejecución por lotes de `processEntitySelection` y se reanuda justo después (o al salir anticipadamente/error crítico). Por defecto `False`: los índices no se tocan. Consulte [Pausar los índices](#pausing-indexes) antes de activarla. |
| `waitForIndexes` | Boolean                     | Solo se utiliza con `pauseIndexes`. Si es `True`, la reanudación de los índices se bloquea hasta que se reconstruyan. Por defecto `False`: la reanudación es asíncrona (los índices se reconstruyen en segundo plano).                                                                                        |
| `shouldCancel`   | 4D.Function                 | Predicado llamado entre chunks durante el procesamiento de una selección. Si devuelve `True`, detiene la ejecución de forma ordenada (cancelación cooperativa), que es lo que utiliza [`Scheduler.cancel()`](Scheduler.md#cancel).                                                                           |
| `embedder`       | [Embedder](Embedder.md)     | Inyecta un embedder personalizado (de lo contrario, se crea uno por defecto).                                                                                                                                                                                                                                |

## Class constructor

Crea una instancia del orquestador.

| Nombre del argumento | Tipo                    | Descripción                                                                                                   |
| -------------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------- |
| *settings*           | [Settings](Settings.md) | Opcional. Si se omite, los ajustes se cargan desde el archivo por defecto `Settings/embeddings.json`.         |
| *options*            | Object                  | Opciones de ejecución opcionales (ver la tabla anterior).                                                     |

```4d
// Simplest — uses defaults
var $p:=cs.EmbeddingStudio.Process.new()

// With explicit settings
var $p:=cs.EmbeddingStudio.Process.new($settings)

// With options
var $p:=cs.EmbeddingStudio.Process.new($settings; {\
	force: True; \
	onProgress: Formula(ALERT("chunk done: "+String($1.report.entitiesUpdated)))})
```

## Funciones de procesamiento por lotes

### process()

**process**(*definition* : Variant) : [ProcessResult](ProcessResult.md)

Procesa una, varias o todas las entradas de [Definition](Definition.md) sobre el contenido completo de su dataclass de destino.

| Argumento           | Tipo                                                                                  | Descripción                                                                                                          |
| ------------------- | ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| *definition*        | `Null`, [Definition](Definition.md), `4D.DataClass`, objeto simple o Collection       | Ver [resolución de process()](#process-resolution). `Null` → todas las definiciones de los ajustes.                  |
| Resultado de la función | [ProcessResult](ProcessResult.md)                                                 | Estadísticas y desglose de errores.                                                                                  |

```4d
// Every definition in settings
var $r:=$p.process()

// One specific definition
var $r:=$p.process($def)

// Multiple definitions
var $r:=$p.process([$def1; $def2])

// Every definition configured for a whole dataclass
var $r:=$p.process(ds.Students)

// A plain descriptor — looked up in settings, or built on the fly
var $r:=$p.process({dataclassName: "Students"; vectorName: "student_vector_1"})

// Any mix — each item is resolved independently and flattened
var $r:=$p.process([ds.Students; $def; {dataclassName: "School"; vectorName: "school_vector_1"}])
```

#### Resolución de process() {#process-resolution}

`process()` no tiene contexto de entidad, por lo que resuelve cada entrada en objetos [Definition](Definition.md) concretos directamente a partir de los ajustes:

| Entrada                                            | Comportamiento                                                                                                                                                                                                  |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Null`                                             | Todas las definiciones de los ajustes.                                                                                                                                                                          |
| [Definition](Definition.md)                        | Se utiliza tal cual.                                                                                                                                                                                            |
| `4D.DataClass` (p. ej. `ds.Students`)              | Todas las definiciones de los ajustes cuyo `dataclassName` coincide con esa dataclass.                                                                                                                          |
| `{dataclassName: "..."; vectorName: "..."}`        | La definición guardada que coincide o, si no se encuentra ninguna, una nueva `Definition` construida a partir de los campos del objeto (`modelAlias`, `phrase.template`).                                       |
| Collection                                         | Cada elemento se resuelve con las reglas anteriores y los resultados se **aplanan** en una sola colección (un elemento `4D.DataClass` puede expandirse a varias definiciones). Los elementos no soportados se descartan. |
| Cualquier otra cosa                                | Resultado vacío.                                                                                                                                                                                                |

### processEntity()

**processEntity**(*entity* : 4D.Entity ; *definition* : Variant) : [ProcessResult](ProcessResult.md)

Procesa una sola entidad. Ruta económica: sin chunking ni filtro del lado del servidor.

| Argumento           | Tipo                                                                    | Descripción                                                                                                             |
| ------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| *entity*            | 4D.Entity                                                               | La entidad para la que se (re)calculan los vectores.                                                                    |
| *definition*        | `Null`, [Definition](Definition.md), Collection o `{vectorName: ...}`   | Ver [reglas de resolución](#definition-resolution-entity-context). `Null` se infiere a partir de la dataclass de la entidad.           |
| Resultado de la función | [ProcessResult](ProcessResult.md)                                   | Estadísticas y desglose de errores.                                                                                     |

```4d
// Auto-resolve every definition matching this entity's dataclass
var $r:=$p.processEntity($entity)

// Specific definition
var $r:=$p.processEntity($entity; $def)

// By vector name only (looked up in settings against the entity's dataclass)
var $r:=$p.processEntity($entity; {vectorName: "student_vector_1"})
```

### processEntitySelection()

**processEntitySelection**(*selection* : 4D.EntitySelection ; *definition* : Variant) : [ProcessResult](ProcessResult.md)

Ruta de trabajo para tareas grandes. Divide la selección en chunks según `settings.batchSize`, envía una llamada a la API por chunk y guarda cada entidad individualmente.

| Argumento           | Tipo                                                                    | Descripción                                                                                                                                      |
| ------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| *selection*         | 4D.EntitySelection                                                      | Entidades a procesar. El llamador puede prefiltrar; el pipeline sigue aplicando su filtro de nulos/dirty.                                        |
| *definition*        | `Null`, [Definition](Definition.md), Collection o `{vectorName: ...}`   | Ver [reglas de resolución](#definition-resolution-entity-context).                                                                                              |
| Resultado de la función | [ProcessResult](ProcessResult.md)                                   | Estadísticas y desglose de errores.                                                                                                              |

```4d
var $todo:=ds.Students.query("country = :1"; "FR")
var $r:=$p.processEntitySelection($todo; $def)
```

### Resolución de definition (contexto de entidad) {#definition-resolution}

El argumento polimórfico *definition* aceptado por `processEntity` y `processEntitySelection`. A diferencia de [`process()`](#process-resolution), estas funciones disponen de una entidad/selección de la que inferir la dataclass, por lo que basta con un stub `{vectorName: "..."}`:

| Entrada                                                    | Comportamiento                                                                                         |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Null`                                                     | Todas las definiciones de los ajustes cuyo `dataclassName` coincide con la entidad/selección.          |
| [Definition](Definition.md)                                | Se utiliza tal cual; el `dataclassName` debe coincidir con la entidad/selección.                       |
| `{vectorName: "..."}`                                      | Se busca en los ajustes por `vectorName` para la dataclass de la entidad/selección.                    |
| Collection                                                 | Cada elemento se resuelve con las reglas anteriores; los que no coinciden se descartan silenciosamente. |

### Reglas de recálculo

Una entidad se (re)calcula cuando se cumple **alguna** de estas condiciones:

- El campo vectorial de destino es `Null`.
- Existe un campo hermano llamado `{vectorName}_dirty` y es `True`.
- La opción `force` es `True`.

El campo dirty es opcional por dataclass. Si no existe, solo el caso del vector nulo desencadena el recálculo. Tras un guardado correcto, el pipeline borra el dirty flag (cuando está presente).

Para `processEntitySelection`, el filtro se ejecuta como una consulta ORDA del lado del servidor antes de cualquier llamada a la API, de modo que solo se cargan en memoria las filas que realmente necesitan trabajo. Para `processEntity`, la comprobación se realiza en memoria sobre la entidad ya recuperada.

### Pausar los índices {#pausing-indexes}

Por defecto, los índices de la tabla de destino se mantienen con normalidad mientras se guardan los vectores. Con la opción `pauseIndexes`, una ejecución por lotes llama a [`PAUSE INDEXES`](https://developer.4d.com/docs/commands/pause-indexes) sobre la tabla antes de escribir y a [`RESUME INDEXES`](https://developer.4d.com/docs/commands/resume-indexes) una vez terminada (también al salir anticipadamente o ante un error crítico).

Tenga en cuenta lo que hacen estos comandos:

- `PAUSE INDEXES` desactiva **todos** los índices de la tabla (excepto el índice de la clave primaria), no solo los vectoriales: también se pausan todos los índices de los demás campos de la tabla. Mientras están pausados, las consultas y ordenaciones sobre esa tabla, incluidas las de otros procesos, se ejecutan sin ningún índice.
- `RESUME INDEXES` **reconstruye después todos estos índices**, para toda la tabla, y no solo para los registros que se han recalculado. En una tabla con varios índices, esta reconstrucción puede costar más que el tiempo ahorrado durante las escrituras.
- Con `waitForIndexes` en `True`, la ejecución se bloquea hasta que finaliza la reconstrucción; de lo contrario, la reconstrucción se ejecuta en segundo plano.
- Estos comandos no pueden ejecutarse en un cliente remoto 4D: en ese caso la opción se ignora (se registra una advertencia una sola vez) y el recálculo se ejecuta con los índices mantenidos con normalidad. Ejecútelo en el servidor, por ejemplo mediante el [Scheduler](Scheduler.md), para utilizarla.

Actívela solo para recálculos grandes, como el cálculo de los vectores de una tabla completa por primera vez.

## Ver también

- [StudioEmbedder](StudioEmbedder.md)
- [Settings](Settings.md)
- [Definition](Definition.md)
- [Embedder](Embedder.md)
- [ProcessResult](ProcessResult.md)
- [Phrase](Phrase.md)
- [Limitación de velocidad](../rateLimit.md)
