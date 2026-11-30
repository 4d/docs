---
id: definition
title: Definición
---

# Definición

La clase `Definition` describe cómo debe calcularse un único campo vectorial de una dataclass: qué dataclass, qué campo vectorial, qué alias de modelo y qué plantilla de texto ([Phrase](Phrase.md)) se debe generar a partir de cada entidad.

[Settings](Settings.md) persiste una colección de estas definiciones.

## Propiedades

| Nombre de la propiedad | Tipo                | Descripción                                                                                      |
| ---------------------- | ------------------- | ------------------------------------------------------------------------------------------------ |
| `dataclassName`        | Text                | Nombre de la dataclass de destino.                                                               |
| `vectorName`           | Text                | Nombre del campo `4D.Vector` de esa dataclass.                                                   |
| `modelAlias`           | Text                | Alias del modelo de embedding (p. ej. `"text-embedding-3-small"`).                               |
| `phrase`               | [Phrase](Phrase.md) | Plantilla compilada utilizada para construir el texto del que se generará el embedding.          |
| `autoInvalidate`       | Boolean             | Controla la invalidación automática al guardar una entidad. Por defecto: `True`.                 |

## Class constructor

Crea una definición.

| Nombre del argumento | Tipo | Descripción                                                                                                  |
| -------------------- | ---- | ------------------------------------------------------------------------------------------------------------ |
| *dataclassName*      | Text | Nombre de la dataclass de destino.                                                                           |
| *vectorName*         | Text | Nombre del campo vectorial de destino.                                                                       |
| *modelAlias*         | Text | Alias del modelo de embedding.                                                                               |
| *phraseTemplate*     | Text | Plantilla de frase con marcadores `{field}` — compilada en una [Phrase](Phrase.md).                          |

```4d
var $def:=cs.EmbeddingStudio.Definition.new(\
	"Students"; \
	"student_vector_1"; \
	"text-embedding-3-small"; \
	"Student {firstName} {lastName}")
```

## Propiedades calculadas

### hasDefinition

**hasDefinition** : Boolean *(solo lectura)*

Devuelve `True` si se ha definido al menos un modelo o una plantilla de frase. Una definición sin ninguno de los dos no tiene contenido que procesar.

```4d
If ($def.hasDefinition)
    // worth validating further
End if
```

## Funciones

### validate()

**validate**( *settings* : Settings ) : Object

Valida la definición con respecto al modelo del datastore activo y los modelos de embedding conocidos. Todos los errores se recopilan antes de devolver el resultado: el resultado siempre describe el conjunto completo de problemas encontrados.

| Argumento  | Tipo                            | Descripción                                                                                                          |
| ---------- | ------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| *settings* | [Settings](Settings.md) \| Null | Se utiliza para pasar las opciones de validación de la frase. Pase `Null` para omitir las opciones de la frase.      |
| Resultado  | Object                          | `{success: Boolean, errors: Collection}` donde cada error es `{field: Text, message: Text}`.                         |

Se comprueba en este orden:

| Comprobación                                       | Valor de `field`  |
| -------------------------------------------------- | ----------------- |
| `dataclassName` no está vacío                      | `"dataclassName"` |
| `vectorName` no está vacío                         | `"vectorName"`    |
| `modelAlias` está definido y es reconocido         | `"modelAlias"`    |
| La dataclass existe en `ds`                        | `"dataclassName"` |
| El campo vectorial existe                          | `"vectorName"`    |
| El tipo del campo es `4D.Vector`                   | `"vectorName"`    |
| La plantilla de frase no está vacía                | `"phrase"`        |
| Las claves de la frase se resuelven en la dataclass | `"phrase"`       |

Las dos primeras comprobaciones (identidad) devuelven el resultado inmediatamente si fallan; las demás se acumulan para que todos los problemas se notifiquen en una sola pasada.

```4d
var $result:=$def.validate(cs.EmbeddingStudio.Settings.new())

If (Not($result.success))
    var $err : Object
    For each ($err; $result.errors)
        TRACE  // $err.field, $err.message
    End for each
End if
```

### invalidateVectors()

**invalidateVectors**() : Object

Marca todas las entidades ya calculadas para volver a generar su embedding, forzando una reconstrucción completa en la siguiente ejecución. Solo se procesan las entidades que ya tienen un valor vectorial; las entidades con un vector `Null` se omiten.

Resulta útil durante el desarrollo o tras un cambio de modelo o de frase para desencadenar una reconstrucción limpia de todos los vectores.

La estrategia depende de si existe un campo `_dirty` complementario en la dataclass:

| Campo `_dirty` complementario | Acción realizada                                                                 |
| ----------------------------- | -------------------------------------------------------------------------------- |
| Presente                      | Asigna `True` a `<vectorName>_dirty` — el vector no se modifica                  |
| Ausente                       | Asigna `Null` al campo vectorial                                                 |

| Argumento | Tipo   | Descripción                                                        |
| --------- | ------ | ------------------------------------------------------------------ |
| Resultado | Object | `{updated: Integer, skipped: Integer, errors: Collection of Text}` |

- `updated` — número de entidades marcadas correctamente
- `skipped` — número de entidades que no pudieron guardarse
- `errors` — una entrada por cada fallo de guardado, con el formato `"DataclassName: statusText"`

```4d
var $result:=$def.invalidateVectors()

If ($result.skipped > 0)
    var $e : Text
    For each ($e; $result.errors)
       // $e
    End for each
End if
// → { updated: 42; skipped: 0; errors: [] }
```

### toObject()

**toObject**() : Object

Devuelve un objeto simple adecuado para la persistencia en JSON. La frase se aplana a su texto de plantilla.

| Argumento | Tipo   | Descripción                                                                                                                |
| --------- | ------ | -------------------------------------------------------------------------------------------------------------------------- |
| Resultado | Object | `{version, dataclassName, vectorName, modelAlias, phrase, autoInvalidate}` donde `phrase` es la cadena de la plantilla.    |

```4d
$def.toObject()
// → { version: 0; dataclassName: "Students"; vectorName: "student_vector_1";
//     modelAlias: "text-embedding-3-small"; phrase: "Student {firstName} {lastName}";
//     autoInvalidate: true }
```

## Invalidación automática

`autoInvalidate` controla si la invalidación automática al guardar está activada para esta definición.

- `True` (por defecto): cuando cambian atributos relevantes al guardar una entidad, los vectores se invalidan automáticamente.
- `False`: se omite la invalidación automática al guardar para esta definición.

Este parámetro no afecta a la invalidación manual mediante `invalidateVectors()`.

## Convención del dirty flag

El pipeline de [Process](Process.md) volverá a calcular una entidad siempre que el vector de destino sea `Null`, o cuando exista en la dataclass un campo hermano `<vectorName>_dirty` cuyo valor sea `True`.

Declarar el dirty flag es opcional: cuando no existe, solo el caso de vector nulo desencadena el recálculo. Cuando existe, se borra automáticamente al guardar correctamente.

## Ver también

- [Settings](Settings.md)
- [Process](Process.md)
- [Phrase](Phrase.md)
