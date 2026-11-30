---
id: ratelimit
title: Limitación de velocidad
---

# Limitación de velocidad

El pipeline de embedding incluye una gestión integrada de los límites de velocidad. Cuando el proveedor de la API devuelve cabeceras de límite de velocidad (como hace OpenAI), el sistema regula automáticamente las solicitudes y adapta el tamaño de los lotes para mantenerse dentro del presupuesto. Los proveedores que no devuelven cabeceras de límite de velocidad (por ejemplo, Ollama) no se ven afectados: el pipeline se ejecuta a plena velocidad.

## Principios de funcionamiento

Cada llamada a [`Embedder.embed()`](Classes/Embedder.md) o [`Embedder.embedBatch()`](Classes/Embedder.md) devuelve un [`EmbedderResult`](Classes/EmbedderResult.md) que contiene el estado del límite de velocidad junto con los vectores de embedding. El pipeline utiliza estos datos en un bucle de tres pasos:

1. **Regulación previa al envío** — antes de enviar un lote, el pipeline comprueba si el presupuesto de tokens restante es suficiente. Si no lo es, espera a que transcurra la ventana de restablecimiento antes de continuar.
2. **Ajuste adaptativo del tamaño del lote** — el pipeline calcula el lote más grande que cabe dentro del 80 % del presupuesto de tokens restante. De este modo se evita alcanzar el límite y, al mismo tiempo, se aprovecha eficazmente la cuota.
3. **Actualización del estado** — tras cada respuesta de la API, el pipeline registra el nuevo presupuesto restante, calcula una estimación del promedio de tokens por entidad y utiliza ambos datos en la siguiente iteración.

## Campos de límite de velocidad en EmbedderResult

Estos campos se rellenan a partir de las cabeceras de la respuesta de la API. Cuando un proveedor no las devuelve, conservan sus valores por defecto y el pipeline omite la regulación.

| Campo               | Por defecto | Significado                                                                                  |
| ------------------- | ----------- | -------------------------------------------------------------------------------------------- |
| `remainingTokens`   | `-1`        | Tokens restantes en la ventana actual. `-1` = desconocido.                                   |
| `remainingRequests` | `-1`        | Solicitudes restantes en la ventana actual.                                                  |
| `limitTokens`       | `0`         | Límite de TPM (tokens por minuto).                                                           |
| `limitRequests`     | `0`         | Límite de RPM (solicitudes por minuto).                                                      |
| `resetTokens`       | `""`        | Tiempo hasta que se rellene el contenedor de tokens (p. ej. `"6m0s"`, `"200ms"`).            |
| `resetRequests`     | `""`        | Tiempo hasta que se rellene el contenedor de solicitudes.                                    |

## Adaptación del tamaño del lote

El pipeline comienza con el `batchSize` configurado (de [Settings](Classes/Settings.md), por defecto 50). Una vez que la primera respuesta de la API proporciona datos de límite de velocidad, el tamaño del lote puede reducirse:

```
nextBatchSize = min( floor(remainingTokens × 0.8 / tokensPerEntity), configBatchSize )
```

- `tokensPerEntity` se estima a partir del último chunk (`totalTokens / chunkSize`).
- El resultado se limita a un mínimo de 1 y a un máximo de `configBatchSize`.
- Cuando `remainingTokens` es desconocido (`-1`), se utiliza tal cual el tamaño de lote configurado.

## Espera previa al envío

Antes de cada lote, el pipeline comprueba:

- **Presupuesto de tokens**: si `remainingTokens < estimatedTokens × 1.1`, espera a la ventana de restablecimiento de tokens.
- **Presupuesto de solicitudes**: si `remainingRequests = 0`, espera a la ventana de restablecimiento de solicitudes.

Las duraciones de restablecimiento se obtienen a partir del formato de cadena de la API (`"6m0s"` → 360 segundos, `"200ms"` → 1 segundo).

## Proveedores sin límites de velocidad

Algunos proveedores (Ollama, modelos locales) no devuelven cabeceras de límite de velocidad. En este caso:

- `remainingTokens` permanece en `-1` (desconocido)
- No se produce ninguna regulación: los lotes se ejecutan con `configBatchSize` sin esperas
- El pipeline funciona exactamente igual que antes de que se añadiese la compatibilidad con límites de velocidad

## Ver también

- [EmbedderResult](Classes/EmbedderResult.md) — contiene los campos de límite de velocidad
- [Embedder](Classes/Embedder.md) — encapsula las llamadas a la API
- [Process](Classes/Process.md) — orquesta el bucle de lotes
- [Settings](Classes/Settings.md) — configuración de `batchSize`
