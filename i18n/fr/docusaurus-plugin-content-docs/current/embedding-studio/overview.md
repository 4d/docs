---
id: overview
title: 4D-Embedding-Studio
---

# 4D-Embedding-Studio

## Vue d'ensemble

4D Embedding Studio est un composant permettant de définir, traiter et maintenir des vecteurs d'embedding IA directement dans les entités de vos dataclasses 4D.

Vous pouvez utiliser le composant sans écrire une seule ligne de code : sélectionnez des attributs de vos dataclasses pour construire les phrases à vectoriser et spécifiez le modèle à utiliser. Pour chaque entité, le composant appelle l'API d'embedding et stocke les valeurs `4D.Vector` obtenues. Configurez le planificateur d'embedding pour (re)calculer les vecteurs de vos données à intervalles fixes ou à la demande.

Vous pouvez ensuite utiliser la fonctionnalité ORDA [`query()` par vecteur](https://developer.4d.com/docs/API/DataClassClass#query-by-vector-similarity) pour interroger vos données de manière sémantique.

Si vous souhaitez avoir plus de contrôle sur vos embeddings, le composant propose une API étendue qui vous permet de personnaliser chaque étape du processus de vectorisation des données, de gérer le planificateur et d'intégrer des fonctionnalités RAG (*Retrieval Augmented Generation*) hautes performances dans votre application 4D.


## Conditions requises

- [4D-AIKit](https://github.com/4d/4D-AIKit) (chargé automatiquement en tant que dépendance).
- Projet 4D (21 R5 ou ultérieur) avec la configuration suivante :
  - un alias de modèle valide
  - une dataclass avec un attribut `4D.Vector` (champ objet au niveau de la base de données).


## Démarrage rapide

**1. Ajoutez un champ de type Objet à la table et associez-le à la classe `4D.Vector`.**  
**2. Sélectionnez **Embedding Studio...** dans le menu **Développement** pour afficher la fenêtre Embedding Studio.**

![menu](../assets/en/embedding-studio/menu.png)

**3. Pour chaque attribut `4D.Vector` listé, écrivez une phrase descriptive basée sur les attributs de la dataclass.**  
Utilisez le menu contextuel pour insérer les attributs appropriés.  
Cette phrase sera vectorisée pour chaque entité.  
**4. Sélectionnez un alias de modèle (ou créez-en un nouveau).**  
**5. Sélectionnez "Exécuter maintenant" pour lancer la vectorisation de vos données ou configurez le planificateur.**


## Guide de l'utilisateur

### Configuration de la dataclass

Pour utiliser l'interface de 4D Embedding Studio, vous devez créer au moins un attribut objet associé à une classe `4D.Vector` dans votre datastore. Cette opération doit être effectuée au niveau de la base de données (seuls les attributs de stockage peuvent être des embeddings).

Dans l'éditeur de structure, ajoutez un champ Objet à la dataclass (table) dont vous souhaitez interroger les entités à l'aide de l'IA et saisissez ["4D.Vector" comme classe](https://developer.4d.com/docs/Develop/structure-fields#class).

#### Prise en charge du dirty flag {#dirty-flag-support}

Dans une application de production, les données sont rarement statiques. Si un embedding est basé sur la valeur d'un attribut qui a changé (par exemple la description d'un produit), il devient obsolète et peut ne plus être pertinent. Par défaut, 4D invalide automatiquement les embeddings concernés et les marque pour recalcul.

Si vous n'utilisez pas de champ dirty flag (voir ci-dessous), 4D remplace simplement tout vecteur invalidé par `Null`. Il n'est donc plus utilisé dans les recherches jusqu'à son prochain calcul. Cette option convient aux applications qui privilégient une cohérence stricte : il vaut mieux ne retourner aucun résultat que de s'appuyer sur un embedding qui ne correspond plus aux données actuelles.

Vous pouvez également ajouter à la structure un champ Booléen nommé `<vectorName>_dirty` (par exemple "myVector_dirty"). Dans ce cas, lorsqu'une mise à jour est nécessaire, ce champ est défini à `True` et le vecteur associé est conservé jusqu'à son recalcul. Votre application peut alors choisir de continuer à utiliser temporairement ce vecteur ou de l'exclure à l'aide d'un filtre sur `dirty = False`. Le flag est effacé automatiquement après un enregistrement réussi.
Cette stratégie favorise la continuité de service tout en vous permettant d'identifier précisément les vecteurs en attente de recalcul. Si votre logique métier exige un contrôle total, vous pouvez également désactiver l'invalidation automatique et gérer vous-même ce cycle de vie.

*Note : Certaines modifications, comme un changement de modèle, nécessitent que les vecteurs soient remplacés immédiatement.*


### Création d'un embedding

Lorsque vous sélectionnez **Embedding Studio...** dans le menu **Développement**, la fenêtre Embedding Studio s'affiche.

La liste située à gauche affiche tous les attributs de classe `4D.Vector` définis dans le datastore. Vous pouvez ajouter autant d'attributs vecteur que vous le souhaitez par dataclass.

Une coche (✓) dans la colonne Dirty Flag indique qu'un [champ booléen `<vectorName>_dirty`](#dirty-flag-support) est associé au champ vecteur.

**Note :** Toute modification de la structure de la base de données nécessite de redémarrer l'application 4D afin que 4D Embedding Studio liste des valeurs à jour.

#### Écriture d'une phrase descriptive

Pour créer ou modifier un embedding, sélectionnez l'attribut à configurer dans cette liste et écrivez la définition de l'embedding dans la zone "Phrase descriptive" située à droite. Utilisez le menu associé pour construire la phrase et ajouter des références aux attributs disponibles de la dataclass à l'aide de la syntaxe `{attribute_name}`.

La phrase doit construire un texte qui décrit l'entité comme le ferait un humain. L'embedding peut alors capturer la sémantique et pas seulement les valeurs des attributs.

Par exemple, pour une dataclass `Product` avec de nombreux attributs tels que le nom et la catégorie, vous pourriez écrire :
"The {name} product is a {category} from the {brand} brand. Description: {description}. Key features: {features}."

![menu](../assets/en/embedding-studio/studio-interface.png)


### Sélection d'un modèle

Une fois votre attribut vecteur défini, choisissez le modèle à utiliser pour générer l'embedding. La liste des modèles comprend les **alias de modèle** que vous avez définis dans les [Propriétés du projet](https://developer.4d.com/docs/settings/ai#model-aliases).

Le choix du modèle est important car il détermine la pertinence et la qualité de vos embeddings. Vous devrez également fournir ce modèle à chaque requête sur les données de la dataclass afin que la comparaison soit effectuée avec le même modèle.

### Invalider automatiquement à l'enregistrement

Lorsque cette option est cochée (par défaut), les embeddings sont automatiquement invalidés lorsqu'au moins l'un des attributs de leur définition a été modifié et que l'entité a été enregistrée avec succès.

Vous pouvez toutefois souhaiter gérer l'invalidation de manière personnalisée à l'aide de l'[API de 4D Embedding Studio](#api-guide). Dans ce cas, décochez cette option pour désactiver le mécanisme automatique.

### Calcul des embeddings

Les embeddings sont calculés en envoyant une requête au modèle d'IA, qui retourne alors le résultat de la vectorisation, lequel est ensuite stocké dans l'attribut `4D.Vector` de la dataclass. 4D gère automatiquement cette opération et l'optimise en ne calculant que les vecteurs nécessaires. Chaque vecteur est traité indépendamment. Ainsi, une erreur sur un élément n'interrompt pas le recalcul des autres. Les éléments en échec seront automatiquement retentés lors de la prochaine exécution. Les recalculs sont effectués de manière asynchrone, sans bloquer les utilisateurs.

Ces calculs peuvent être effectués **à la demande** ou **planifiés à intervalles réguliers** à l'aide du planificateur du composant 4D Embedding Studio.

**Note :** Vous pouvez également personnaliser les calculs d'embeddings par dataclass ou par entité à l'aide de l'[API de 4D Embedding Studio](#api-guide).

#### À la demande

Pour lancer un calcul d'embeddings, sélectionnez **Exécuter maintenant** dans le menu situé en bas de la fenêtre 4D Embedding Studio. Cet élément est désactivé si le datastore ne contient aucun embedding à calculer. Une fois le calcul lancé, vous pouvez sélectionner **Annuler l'exécution** à tout moment.

#### Planificateur

Vous pouvez configurer le planificateur du composant 4D Embedding Studio afin d'ajuster la fréquence de calcul aux besoins de votre application.

**Important :** Le planificateur nécessite un process worker 4D pour s'exécuter. Vous pouvez le démarrer manuellement à des fins de test (bouton **Démarrer maintenant** dans la boîte de dialogue du planificateur), mais pour vous assurer qu'un worker est disponible à chaque ouverture de l'application, vous devez le configurer. Vous pouvez soit :
- sélectionner l'option **Exécuter la méthode "On Host Database Event" des composants** dans les [Propriétés du projet](https://developer.4d.com/docs/settings/security#options)
- soit écrire le code suivant dans votre code de démarrage :

```4d
  //at startup
cs.EmbeddingStudio.Scheduler.me.start()
```

Le planificateur permet de définir l'intervalle de temps entre deux calculs. Sélectionnez l'onglet correspondant à vos besoins et cliquez sur **Enregistrer**.
- **Jamais** : le planificateur est désactivé et ne s'exécute jamais
- **À intervalle régulier** : définit l'intervalle de temps entre chaque calcul à partir d'une heure donnée.
- **Une fois par jour** : le calcul a lieu chaque jour à une heure précise.


### Construction de requêtes avec des embeddings

Une fois les embeddings définis dans votre datastore, vous pouvez commencer à [interroger vos dataclasses à l'aide de fonctionnalités basées sur l'IA](https://developer.4d.com/docs/API/DataClassClass#query-by-vector-similarity). Vous devez simplement vous assurer d'utiliser le même modèle pour la définition de votre embedding et dans la chaîne de requête.

Par exemple, en supposant que :

• vous avez défini un attribut `4D.Vector` nommé "product_vector" dans la dataclass Products à l'aide d'une phrase : "The {name} is in the {category} category. It has these {features} features and can be used for {usage}."  
• vous souhaitez trouver les produits qui "can be used safely outside".

Vous pouvez écrire :

```4d
// Retrieve the model alias from the embedding definition, configured in 4D Embedding Studio
var $settings:=cs.EmbeddingStudio.Settings.new()
var $definition:=$settings.find("Products"; "product_vector")

// Compute the vector of the query with the same model
var $result:=cs.EmbeddingStudio.StudioEmbedder.new().embed("products that can be used safely outside"; $definition)
var $vector:=$result.vector

  //search with default metric (cosine)
var $products:=ds.Products.query("product_vector > :1 order by product_vector desc"; {vector : $vector})

```

Si vous utilisez un champ dirty, ajoutez simplement un critère pour exclure les vecteurs en attente de recalcul :

```4d
var $products:=ds.Products.query("product_vector > :1 and product_vector_dirty = false order by product_vector desc"; {vector : $vector})
```


## Guide de l'API {#api-guide}

### Démarrage rapide

**1. Configurez vos vecteurs** dans `Settings/embeddings.json` :

```json
{
  "batchSize": 50,
  "definitions": [
    {
      "dataclassName": "Students",
      "vectorName": "student_vector_1",
      "modelAlias": "text-embedding",
      "phrase": "Student {firstName} {lastName}, enrolled in {program}",
      "autoInvalidate": true
    }
  ]
}
```

**2. Exécutez le pipeline complet** (toutes les définitions, tous les enregistrements) :

```4d
var $p:=cs.EmbeddingStudio.Process.new()
var $r:=$p.process()

If ($r.success)
    ALERT("Updated "+String($r.entitiesUpdated)+" entities in "+String($r.duration)+" ms")
End if
```

**3. Traitez une seule entité à l'enregistrement** (par exemple dans un trigger ou un hook REST) :

```4d
var $p:=cs.EmbeddingStudio.Process.new()
$p.processEntity($entity)
```



### Référence des classes

| Classe | Description |
|---|---|
| [Process](Classes/Process.md) | Orchestrateur principal — point d'entrée de toutes les opérations par lot et par entité. |
| [Scheduler](Classes/Scheduler.md) | Planificateur de recalcul automatisé — tâche en arrière-plan, forçage/annulation et état d'exécution. |
| [StudioEmbedder](Classes/StudioEmbedder.md) | Génère le rendu et calcule des embeddings à la demande à partir de vos définitions enregistrées — par exemple pour construire le vecteur d'une requête de recherche. Rien n'est persisté. |
| [Settings](Classes/Settings.md) | Charge et enregistre le fichier de configuration `embeddings.json`. |
| [Definition](Classes/Definition.md) | Décrit un champ vecteur : dataclass, nom du champ, alias de modèle et modèle de phrase. |
| [Embedder](Classes/Embedder.md) | Surcouche légère de l'API d'embeddings d'AIKit avec logique de nouvelle tentative/backoff. |
| [EmbedderResult](Classes/EmbedderResult.md) | Wrapper typé normalisant les réponses de l'API — vecteurs, métriques d'utilisation, état de la limitation de débit. |
| [ProcessResult](Classes/ProcessResult.md) | Retourné par chaque fonction de traitement par lot — statistiques et détail des erreurs. |
| [ProcessError](Classes/ProcessError.md) | Entrée typée dans `ProcessResult.errors` — scope, severity, code, ref, message, retryable. |
| [ProcessErrorCode](Classes/ProcessErrorCode.md) | Catalogue singleton des codes d'erreur exploitables par machine, avec leur sévérité et leur caractère réessayable par défaut. |
| [Phrase](Classes/Phrase.md) | Moteur de modèles `{variable}` léger utilisé pour construire du texte à partir des attributs d'une entité. |



### Voir aussi

Article de blog : [Vectorize your data effortlessly with 4D Embedding Studio](https://blog.4d.com/vectorize-your-data-effortlessly-with-4d-vector-studio)
