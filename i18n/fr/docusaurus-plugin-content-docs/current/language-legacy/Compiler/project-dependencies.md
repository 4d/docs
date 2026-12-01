---
id: project-dependencies
title: Project dependencies
slug: /commands/project-dependencies
displayed_sidebar: docs
---

<!--REF #_command_.Project dependencies.Syntax-->**Project dependencies** ( {*projectFile* : 4D.File} ) : Object<!-- END REF-->
<!--REF #_command_.Project dependencies.Params-->
<div class="no-index">

| Paramètres  | Type    |         | Description                                                                                                                              |
| ----------- | ------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| projectFile | 4D.File | &#8594; | Fichier .4DProject ou .4dz dont les dépendances doivent être résolues. Si omis, le projet courant est utilisé.                           |
| Résultat    | Object  | &#8592; | Objet contenant le fichier du projet racine et ses dépendances dans l'ordre de compilation.                                              |

</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historique</summary>

| Release | Modifications |
| ------- | ------------- |
| 21 R6   | Ajout         |

</details>
</div>

## Description

**Project dependencies**<!--REF #_command_.Project dependencies.Summary--> retourne les dépendances du projet courant, ou les dépendances du fichier projet passé dans *projectFile*.<!-- END REF--> Les dépendances sont retournées dans l'ordre requis pour [les compiler](../../Project/compiler.md#compile-components) avant le projet racine.

La commande utilise le [fichier `dependencies.json`](../../Project/components.md#dependenciesjson) du projet pour déterminer l'ordre des dépendances. Dans un graphe de dépendances où plusieurs composants dépendent du même composant, la dépendance partagée n'est retournée qu'une seule fois, et avant ses dépendants. Les cycles de dépendances n'empêchent pas la commande de retourner un résultat ; ils sont signalés sous forme de warnings.

:::note

La commande ne récupère, ne télécharge et n'installe pas les dépendances. La récupération des dépendances reste de la responsabilité du gestionnaire de dépendances.

:::

La commande génère une [erreur 4D standard](../../Concepts/error-handling.md) si le fichier `dependencies.json` du projet racine existe mais ne peut pas être lu, contient du JSON invalide ou possède une structure de manifeste invalide (ces erreurs ne sont pas retournées dans la collection `errors` d'une dépendance).

## Résultat

L'objet retourné par **Project dependencies** contient les propriétés suivantes :

| Propriété                | Type            | Description                                                                                                                                                                                                                                                                      |
| ------------------------ | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| projectFile              | 4D.File ou Null | Fichier du projet racine à compiler en dernier (`.4DProject` ou `.4dz`). Même valeur que celle passée dans le paramètre *projectFile*, ou fichier du projet courant si omis. `Null` si aucun n'a été trouvé.                                                                     |
| dependencies             | Collection      | Dépendances dans l'ordre requis pour la compilation. Chaque dépendance n'est listée qu'une seule fois.                                                                                                                                                                           |
| dependencies[].projectFile | 4D.File ou Null | Fichier `.4DProject` ou `.4dz` de la dépendance. `Null` si la dépendance n'est pas disponible.                                                                                                                                                                                |
| dependencies[].name      | Text            | Nom du projet de la dépendance.                                                                                                                                                                                                                                                  |
| dependencies[].errors    | Collection      | Erreurs pour cette dépendance. Elles peuvent décrire un composant corrompu ou invalide, un échec réseau lors de sa récupération, ou un dossier de composant manquant.                                                                                                             |
| dependencies[].warnings  | Collection      | Problèmes non bloquants de la dépendance. Cette propriété n'est retournée que si au moins un warning est présent. Les warnings peuvent signaler des incohérences, des cycles de dépendances et des warnings enregistrés par le gestionnaire de dépendances.                      |

:::tip Article de blog associé

[Compile 4D project dependencies in the right order using code](https://blog.4d.com/compile-4d-project-dependencies-in-the-right-order-using-code)

:::

## Exemple

Compiler les dépendances interprétées dans l'ordre requis, puis compiler le projet racine en déclarant ces dépendances comme composants :

```4d
var $dependency : Object

// Résoudre les dépendances du projet courant dans l'ordre de compilation
var $deps:=Project dependencies

// Compiler chaque dépendance disponible avant le projet qui l'utilise
For each ($dependency; $deps.dependencies)	
		// Ignorer les dépendances qui n'ont pas pu être résolues ou qui comportent des erreurs.
	If (($dependency.projectFile#Null) && \
		($dependency.errors=Null) && \
		($dependency.projectFile.extension=".4DProject"))
		
		$options:={components: $dependency.components; targets: ["x86_64_generic"]}
		
		var $result:=Compile project($dependency.projectFile; $options)
		
		If (Not($result.success))
			ALERT("Failed to compile dependency: "+$dependency.name)
			return 
		End if 
		
	End if 
End for each 

// Compiler le projet racine
var $options:={components: $deps.dependencies; targets: ["x86_64_generic"]}
$result:=Compile project($deps.projectFile; $options)
If ($result.success)
	ALERT("Project compiled successfully.")
Else 
	ALERT("Failed to compile the root project.")
End if  

```

## Voir aussi

[Compile project](../commands/compile-project)  
[COMPONENT LIST](../commands/component-list)  
[Gestion des dépendances du projet](../../Project/components.md#monitoring-project-dependencies-monitoring-project-dependencies)

## Propriétés

|  |  |
| --- | --- |
| Numéro de commande | 1868 |
| Thread safe | yes |

