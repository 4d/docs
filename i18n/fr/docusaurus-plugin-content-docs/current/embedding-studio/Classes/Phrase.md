---
id: phrase
title: Phrase
---

# Phrase

La classe `Phrase` est un moteur de modèles léger : un modèle de phrase contenant des marqueurs `{variable}` est compilé une seule fois, puis rendu efficacement à partir de différents objets de données.

## Propriétés

| Nom de propriété | Type       | Description                                                                                                                                       |
| ---------------- | ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `template`       | Text       | Calculée — retourne la chaîne du modèle d'origine.                                                                                                |
| `keys`           | Collection | Calculée — retourne les noms de variables trouvés dans le modèle, les clés en notation pointée étant reconstituées sous forme de chaînes. |

## Class constructor

Compile un modèle de phrase. La compilation parcourt le modèle une seule fois et en extrait les parties statiques et les chemins des variables.

| Nom de l'argument | Type | Description                                                         |
| ----------------- | ---- | ------------------------------------------------------------------- |
| *template*        | Text | Chaîne du modèle contenant des marqueurs `{variable}`. |

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("Hello {firstName}, you study at {schoolName}.")
$tpl.keys // → ["firstName"; "schoolName"]
```

## Fonctions

### render()

**render**(*data* : Object) : Text

Rend le modèle compilé en remplaçant les variables par les valeurs de *data*. Les clés manquantes produisent une chaîne vide.

| Argument                | Type   | Description                                                                                                       |
| ----------------------- | ------ | ----------------------------------------------------------------------------------------------------------------- |
| *data*                  | Object | Un objet simple ou une 4D.Entity dont les champs fournissent les valeurs des variables. |
| Résultat de la fonction | Text   | Le texte rendu.                                                                                                   |

```4d
var $text:=$tpl.render({firstName: "Alice"; school: {name: "MIT"}})
// → "Hello Alice, you study at MIT."

// Works directly on entities
$text:=$tpl.render(ds.Students.first())
```

### validate()

**validate**(*dataclass* : 4D.DataClass ; *options* : Object) : Object

Vérifie que toutes les clés de la phrase peuvent être résolues par rapport à la dataclass donnée. Parcourt les chemins en notation pointée à travers les relations N:1 / 1:1.

| Argument                | Type                         | Description                                                                                                                         |
| ----------------------- | ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| *dataclass*             | 4D.DataClass | La dataclass par rapport à laquelle valider.                                                                        |
| *options*               | Object                       | Indicateurs de validation facultatifs (voir ci-dessous). Tous valent `False` par défaut — type storage uniquement. |
| Résultat de la fonction | Object                       | `{success: Boolean, errors: Collection of {key, message}}`.                                                                         |

#### Options

| Champ             | Type    | Par défaut | Description                                                                                  |
| ----------------- | ------- | ---------- | -------------------------------------------------------------------------------------------- |
| `allowRelations`  | Boolean | `False`    | Autorise les chemins en notation pointée à travers les relations N:1 / 1:1. |
| `allowCalculated` | Boolean | `False`    | Autorise les attributs calculés.                                                             |
| `allowAlias`      | Boolean | `False`    | Autorise les attributs alias.                                                                |

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("{firstName} at {school.name}")

// Storage-only validation — fails because {school.name} uses a relation
var $v:=$tpl.validate(ds.Students)
// $v.success → False
// $v.errors → [{key: "school.name"; message: "..."}]

// Allow relations
$v:=$tpl.validate(ds.Students; {allowRelations: True})
// $v.success → True
```

#### Formes rejetées {#rejected-shapes}

Quelles que soient les options :

- Les attributs qui n'existent pas dans la dataclass.
- Les attributs dont l'ID de classe est `4D.Vector`.
- Les relations 1:N (`relatedEntities`) en tant que clé finale.
- Les segments intermédiaires qui ne sont pas des relations (lorsque la notation pointée est utilisée).

### attributes()

**attributes**(*dataclass* : 4D.DataClass) : Collection

Résout chaque clé de la phrase par rapport à *dataclass* et retourne une collection ordonnée d'objets descripteurs d'attributs ORDA, un par clé, dans le même ordre que `.keys`. Pour les chemins en notation pointée, traverse les relations N:1 pour atteindre l'attribut final. Ajoute `Null` pour toute clé dont le chemin ne peut pas être résolu (attribut inconnu ou segment intermédiaire qui n'est pas une relation).

| Argument                | Type                         | Description                                                                        |
| ----------------------- | ---------------------------- | ---------------------------------------------------------------------------------- |
| *dataclass*             | 4D.DataClass | La dataclass par rapport à laquelle résoudre les attributs.        |
| Résultat de la fonction | Collection                   | Collection ordonnée d'objets attribut ORDA (ou `Null`). |

Chaque entrée résolue est un descripteur d'attribut ORDA avec `.name`, `.kind`, etc. — voir [DataClass.attributeName](https://developer.4d.com/docs/API/DataClassClass#attributename).

```4d
var $tpl:=cs.EmbeddingStudio.Phrase.new("{firstName} graduated from {school.name}")
var $attrs:=$tpl.attributes(ds.Students)
// $attrs[0].name → "firstName"   $attrs[0].type → "string"
// $attrs[1].name → "name"        $attrs[1].type → "string"   (from School dataclass)
// $attrs[1] is Null if school.name could not be resolved
```

## Voir également

- [Definition](Definition.md) — contient une `Phrase`.
- [StudioEmbedder.render()](StudioEmbedder.md#render) — rend une phrase pour une entité, sans persistance.
