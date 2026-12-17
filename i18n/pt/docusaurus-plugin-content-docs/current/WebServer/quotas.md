---
id: quotas
title: Quotas & Usage
---

Web applications can receive requests from many different clients, generating varying levels of traffic and resource consumption. Without appropriate limits, excessive activity from one or more clients can affect Web server performance and availability.
Web server quotas let you control resource usage by limiting traffic, requests, active sessions, Guest sessions, and REST entity sets. Quotas can be configured at the web server global level (for all sessions combined), at the session default level (for each new session) or at the current REST session level.

Definir quotas relevantes requer saber como seu servidor web é realmente utilizado. Para ajudar nisso, o 4D pode medir a atividade do servidor web nos últimos 30 dias: volumes de dados recebidos e enviados, contagem de requisições e picos de sessões ativas, sessões Guest e entity selections REST. Ao analisar essas [medições de uso](#recording-web-usage) ao longo do tempo, você pode identificar picos de tráfego e volumes típicos, e [definir quotas mais precisas e calibradas](#defining-quotas-from-web-usage) que protegem o servidor sem bloquear tráfego legítimo.

:::tip Related Blog posts

[A 4D web server that knows when to say No](https://blog.4d.com/a-4d-web-server-that-knows-when-to-say-no/)  
[From real web traffic to the right web server quotas](https://blog.4d.com/from-real-web-traffic-to-the-right-web-server-quotas)

:::

## Requisitos

Quota configuration and usage measurements require [scalable sessions](./sessions.md#enabling-web-sessions) to be enabled.

## How to configure quotas

### Na inicialização

At startup, you can configure quotas in the `quotas` property passed to [`WebServer.start()`](../API/WebServerClass.md#start) for the host Web server or a component Web server. For the host Web server only, you can also load quotas from an **HTTPQuotas.json** file stored in the [`Project/Sources`](../Project/architecture.md#sources) folder.

#### Using the `quotas` property

Quotas can be defined using the `quotas` property in the *settings* parameter passed to the [`start()`](../API/WebServerClass.md#start) function.

```4d

var $quotas:={}
$quotas.inBytesPerMin:=20000000

WEB Server().start({quotas: $quotas})
```

#### Using an HTTPQuotas.json file

For the host Web server, you can create an **HTTPQuotas.json** file and store it in the [`Project/Sources`](../Project/architecture.md#sources) folder. This file is loaded at startup by the host Web server. The file must contain a JSON object whose properties are [quota property names](../API/QuotaManagerClass.md):

```json title="/Project/Sources/HTTPQuotas.json"
{
    "inBytesPerHour": 100000000,
    "inBytesPerHourPerSession": 10000000,
    "nbRequestsPerMin": 1000,
    "nbRequestsPerMinPerSession": 100
}
```

If the **HTTPQuotas.json** file contains malformed JSON, the Web server does not start and returns error *551 - JSON malformed*.

If `settings.quotas` is provided when the Web server starts, **HTTPQuotas.json** is ignored.

### At runtime

For a running Web server, you can update quotas through the [`WebServer.quotas`](../API/WebServerClass.md#quotas) property. Changes are applied to subsequent Web server activity; session default quotas apply to new sessions created after the quota value is updated.

### Current REST session quotas

The [`Session.quotas`](../API/SessionClass.md#quotas) property configures quotas for the current REST session. It provides current usage values and lets you configure the session's REST entity-set limits and timeouts. These quotas are distinct from the session default quotas configured through [`WebServer.quotas`](../API/WebServerClass.md#quotas), which are applied when new Web sessions are created.

### Exemplo

The following example configures web server quotas at startup for an internal application used by approximately 20 people with occasional usage:

```4d

var $quotas:={}
var $webServer : Object:=WEB Server

// Maximum number of input bytes accepted in a one-minute time window on the web server
$quotas.inBytesPerMin:=20000000

// Maximum number of output bytes sent in a one-minute time window for a session
$quotas.outBytesPerMinPerSession:=10000000

// Maximum number of active sessions on the web server
$quotas.nbSessions:=50

// Maximum number of unauthenticated sessions on the web server
$quotas.nbGuestSessions:=10

// Maximum number of requests accepted in a one-minute time window on the web server
$quotas.nbRequestsPerMin:=500

// Maximum number of requests accepted in a one-hour time window on the web server
$quotas.nbRequestsPerHour:=20000

// We launch the Web server
$webServer.start({quotas: $quotas})
```

Para escolher valores apropriados, você pode [registrar o uso do servidor web](#recording-web-usage) e analisar os picos e volumes de tráfego observados nos últimos 30 dias. Em seguida, você pode [derivar quotas recomendadas a partir dessas medições](#defining-quotas-from-web-usage).

## Quota enforcement

For each incoming request, the Web server checks quotas during preprocessing, before the [`On Web Connection`](./httpRequests.md#on-web-connection) database method is called (if defined):

1. If a session quota is configured, it is checked first.
2. If the request is accepted, the server global quota is checked.
3. If both checks pass, the request is processed.

If either quota is exceeded, the request is rejected with an **HTTP 429 Too Many Requests** response. No web process is created and [`On Web Connection`](./httpRequests.md#on-web-connection) is not called (if defined).

If an output byte quota is exceeded while a response is being sent, the current request is interrupted. The preprocessing rules above apply to the next request in the same time window.

### Rate limiting responses

Rate-limiting quotas use fixed time windows. When a quota is reached, subsequent requests are rejected until the current one-minute or one-hour window ends. The **HTTP 429 Too Many Requests** response includes a `Retry-After` header containing the time to wait before sending another request.

When one of concurrent quotas (`nbSessions`, `nbGuestSessions`, and `nbEntitySetsPerSession`) is reached, the response includes an empty `Retry-After` header until the quota is no longer reached.

The input byte quotas apply to all data received for a request, including its headers and body. The output byte quotas are evaluated against the uncompressed response size, regardless of the Web server compression settings.

### Quota values

Quota limits must be positive integers. An *Undefined* value means that the quota is not configured and is not enforced. Setting a quota value to zero or a negative number raises an error, and the existing quota value remains unchanged.

Para redefinir um valor de quota, passe *Null* na propriedade, por exemplo:

```4d
WEB Server.quotas.inBytesPerHour:=Null //resets the quota
```

Quota counters are stored in memory for each 4D Server instance and are not shared between multiple server instances.

### Component Web servers

Quotas configured for a component Web server apply only to that server and are independent of the quotas configured for the host Web server or other component Web servers.

The [**HTTPQuotas.json**](#using-an-httpquotasjson-file) configuration file applies only to the host Web server. Component Web servers must be configured with the Web server [`.quotas`](../API/WebServerClass.md#quotas) property and/or the session [`.quotas`](../API/SessionClass.md#quotas) property.

## Web usage

As medições de uso são a base para [definir suas quotas](#defining-quotas-from-web-usage): elas mostram os volumes e picos realmente atingidos pelo seu servidor web, para que as quotas possam ser definidas acima da atividade normal e abaixo do nível que sobrecarregaria o servidor.

### Recording web usage

O registro do uso web é opcional e vem desabilitado por padrão. Para habilitá-lo, passe `recordUsage: True` no parâmetro *settings* da função [`WebServer.start()`](../API/WebServerClass.md#start). Quando esta opção está ativada, o uso é calculado enquanto o servidor web está em execução e é salvo regularmente em disco no formato JSON, para que não seja perdido quando o servidor web for parado ou reiniciado.

```4d
var $settings:={recordUsage: True}
WEB Server.start($settings)
```

O uso web pode ser registrado tanto para o servidor web principal quanto para [component web servers](./webServerObject.md).

:::note

- Os volumes de dados enviados são computados **antes** da compressão.
- Se o arquivo de uso não puder ser salvo (pasta somente leitura, falta de espaço em disco...), as mesmas regras dos arquivos de log se aplicam.
- Se o arquivo de uso persistido estiver inválido ou parcialmente escrito ao ser carregado na inicialização, ele será rejeitado e um modelo de uso vazio será criado.

:::

### Reading web usage

Chame a função [`WebServer.getUsage()`](../API/WebServerClass.md#getusage) para obter um objeto `WebUsage`. O uso pode ser lido a qualquer momento, inclusive quando o servidor web não está iniciado.

```4d
var $usage:=WEB Server.getUsage()
```

### WebUsage object

O objeto `WebUsage` cobre os **últimos 30 dias**. Ele contém uma coleção `serverUsage` de 30 objetos *day*, cada um contendo uma coleção `hours` de 24 objetos *hour*.

- Dias e horas são ordenados do **mais antigo para o mais recente**: o último dia está no índice 29 e a última hora no índice 23.
- Períodos sem atividade são mantidos, com valores zero.

#### Day object

Um objeto day fornece a atividade global do dia. Esses valores são a soma dos 24 objetos hour.

| Property | Type | Description |
|---|---|---|
| in.bytes | Number | Total bytes received during the day |
| in.requests | Number | Total requests received during the day |
| out.bytes | Number | Total bytes sent during the day |
| hours | Collection | Collection of 24 hour objects |

#### Hour object

Um objeto hour fornece a atividade detalhada da hora.

| Property | Type | Description |
|---|---|---|
| in.bytes | Number | Total bytes received by the server |
| in.requests | Number | Total requests received by the server |
| in.sessionBytes | Number | Highest total of bytes received by a single session |
| in.sessionRequests | Number | Highest total of requests received by a single session |
| in.peakMinuteBytes | Number | Peak of bytes received during any one-minute interval |
| in.peakMinuteRequests | Number | Peak of requests received during any one-minute interval |
| out.bytes | Number | Total bytes sent by the server |
| out.sessionBytes | Number | Highest total of bytes sent by a single session |
| out.peakMinuteBytes | Number | Peak of bytes sent during any one-minute interval |
| peakSessionEntitySetCount | Number | Highest number of active entity sets observed in a single REST session |
| activeSessionsPeak | Number | Peak of active sessions |
| activeGuestSessionsPeak | Number | Peak of Guest sessions |

#### Example

Apenas 2 dias dos 30 estão representados.

```json
{
  "serverUsage": [
    {
      "in": {
        "bytes": 200000,
        "requests": 450
      },
      "out": {
        "bytes": 250000
      },
      "hours": [
        {
          "in": {
            "bytes": 1000,
            "sessionBytes": 10,
            "requests": 50,
            "sessionRequests": 10,
            "peakMinuteBytes": 50,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 2000,
            "sessionBytes": 10,
            "peakMinuteBytes": 500
          },
          "peakSessionEntitySetCount": 2000,
          "activeSessionsPeak": 100,
          "activeGuestSessionsPeak": 10
        },
        {
          "in": {
            "bytes": 1052,
            "sessionBytes": 10,
            "requests": 50,
            "sessionRequests": 10,
            "peakMinuteBytes": 52,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 2100,
            "sessionBytes": 10,
            "peakMinuteBytes": 525
          },
          "peakSessionEntitySetCount": 500,
          "activeSessionsPeak": 5,
          "activeGuestSessionsPeak": 2
        }
        // ... Até a hora 24
      ]
    },
    {
      "in": {
        "bytes": 50000,
        "requests": 4000
      },
      "out": {
        "bytes": 300000
      },
      "hours": [
        {
          "in": {
            "bytes": 3000,
            "sessionBytes": 10,
            "requests": 100,
            "sessionRequests": 10,
            "peakMinuteBytes": 100,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 1000,
            "sessionBytes": 10,
            "peakMinuteBytes": 30
          },
          "peakSessionEntitySetCount": 200,
          "activeSessionsPeak": 200,
          "activeGuestSessionsPeak": 10
        },
        {
          "in": {
            "bytes": 2150,
            "sessionBytes": 10,
            "requests": 100,
            "sessionRequests": 10,
            "peakMinuteBytes": 105,
            "peakMinuteRequests": 5
          },
          "out": {
            "bytes": 1050,
            "sessionBytes": 10,
            "peakMinuteBytes": 31
          },
          "peakSessionEntitySetCount": 1000,
          "activeSessionsPeak": 5,
          "activeGuestSessionsPeak": 3
        }
                // ... Até a hora 24
      ]
    }
    // ... Até o dia 30
  ]
}
```

## Defining quotas from web usage

As medições de uso dos últimos 30 dias permitem analisar volumes e picos de tráfego (por hora, por minuto, por sessão) e, assim, definir quotas com mais precisão. Cada valor de uso ajuda a definir uma quota:

| Web usage | Related quota |
|---|---|
| `in.bytes` | [`inBytesPerHour`](../API/QuotaManagerClass.md#inbytesperhour) |
| `in.peakMinuteBytes` | [`inBytesPerMin`](../API/QuotaManagerClass.md#inbytespermin) |
| `out.bytes` | [`outBytesPerHour`](../API/QuotaManagerClass.md#outbytesperhour) |
| `out.peakMinuteBytes` | [`outBytesPerMin`](../API/QuotaManagerClass.md#outbytespermin) |
| `in.requests` | [`nbRequestsPerHour`](../API/QuotaManagerClass.md#nbrequestsperhour) |
| `in.peakMinuteRequests` |[`nbRequestsPerMin`](../API/QuotaManagerClass.md#nbrequestspermin) |
| `activeSessionsPeak` | [`nbSessions`](../API/QuotaManagerClass.md#nbsessions) |
| `activeGuestSessionsPeak` | [`nbGuestSessions`](../API/QuotaManagerClass.md#nbguestsessions) |
| `in.sessionBytes` | [`inBytesPerHourPerSession`](../API/QuotaManagerClass.md#inbytesperhourpersession), [`inBytesPerMinPerSession`](../API/QuotaManagerClass.md#inbytesperminpersession) |
| `out.sessionBytes` | [`outBytesPerHourPerSession`](../API/QuotaManagerClass.md#outbytesperhourpersession), [`outBytesPerMinPerSession`](../API/QuotaManagerClass.md#outbytesperminpersession) |
| `in.sessionRequests` | [`nbRequestsPerHourPerSession`](../API/QuotaManagerClass.md#nbrequestsperhourpersession), [`nbRequestsPerMinPerSession`](../API/QuotaManagerClass.md#nbrequestsperminpersession) |
| `peakSessionEntitySetCount` | [`nbEntitySetsPerSession`](../API/QuotaManagerClass.md#nbentitysetspersession) |

O comando [`WEB Quotas from usage`](../commands/web-quotas-from-usage) analisa um objeto `WebUsage` e retorna quotas recomendadas, que você pode então aplicar ao servidor web:

### Exemplos

- Você deseja aplicar algumas quotas selecionadas:

```4d
var $webServer:=WEB Server
var $usage:=$webServer.getUsage()

// Quotas recomendadas com uma margem de segurança de 20%
var $recommended:=WEB Quotas from usage($usage; 1.2)

$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbSessions:=$recommended.nbSessions
```

- Você deseja aplicar automaticamente todas as quotas recomendadas:

```4d
var $usage; $recommendedQuotas: Object
var $prop: Text

$usage:=WEB Server.getUsage()
$recommendedQuotas:=WEB Quotas from usage($usage; 1.1)

For each($prop; $recommendedQuotas)
    WEB Server.quotas[$prop]:=$recommendedQuotas[$prop]
End for each
```

:::note

É recomendado definir as quotas na inicialização do servidor web (por exemplo, através do parâmetro *settings* da função [`start()`](../API/WebServerClass.md#start)) depois de determinar seus valores ideais monitorando o uso web.

:::

## Veja também

- [`WebServer.getUsage()`](../API/WebServerClass.md#getusage)
- [`WEB Quotas from usage`](../commands/web-quotas-from-usage)
- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)
