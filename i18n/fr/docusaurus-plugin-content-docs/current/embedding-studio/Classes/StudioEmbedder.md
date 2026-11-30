---
id: studioembedder
title: StudioEmbedder
---

# StudioEmbedder

La classe `StudioEmbedder` effectue le rendu et l'embedding à la demande, résolus à partir des paramètres de Studio : une définition enregistrée fournit la phrase et le modèle, de sorte que le vecteur que vous calculez correspond à ceux stockés par [Process](Process.md). Rien n'est persisté. Utilisations typiques : construire le vecteur d'une requête de recherche, trouver des entités similaires à une entité donnée, ou prévisualiser le texte envoyé pour une entité.

Pour le pipeline complet de traitement par lots qui persiste les vecteurs sur les entités, voir [Process](Process.md).

## Propriétés

| Nom de propriété | Type                    | Description                                                                                          |
| ---------------- | ----------------------- | ---------------------------------------------------------------------------------------------------- |
| `settings`       | [Settings](Settings.md) | Les paramètres (vecteurs, taille des lots, options de validation des phrases). |
| `embedder`       | [Embedder](Embedder.md) | Le moteur qui appelle l'API. Sans état et remplaçable.                         |
| `options`        | Object                  | Objet d'options d'exécution.                                                                         |

## Constructeur de classe

| Nom de l'argument | Type                    | Description                                                                                                                    |
| ----------------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| *settings*        | [Settings](Settings.md) | Optionnel. S'il est omis, les paramètres sont chargés depuis le fichier par défaut `Settings/embeddings.json`. |
| *options*         | Object                  | Options d'exécution optionnelles. Prend en charge `embedder` pour l'injection.                                 |

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new($settings)
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new($settings; {embedder: $mockEmbedder})
```

## Fonctions

### render()

**render**(*entity* : 4D.Entity ; *definitionOrPhrase* : Variant) : Text

Retourne le texte que [`embed()`](#embed) envoie pour une entité (la phrase rendue par rapport à celle-ci). Aucun appel d'API, aucune persistance.

| Nom de l'argument       | Type                                                                                      | Description                                                                                                                                                                                                                                                                              |
| ----------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| *entity*                | 4D.Entity                                                                                 | L'entité par rapport à laquelle effectuer le rendu.                                                                                                                                                                                                                                      |
| *definitionOrPhrase*    | `Null`, [Phrase](Phrase.md), [Definition](Definition.md), Text, ou stub d'objet standard  | `Null` → résolution automatique via les paramètres (nécessite une correspondance unique). Text → compilé comme un `cs.EmbeddingStudio.Phrase` temporaire. Stub d'objet → voir [résolution des stubs](#stub-resolution). |
| Résultat de la fonction | Text                                                                                      | Le texte rendu.                                                                                                                                                                                                                                                                          |

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $text: Text
$text:=$studioEmbedder.render($student; $def)                        // use def's phrase
$text:=$studioEmbedder.render($student; cs.EmbeddingStudio.Phrase.new("Hi {firstName}"))
$text:=$studioEmbedder.render($student; "Student: {lastName}")       // raw template
$text:=$studioEmbedder.render($student)                              // auto-resolve
$text:=$studioEmbedder.render($student; {vectorName: "student_vector_1"})  // stub → saved definition's phrase
$text:=$studioEmbedder.render($student; {phrase: "Hi {firstName}"})        // ad-hoc stub → inline template
```

### embed()

**embed**(*input* : Variant ; *context* : Variant ; *model* : Text) : [cs.EmbeddingStudio.EmbedderResult](EmbedderResult.md)

Calcule un vecteur pour une entrée quelconque, sans rien persister.

