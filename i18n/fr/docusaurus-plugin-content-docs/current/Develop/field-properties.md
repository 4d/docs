---
id: structure-fields
title: Champs
---

<!-- INCLUDE my.section.id.Desc -->

### Classe

![](../assets/en/Develop/inspector-class.png)

Cette propriété est disponible pour les champs de type **Objet** (dans les projets 4D uniquement). Elle vous permet de définir un **champ de type classe d'objet**, ce qui améliore la complétion de code, la vérification syntaxique et la validation d'exécution lors de la saisie de code impliquant des champs objet.

Vous pouvez saisir n'importe quel nom de classe valide dans cette propriété, y compris :

- des classes utilisateurs (par exemple `cs.MyClass`)
- des classes 4D intégrées (par exemple `4D.File`, `4D.Folder`)
- des classes [exposées](../Extensions/develop-components.md#sharing-of-classes) définies par les composants (par exemple `cs.MyComponent.MyClass`)

Si vous saisissez un nom de classe non valide, la saisie est rejetée.

:::note

Les [**classes non sérialisables**](../Concepts/dt_object.md#streaming-support) telles que les [classes du modèle de données ORDA](../ORDA/ordaClasses.md), la classe [FileHandle](../API/FileHandleClass.md), [WebServer](../API/WebServerClass.md)... ne peuvent pas être associées à des champs objets.

:::

Dans votre code, lors de l'affectation d'une valeur à un champ de type classe d'objet, 4D vérifie qu'elle appartient à la classe déclarée. Si ce n'est pas le cas ou si l'objet n'a pas de classe, une erreur est déclenchée. L'accès à des attributs inconnus entraîne également des erreurs de syntaxe.

Pour récupérer le nom de la classe associée lors de l'exécution, utilisez la propriété [`classID`](../API/DataClassClass.md#attributename), par exemple `ds.MyTable.MyField.classID`.

:::tip Article(s) de blog sur le sujet

[Typage plus strict des objets basés sur les classes](https://blog.4d.com/stricter-class-based-typing-for-objects/)

:::

### Classe `4D.Vector`

Si vous assignez la classe `4D.Vector` à un champ de type Objet, vous définissez un **champ vectoriel**. Ces champs stockent des vecteurs (ou *embeddings*) et peuvent être utilisés pour interroger les données à l'aide des fonctionnalités d'IA. Reportez-vous à la documentation de la [classe `4D.Vector`](../API/VectorClass.md) pour savoir comment effectuer des requêtes à l'aide de vecteurs.

Notez que le [composant **4D Embedding Studio**](https://corner.4d.com/component/4d-embedding-studio) peut vous aider à configurer et à mettre à jour vos champs 4D.Vector.

Lorsque vous assignez la classe `4D.Vector` à un champ de type Objet, une icône spécifique s'affiche pour indiquer le type du champ dans l'éditeur de structure : ![](../assets/en/Develop/ai-icon.png)

:::tip Article(s) de blog sur le sujet

[Indexation vectorielle en 4D : recherche par similarité plus rapide pour les champs vectoriels 4D](https://blog.4d.com/vector-indexing-in-4d-faster-similarity-search-for-4d-vector-fields)

:::

