---
id: quotas
title: Quotas & Usage
---

Web applications can receive requests from many different clients, generating varying levels of traffic and resource consumption. Without appropriate limits, excessive activity from one or more clients can affect Web server performance and availability.
Web server quotas let you control resource usage by limiting traffic, requests, active sessions, Guest sessions, and REST entity sets. Quotas can be configured at the web server global level (for all sessions combined), at the session default level (for each new session) or at the current REST session level.

Setting relevant quotas requires knowing how your web server is actually used. To help you with this, 4D can measure the web server activity over the last 30 days: inbound and outbound data volumes, request counts, and peaks of active sessions, Guest sessions and REST entity sets. By analyzing these [usage measures](#recording-web-usage) over time, you can identify traffic peaks and typical volumes, and [define finer, better-calibrated quotas](#defining-quotas-from-web-usage) that protect the server without blocking legitimate traffic.

:::tip Related Blog posts

[A 4D web server that knows when to say No](https://blog.4d.com/a-4d-web-server-that-knows-when-to-say-no/)  
[From real web traffic to the right web server quotas](https://blog.4d.com/from-real-web-traffic-to-the-right-web-server-quotas)

:::


## Requirements

Quota configuration and usage measurements require [scalable sessions](./sessions.md#enabling-web-sessions) to be enabled.

## How to configure quotas

### At startup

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


### Example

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

To choose appropriate values, you can [record the web server usage](#recording-web-usage) and analyze the traffic peaks and volumes observed over the last 30 days. You can then [derive recommended quotas from these measures](#defining-quotas-from-web-usage).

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

To reset a quota value, pass *Null* in the property, for example:


```4d
WEB Server.quotas.inBytesPerHour:=Null //resets the quota
```


Quota counters are stored in memory for each 4D Server instance and are not shared between multiple server instances.

### Component Web servers

Quotas configured for a component Web server apply only to that server and are independent of the quotas configured for the host Web server or other component Web servers.

The [**HTTPQuotas.json**](#using-an-httpquotasjson-file) configuration file applies only to the host Web server. Component Web servers must be configured with the Web server [`.quotas`](../API/WebServerClass.md#quotas) property and/or the session [`.quotas`](../API/SessionClass.md#quotas) property.

## Web usage

Usage measures are the basis for [defining your quotas](#defining-quotas-from-web-usage): they show the volumes and peaks actually reached by your web server, so that quotas can be set above normal activity and below the level that would overload the server.


### Recording web usage

Web usage recording is optional, and is disabled by default. To enable it, pass `recordUsage: True` in the *settings* parameter of the [`WebServer.start()`](../API/WebServerClass.md#start) function. When this option is set, usage is computed while the web server is running and is regularly saved on disk in JSON format, so that it is not lost when the web server is stopped or restarted.

```4d
var $settings:={recordUsage: True}
WEB Server.start($settings)
```

Web usage can be recorded for the host web server and for [component web servers](./webServerObject.md).

:::note

- Sent data volumes are computed **before** compression.
- If the usage file cannot be saved (read-only folder, no more disk space...), the same rules as for log files apply.
- If the persisted usage file is invalid or partially written when loaded at startup, it is rejected and an empty usage model is created.

:::

### Reading web usage

Call the [`WebServer.getUsage()`](../API/WebServerClass.md#getusage) function to get a `WebUsage` object. Usage can be read at any time, including when the web server is not launched.

```4d
var $usage:=WEB Server.getUsage()
```

### WebUsage object

The `WebUsage` object covers the **last 30 days**. It contains a `serverUsage` collection of 30 *day* objects, each of them containing an `hours` collection of 24 *hour* objects.

- Days and hours are ordered from the **oldest to the most recent**: the last day is at index 29 and the last hour is at index 23.
- Periods with no activity are kept, with zero values.

#### Day object

A day object provides the global activity of the day. These values are the sum of the 24 hour objects.

| Property | Type | Description |
|---|---|---|
| in.bytes | Number | Total bytes received during the day |
| in.requests | Number | Total requests received during the day |
| out.bytes | Number | Total bytes sent during the day |
| hours | Collection | Collection of 24 hour objects |

#### Hour object

An hour object provides the detailed activity of the hour.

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

Only 2 days out of 30 are represented.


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
        // ... Until hour 24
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
                // ... Until hour 24
      ]
    }
    // ... Until day 30
  ]
}
```

## Defining quotas from web usage

Usage measures over the last 30 days let you analyze traffic volumes and peaks (per hour, per minute, per session) and therefore set quotas more precisely. Each usage value helps you set a quota:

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


The [`WEB Quotas from usage`](../commands/web-quotas-from-usage) command analyzes a `WebUsage` object and returns recommended quotas, that you can then apply to the web server:

### Examples

- You want to apply some selected quotas:

```4d
var $webServer:=WEB Server
var $usage:=$webServer.getUsage()

// Recommended quotas with a 20% safety margin
var $recommended:=WEB Quotas from usage($usage; 1.2)

$webServer.quotas.inBytesPerHour:=$recommended.inBytesPerHour
$webServer.quotas.nbSessions:=$recommended.nbSessions
```

- You want to automatically apply all recommended quotas:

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

It is recommended that you set the quotas at web server startup (e.g. through the *settings* parameter of the [`start()`](../API/WebServerClass.md#start) function) once you have determined their optimal values by monitoring web usage.

:::


## See also

- [`WebServer.getUsage()`](../API/WebServerClass.md#getusage)
- [`WEB Quotas from usage`](../commands/web-quotas-from-usage)
- [`WebServer.quotas`](../API/WebServerClass.md#quotas)
- [`WebServer.start()`](../API/WebServerClass.md#start)
- [`Session.quotas`](../API/SessionClass.md#quotas)
- [`4D.QuotaManager`](../API/QuotaManagerClass.md)