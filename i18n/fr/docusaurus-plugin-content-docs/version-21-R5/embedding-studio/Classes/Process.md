---
id: process
title: Process
---

# Process

La classe `Process` orchestre le pipeline complet d'embedding : elle parcourt les entités 4D, génère du texte à partir de leurs champs à l'aide d'une [Definition](Definition.md), appelle l'API d'embeddings via un [Embedder](Embedder.md) et stocke le `4D.Vector` obtenu dans chaque entité.

Pour générer ou vectoriser à la demande sans persistance (vecteurs de requêtes de recherche, aperçus de phrases), voir [StudioEmbedder](StudioEmbedder.md).

## Propriétés

| Nom de propriété | Type                    | Description                                                                                                 |
| ---------------- | ----------------------- | ----------------------------------------------------------------------------------------------------------- |
| `settings`       | [Settings](Settings.md) | Les paramètres (définitions, taille de lot, options de validation des phrases).                             |
| `embedder`       | [Embedder](Embedder.md) | Le moteur d'appel à l'API. Sans état et interchangeable.                                                    |
| `options`        | Object                  | Objet d'options d'exécution (voir [Objet options](#options-object) ci-dessous).                             |

### Objet options {#options-object}

| Touche           | Type                        | Description                                                                                                                                                                                                                                                                                                                                                                   |
| ---------------- | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `onProgress`     | 4D.Function                 | Appelée après chaque segment traité avec `{definition, report}`.                                                                                                                                                                                                                                                                                                              |
| `onSuccess`      | 4D.Function                 | Appelée une fois à la fin lorsque `report.success = True`, avec `{report, success, errors}`.                                                                                                                                                                                                                                                                                  |
| `onError`        | 4D.Function                 | Appelée une fois à la fin lorsque `report.success = False`, avec `{report, success, errors}`.                                                                                                                                                                                                                                                                                 |
| `onTerminate`    | 4D.Function                 | Appelée une fois à la fin dans tous les cas (après `onSuccess`/`onError`), avec `{report, success, errors}`.                                                                                                                                                                                                                                                                  |
| `dryRun`         | Boolean                     | Si `True`, exécute la logique de sélection/filtrage mais ignore les appels à l'API et les sauvegardes d'entités.                                                                                                                                                                                                                                                              |
| `force`          | Boolean                     | Si `True`, recalcule toutes les entités en ignorant le filtre sur vecteur null / dirty flag.                                                                                                                                                                                                                                                                                  |
| `debug`          | Boolean                     | Si `True`, émet des entrées de journal de diagnostic supplémentaires.                                                                                                                                                                                                                                                                                                         |
| `pauseIndexes`   | Boolean                     | Si `True`, la maintenance des index de la table cible est suspendue pendant toute la durée d'un traitement par lot `processEntitySelection`, puis reprise immédiatement après (ou en cas de sortie anticipée/erreur critique). Par défaut `False` — les index ne sont pas modifiés. Voir [Suspension des index](#pausing-indexes) avant de l'activer.                           |
| `waitForIndexes` | Boolean                     | Utilisé uniquement avec `pauseIndexes`. Si `True`, la reprise des index bloque jusqu'à leur reconstruction. Par défaut `False` — la reprise est asynchrone (les index sont reconstruits en arrière-plan).                                                                                                                                                                       |
| `shouldCancel`   | 4D.Function                 | Prédicat appelé entre les segments pendant le traitement d'une sélection. Retourner `True` arrête proprement l'exécution (annulation coopérative) — c'est ce qu'utilise [`Scheduler.cancel()`](Scheduler.md#cancel).                                                                                                                                                            |
| `embedder`       | [Embedder](Embedder.md)     | Injecte un embedder personnalisé (sinon un embedder par défaut est créé).                                                                                                                                                                                                                                                                                                     |

## Constructeur de classe

Crée une instance de l'orchestrateur.

| Nom de l'argument | Type                    | Description                                                                                                     |
| ----------------- | ----------------------- | --------------------------------------------------------------------------------------------------------------- |
| *settings*        | [Settings](Settings.md) | Optionnel. Si omis, les paramètres sont chargés depuis le fichier par défaut `Settings/embeddings.json`.        |
| *options*         | Object                  | Options d'exécution optionnelles (voir le tableau ci-dessus).                                                   |

```4d
// Simplest — uses defaults
var $p:=cs.EmbeddingStudio.Process.new()

// With explicit settings
var $p:=cs.EmbeddingStudio.Process.new($settings)

// With options
var $p:=cs.EmbeddingStudio.Process.new($settings; {\
	force: True; \
	onProgress: Formula(ALERT("chunk done: "+String($1.report.entitiesUpdated)))})
```

## Fonctions de traitement par lot

### process()

**process**(*definition* : Variant) : [ProcessResult](ProcessResult.md)

Traite une, plusieurs ou toutes les entrées [Definition](Definition.md) sur l'ensemble du contenu de leur dataclass cible.

| Nom de l'argument       | Type                                                                                 | Description                                                                                                         |
| ----------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------- |
| *definition*            | `Null`, [Definition](Definition.md), `4D.DataClass`, objet simple ou collection      | Voir [Résolution de process()](#process-resolution). `Null` → toutes les définitions des paramètres.                |
| Résultat de la fonction | [ProcessResult](ProcessResult.md)                                                    | Statistiques et détail des erreurs.                                                                                 |

```4d
// Every definition in settings
var $r:=$p.process()

// One specific definition
var $r:=$p.process($def)

// Multiple definitions
var $r:=$p.process([$def1; $def2])

// Every definition configured for a whole dataclass
var $r:=$p.process(ds.Students)

// A plain descriptor — looked up in settings, or built on the fly
var $r:=$p.process({dataclassName: "Students"; vectorName: "student_vector_1"})

// Any mix — each item is resolved independently and flattened
var $r:=$p.process([ds.Students; $def; {dataclassName: "School"; vectorName: "school_vector_1"}])
```

#### Résolution de process() {#process-resolution}

`process()` n'a pas de contexte d'entité ; elle résout donc chaque entrée en objets [Definition](Definition.md) concrets directement à partir des paramètres :

| Entrée                                      | Comportement                                                                                                                                                                                                                                   |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Null`                                      | Toutes les définitions des paramètres.                                                                                                                                                                                                         |
| [Definition](Definition.md)                 | Utilisée telle quelle.                                                                                                                                                                                                                         |
| `4D.DataClass` (ex. `ds.Students`)          | Toutes les définitions des paramètres dont le `dataclassName` correspond à cette dataclass.                                                                                                                                                    |
| `{dataclassName: "..."; vectorName: "..."}` | La définition enregistrée correspondante ou, si aucune n'est trouvée, une nouvelle `Definition` construite à partir des champs de l'objet (`modelAlias`, `phrase.template`).                                                                   |
| Collection                                  | Chaque élément est résolu selon les règles ci-dessus et les résultats sont **aplatis** en une seule collection (un élément `4D.DataClass` peut se développer en plusieurs définitions). Les éléments non pris en charge sont ignorés.            |
| Tout autre type                             | Résultat vide.                                                                                                                                                                                                                                 |

### processEntity()

**processEntity**(*entity* : 4D.Entity ; *definition* : Variant) : [ProcessResult](ProcessResult.md)

Traite une seule entité. Chemin économique — pas de découpage en segments, pas de filtre côté serveur.

| Nom de l'argument       | Type                                                                    | Description                                                                                                                  |
| ----------------------- | ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| *entity*                | 4D.Entity                                                               | L'entité dont les vecteurs doivent être (re)calculés.                                                                        |
| *definition*            | `Null`, [Definition](Definition.md), collection ou `{vectorName: ...}`  | Voir [règles de résolution](#definition-resolution-entity-context). `Null` : déduite de la dataclass de l'entité.                           |
| Résultat de la fonction | [ProcessResult](ProcessResult.md)                                       | Statistiques et détail des erreurs.                                                                                          |

```4d
// Auto-resolve every definition matching this entity's dataclass
var $r:=$p.processEntity($entity)

// Specific definition
var $r:=$p.processEntity($entity; $def)

// By vector name only (looked up in settings against the entity's dataclass)
var $r:=$p.processEntity($entity; {vectorName: "student_vector_1"})
```

### processEntitySelection()

**processEntitySelection**(*selection* : 4D.EntitySelection ; *definition* : Variant) : [ProcessResult](ProcessResult.md)

Chemin principal pour les traitements volumineux. Découpe la sélection en segments selon `settings.batchSize`, envoie un appel à l'API par segment et sauvegarde chaque entité individuellement.

| Nom de l'argument       | Type                                                                    | Description                                                                                                                                         |
| ----------------------- | ----------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| *selection*             | 4D.EntitySelection                                                      | Entités à traiter. Un pré-filtrage par l'appelant est autorisé ; le pipeline applique tout de même son filtre null/dirty.                           |
| *definition*            | `Null`, [Definition](Definition.md), collection ou `{vectorName: ...}`  | Voir [règles de résolution](#definition-resolution-entity-context).                                                                                                |
| Résultat de la fonction | [ProcessResult](ProcessResult.md)                                       | Statistiques et détail des erreurs.                                                                                                                 |

```4d
var $todo:=ds.Students.query("country = :1"; "FR")
var $r:=$p.processEntitySelection($todo; $def)
```

### Résolution de definition (contexte d'entité) {#definition-resolution}

L'argument polymorphe *definition* accepté par `processEntity` et `processEntitySelection`. Contrairement à [`process()`](#process-resolution), ces fonctions disposent d'une entité/sélection dont elles peuvent déduire la dataclass ; un simple stub `{vectorName: "..."}` suffit donc :

| Entrée                      | Comportement                                                                                                             |
| --------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `Null`                      | Toutes les définitions des paramètres dont le `dataclassName` correspond à l'entité/sélection.                           |
| [Definition](Definition.md) | Utilisée telle quelle ; le `dataclassName` doit correspondre à l'entité/sélection.                                       |
| `{vectorName: "..."}`       | Recherchée dans les paramètres par `vectorName` pour la dataclass de l'entité/sélection.                                 |
| Collection                  | Chaque élément est résolu selon les règles ci-dessus ; les éléments non correspondants sont ignorés silencieusement.     |

### Règles de recalcul

Une entité est (re)calculée lorsque **l'une** des conditions suivantes est remplie :

- Le champ vectoriel cible est `Null`.
- Un champ frère nommé `{vectorName}_dirty` existe et vaut `True`.
- L'option `force` est `True`.

Le champ dirty est optionnel pour chaque dataclass. S'il n'existe pas, seul le cas du vecteur null déclenche le recalcul. Après une sauvegarde réussie, le pipeline réinitialise le dirty flag (lorsqu'il est présent).

Pour `processEntitySelection`, le filtre est exécuté sous forme de requête ORDA côté serveur avant tout appel à l'API ; seules les lignes nécessitant réellement un traitement sont donc chargées en mémoire. Pour `processEntity`, la vérification est effectuée en mémoire sur l'entité déjà récupérée.

### Suspension des index {#pausing-indexes}

Par défaut, les index de la table cible sont maintenus normalement pendant la sauvegarde des vecteurs. Avec l'option `pauseIndexes`, un traitement par lot appelle [`PAUSE INDEXES`](https://developer.4d.com/docs/commands/pause-indexes) sur la table avant l'écriture, puis [`RESUME INDEXES`](https://developer.4d.com/docs/commands/resume-indexes) une fois terminé (également en cas de sortie anticipée ou d'erreur critique).

Il est important de comprendre ce que font ces commandes :

- `PAUSE INDEXES` désactive **tous** les index de la table (sauf l'index de clé primaire), pas seulement les index vectoriels : tous les index des autres champs de la table sont également suspendus. Pendant la suspension, les requêtes et les tris sur cette table, y compris ceux des autres process, s'exécutent sans aucun index.
- `RESUME INDEXES` **reconstruit ensuite tous ces index**, pour l'ensemble de la table, et pas seulement pour les enregistrements qui ont été recalculés. Sur une table comportant plusieurs index, cette reconstruction peut coûter plus cher que le temps gagné lors des écritures.
- Avec `waitForIndexes` défini à `True`, l'exécution est bloquée jusqu'à la fin de la reconstruction ; sinon, la reconstruction s'effectue en arrière-plan.
- Ces commandes ne peuvent pas être exécutées sur un client distant 4D : dans ce cas, l'option est ignorée (un avertissement est consigné une seule fois) et le recalcul s'exécute avec les index maintenus normalement. Exécutez-le sur le serveur, par exemple via le [Scheduler](Scheduler.md), pour l'utiliser.

Ne l'activez que pour les recalculs volumineux, comme le calcul des vecteurs de toute une table pour la première fois.

## Voir également

- [StudioEmbedder](StudioEmbedder.md)
- [Settings](Settings.md)
- [Definition](Definition.md)
- [Embedder](Embedder.md)
- [ProcessResult](ProcessResult.md)
- [Phrase](Phrase.md)
- [Limitation de débit](../rateLimit.md)
