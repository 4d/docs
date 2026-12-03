---
id: processresult
title: ProcessResult
---

# ProcessResult

La clase `ProcessResult` es el valor devuelto por cada punto de entrada por lotes de [Process](Process.md) (`process`, `processEntity`, `processEntitySelection`). Acumula estadísticas, desgloses por error y la duración real (wall-clock).

El orquestador nunca lanza excepciones desde su API pública por lotes: los fallos se registran aquí y el trabajo continúa. El llamador decide qué hacer con ellos.

## Propiedades

| Nombre de la propiedad | Tipo       | Descripción                                                                                                                                                                         |
| ---------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `definitionsProcessed` | Integer    | Número de entradas de [Definition](Definition.md) procesadas.                                                                                                                       |
| `entitiesConsidered`   | Integer    | Número de entidades que pasaron el filtro "necesita recálculo".                                                                                                                     |
| `entitiesUpdated`      | Integer    | Número de entidades cuyo vector se escribió y guardó correctamente.                                                                                                                 |
| `entitiesSkipped`      | Integer    | Número de entidades que no pudieron procesarse: errores individuales de embedding o de guardado, o fallos de la API en un chunk completo (esas entidades se dejan sin cambios para la siguiente ejecución). |
| `apiCalls`             | Integer    | Número de llamadas a la API de embeddings realizadas.                                                                                                                               |
| `promptTokens`         | Integer    | Total de tokens de prompt consumidos en todas las llamadas a la API de esta ejecución.                                                                                              |
| `totalTokens`          | Integer    | Total de tokens consumidos en todas las llamadas a la API de esta ejecución.                                                                                                        |
| `duration`             | Integer    | Duración total del trabajo en milisegundos.                                                                                                                                         |
| `errors`               | Collection | Lista de entradas de [ProcessError](ProcessError.md) registradas durante la ejecución.                                                                                              |

### Propiedades calculadas

| Propiedad  | Tipo    | Descripción                                                                                                  |
| ---------- | ------- | ------------------------------------------------------------------------------------------------------------ |
| `success`  | Boolean | `True` cuando no se registró ninguna entrada `"error"` ni `"fatal"`. Las entradas `"warning"` no hacen fallar la ejecución. |
| `hasFatal` | Boolean | `True` cuando se registró al menos una entrada `"fatal"` (p. ej., un modelo dejó de estar disponible).      |

### Entradas de error

Cada elemento de `errors` es un [ProcessError](ProcessError.md) con `scope`, `severity`, `code`, `ref`, `message` y `retryable`. Consulte [ProcessError](ProcessError.md) para el significado de los campos y [ProcessErrorCode](ProcessErrorCode.md) para el catálogo de `code`.

## Funciones

### errorsByScope()

**errorsByScope**( $scope : Text ) : Collection

Errores filtrados por `scope` (`"pipeline"`, `"definition"`, `"chunk"`, `"entity"`).

### errorsByCode()

**errorsByCode**( $code : Integer ) : Collection

Errores filtrados por código legible por máquina; vea [ProcessErrorCode](ProcessErrorCode.md).

### retryableErrors()

**retryableErrors**() : Collection

Errores marcados como `retryable`: volver a ejecutar la operación podría tener éxito.

### toObject()

**toObject**() : Object

Devuelve un objeto simple adecuado para el registro (logging) o la serialización JSON.

| Argumento | Tipo   | Descripción                                                  |
| --------- | ------ | ------------------------------------------------------------ |
| Resultado | Object | Una instantánea del informe compatible con JSON.             |

```4d
var $r:=$p.process()
LOG EVENT(Into 4D log file; JSON Stringify($r.toObject()))
```

## Ejemplo

```4d
var $r:=$p.processEntitySelection(ds.Students.all(); $def)

If ($r.success)
	ALERT("Updated "+String($r.entitiesUpdated)+" students in "+String($r.duration)+" ms")
Else
	var $err : Object
	For each ($err; $r.errors)
		ALERT("[" + $err.scope + "] " + String($err.ref) + " — " + $err.message)
	End for each
End if
```

## Ver también

- [Process](Process.md)
- [ProcessError](ProcessError.md): la forma tipada de cada entrada de `errors`.
- [ProcessErrorCode](ProcessErrorCode.md): el catálogo de `code`.
