---
id: definition
title: Définition
---

# Définition

La classe `Definition` décrit comment un champ vectoriel d'une dataclass doit être calculé : quelle dataclass, quel champ vectoriel, quel alias de modèle et quel modèle de texte ([Phrase](Phrase.md)) utiliser pour générer le texte de chaque entité.

Une collection de ces définitions est ce que [Settings](Settings.md) persiste.

## Propriétés

| Nom de propriété | Type                | Description                                                                              |
| ---------------- | ------------------- | ---------------------------------------------------------------------------------------- |
| `dataclassName`  | Text                | Nom de la dataclass cible.                                                               |
| `vectorName`     | Text                | Nom du champ `4D.Vector` de cette dataclass.                                             |
| `modelAlias`     | Text                | Alias du modèle d'embedding (par exemple `"text-embedding-3-small"`).                    |
| `phrase`         | [Phrase](Phrase.md) | Modèle compilé utilisé pour construire le texte qui sera vectorisé.                      |
| `autoInvalidate` | Boolean             | Contrôle l'invalidation automatique lors de l'enregistrement d'une entité. Défaut : `True`. |

## Constructeur de classe {#class-constructor}

Crée une définition.

| Nom de l'argument | Type | Description                                                                                          |
| ----------------- | ---- | ---------------------------------------------------------------------------------------------------- |
| *dataclassName*   | Text | Nom de la dataclass cible.                                                                           |
| *vectorName*      | Text | Nom du champ vectoriel cible.                                                                        |
| *modelAlias*      | Text | Alias du modèle d'embedding.                                                                         |
| *phraseTemplate*  | Text | Modèle de phrase avec des espaces réservés `{field}` — compilé en [Phrase](Phrase.md).               |

```4d
var $def:=cs.EmbeddingStudio.Definition.new(\
	"Students"; \
	"student_vector_1"; \
	"text-embedding-3-small"; \
	"Student {firstName} {lastName}")
```

## Propriétés calculées

### hasDefinition

**hasDefinition** : Boolean *(lecture seule)*

Retourne `True` si au moins un modèle ou un modèle de phrase a été défini. Une définition sans l'un ni l'autre n'a aucun contenu à traiter.

```4d
If ($def.hasDefinition)
    // worth validating further
End if
```

## Fonctions

### validate()

**validate**( *settings* : Settings ) : Object

Valide la définition par rapport au modèle du datastore actif et aux modèles d'embedding connus. Toutes les erreurs sont collectées avant le retour — le résultat décrit toujours l'ensemble des problèmes détectés.

| Argument                | Type                            | Description                                                                                                  |
| ----------------------- | ------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| *settings*              | [Settings](Settings.md) \| Null | Utilisé pour transmettre les options de validation des phrases. Passez `Null` pour ignorer ces options.      |
| Résultat de la fonction | Object                          | `{success: Boolean, errors: Collection}` où chaque erreur est `{field: Text, message: Text}`.                |

Vérifications effectuées dans l'ordre :

| Vérification                                          | Valeur de `field` |
| ----------------------------------------------------- | ----------------- |
| `dataclassName` n'est pas vide                        | `"dataclassName"` |
| `vectorName` n'est pas vide                           | `"vectorName"`    |
| `modelAlias` est défini et reconnu                    | `"modelAlias"`    |
| La dataclass existe dans `ds`                         | `"dataclassName"` |
| Le champ vectoriel existe                             | `"vectorName"`    |
| Le type du champ est `4D.Vector`                      | `"vectorName"`    |
| Le modèle de phrase n'est pas vide                    | `"phrase"`        |
| Les clés de la phrase se résolvent dans la dataclass  | `"phrase"`        |

Les deux premières vérifications (identité) retournent immédiatement en cas d'échec ; les autres s'accumulent afin que tous les problèmes soient signalés en une seule passe.

```4d
var $result:=$def.validate(cs.EmbeddingStudio.Settings.new())

If (Not($result.success))
    var $err : Object
    For each ($err; $result.errors)
        TRACE  // $err.field, $err.message
    End for each
End if
```

### invalidateVectors()

**invalidateVectors**() : Object

Marque toutes les entités déjà calculées pour un nouveau calcul d'embedding, ce qui force une reconstruction complète à la prochaine exécution. Seules les entités qui possèdent déjà une valeur vectorielle sont traitées — les entités dont le vecteur est `Null` sont ignorées.

Utile pendant le développement ou après un changement de modèle ou de phrase pour déclencher une reconstruction propre de tous les vecteurs.

La stratégie dépend de l'existence d'un champ compagnon `_dirty` sur la dataclass :

| Champ compagnon `_dirty` | Action effectuée                                                         |
| ------------------------ | ------------------------------------------------------------------------ |
| Présent                  | Définit `<vectorName>_dirty` à `True` — le vecteur n'est pas modifié     |
| Absent                   | Met le champ vectoriel à `Null`                                          |

| Argument                | Type   | Description                                                        |
| ----------------------- | ------ | ------------------------------------------------------------------ |
| Résultat de la fonction | Object | `{updated: Integer, skipped: Integer, errors: Collection of Text}` |

- `updated` — nombre d'entités marquées avec succès
- `skipped` — nombre d'entités qui n'ont pas pu être enregistrées
- `errors` — une entrée par échec d'enregistrement, au format `"DataclassName: statusText"`

```4d
var $result:=$def.invalidateVectors()

If ($result.skipped > 0)
    var $e : Text
    For each ($e; $result.errors)
       // $e
    End for each
End if
// → { updated: 42; skipped: 0; errors: [] }
```

### toObject()

**toObject**() : Object

Retourne un objet simple adapté à la persistance JSON. La phrase est aplatie en son texte de modèle.

| Argument                | Type   | Description                                                                                                                  |
| ----------------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------- |
| Résultat de la fonction | Object | `{version, dataclassName, vectorName, modelAlias, phrase, autoInvalidate}` où `phrase` est la chaîne du modèle.              |

```4d
$def.toObject()
// → { version: 0; dataclassName: "Students"; vectorName: "student_vector_1";
//     modelAlias: "text-embedding-3-small"; phrase: "Student {firstName} {lastName}";
//     autoInvalidate: true }
```

## Invalidation automatique {#automatic-invalidation}

`autoInvalidate` contrôle si l'invalidation automatique à l'enregistrement est activée pour cette définition.

- `True` (défaut) : lorsque des attributs pertinents changent lors de l'enregistrement d'une entité, les vecteurs sont automatiquement invalidés.
- `False` : l'invalidation automatique à l'enregistrement est ignorée pour cette définition.

Ce paramètre n'affecte pas l'invalidation manuelle via `invalidateVectors()`.

## Convention du dirty flag {#dirty-flag-convention}

Le pipeline de [Process](Process.md) recalcule une entité lorsque le vecteur cible est `Null`, ou lorsqu'un champ frère `<vectorName>_dirty` existe sur la dataclass et vaut `True`.

La déclaration du dirty flag est facultative — en son absence, seul le cas du vecteur `Null` déclenche un nouveau calcul. Lorsqu'il est présent, il est automatiquement réinitialisé lors d'un enregistrement réussi.

## Voir également

- [Settings](Settings.md)
- [Process](Process.md)
- [Phrase](Phrase.md)
