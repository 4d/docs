---
id: settings
title: Settings
---

# Settings

La classe `Settings` est la configuration persistante du pipeline d'embedding. Elle charge et enregistre un fichier JSON (par défaut : `Settings/embeddings.json`, modifiable avec la variable d'environnement `EMBEDDINGS_SETTINGS_PATH`) contenant une liste d'entrées [Definition](Definition.md), une taille de lot et des options de validation des phrases.

## Propriétés

| Nom de propriété | Type                                      | Description                                                                                                                         |
| ---------------- | ----------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `definitions`    | Collection de [Definition](Definition.md) | Les définitions configurées.                                                                                                        |
| `batchSize`      | Entier                                    | Taille de lot utilisée par [Process.processEntitySelection](Process.md#processentityselection). Par défaut : `50`.                  |
| `phrase`         | Objet                                     | Options de validation des phrases (voir ci-dessous).                                                                                |
| `embedder`       | Objet                                     | Configuration optionnelle de l'embedder (voir ci-dessous).                                                                          |
| `file`           | 4D.File *(lecture seule)*                 | Le fichier sur lequel les paramètres sont chargés et enregistrés.                                                                   |

### Options de phrase

Transmises telles quelles à [Phrase.validate()](Phrase.md#validate) chaque fois que le pipeline valide une définition.

| Champ             | Type     | Par défaut | Description                                                          |
| ----------------- | -------- | ---------- | -------------------------------------------------------------------- |
| `allowRelations`  | Booléen  | `False`    | Autorise la notation pointée à travers les relations N:1 / 1:1.      |
| `allowCalculated` | Booléen  | `False`    | Autorise les attributs calculés dans les phrases.                    |
| `allowAlias`      | Booléen  | `False`    | Autorise les attributs alias dans les phrases.                       |
| `allowObject`     | Booléen  | `False`    | Autorise les attributs objet dans les phrases.                       |

> **Limite de l'invalidation.** Le suivi du dirty flag ne couvre que les champs scalaires directs de l'entité. Les champs accessibles uniquement via l'une de ces options — l'attribut d'une entité liée, une valeur calculée, un alias ou une sous-propriété d'un objet — ne marquent **pas** automatiquement l'entité comme dirty lorsqu'ils changent. Si de tels champs font partie d'une phrase et que leurs données sources changent, le vecteur ne sera pas recalculé, sauf si vous appelez explicitement `invalidateVectors()` ou utilisez `force: true` lors du traitement.

### Options de l'embedder

Contrôle la manière dont [Process](Process.md) construit son embedder. En l'absence de cette option, un `Embedder` par défaut est créé avec ses propres valeurs par défaut.

| Champ        | Type    | Par défaut | Description                                                                                                                                                                                                                                                                                                                                 |
| ------------ | ------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `className`  | Texte   | —          | Nom d'une classe de projet à instancier à la place de l'`Embedder` intégré. La classe doit exposer les fonctions `embed` et `embedBatch`. Si l'instanciation échoue ou si l'interface est absente, une erreur de diagnostic est consignée et l'`Embedder` par défaut est utilisé en repli.                                                  |
| `maxRetries` | Entier  | `3`        | Nombre de nouvelles tentatives en cas d'erreur de limitation de débit (transmis à `Embedder`).                                                                                                                                                                                                                                              |
| `backoffMs`  | Entier  | `500`      | Délai d'attente de base en ms, doublé à chaque nouvelle tentative (transmis à `Embedder`).                                                                                                                                                                                                                                                  |

Toute clé supplémentaire est transmise telle quelle au constructeur de la classe cible (intégrée ou personnalisée).

## Format de fichier

```json
{
  "batchSize": 50,
  "phrase": {
    "allowRelations": false,
    "allowCalculated": false,
    "allowAlias": false,
    "allowObject": false
  },
  "embedder": {
    "maxRetries": 5,
    "backoffMs": 200
  },
  "definitions": [
    {
      "dataclassName": "Students",
      "vectorName": "student_vector_1",
      "modelAlias": "text-embedding-3-small",
      "phrase": "Student {firstName} {lastName}",
      "autoInvalidate": true
    }
  ]
}
```

Chaque définition peut inclure `autoInvalidate` (`true` par défaut) pour contrôler l'invalidation automatique à l'enregistrement.

Le même fichier contient également la clé `scheduler` (voir [Scheduler](Scheduler.md#configuration)) ainsi que toute autre clé de premier niveau que vous ajoutez : `Settings` ne lit et ne réécrit que les clés listées ci-dessus et laisse les autres intactes.

Avec une classe d'embedder personnalisée :

```json
{
  "embedder": {
    "className": "MyCustomEmbedder"
  },
  "definitions": [...]
}
```

## Class constructor

Crée une instance de paramètres. Le fichier de configuration est chargé immédiatement.

| Nom de l'argument | Type    | Description                                                                                                                                                                                                                                                                                    |
| ----------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *file*            | 4D.File | Optionnel. Fichier à utiliser à la place de l'emplacement par défaut. La substitution s'applique à l'ensemble du process pour les accès ultérieurs aux paramètres. **Non pris en charge en mode 4D Remote** — ne le passez que lors d'une exécution en local ou sur le serveur.               |

Lorsque *file* est omis, l'emplacement par défaut est utilisé : `Settings/embeddings.json`, ou le chemin indiqué par la variable d'environnement `EMBEDDINGS_SETTINGS_PATH`.

```4d
// Default location
var $settings:=cs.EmbeddingStudio.Settings.new()

// Custom file (server / mono only)
var $settings:=cs.EmbeddingStudio.Settings.new(File("/some/path/custom.json"))
```

## Fonctions

### load()

**load**()

Recharge le fichier sous-jacent en mémoire, en écrasant l'état en mémoire. Un fichier manquant réinitialise les valeurs par défaut sans générer d'erreur.

Un fichier qui **existe mais ne peut pas être analysé** laisse également l'instance sur les valeurs par défaut, mais cela est mémorisé : une erreur est consignée et [`save()`](#save) refuse ensuite d'écrire, de sorte qu'un fichier mal formé n'est jamais remplacé silencieusement par les valeurs par défaut.

### save()

**save**() : Boolean

Sérialise l'état actuel en mémoire dans le fichier sous-jacent. Seules les clés que possède cette classe (`batchSize`, `phrase`, `embedder`, `definitions`) sont écrites — toutes les autres clés de premier niveau présentes dans le fichier (la configuration `scheduler`, les alias de modèles…) sont conservées telles quelles. Une clé dont la valeur est revenue à sa valeur par défaut est *supprimée* du fichier au lieu d'être écrite.

Les définitions sont fusionnées avec le contenu du fichier à cet instant, en utilisant l'instantané pris au moment du chargement comme ancêtre commun : deux éditeurs ouverts en même temps ne s'écrasent plus mutuellement leurs définitions.

| Résultat | Type    | Description                                                                                                         |
| -------- | ------- | ------------------------------------------------------------------------------------------------------------------- |
| result   | Boolean | `True` si l'écriture a eu lieu. `False` — rien n'est écrit — si le fichier n'a pas pu être lu lors du chargement.   |

```4d
$settings.definitions.push(cs.EmbeddingStudio.Definition.new("Students"; "student_vector_1"; "text-embedding-3-small"; "{firstName}"))
$settings.batchSize:=100
$settings.save()
```

### find()

**find**(*dataclassName* : Text ; *vectorName* : Text) : [Definition](Definition.md)

Recherche la définition enregistrée pour la paire dataclass/vecteur donnée.

| Argument                | Type                        | Description                                                  |
| ----------------------- | --------------------------- | ------------------------------------------------------------ |
| *dataclassName*         | Text                        | Nom de la dataclass.                                         |
| *vectorName*            | Text                        | Nom du champ vectoriel de cette dataclass.                   |
| Résultat de la fonction | [Definition](Definition.md) | La définition correspondante, ou `Null` si aucune ne correspond. |

```4d
var $def:=$settings.find("Students"; "student_vector_1")
```

### findAll()

**findAll**(*dataclassName* : Text) : Collection of [Definition](Definition.md)

Retourne toutes les définitions enregistrées configurées pour la dataclass donnée.

| Argument                | Type                                      | Description                                                                        |
| ----------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------- |
| *dataclassName*         | Text                                      | Nom de la dataclass.                                                               |
| Résultat de la fonction | Collection of [Definition](Definition.md) | Toutes les définitions correspondantes (collection vide si aucune ne correspond).  |

```4d
var $defs:=$settings.findAll("Students")
// → every Students definition; used by Process.process(ds.Students)
```

### invalidateVectors()

**invalidateVectors**() : Object

Appelle [`invalidateVectors()`](Definition.md#invalidatevectors) sur chaque définition de `definitions` et fusionne les résultats dans un seul objet de statut.

| Argument                | Type   | Description                                                                                                                 |
| ----------------------- | ------ | --------------------------------------------------------------------------------------------------------------------------- |
| Résultat de la fonction | Object | `{updated: Integer, skipped: Integer, errors: Collection of Text}` — cumulé sur l'ensemble des définitions.                 |

```4d
var $result:=cs.EmbeddingStudio.Settings.new().invalidateVectors()
// → { updated: 120; skipped: 0; errors: [] }
```

## Voir également

- [Definition](Definition.md)
- [Process](Process.md)
- [Phrase](Phrase.md)
