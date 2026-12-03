---
id: phrase
title: Phrase
---

# Phrase

La clase `Phrase` es un motor de plantillas ligero: una plantilla con marcadores `{variable}` se compila una sola vez y luego se renderiza de forma eficiente con distintos objetos de datos.

## Propiedades

| Nombre de la propiedad | Tipo       | Descripción                                                                                                                       |
| ---------------------- | ---------- | --------------------------------------------------------------------------------------------------------------------------------- |
| `template`             | Text       | Calculada — devuelve la cadena de plantilla original.                                                                             |
| `keys`                 | Collection | Calculada — devuelve los nombres de variables encontrados en la plantilla, con las claves en notación de puntos unidas de nuevo en cadenas. |

## Class constructor

Compila una plantilla. La compilación recorre la plantilla una sola vez y extrae las partes estáticas y las rutas de las variables.

| Nombre del argumento | Tipo | Descripción                                                     |
| -------------------- | ---- | --------------------------------------------------------------- |
| *template*           | Text | Cadena de plantilla con marcadores `{variable}`.                |

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("Hello {firstName}, you study at {schoolName}.")
$tpl.keys // → ["firstName"; "schoolName"]
```

## Funciones

### render()

**render**(*data* : Object) : Text

Renderiza la plantilla compilada reemplazando las variables por los valores de *data*. Las claves ausentes producen una cadena vacía.

| Parámetro  | Tipo   | Descripción                                                                                         |
| ---------- | ------ | --------------------------------------------------------------------------------------------------- |
| *data*     | Object | Un objeto simple o una 4D.Entity cuyos campos proporcionan los valores de las variables.            |
| Resultado  | Text   | El texto renderizado.                                                                               |

```4d
var $text:=$tpl.render({firstName: "Alice"; school: {name: "MIT"}})
// → "Hello Alice, you study at MIT."

// Works directly on entities
$text:=$tpl.render(ds.Students.first())
```

### validate()

**validate**(*dataclass* : 4D.DataClass ; *options* : Object) : Object

Valida que todas las claves de la frase puedan resolverse con la dataclass indicada. Recorre las rutas en notación de puntos a través de relaciones N:1 / 1:1.

| Parámetro   | Tipo         | Descripción                                                                                                              |
| ----------- | ------------ | ------------------------------------------------------------------------------------------------------------------------ |
| *dataclass* | 4D.DataClass | La dataclass con la que se valida.                                                                                       |
| *options*   | Object       | Indicadores de validación opcionales (ver abajo). Todos valen `False` por defecto — solo atributos de tipo storage.      |
| Resultado   | Object       | `{success: Boolean, errors: Collection of {key, message}}`.                                                              |

#### Opciones {#options}

| Campo             | Tipo    | Por defecto | Descripción                                                          |
| ----------------- | ------- | ----------- | -------------------------------------------------------------------- |
| `allowRelations`  | Boolean | `False`     | Permite rutas en notación de puntos a través de relaciones N:1 / 1:1. |
| `allowCalculated` | Boolean | `False`     | Permite atributos calculados.                                        |
| `allowAlias`      | Boolean | `False`     | Permite atributos alias.                                             |

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("{firstName} at {school.name}")

// Storage-only validation — fails because {school.name} uses a relation
var $v:=$tpl.validate(ds.Students)
// $v.success → False
// $v.errors → [{key: "school.name"; message: "..."}]

// Allow relations
$v:=$tpl.validate(ds.Students; {allowRelations: True})
// $v.success → True
```

#### Formas rechazadas {#rejected-shapes}

Independientemente de las opciones:

- Atributos que no existen en la dataclass.
- Atributos cuyo class ID es `4D.Vector`.
- Relaciones 1:N (`relatedEntities`) como clave final.
- Segmentos intermedios que no son relaciones (cuando se usa la notación de puntos).

### attributes()

**attributes**(*dataclass* : 4D.DataClass) : Collection

Resuelve cada clave de la frase con *dataclass* y devuelve una Collection ordenada de objetos descriptores de atributos ORDA, uno por cada clave y en el mismo orden que `.keys`. Para las rutas en notación de puntos, recorre las relaciones N:1 hasta llegar al atributo final. Añade `Null` para cualquier clave cuya ruta no pueda resolverse (atributo desconocido o segmento intermedio que no es una relación).

| Parámetro   | Tipo         | Descripción                                                                  |
| ----------- | ------------ | ---------------------------------------------------------------------------- |
| *dataclass* | 4D.DataClass | La dataclass con la que se resuelven los atributos.                          |
| Resultado   | Collection   | Collection ordenada de objetos de atributos ORDA (o `Null`).                 |

Cada entrada resuelta es un descriptor de atributo ORDA con `.name`, `.kind` y más — ver [DataClass.attributeName](https://developer.4d.com/docs/API/DataClassClass#attributename).

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("{firstName} graduated from {school.name}")
var $attrs:=$tpl.attributes(ds.Students)
// $attrs[0].name → "firstName"   $attrs[0].type → "string"
// $attrs[1].name → "name"        $attrs[1].type → "string"   (from School dataclass)
// $attrs[1] is Null if school.name could not be resolved
```

## Ver también

- [Definition](Definition.md) — contiene una `Phrase`.
- [StudioEmbedder.render()](StudioEmbedder.md#render) — renderiza una frase para una entidad, sin persistir.
