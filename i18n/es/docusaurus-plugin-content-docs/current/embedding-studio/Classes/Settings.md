---
id: settings
title: Settings
---

# Settings

La clase `Settings` es la configuración persistente del pipeline de embedding. Carga y guarda un archivo JSON (por defecto: `Settings/embeddings.json`, modificable con la variable de entorno `EMBEDDINGS_SETTINGS_PATH`) que contiene una lista de entradas [Definition](Definition.md), un tamaño de lote y opciones de validación de frases.

## Propiedades

| Nombre de la propiedad | Tipo                                                     | Descripción                                                                                                                  |
| ---------------------- | -------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `definitions`          | Collection de [Definition](Definition.md)                | Las definiciones configuradas.                                                                                               |
| `batchSize`            | Integer                                                  | Tamaño del fragmento utilizado por [Process.processEntitySelection](Process.md#processentityselection). Valor por defecto: `50`. |
| `phrase`               | Object                                                   | Opciones de validación de frases (ver más abajo).                                                                            |
| `embedder`             | Object                                                   | Configuración opcional del embedder (ver más abajo).                                                                         |
| `file`                 | 4D.File *(solo lectura)*                                 | El archivo de respaldo desde el que se cargan y en el que se guardan los parámetros.                                         |

### Opciones de phrase {#phrase-options}

Se pasan tal cual a [Phrase.validate()](Phrase.md#validate) cada vez que el pipeline valida una definición.

| Campo             | Tipo    | Por defecto | Descripción                                                          |
| ----------------- | ------- | ----------- | -------------------------------------------------------------------- |
| `allowRelations`  | Boolean | `False`     | Permite la notación con punto a través de relaciones N:1 / 1:1.      |
| `allowCalculated` | Boolean | `False`     | Permite atributos calculados en las frases.                          |
| `allowAlias`      | Boolean | `False`     | Permite atributos alias en las frases.                               |
| `allowObject`     | Boolean | `False`     | Permite atributos de tipo objeto en las frases.                      |

> **Advertencia sobre la invalidación.** El seguimiento del dirty flag solo cubre los campos escalares directos de la entidad. Los campos que solo son accesibles a través de una de estas opciones (un atributo de una entidad relacionada, un valor calculado, un alias o una subpropiedad de un objeto) **no** marcarán automáticamente la entidad como dirty cuando cambien. Si dichos campos forman parte de una frase y sus datos de origen cambian, el vector no se recalculará a menos que llame explícitamente a `invalidateVectors()` o utilice `force: true` al procesar.

### Opciones de embedder {#embedder-options}

Controla cómo [Process](Process.md) construye su embedder. Si no se define, se crea un `Embedder` por defecto con sus propios valores por defecto.

| Campo        | Tipo    | Por defecto | Descripción                                                                                                                                                                                                                                                                                                                                              |
| ------------ | ------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `className`  | Text    | —           | Nombre de una clase de proyecto que se instanciará en lugar del `Embedder` integrado. La clase debe exponer las funciones `embed` y `embedBatch`. Si la instanciación falla o falta la interfaz, se registra un error de diagnóstico y se utiliza el `Embedder` por defecto como alternativa. |
| `maxRetries` | Integer | `3`         | Número de reintentos en caso de errores de limitación de velocidad (se transmite a `Embedder`).                                                                                                                                                                                                                                                          |
| `backoffMs`  | Integer | `500`       | Retardo base de espera (back-off) en ms, que se duplica en cada reintento (se transmite a `Embedder`).                                                                                                                                                                                                                                                   |

Cualquier clave adicional se transmite tal cual al constructor de la clase de destino (integrada o personalizada).

## Formato del archivo

```json
{
  "batchSize": 50,
  "phrase": {
    "allowRelations": false,
    "allowCalculated": false,
    "allowAlias": false,
    "allowObject": false
  },
  "embedder": {
    "maxRetries": 5,
    "backoffMs": 200
  },
  "definitions": [
    {
      "dataclassName": "Students",
      "vectorName": "student_vector_1",
      "modelAlias": "text-embedding-3-small",
      "phrase": "Student {firstName} {lastName}",
      "autoInvalidate": true
    }
  ]
}
```

Cada definición puede incluir `autoInvalidate` (`true` por defecto) para controlar la invalidación automática al guardar.

El mismo archivo contiene también la clave `scheduler` (ver [Scheduler](Scheduler.md#configuration)) y cualquier otra clave de primer nivel que añada: `Settings` solo lee y reescribe las claves indicadas arriba y deja el resto intacto.

Con una clase de embedder personalizada:

```json
{
  "embedder": {
    "className": "MyCustomEmbedder"
  },
  "definitions": [...]
}
```

## Class constructor

Crea una instancia de settings. El archivo de configuración se carga inmediatamente.

| Nombre del argumento | Tipo    | Descripción                                                                                                                                                                                                                                                                  |
| -------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *file*               | 4D.File | Opcional. Un archivo a utilizar en lugar de la ubicación por defecto. La sustitución se aplica a todo el proceso para los accesos posteriores a los parámetros. **No se admite en modo 4D Remote**: páselo únicamente cuando se ejecute localmente o en el servidor. |

Si se omite *file*, se utiliza la ubicación por defecto: `Settings/embeddings.json`, o la ruta indicada por la variable de entorno `EMBEDDINGS_SETTINGS_PATH`.

```4d
// Default location
var $settings:=cs.EmbeddingStudio.Settings.new()

// Custom file (server / mono only)
var $settings:=cs.EmbeddingStudio.Settings.new(File("/some/path/custom.json"))
```

## Funciones

### load()

**load**()

Recarga el archivo de respaldo en memoria, sobrescribiendo el estado en memoria. Si el archivo no existe, se restablecen los valores por defecto sin generar error.

Un archivo que **existe pero no se puede analizar** también deja la instancia con los valores por defecto, pero se recuerda: se registra un error y [`save()`](#save) se niega entonces a escribir, de modo que un archivo mal formado nunca se sustituye silenciosamente por los valores por defecto.

### save()

**save**() : Boolean

Serializa el estado actual en memoria en el archivo de respaldo. Solo se escriben las claves que pertenecen a esta clase (`batchSize`, `phrase`, `embedder`, `definitions`); todas las demás claves de primer nivel presentes en el archivo (la configuración de `scheduler`, los alias de modelos...) se conservan tal cual. Una clave cuyo valor vuelve a ser el valor por defecto se *elimina* del archivo en lugar de escribirse.

Las definiciones se fusionan con lo que contiene el archivo en ese instante, utilizando la instantánea tomada en el momento de la carga como ancestro común: dos editores abiertos al mismo tiempo ya no se eliminan mutuamente las definiciones.

| Resultado | Tipo    | Descripción                                                                                                                    |
| --------- | ------- | ------------------------------------------------------------------------------------------------------------------------------ |
| resultado | Boolean | `True` si se ha escrito. `False` (no se escribe nada) si el archivo no pudo leerse en el momento de la carga.                  |

```4d
$settings.definitions.push(cs.EmbeddingStudio.Definition.new("Students"; "student_vector_1"; "text-embedding-3-small"; "{firstName}"))
$settings.batchSize:=100
$settings.save()
```

### find()

**find**(*dataclassName* : Text ; *vectorName* : Text) : [Definition](Definition.md)

Busca la definición guardada para el par dataclass/vector indicado.

| Argumento       | Tipo                        | Descripción                                                    |
| --------------- | --------------------------- | -------------------------------------------------------------- |
| *dataclassName* | Text                        | Nombre de la dataclass.                                        |
| *vectorName*    | Text                        | Nombre del campo vectorial en esa dataclass.                   |
| Resultado       | [Definition](Definition.md) | La definición correspondiente, o `Null` si ninguna coincide.   |

```4d
var $def:=$settings.find("Students"; "student_vector_1")
```

### findAll()

**findAll**(*dataclassName* : Text) : Collection of [Definition](Definition.md)

Devuelve todas las definiciones guardadas configuradas para la dataclass indicada.

| Argumento       | Tipo                                      | Descripción                                                                  |
| --------------- | ----------------------------------------- | ---------------------------------------------------------------------------- |
| *dataclassName* | Text                                      | Nombre de la dataclass.                                                      |
| Resultado       | Collection of [Definition](Definition.md) | Todas las definiciones coincidentes (colección vacía si ninguna coincide).   |

```4d
var $defs:=$settings.findAll("Students")
// → every Students definition; used by Process.process(ds.Students)
```

### invalidateVectors()

**invalidateVectors**() : Object

Llama a [`invalidateVectors()`](Definition.md#invalidatevectors) en cada definición de `definitions` y fusiona los resultados en un único objeto de estado.

| Argumento | Tipo   | Descripción                                                                                                          |
| --------- | ------ | -------------------------------------------------------------------------------------------------------------------- |
| Resultado | Object | `{updated: Integer, skipped: Integer, errors: Collection of Text}`: acumulado en todas las definiciones.             |

```4d
var $result:=cs.EmbeddingStudio.Settings.new().invalidateVectors()
// → { updated: 120; skipped: 0; errors: [] }
```

## Ver también

- [Definition](Definition.md)
- [Process](Process.md)
- [Phrase](Phrase.md)
