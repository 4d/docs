---
id: scheduler
title: Scheduler
---

# Scheduler

La clase `Scheduler` es el punto de entrada público del servicio de **recálculo automático de embeddings**. Mantiene una tarea en segundo plano que ejecuta el pipeline de embeddings (ver [Process](Process.md)) a un intervalo configurado o a una hora diaria fija, garantiza que **como máximo un** lote de recálculo se ejecute a la vez y expone el estado en tiempo de ejecución para las interfaces de administración y monitorización.

Es un **singleton**, al que se accede mediante `cs.EmbeddingStudio.Scheduler.me`.

El planificador ejecuta dos workers con nombre:

| Worker | Función |
|--------|---------|
| `EmbeddingStudioScheduler` | Bucle en segundo plano que vuelve a leer la configuración en cada ciclo, calcula la siguiente ejecución y se dispara cuando corresponde. |
| `EmbeddingStudio` | Worker de ejecución que ejecuta un lote de recálculo (compartido con la interfaz de Studio, por lo que las ejecuciones programadas y manuales se serializan). |

## Configuración {#configuration}

La configuración se encuentra bajo la clave `scheduler` de `Settings/embeddings.json`:

```json
{
  "scheduler": {
    "mode": "interval",
    "intervalHours": 3,
    "startFrom": "reference",
    "startReference": "2026-09-02T14:00:00",
    "dailyTime": "00:00"
  }
}
```

| Clave           | Tipo    | Valores / rango                    | Descripción                                                                 |
|-----------------|---------|------------------------------------|-----------------------------------------------------------------------------|
| `mode`          | Text    | `"never"` \| `"interval"` \| `"daily"` | Modo de planificación. Ausente/desconocido ⇒ `never` (sin ejecución automática). |
| `intervalHours` | Integer | `1`..`24`                          | Solo modo interval. Fuera de rango ⇒ valor por defecto `3`.                 |
| `startFrom`     | Text    | `"reference"` \| `"lastExecution"` | Solo modo interval. Ancla del intervalo (ver más abajo). Cualquier valor distinto de `"lastExecution"` — incluido el antiguo `"now"` — se normaliza a `reference`. Por defecto `reference`. |
| `startReference`| Text    | `"YYYY-MM-DDThh:mm:ss"`            | Modo interval con `startFrom = "reference"`. Instante fijo a partir del cual se cuenta el intervalo. Ausente ⇒ el momento en que se armó el planificador y, después, el instante actual. |
| `dailyTime`     | Text    | `"HH:MM"`                          | Solo modo daily. Hora del día para el recálculo. Por defecto `"00:00"`.     |

**Anclaje del intervalo (`startFrom`)**

- `reference` — **tasa fija**: el intervalo se ancla en el instante fijo `startReference`, de modo que las franjas no se desplazan sea cual sea la duración de una ejecución. Las franjas se avanzan de `intervalHours` en `intervalHours` hasta la primera estrictamente posterior al momento actual. Cuando `startReference` está ausente (una configuración nueva o antigua), el ancla recurre al momento en que se armó el planificador (`start()`) y, después, al instante actual.
- `lastExecution` — **retardo fijo**: el intervalo se ancla en el último recálculo completado. Si el tiempo transcurrido desde la última ejecución ya supera el intervalo (por ejemplo, tras un reinicio), la ejecución se lanza inmediatamente. Si no hay ninguna ejecución previa, se ejecuta inmediatamente.

La configuración efectiva se lee del archivo en **cada ciclo del bucle**, por lo que los cambios se aplican sin reiniciar el planificador.

## Iniciar el planificador {#starting-the-scheduler}

Configurar un `mode` **no es suficiente**: no se ejecuta nada hasta que se inicia el planificador. Hay dos maneras de hacerlo, y cuál se aplica depende de una única opción de su base de datos host.

### 1. Automático — dejar que la base de datos host lo inicie

En la base de datos host, abra **Propiedades > Seguridad** y marque **"Ejecutar el método 'On Host Database Event' de los componentes"** (está *desmarcada* por defecto, por razones de seguridad).

