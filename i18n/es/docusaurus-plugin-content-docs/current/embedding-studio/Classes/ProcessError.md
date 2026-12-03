---
id: processerror
title: ProcessError
---

# ProcessError

Un `ProcessError` es una entrada estructurada y tipada de la colección `errors` de un [ProcessResult](ProcessResult.md). Sus campos tipados permiten a quien llama reaccionar de forma programática a un modo de fallo concreto (reintentar fallos transitorios, abortar ante una caída fatal del modelo, contar los fallos de guardado) sin analizar las cadenas de los mensajes.

Se leen estas instancias desde [ProcessResult](ProcessResult.md)`.errors`, directamente o mediante sus funciones de consulta (`errorsByCode`, `errorsByScope`, `retryableErrors`).

## Propiedades

| Nombre de la propiedad | Tipo    | Descripción                                                                                                                                       |
| ---------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `scope`                | Text    | Origen del error: `"pipeline"`, `"definition"`, `"chunk"` o `"entity"`.                                                                           |
| `severity`             | Text    | `"warning"`, `"error"` o `"fatal"`. Determinada por `code` (ver [ProcessErrorCode](ProcessErrorCode.md)).                                          |
| `code`                 | Integer | Código de error legible por máquina: compárelo con las constantes de [ProcessErrorCode](ProcessErrorCode.md).                                     |
| `ref`                  | Variant | Referencia que depende del alcance: `"Dataclass.vector"`, una clave primaria de entidad, un alias de modelo o `Null`.                             |
| `message`              | Text    | Mensaje localizado, legible por una persona.                                                                                                      |
| `retryable`            | Boolean | `True` cuando volver a ejecutar la operación podría tener éxito. Determinado por `code`.                                                          |

### Valores de scope {#scope-values}

| Alcance        | Significado                                                                                                                  |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `"pipeline"`   | Fallo de nivel superior que afecta a toda la ejecución (selección nula, un modelo dejó de estar disponible).                  |
| `"definition"` | Una [Definition](Definition.md) no superó la validación o se omitió.                                                          |
| `"chunk"`      | Un lote completo (chunk) de entidades falló en una única llamada a la API.                                                    |
| `"entity"`     | Una sola entidad no se pudo vectorizar (embed) o guardar.                                                                     |

### Valores de severity {#severity-values}

| Severity    | Significado                                                                                                                  |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `"warning"` | No bloqueante: **no** hace que [ProcessResult](ProcessResult.md)`.success` sea false.                                         |
| `"error"`   | Fallo recuperable limitado a una entidad, un chunk o una definition. Hace que `success` sea false.                            |
| `"fatal"`   | Bloquea el resto de la ejecución (p. ej., el modelo no está disponible). También se refleja en `hasFatal`.                    |

## Propiedades calculadas

| Propiedad | Tipo    | Descripción                          |
| --------- | ------- | ------------------------------------ |
| `isFatal` | Boolean | `True` cuando `severity = "fatal"`.  |

## Funciones

### toObject()

**toObject**() : Object

Devuelve un objeto simple (`{scope, severity, code, ref, message, retryable}`) adecuado para el registro o la serialización JSON.

| Parámetro  | Tipo   | Descripción                                          |
| ---------- | ------ | ---------------------------------------------------- |
| Resultado  | Object | Una instantánea del error compatible con JSON.       |

## Ejemplo

Reaccione a los fallos según su tipo en lugar de según el texto del mensaje:

```4d
var $r:=$p.process()

If (Not($r.success))

	If ($r.hasFatal)
		ALERT("A model became unavailable — aborting until it recovers.")
	End if

	var $codes:=cs.EmbeddingStudio.ProcessErrorCode.me
	var $saveFailures:=$r.errorsByCode($codes.SAVE_FAILED)
	If ($saveFailures.length>0)
		ALERT(String($saveFailures.length)+" entities failed to save.")
	End if

	// Collect entity keys worth retrying later
	var $retry:=$r.retryableErrors().query("scope = :1"; "entity").extract("ref")

End if
```

## Ver también

- [ProcessErrorCode](ProcessErrorCode.md): el catálogo de valores de `code` con su severity y su carácter reintentable.
- [ProcessResult](ProcessResult.md): contiene la colección `errors` y las funciones de consulta (`errorsByCode`, `errorsByScope`, `retryableErrors`).
- [Process](Process.md): genera estos errores.
