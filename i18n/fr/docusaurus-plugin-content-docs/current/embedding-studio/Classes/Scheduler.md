---
id: scheduler
title: Scheduler
---

# Scheduler

La classe `Scheduler` est le point d'entrée public du service de **recalcul automatisé des embeddings**. Elle maintient une tâche en arrière-plan qui exécute le pipeline d'embedding (voir [Process](Process.md)) à un intervalle configuré ou à une heure quotidienne fixe, garantit qu'**un seul** lot de recalcul s'exécute à la fois, et expose l'état d'exécution pour les interfaces d'administration et de supervision.

C'est un **singleton**, accessible via `cs.EmbeddingStudio.Scheduler.me`.

Le planificateur exécute deux workers nommés :

| Worker | Rôle |
|--------|------|
| `EmbeddingStudioScheduler` | Boucle d'arrière-plan qui relit la configuration à chaque cycle, calcule la prochaine exécution et la déclenche lorsqu'elle est due. |
| `EmbeddingStudio` | Worker d'exécution qui lance un lot de recalcul (partagé avec l'interface Studio, de sorte que les exécutions planifiées et manuelles sont sérialisées). |

## Configuration

La configuration se trouve sous la clé `scheduler` de `Settings/embeddings.json` :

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

| Clé             | Type    | Valeurs / plage                    | Description                                                                 |
|-----------------|---------|------------------------------------|-----------------------------------------------------------------------------|
| `mode`          | Text    | `"never"` \| `"interval"` \| `"daily"` | Mode de planification. Absent/inconnu ⇒ `never` (aucune exécution automatique). |
| `intervalHours` | Integer | `1`..`24`                          | Mode interval uniquement. Hors plage ⇒ valeur par défaut `3`.               |
| `startFrom`     | Text    | `"reference"` \| `"lastExecution"` | Mode interval uniquement. Ancrage de l'intervalle (voir ci-dessous). Toute valeur autre que `"lastExecution"` — y compris l'ancienne valeur `"now"` — est normalisée en `reference`. Valeur par défaut : `reference`. |
| `startReference`| Text    | `"YYYY-MM-DDThh:mm:ss"`            | Mode interval avec `startFrom = "reference"`. Instant fixe à partir duquel l'intervalle est compté. Absent ⇒ l'instant où le planificateur a été armé, puis l'instant courant. |
| `dailyTime`     | Text    | `"HH:MM"`                          | Mode daily uniquement. Heure du jour du recalcul. Valeur par défaut : `"00:00"`. |

**Ancrage de l'intervalle (`startFrom`)**

- `reference` — **débit fixe** : l'intervalle est ancré sur l'instant fixe `startReference`, de sorte que les créneaux ne dérivent pas, quelle que soit la durée d'une exécution. Les créneaux sont avancés de `intervalHours` jusqu'au premier strictement postérieur à l'instant présent. Lorsque `startReference` est absent (configuration neuve ou ancienne), l'ancrage se rabat sur l'instant où le planificateur a été armé (`start()`), puis sur l'instant courant.
- `lastExecution` — **délai fixe** : l'intervalle est ancré sur le dernier recalcul terminé. Si le temps écoulé depuis la dernière exécution dépasse déjà l'intervalle (par exemple après un redémarrage), l'exécution est déclenchée immédiatement. S'il n'y a aucune exécution précédente, elle s'exécute immédiatement.

La configuration effective est lue dans le fichier à **chaque cycle de la boucle**, de sorte que les modifications prennent effet sans redémarrer le planificateur.

## Démarrer le planificateur {#starting-the-scheduler}

Configurer un `mode` **ne suffit pas** : rien ne s'exécute tant que le planificateur n'est pas démarré. Il y a deux façons d'y parvenir, et celle qui s'applique dépend d'une seule option de votre base hôte.

### 1. Automatique — laisser la base hôte le démarrer

Dans la base hôte, ouvrez **Settings > Security** et cochez **"Execute 'On Host Database Event' method of the components"** (elle est *décochée* par défaut, pour des raisons de sécurité).

Lorsque cette option est activée, 4D Embedding Studio démarre le planificateur de lui-même à l'ouverture de la base hôte, et l'arrête à sa fermeture. Il n'y a rien d'autre à écrire.

