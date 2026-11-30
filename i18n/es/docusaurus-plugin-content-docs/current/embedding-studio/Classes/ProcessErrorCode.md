---
id: processerrorcode
title: ProcessErrorCode
---

# ProcessErrorCode

Un `singleton` que expone los códigos de error estables y legibles por máquina transportados por [ProcessError](ProcessError.md) `.code`, además de una búsqueda `meta()` que asocia cada código con su `severity` y su indicador `retryable` por defecto. Compare con estas constantes en lugar de analizar los mensajes de texto.

Acceda a la instancia compartida mediante `.me`:

```4d
var $codes:=cs.EmbeddingStudio.ProcessErrorCode.me
If ($error.code=$codes.SAVE_FAILED)
	// …
End if
```

## Códigos {#codes}

| Constante               | Valor | Severidad por defecto | Reintentable | Se genera cuando…                                                                      |
| ----------------------- | ----- | --------------------- | ------------ | -------------------------------------------------------------------------------------- |
| `NULL_INPUT`            | 100   | error                 | No           | Una entidad, selección o definición requerida era `Null`.                              |
| `INVALID_DEFINITION`    | 101   | error                 | No           | Un valor no es una instancia utilizable de [Definition](Definition.md).                |
| `VALIDATION_FAILED`     | 102   | error                 | No           | `Definition.validate()` informó de un problema.                                        |
| `MODEL_UNAVAILABLE`     | 200   | fatal                 | Sí           | Un error crítico de la API dejó el modelo inutilizable durante el resto de la ejecución. |
| `MODEL_SKIPPED`         | 201   | error                 | Sí           | Se omitió una definición porque su modelo ya había fallado de forma crítica.           |
| `EMBED_FAILED`          | 202   | error                 | Sí           | Falló una llamada de embedding no crítica (una sola entidad o fragmento).              |
| `VECTOR_COUNT_MISMATCH` | 300   | error                 | No           | El proveedor devolvió un número de vectores distinto del solicitado.                   |
| `SAVE_FAILED`           | 400   | error                 | Sí           | `entity.save()` falló (validación, bloqueo, …).                                        |

Los códigos se agrupan por centenas: `1xx` entrada/configuración, `2xx` modelo/API, `3xx` integridad de los datos, `4xx` persistencia. Los códigos desconocidos se resuelven como `{severity: "error"; retryable: False; label: "UNKNOWN"}`.

## Funciones

### meta()

**meta**( $code : Integer ) : Object

Devuelve el `severity` y el indicador `retryable` asociados a un código, es decir, los mismos valores transportados por un [ProcessError](ProcessError.md) con ese `code`.

| Argumento | Tipo    | Descripción                                             |
| --------- | ------- | ------------------------------------------------------- |
| `$code`   | Integer | Una de las constantes de código anteriores.             |
| Resultado | Object  | `{severity : Text; retryable : Boolean; label : Text}`. |

```4d
var $m:=cs.EmbeddingStudio.ProcessErrorCode.me.meta(cs.EmbeddingStudio.ProcessErrorCode.me.MODEL_UNAVAILABLE)
// $m = {severity: "fatal"; retryable: True; label: "MODEL_UNAVAILABLE"}
```

## Ver también

- [ProcessError](ProcessError.md) — transporta un `.code` de esta lista.
- [ProcessResult](ProcessResult.md) — `errorsByCode()` filtra los errores por código.