| Nom de l'argument       | Type                                                                                                                  | Description                                                                                                                                       |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| *input*                 | Text ou 4D.Entity                                                                                                     | Text → l'embedding est calculé directement. Entity → la phrase est rendue puis l'embedding est calculé.                                           |
| *context*               | Text, [Phrase](Phrase.md), [Definition](Definition.md), modèle Text, stub d'objet standard, ou `Null`                 | Fournit la phrase et/ou le modèle selon *input*. Stub d'objet → voir [résolution des stubs](#stub-resolution).                                    |
| *model*                 | Text                                                                                                                  | Nom de modèle explicite optionnel. Utilisé lorsque *context* n'en contient pas.                                                                   |
| Résultat de la fonction | [EmbedderResult](EmbedderResult.md)                                                                                   | Le résultat de l'embedding (utilisez `.vector` pour obtenir le 4D.Vector).                                                                        |

Génère une erreur si aucun modèle ne peut être déterminé.

```4d
var $studioEmbedder:=cs.EmbeddingStudio.StudioEmbedder.new()
var $vector: 4D.Vector

// Text + model
$vector:=$studioEmbedder.embed("some text"; "text-embedding-3-small").vector

// Text + definition (picks up def.modelAlias)
$vector:=$studioEmbedder.embed("some text"; $def).vector

// Entity + definition (uses def.phrase + def.modelAlias)
$vector:=$studioEmbedder.embed($student; $def).vector

// Entity + phrase + explicit model
$vector:=$studioEmbedder.embed($student; $phrase; "text-embedding-3-small").vector

// Entity + ad-hoc template + model
$vector:=$studioEmbedder.embed($student; "Profile: {firstName} {lastName}"; "text-embedding-3-small").vector

// Entity alone (auto-resolve, only when exactly one def matches the dataclass)
$vector:=$studioEmbedder.embed($student).vector

// Entity + stub (deduces phrase + model from the matching saved definition)
$vector:=$studioEmbedder.embed($student; {vectorName: "student_vector_1"}).vector

// Entity + ad-hoc stub (phrase compiled inline, model taken from the stub)
$vector:=$studioEmbedder.embed($student; {phrase: "Hi {firstName}"; modelAlias: "text-embedding-3-small"}).vector

// Text + stub that only supplies the model
$vector:=$studioEmbedder.embed("some text"; {modelAlias: "text-embedding-3-small"}).vector
```

## Résolution des stubs {#stub-resolution}

`render()` et `embed()` acceptent tous deux un objet standard à la place d'une `Phrase`/`Definition`. Un stub est résolu de la même manière que [`Process`](Process.md#definition-resolution) résout son argument `definition`, le comportement est donc identique. Deux variantes sont prises en charge :

| Stub                                                         | Résolu en                                                                                                                                                                                                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `{vectorName: "..."}` (optionnellement `{dataclassName: "..."}`) | La **définition enregistrée** correspondante pour la dataclass de l'entité — en déduisant sa phrase (et, pour `embed`, son modèle). Ne résout rien lorsqu'il n'y a pas de correspondance unique.                          |
| `{phrase: "tpl {field}"}` ou `{template: "tpl {field}"}`     | Une `Phrase` **ad hoc** compilée à la volée ; rien n'est recherché. À associer à `{modelAlias: "..."}` pour fournir un modèle à `embed()`.                                                                                     |

Pour `embed()`, le modèle est déduit dans cet ordre : un `{modelAlias}` explicite sur le stub → le modèle d'une définition enregistrée correspondant au stub → l'argument *model* → la définition unique de l'entité. Un `{modelAlias}` explicite l'emporte toujours.

Contrairement à [`Process.process()`](Process.md#process-resolution), un stub n'est **pas** transformé en une toute nouvelle `Definition` à partir de ses champs — `StudioEmbedder` ne persiste rien, utilisez donc `{phrase}`/`{template}` pour les modèles ponctuels.

## Voir également

- [Process](Process.md)
- [Settings](Settings.md)
- [Definition](Definition.md)
- [Embedder](Embedder.md)
- [EmbedderResult](EmbedderResult.md)
- [Phrase](Phrase.md)