Con esta opción activada, 4D Embedding Studio inicia el planificador por sí mismo cuando se abre la base de datos host y lo detiene cuando se cierra. No hay que escribir nada más.

Utilice [`autoStart()`](#autostart) para comprobar si la opción está activada:

```4d
If (Not(cs.EmbeddingStudio.Scheduler.me.autoStart()))
	// the option is off — I must start the scheduler myself
	cs.EmbeddingStudio.Scheduler.me.start()
End if
```

### 2. Manual — iniciarlo desde su propio código

Si prefiere dejar la opción desactivada, el planificador nunca se inicia por sí solo. Llame a [`start()`](#start) desde donde le convenga — normalmente el método base host `On Startup` u `On Server Startup` — y a [`stop()`](#stop) cuando se cierre la base de datos (`On Exit` / `On Server Shutdown`):

```4d
// Host "On Server Startup"
cs.EmbeddingStudio.Scheduler.me.start()

// Host "On Server Shutdown"
cs.EmbeddingStudio.Scheduler.me.stop()
```

> En cliente/servidor, arme el planificador desde `On Server Startup`, no desde `On Startup`:
> `On Startup` se ejecuta en cada cliente remoto, y el estado del planificador es por máquina — cada
> cliente armaría su propio bucle y ejecutaría sus propios lotes. Si llama a [`start()`](#start)
> desde `On Startup` (configuraciones monopuesto), protéjalo con
> `If (Application type#4D Remote mode)`.

`start()` es idempotente, por lo que llamarlo desde varios lugares es inofensivo.

### Comprobar que realmente se ejecuta

[`isStarted()`](#isstarted) indica si el bucle en segundo plano está activo en este momento — la respuesta a "¿mi planificación está siendo realmente vigilada?":

```4d
var $s:=cs.EmbeddingStudio.Scheduler.me.status()
If ($s.enabled && Not($s.started))
	ALERT("A schedule is configured but the scheduler is not started.")
End if
```

## Funciones

### start()

**start**() : Boolean

Arma el planificador e inicia el worker del bucle en segundo plano si no se está ejecutando ya. Idempotente — volver a llamarla cuando ya está armado simplemente refresca el ancla "iniciar desde ahora".

| Resultado | Tipo    | Descripción        |
|-----------|---------|--------------------|
| result    | Boolean | Siempre `True`.    |

```4d
cs.EmbeddingStudio.Scheduler.me.start()
```

### stop()

**stop**()

Desarma el planificador y detiene el worker del bucle en segundo plano. Un lote de recálculo en curso **no** se interrumpe — termina con normalidad (utilice [`cancel()`](#cancel) para solicitar una parada anticipada).

```4d
cs.EmbeddingStudio.Scheduler.me.stop()
```

### cancel()

**cancel**()

Solicita una cancelación **cooperativa** del lote en ejecución. El lote en curso nunca se termina a la fuerza; se detiene de forma ordenada entre dos fragmentos (chunks). No tiene efecto si no hay ningún lote en ejecución.

```4d
cs.EmbeddingStudio.Scheduler.me.cancel()
```

### force()

**force**() : Object

Fuerza un recálculo **ahora**, independientemente de la planificación. Respeta la regla de un único lote: si ya hay un lote en ejecución, el disparo forzado se omite (y se registra). No bloqueante — la ejecución tiene lugar en el worker de ejecución.

| Resultado | Tipo   | Descripción                                  |
|-----------|--------|----------------------------------------------|
| result    | Object | El objeto [status](#status) actual.          |

```4d
var $status:=cs.EmbeddingStudio.Scheduler.me.force()
```

### status()

**status**() : Object

Devuelve el estado actual del planificador, sin ningún parámetro de entrada — adecuado para las pantallas de administración y monitorización.

| Resultado | Tipo   | Descripción                              |
|-----------|--------|------------------------------------------|
| result    | Object | Ver [Objeto status](#status-object).     |

```4d
var $s:=cs.EmbeddingStudio.Scheduler.me.status()
If ($s.running)
	ALERT("A recalculation is running since "+$s.batchStart)
End if
```

#### Objeto status {#status-object}

| Clave           | Tipo          | Descripción                                                                     |
|-----------------|---------------|---------------------------------------------------------------------------------|
| `enabled`       | Boolean       | `False` cuando `mode = "never"`.                                              |
| `mode`          | Text          | Modo efectivo (`never` \| `interval` \| `daily`).                             |
| `armed`         | Boolean       | `True` cuando el bucle en segundo plano está armado (tras `start()`, hasta `stop()`). |
| `running`       | Boolean       | `True` mientras un lote de recálculo está en curso.                             |
| `batchStart`    | Text \| Null  | Marca de tiempo ISO del inicio del lote en ejecución (`Null` cuando está inactivo). |
| `lastExecution` | Text \| Null  | Marca de tiempo ISO de la última ejecución completada (`Null` si todavía no hay ninguna). Se restaura a partir del historial persistido tras un reinicio, por lo que sobrevive a la pérdida del estado en memoria. |
| `lastRunBeforeRestart` | Boolean | `True` cuando `lastExecution` se recuperó del historial tras un reinicio en lugar de haber sido producida por una ejecución de la sesión actual. |
| `nextRun`       | Text \| Null  | Marca de tiempo ISO de la siguiente ejecución programada (`Null` en modo `never`). |
| `lastResult`    | Text \| Null  | Resultado del último disparo: `started` \| `skipped` \| `completed` \| `failed`. |
| `error`         | Text \| Null  | Resumen del error cuando la última ejecución falló (seguro para mostrar en administración), o `Null` en caso contrario. |
| `started`       | Boolean       | `True` cuando el bucle en segundo plano está realmente activo (ver [`isStarted()`](#isstarted)). |
| `autoStart`     | Boolean       | `True` cuando la base de datos host inicia el planificador por sí misma (ver [`autoStart()`](#autostart)). |

### isStarted()

**isStarted**() : Boolean

Indica si el planificador **se está ejecutando efectivamente**, es decir, si su bucle en segundo plano está activo en este preciso momento. A diferencia del indicador `armed` del [objeto status](#status-object), refleja la realidad: si el bucle nunca se inició, o fue terminado, el resultado es `False`.

| Resultado | Tipo    | Descripción                                    |
|-----------|---------|------------------------------------------------|
| result    | Boolean | `True` cuando el bucle en segundo plano está activo. |

```4d
If (Not(cs.EmbeddingStudio.Scheduler.me.isStarted()))
	cs.EmbeddingStudio.Scheduler.me.start()
End if
```

### autoStart()

**autoStart**() : Boolean

Indica si la base de datos host autoriza a 4D Embedding Studio a iniciarse por sí mismo, es decir, si la opción **"Ejecutar el método 'On Host Database Event' de los componentes"** está marcada en **Propiedades > Seguridad** del host (ver [Iniciar el planificador](#starting-the-scheduler)).

- `True` — el planificador se inicia con la base de datos host y se detiene con ella. No tiene nada que llamar.
- `False` — nada se inicia automáticamente: su código debe llamar a [`start()`](#start) y [`stop()`](#stop).

La respuesta se lee de las propiedades de estructura del host. Cuando no se pueden leer, el resultado es `False` — la respuesta segura, ya que iniciar un planificador ya iniciado es inofensivo.

| Resultado | Tipo    | Descripción                                                       |
|-----------|---------|-------------------------------------------------------------------|
| result    | Boolean | `True` cuando el host inicia el planificador por sí mismo.        |

```4d
var $auto:=cs.EmbeddingStudio.Scheduler.me.autoStart()
```

### config()

**config**() : Object

Devuelve la configuración efectiva del planificador con los valores por defecto aplicados (tal como se resuelve a partir de `embeddings.json`).

| Resultado | Tipo   | Descripción                                                        |
|-----------|--------|--------------------------------------------------------------------|
| result    | Object | `{mode; intervalHours; startFrom; startReference; dailyTime}` (ver [Configuración](#configuration)). |

```4d
var $cfg:=cs.EmbeddingStudio.Scheduler.me.config()
```

### saveConfig()

**saveConfig**( *cfg* : Object ) : Object

Valida, normaliza y **persiste** una configuración del planificador en la clave `scheduler` de `embeddings.json`, y luego devuelve el valor normalizado. Es el equivalente programático de la ventana de configuración del planificador: permite cambiar la planificación enteramente por código, sin la interfaz gráfica. Solo se escribe la clave `scheduler` — las demás claves del archivo de configuración se conservan.

La configuración se escribe **en el servidor**: en una configuración 4D Server / 4D remoto, el archivo siempre se edita en la máquina servidor, por lo que un cliente remoto puede llamar a este método con total seguridad. Como el bucle vuelve a leer la configuración en cada ciclo, la nueva planificación se aplica sin reiniciar el planificador.

| Parámetro | Tipo   | Descripción                                                                 |
|-----------|--------|-----------------------------------------------------------------------------|
| cfg       | Object | Configuración en bruto `{mode; intervalHours; startFrom; startReference; dailyTime}` (ver [Configuración](#configuration)). Los valores ausentes o fuera de rango se sustituyen por los valores por defecto. |

| Resultado | Tipo   | Descripción                                                        |
|-----------|--------|--------------------------------------------------------------------|
| result    | Object | La configuración normalizada que se persistió.                     |

```4d
// Switch to a 6-hour interval counting from the last execution
cs.EmbeddingStudio.Scheduler.me.saveConfig({mode: "interval"; intervalHours: 6; startFrom: "lastExecution"})

// Switch to a daily run at 02:30
cs.EmbeddingStudio.Scheduler.me.saveConfig({mode: "daily"; dailyTime: "02:30"})

// Disable the automatic schedule
cs.EmbeddingStudio.Scheduler.me.saveConfig({mode: "never"})
```

### nextRun()

**nextRun**() : Object

Calcula la siguiente ejecución programada a partir de la configuración y el estado actuales.

| Resultado | Tipo           | Descripción                                                                          |
|-----------|----------------|--------------------------------------------------------------------------------------|
| result    | Object \| Null | `{date : Date; time : Time; timestamp : Text; immediate : Boolean}`, o `Null` en modo `never`. |

```4d
var $next:=cs.EmbeddingStudio.Scheduler.me.nextRun()
```

### reload()

**reload**() : Object

Función de conveniencia sin efecto: la configuración se vuelve a leer automáticamente en cada ciclo del bucle, por lo que simplemente devuelve el [status](#status) actual. Se proporciona para los llamadores que desean una llamada explícita del tipo "la configuración ha cambiado, dame el estado actualizado".

| Resultado | Tipo   | Descripción                          |
|-----------|--------|--------------------------------------|
| result    | Object | El objeto [status](#status) actual.  |

## Concurrencia y registro

- **Lote único** — en todo momento, como máximo un lote de recálculo está en ejecución. Un disparo (programado o forzado) que se produce mientras un lote está en ejecución se **omite**, no se pone en cola.
- **Trazabilidad de las omisiones** — los disparos omitidos se registran con su marca de tiempo en el historial de ejecución (`Logs/embeddingHistory.json`).
- **Cancelación cooperativa** — `cancel()` detiene un lote en ejecución de forma ordenada entre fragmentos (chunks); nunca se termina a la fuerza.
- **Historial** — cada ejecución registra las marcas de tiempo de inicio/fin, el estado, el uso de tokens y la fecha de la siguiente ejecución calculada en `Logs/embeddingHistory.json` (ver [ProcessResult](ProcessResult.md) para los detalles de cada ejecución).

### Archivo de historial de ejecución

`Logs/embeddingHistory.json` lo escribe el propio pipeline (en cada ejecución completa de `process()`, programada o manual), protegido por un semáforo para que los procesos concurrentes nunca entrelacen sus escrituras. Contiene la ejecución **actual** en el nivel superior, la anterior bajo `previous` y el mismo par por definición bajo `definitions`.

```json
{
  "startTime": "2026-09-01T14:03:00",
  "endTime": "2026-09-01T14:03:00",
  "status": "completed",
  "trigger": "completed",
  "error": null,
  "nextComputeDate": "2026-09-02T14:03:00",
  "promptTokens": 0,
  "totalTokens": 0,
  "cumulativePromptTokens": 37802,
  "cumulativeTotalTokens": 37802,
  "previous": { "startTime": "…", "endTime": "…", "status": "completed", "error": null,
                "nextComputeDate": "…", "promptTokens": 12764, "totalTokens": 12764,
                "cumulativePromptTokens": 37802, "cumulativeTotalTokens": 37802 },
  "skipped": ["2026-09-01T12:00:00"],
  "definitions": {
    "Students.student_vector_1": {
      "startTime": "…", "endTime": "…", "status": "completed", "error": null,
      "promptTokens": 1054, "totalTokens": 1054,
      "cumulativePromptTokens": 4210, "cumulativeTotalTokens": 4210,
      "previous": { "…": "…" }
    }
  }
}
```

| Clave                    | Tipo          | Descripción                                                                                   |
|--------------------------|---------------|-----------------------------------------------------------------------------------------------|
| `startTime` / `endTime`  | Text \| Null  | Marcas de tiempo ISO de la ejecución, en la base local del planificador. `endTime` es `null` mientras una ejecución está en curso. |
| `status`                 | Text          | `running` \| `completed` \| `failed`.                                                          |
| `trigger`                | Text          | Último evento que tocó el archivo: `started` \| `skipped` \| `completed` \| `failed`.          |
| `error`                  | Text \| Null  | Resumen de los errores de la ejecución, o `null`. Nunca contiene una clave de API.            |
| `nextComputeDate`        | Text \| Null  | Siguiente ejecución programada calculada al final de la ejecución (la opción `nextComputeDate` de [Process](Process.md)). |
| `promptTokens` / `totalTokens` | Integer | Uso de esta ejecución únicamente.                                                             |
| `cumulativePromptTokens` / `cumulativeTotalTokens` | Integer | Totales acumulados de todas las ejecuciones registradas.                       |
| `previous`               | Object        | Instantánea de la ejecución anterior — las mismas claves, sin `trigger`, `skipped` ni `definitions`. Solo se conserva una generación. |
| `skipped`                | Collection    | Marcas de tiempo ISO de los disparos omitidos porque ya había un lote en ejecución. Limitado a los **últimos 50**. |
| `definitions`            | Object        | Una entrada por definición, con la clave `"<dataclassName>.<vectorName>"`, cada una con sus propios `startTime`, `endTime`, `status` (`completed` \| `failed` \| `skipped`), `error`, contadores de tokens y `previous`. |

[`status()`](#status) vuelve a leer `startTime`, `endTime`, `status`, `trigger`, `error` y `nextComputeDate` de este archivo, que es lo que permite que `lastExecution` sobreviva a un reinicio del servidor.

## Ciclo de vida

| Propiedad del host | Qué ocurre | Qué debe hacer |
|--------------------|------------|----------------|
| **"Ejecutar el método 'On Host Database Event' de los componentes"** marcada | El planificador se inicia cuando se abre la base de datos host y se detiene cuando se cierra. | Nada. |
| Opción desmarcada (por defecto) | El planificador nunca se inicia por sí mismo. | Llamar a [`start()`](#start) al arrancar y a [`stop()`](#stop) al cerrar. |

Pregunte a [`autoStart()`](#autostart) en qué caso se encuentra, y a [`isStarted()`](#isstarted) si el bucle está activo en ese momento. Detener el planificador nunca interrumpe un lote en curso — termina con normalidad.

## Ejemplo

```4d
// --- Start at server startup, unless the host does it for us ---
If (Not(cs.EmbeddingStudio.Scheduler.me.autoStart()))
	cs.EmbeddingStudio.Scheduler.me.start()
End if

// --- Admin panel: force a recalculation and read status ---
var $status:=cs.EmbeddingStudio.Scheduler.me.force()

// --- Monitoring: display last / next run and current state ---
$status:=cs.EmbeddingStudio.Scheduler.me.status()
var $info:="Mode: "+$status.mode\
	+" — Last: "+String($status.lastExecution)\
	+" — Next: "+String($status.nextRun)\
	+" — "+($status.running ? "running" : String($status.lastResult))

// --- Cancel a long-running batch ---
cs.EmbeddingStudio.Scheduler.me.cancel()

// --- Disable automatic runs ---
cs.EmbeddingStudio.Scheduler.me.stop()
```