Utilisez [`autoStart()`](#autostart) pour vérifier si l'option est activée :

```4d
If (Not(cs.EmbeddingStudio.Scheduler.me.autoStart()))
	// the option is off — I must start the scheduler myself
	cs.EmbeddingStudio.Scheduler.me.start()
End if
```

### 2. Manuel — le démarrer depuis votre propre code

Si vous préférez laisser l'option désactivée, le planificateur ne démarre jamais de lui-même. Appelez [`start()`](#start) où cela vous convient — typiquement dans la méthode base hôte `On Startup` ou `On Server Startup` — et [`stop()`](#stop) à la fermeture de la base (`On Exit` / `On Server Shutdown`) :

```4d
// Host "On Server Startup"
cs.EmbeddingStudio.Scheduler.me.start()

// Host "On Server Shutdown"
cs.EmbeddingStudio.Scheduler.me.stop()
```

> En client/serveur, armez le planificateur depuis `On Server Startup`, et non depuis `On Startup` :
> `On Startup` s'exécute sur chaque client distant, et l'état du planificateur est propre à
> chaque machine — chaque client armerait sa propre boucle et exécuterait ses propres lots.
> Si vous appelez tout de même [`start()`](#start) depuis `On Startup` (configurations
> mono-utilisateur), protégez l'appel avec
> `If (Application type#4D Remote mode)`.

`start()` est idempotente ; l'appeler depuis plusieurs endroits est donc sans danger.

### Vérifier qu'il s'exécute réellement

[`isStarted()`](#isstarted) indique si la boucle d'arrière-plan est vivante à cet instant — la réponse à la question "ma planification est-elle réellement surveillée ?" :

```4d
var $s:=cs.EmbeddingStudio.Scheduler.me.status()
If ($s.enabled && Not($s.started))
	ALERT("A schedule is configured but the scheduler is not started.")
End if
```

## Fonctions

### start()

**start**() : Boolean

Arme le planificateur et démarre le worker de la boucle d'arrière-plan s'il n'est pas déjà en cours d'exécution. Idempotente — l'appeler à nouveau alors qu'il est déjà armé rafraîchit simplement l'ancrage "démarrer à partir de maintenant".

| Résultat de la fonction | Type    | Description        |
|-------------------------|---------|--------------------|
| result                  | Boolean | Toujours `True`.   |

```4d
cs.EmbeddingStudio.Scheduler.me.start()
```

### stop()

**stop**()

Désarme le planificateur et arrête le worker de la boucle d'arrière-plan. Un lot de recalcul déjà en cours n'est **pas** interrompu — il se termine normalement (utilisez [`cancel()`](#cancel) pour demander un arrêt anticipé).

```4d
cs.EmbeddingStudio.Scheduler.me.stop()
```

### cancel()

**cancel**()

Demande l'annulation **coopérative** du lot en cours d'exécution. Le lot en cours n'est jamais tué de force ; il s'arrête proprement entre deux segments. Sans effet si aucun lot n'est en cours.

```4d
cs.EmbeddingStudio.Scheduler.me.cancel()
```

### force()

**force**() : Object

Force un recalcul **immédiatement**, indépendamment de la planification. Elle respecte la règle du lot unique : si un lot est déjà en cours d'exécution, le déclenchement forcé est ignoré (et journalisé). Non bloquante — l'exécution a lieu sur le worker d'exécution.

| Résultat de la fonction | Type   | Description                                  |
|-------------------------|--------|----------------------------------------------|
| result                  | Object | L'objet [status](#status) courant.           |

```4d
var $status:=cs.EmbeddingStudio.Scheduler.me.force()
```

### status()

**status**() : Object

Retourne l'état courant du planificateur, sans aucun paramètre d'entrée — adapté aux affichages d'administration et de supervision.

| Résultat de la fonction | Type   | Description                              |
|-------------------------|--------|------------------------------------------|
| result                  | Object | Voir [Objet status](#status-object).     |

```4d
var $s:=cs.EmbeddingStudio.Scheduler.me.status()
If ($s.running)
	ALERT("A recalculation is running since "+$s.batchStart)
End if
```

#### Objet status {#status-object}

| Clé             | Type          | Description                                                                     |
|-----------------|---------------|---------------------------------------------------------------------------------|
| `enabled`       | Boolean       | `False` lorsque `mode = "never"`.                                               |
| `mode`          | Text          | Mode effectif (`never` \| `interval` \| `daily`).                               |
| `armed`         | Boolean       | `True` lorsque la boucle d'arrière-plan est armée (après `start()`, jusqu'à `stop()`). |
| `running`       | Boolean       | `True` tant qu'un lot de recalcul est en cours.                                 |
| `batchStart`    | Text \| Null  | Horodatage ISO du début du lot en cours (`Null` si inactif).                    |
| `lastExecution` | Text \| Null  | Horodatage ISO de la dernière exécution terminée (`Null` s'il n'y en a pas encore). Restauré depuis l'historique persistant après un redémarrage, il survit donc à la perte de l'état en mémoire. |
| `lastRunBeforeRestart` | Boolean | `True` lorsque `lastExecution` a été récupéré depuis l'historique après un redémarrage plutôt que produit par une exécution de la session courante. |
| `nextRun`       | Text \| Null  | Horodatage ISO de la prochaine exécution planifiée (`Null` en mode `never`).    |
| `lastResult`    | Text \| Null  | Résultat du dernier déclenchement : `started` \| `skipped` \| `completed` \| `failed`. |
| `error`         | Text \| Null  | Résumé de l'erreur lorsque la dernière exécution a échoué (sûr pour l'affichage d'administration), sinon `Null`. |
| `started`       | Boolean       | `True` lorsque la boucle d'arrière-plan est réellement vivante (voir [`isStarted()`](#isstarted)). |
| `autoStart`     | Boolean       | `True` lorsque la base hôte démarre le planificateur d'elle-même (voir [`autoStart()`](#autostart)). |

### isStarted()

**isStarted**() : Boolean

Indique si le planificateur est **effectivement en cours d'exécution**, c'est-à-dire si sa boucle d'arrière-plan est vivante à cet instant précis. Contrairement au drapeau `armed` de l'[objet status](#status-object), elle reflète la réalité : si la boucle n'a jamais été démarrée, ou a été tuée, le résultat est `False`.

| Résultat de la fonction | Type    | Description                                    |
|-------------------------|---------|------------------------------------------------|
| result                  | Boolean | `True` lorsque la boucle d'arrière-plan est vivante. |

```4d
If (Not(cs.EmbeddingStudio.Scheduler.me.isStarted()))
	cs.EmbeddingStudio.Scheduler.me.start()
End if
```

### autoStart()

**autoStart**() : Boolean

Indique si la base hôte autorise 4D Embedding Studio à démarrer de lui-même, c'est-à-dire si l'option **"Execute 'On Host Database Event' method of the components"** est cochée dans **Settings > Security** de la base hôte (voir [Démarrer le planificateur](#starting-the-scheduler)).

- `True` — le planificateur démarre avec la base hôte et s'arrête avec elle. Vous n'avez rien à appeler.
- `False` — rien ne démarre automatiquement : votre code doit appeler [`start()`](#start) et [`stop()`](#stop).

La réponse est lue dans les paramètres de structure de la base hôte. Lorsqu'ils ne peuvent pas être lus, le résultat est `False` — la réponse la plus sûre, puisque démarrer un planificateur déjà démarré est sans danger.

| Résultat de la fonction | Type    | Description                                                       |
|-------------------------|---------|-------------------------------------------------------------------|
| result                  | Boolean | `True` lorsque l'hôte démarre le planificateur de lui-même.       |

```4d
var $auto:=cs.EmbeddingStudio.Scheduler.me.autoStart()
```

### config()

**config**() : Object

Retourne la configuration effective du planificateur avec les valeurs par défaut appliquées (telle que résolue depuis `embeddings.json`).

| Résultat de la fonction | Type   | Description                                                        |
|-------------------------|--------|--------------------------------------------------------------------|
| result                  | Object | `{mode; intervalHours; startFrom; startReference; dailyTime}` (voir [Configuration](#configuration)). |

```4d
var $cfg:=cs.EmbeddingStudio.Scheduler.me.config()
```

### saveConfig()

**saveConfig**( *cfg* : Object ) : Object

Valide, normalise et **persiste** une configuration du planificateur dans la clé `scheduler` de `embeddings.json`, puis retourne la valeur normalisée. C'est l'équivalent programmatique de la fenêtre de paramètres du planificateur : elle permet de modifier entièrement la planification par code, sans l'interface graphique. Seule la clé `scheduler` est écrite — les autres clés du fichier de paramètres sont préservées.

La configuration est écrite **sur le serveur** : dans une configuration 4D Server / 4D distant, le fichier est toujours modifié sur la machine serveur, un client distant peut donc appeler cette méthode en toute sécurité. Comme la boucle relit la configuration à chaque cycle, la nouvelle planification prend effet sans redémarrer le planificateur.

| Argument  | Type   | Description                                                                 |
|-----------|--------|-----------------------------------------------------------------------------|
| cfg       | Object | Configuration brute `{mode; intervalHours; startFrom; startReference; dailyTime}` (voir [Configuration](#configuration)). Les valeurs manquantes ou hors plage reçoivent leur valeur par défaut. |

| Résultat de la fonction | Type   | Description                                                        |
|-------------------------|--------|--------------------------------------------------------------------|
| result                  | Object | La configuration normalisée qui a été persistée.                   |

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

Calcule la prochaine exécution planifiée à partir de la configuration et de l'état courants.

| Résultat de la fonction | Type           | Description                                                                          |
|-------------------------|----------------|--------------------------------------------------------------------------------------|
| result                  | Object \| Null | `{date : Date; time : Time; timestamp : Text; immediate : Boolean}`, ou `Null` en mode `never`. |

```4d
var $next:=cs.EmbeddingStudio.Scheduler.me.nextRun()
```

### reload()

**reload**() : Object

Commodité sans effet : la configuration est relue automatiquement à chaque cycle de la boucle, cette fonction retourne donc simplement l'[état](#status) courant. Fournie pour les appelants qui souhaitent un appel explicite du type "la configuration a changé, donne-moi l'état à jour".

| Résultat de la fonction | Type   | Description                          |
|-------------------------|--------|--------------------------------------|
| result                  | Object | L'objet [status](#status) courant.   |

## Concurrence et journalisation {#concurrency--logging}

- **Lot unique** — à tout moment, un seul lot de recalcul s'exécute. Un déclenchement (planifié ou forcé) survenant pendant qu'un lot s'exécute est **ignoré**, et non mis en file d'attente.
- **Traçabilité des déclenchements ignorés** — les déclenchements ignorés sont journalisés avec leur horodatage dans l'historique d'exécution (`Logs/embeddingHistory.json`).
- **Annulation coopérative** — `cancel()` arrête proprement un lot en cours entre deux segments ; il n'est jamais tué de force.
- **Historique** — chaque exécution enregistre ses horodatages de début/fin, son statut, la consommation de tokens et la date de la prochaine exécution calculée dans `Logs/embeddingHistory.json` (voir [ProcessResult](ProcessResult.md) pour le détail de chaque exécution).

### Fichier d'historique d'exécution

`Logs/embeddingHistory.json` est écrit par le pipeline lui-même (à chaque exécution complète de `process()`, planifiée ou manuelle), protégé par un sémaphore afin que des processus concurrents n'entrelacent jamais leurs écritures. Il contient l'exécution **courante** au niveau supérieur, la précédente sous `previous`, et la même paire par definition sous `definitions`.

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

| Clé                      | Type          | Description                                                                                   |
|--------------------------|---------------|-----------------------------------------------------------------------------------------------|
| `startTime` / `endTime`  | Text \| Null  | Horodatages ISO de l'exécution, dans la base locale du planificateur. `endTime` vaut `null` tant qu'une exécution est en cours. |
| `status`                 | Text          | `running` \| `completed` \| `failed`.                                                          |
| `trigger`                | Text          | Dernier événement ayant touché le fichier : `started` \| `skipped` \| `completed` \| `failed`. |
| `error`                  | Text \| Null  | Résumé des erreurs de l'exécution, ou `null`. Ne contient jamais de clé d'API.                |
| `nextComputeDate`        | Text \| Null  | Prochaine exécution planifiée, calculée à la fin de l'exécution (l'option `nextComputeDate` de [Process](Process.md)). |
| `promptTokens` / `totalTokens` | Integer | Consommation de cette exécution seule.                                                  |
| `cumulativePromptTokens` / `cumulativeTotalTokens` | Integer | Totaux cumulés sur toutes les exécutions enregistrées.                     |
| `previous`               | Object        | Instantané de l'exécution précédente — mêmes clés, sans `trigger`, `skipped` ni `definitions`. Une seule génération est conservée. |
| `skipped`                | Collection    | Horodatages ISO des déclenchements ignorés parce qu'un lot était déjà en cours. Limité aux **50 derniers**. |
| `definitions`            | Object        | Une entrée par definition, avec pour clé `"<dataclassName>.<vectorName>"`, chacune avec ses propres `startTime`, `endTime`, `status` (`completed` \| `failed` \| `skipped`), `error`, compteurs de tokens et `previous`. |

[`status()`](#status) relit `startTime`, `endTime`, `status`, `trigger`, `error` et `nextComputeDate` depuis ce fichier, ce qui permet à `lastExecution` de survivre à un redémarrage du serveur.

## Cycle de vie

| Paramètre de l'hôte | Ce qui se passe | Ce que vous devez faire |
|---------------------|-----------------|-------------------------|
| **"Execute 'On Host Database Event' method of the components"** cochée | Le planificateur démarre à l'ouverture de la base hôte et s'arrête à sa fermeture. | Rien. |
| Option décochée (par défaut) | Le planificateur ne démarre jamais de lui-même. | Appeler [`start()`](#start) au démarrage et [`stop()`](#stop) à l'arrêt. |

Demandez à [`autoStart()`](#autostart) dans quel cas vous vous trouvez, et à [`isStarted()`](#isstarted) si la boucle est actuellement vivante. Arrêter le planificateur n'interrompt jamais un lot en cours — il se termine normalement.

## Exemple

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
