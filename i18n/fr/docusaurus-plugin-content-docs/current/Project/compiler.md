---
id: compiler
title: Compilation
---

Vous pouvez compiler vos projets, c'est-à-dire traduire toutes vos méthodes en langage machine. La compilation d'un projet permet de vérifier la cohérence du code et d'accélérer son exécution, mais aussi de masquer le code dans son intégralité. La compilation est une étape indispensable, entre le développement de projets avec 4D et leur déploiement en tant qu'applications autonomes.

## Compiler

La compilation est gérée depuis votre application 4D et est entièrement automatique.

> Sur macOS, la compilation nécessite l'installation d'`Xcode`. Consultez [cette section](#silicon-compiler) pour plus d'informations sur ce pré-requis.

1. Ouvrez la fenêtre de compilation en sélectionnant la commande **Compilateur...** dans le menu **Développement** ou le bouton **Compilateur** de la barre d'outils.

   ![](../assets/en/Project/compilerWin1.png)

   ![](../assets/en/Project/comp1.png)

> Vous pouvez également lancer directement la compilation en sélectionnant l'élément de menu **Lancer la compilation** dans le menu **Développement**.

2. Cliquez sur le bouton **Compiler** pour lancer la compilation à l'aide des [paramètres de compilation](#compiler-settings) courants.

Si aucune erreur n'est détectée, la compilation démarre et le message "Compilation successful" s'affiche au bas de la fenêtre lorsque la compilation est terminée :

![](../assets/en/Project/success.png)

Vous pouvez immédiatement [exécuter votre application en mode compilé](#run-compiled) et identifier sa rapidité.

Si des erreurs sont détectées, le process est stoppé et le message "Compilation failed" s'affiche. La zone d'information de la fenêtre affiche les noms des méthodes et les numéros de ligne concernés dans une liste hiérarchique :

![](../assets/en/Project/compilerWin2.png)

Double-cliquez sur chaque erreur détectée pour ouvrir la méthode ou la classe concernée directement dans l'éditeur de code 4D. La ligne contenant l'erreur est mise en évidence et le type d'erreur est affiché dans la zone syntaxique de la fenêtre.

Utilisez les commandes **Erreur précédente** / **Erreur suivante** du menu **Méthode** pour naviguer d'une erreur à l'autre.

Le nombre d'erreurs trouvées lors de vos premières compilations peut être déconcertant, mais ne vous laissez pas décourager. Vous découvrirez rapidement qu'elles proviennent souvent de la même source, à savoir la non-conformité avec certaines conventions du projet. Le compilateur fournit toujours un [diagnostic précis](#error-file) des erreurs afin de vous aider à les corriger.

:::note

La compilation nécessite une [licence adéquate](../Admin/licenses.md). Sans cette licence, il n'est pas possible d'effectuer une compilation (les boutons sont désactivés). Néanmoins, il est toujours possible de vérifier la syntaxe et de générer des méthodes de typage.

:::

### Compilation des composants

<details><summary>Historique</summary>

| Release | Modifications |
| ------- | ------------- |
| 21 R5   | Ajout         |

</details>

Lors du développement de votre application, vous pouvez compiler les composants utilisés par le projet hôte directement à partir de ce dernier, sans avoir à les ouvrir séparément. Lorsque le projet hôte contient un ou plusieurs composants *éligibles* (voir [Conditions requises](#requirements) ci-dessous), un menu supplémentaire s'affiche dans la fenêtre du compilateur. Ce menu vous permet de sélectionner le ou les projet(s) que vous souhaitez compiler :

- uniquement le projet hôte (par défaut)
- le projet hôte et tous ses composants éligibles
- un seul composant parmi la liste de tous les composants éligibles.

![](../assets/en/Project/compile-component.png)

:::note

Vous pouvez ouvrir la fenêtre « Compilateur » à partir de la section **Méthodes > Méthodes des composants** de l'Explorateur : cliquez avec le bouton droit sur le nom d'un composant éligible et sélectionnez **Compilateur...** dans le menu contextuel.

:::

La liste des composants en cours de compilation s'affiche dans la fenêtre du compilateur. Si une erreur est détectée dans un composant, sa compilation est interrompue, mais le processus se poursuit pour les autres composants.

- Les composants comportant au moins une erreur peuvent être dépliés pour afficher la liste des erreurs et apparaissent **en gras**.
- Les composants comportant au moins un warning peuvent être dépliés pour afficher la liste des warnings.
- Les composants ne comportant aucune erreur ne peuvent pas être dépliés.

:::note

Si vos composants doivent être compilés selon un ordre de dépendance, pensez à utiliser la commande [`Project dependencies`](../commands/project-dependencies) avec la commande [`Compile project`](../commands/compile-project) afin d'organiser une séquence de compilation ordonnée des composants.

:::

#### Conditions requises

Pour pouvoir être compilé à partir du projet hôte, un composant doit respecter les exigences suivantes :

- le composant utilise l'[architecture projet](../Project/architecture.md),
- le [code interprété](../Concepts/interpreted.md) du composant est disponible et le composant ne [fonctionne pas en mode compilé](#run-compiled),
- Le composant utilise des déclarations de [typage direct](#enabling-direct-typing).

:::note

Le menu supplémentaire ne s'affiche pas si le projet ne contient aucun composant éligible.

:::

#### Fonctionnalités et paramètres du compilateur

Toutes les fonctionnalités disponibles dans la fenêtre du compilateur sont appliquées au(x) composant(s) sélectionné(s) : **Compiler**, **Vérifier la syntaxe**, **Effacer le code compilé**.

Les [paramètres](../settings/) ne peuvent pas être modifiés lorsqu'un composant est sélectionné (le bouton est grisé).

Les [paramètres](../settings/) de chaque composant sont pris en compte lors de la compilation, à l'exception des [options de génération des fichiers d'erreurs et des fichiers de symboles](#compilation-options) : les paramètres du projet hôte prévalent sur les options du composant. Lorsqu'ils sont activés, le [fichier d'erreurs et d'avertissements](#error-file) ainsi que le [fichier de symboles](#symbol-file) de chaque composant sont stockés dans le [dossier **Logs** du projet hôte](../Project/architecture.md#logs), au sein d'un dossier dédié (le nom du dossier correspond au nom du composant).

Lorsque vous lancez une compilation ou une vérification syntaxique, tous les projets traités s'affichent dans la fenêtre du compilateur. Si des erreurs ou des warnings sont détectés, ils s'affichent sous forme de listes hiérarchiques sous le projet correspondant. Les projets contenant des erreurs sont affichés en **gras** :

![](../assets/en/Project/compile-components-errors.png)

## Exécuter en compilé

Une fois le projet compilé, il est possible de passer du [mode interprété au mode compilé](Concepts/interpreted.md), et vice versa, à tout moment et sans avoir à quitter l'application 4D (sauf si le code interprété a été supprimé). Pour ce faire, utilisez les commandes **Redémarrer en interprété** et **Redémarrer en compilé** du menu **Exécution**. La [boîte de dialogue d'ouverture de projet ](GettingStarted/creating.md#options) de 4D permet également de choisir le mode interprété ou compilé au lancement du projet.

Lorsque vous passez d'un mode à l'autre, 4D ferme le mode courant et ouvre le nouveau. Cela équivaut à quitter et à rouvrir l'application. Chaque fois que vous passez d'un mode à l'autre, 4D exécute les deux méthodes base suivantes (si elles sont spécifiées) dans cet ordre : `On Exit` -> `On Startup`.

Si vous modifiez votre projet en mode interprété, vous devez le recompiler pour que vos modifications soient prises en compte en mode compilé.

## Caractéristiques de la fenêtre du compilateur

En plus du bouton [**Compiler**](#compiler), la fenêtre du compilateur fournit des fonctionnalités supplémentaires qui sont utiles pendant la phase de développement du projet.

### Vérifier la syntaxe

Le bouton **Vérifier la syntaxe** lance l'exécution de la phase de vérification de la syntaxe. À la fin du processus de vérification, les erreurs détectées sont listées dans la zone d'information. Vous pouvez double-cliquer sur une ligne d'erreur afin d'afficher la méthode ou l'objet de formulaire correspondant(e).

Le contrôle syntaxique peut également être lancé directement à l'aide de la commande **Check Syntax** associée au bouton de la barre d'outils **Compiler**. Cette option est la seule disponible si vous ne disposez pas d'une licence adéquate pour permettre la compilation d'applications.

### Générer le typage

:::info Compatibilité

Ce bouton n'est affiché dans les projets convertis que si l'[option du chemin de compilation](#enabling-direct-typing) **Toutes les variables sont typées (typage direct)** n'est pas sélectionnée. Pour plus d'informations sur ce bouton, veuillez vous référer à la [documentation des versions précédentes de 4D](../Project/compiler.md#generate-typing).

:::

### Effacer le code compilé

Le bouton **Effacer le code compilé** permet de supprimer le code compilé du projet. Lorsque vous cliquez dessus, tout le [code généré lors de la compilation](#classic-compiler) est supprimé, la commande **Redémarrer en compilé** du menu **Exécution** est désactivée et l'option "Projet compilé" n'est pas disponible au démarrage.

### Afficher/masquer les warnings

Vous pouvez permuter l'affichage des [warnings](#warnings) dans la fenêtre du Compilateur en cliquant sur le bouton **Afficher/Masquer les warnings** :

![](../assets/en/Project/compilerWin4.png)

Lorsque cette option est cochée, les warnings (le cas échéant) sont affichés dans la fenêtre, après les autres types d'erreurs. Ils apparaissent en italique :

![](../assets/en/Project/compilerWin5.png)

Un double-clic sur un warning ouvre la méthode correspondante.

## Paramètres du compilateur

L'onglet "Compilateur" de la boîte de dialogue des Propriétés permet de définir les paramètres relatifs à la compilation du projet. Vous pouvez ouvrir directement cette page à partir de la [fenêtre du compilateur](#compiler-window-features) en cliquant sur le bouton **Paramètres du compilateur** :

![](../assets/en/Project/compilerWin6.png)

### Options de compilation

Cette zone regroupe les options génériques utilisées lors du processus de compilation.

#### Générer le fichier de symboles

Permet de générer le fichier de symboles (voir [fichier de symboles](#symbol-file)). Le fichier de symboles est créé dans le [dossier Logs](../Project/architecture.md#logs) du projet et est nommé `ProjectName_symbols.xml`.

#### Générer le fichier d'erreurs

Permet de générer le fichier d'erreurs (voir [fichier d'erreurs](#fichier-derreurs)) au moment du contrôle syntaxique. Le fichier d'erreur est créé dans le [dossier Logs](../Project/architecture.md#logs) du projet et est nommé `ProjectName_errors.xml`.

#### Cible de compilation

<details><summary>Historique</summary>

| Release | Modifications |
| ------- | ------------- |
| 19      | Ajout         |

</details>

Ce paramètre vous permet de sélectionner la famille de processeurs pour laquelle votre projet 4D doit être compilé en mode natif. Le compilateur 4D peut générer du code natif pour deux familles de processeurs :

- Les processeurs **Intel/AMD** (toutes les machines),
- les processeurs **Apple Silicon**.

Deux options de cible sont proposées. Le résultat dépend du processeur de la machine sur laquelle 4D est exécuté.

| *Option*                                                                 | *sur Windows Intel/AMD*                                                                       | *sur macOS Intel*                                                                          | *sur macOS Silicon*                                                                        |
| ------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| **Tous les processeurs (Intel/AMD et Apple Silicon)** | Code pour Intel/AMD<br/>*Il n'est pas possible de produire du code Apple Silicon sur Windows* | Code pour Apple Silicon + Code pour Intel/AMD<br/>*Deux codes compilés seront disponibles* | Code pour Apple Silicon + Code pour Intel/AMD<br/>*Deux codes compilés seront disponibles* |
| **Mon processeur (processeur)**                       | Code pour Intel/AMD                                                                           | Code pour Intel/AMD                                                                        | Code pour Apple Silicon                                                                    |

> La cible de compilation Apple Silicon nécessite que l'application **Clang** soit installée sur votre machine. Clang est fournie avec la dernière version de Xcode. Voir les [pré-requis du compilateur Silicon](#requirements) pour plus d'informations.

### Options supplémentaires (Compatibilité)

Dans les projets convertis à partir de versions de 4D antérieures à la 20 R7, des options de compilation supplémentaires sont disponibles :

- **Chemin de compilation**
- **Typage par défaut**
- **Méthodes Compilateur pour...**

Ces options ne sont maintenues que pour des raisons de compatibilité avec le code existant. Pour plus d'informations, veuillez vous référer à la [documentation des versions précédentes de 4D](../Project/compiler.md#compiler-settings).

Dans les projets convertis, il est recommandé [d'activer le mode de typage direct](#enabling-direct-typing) et d'écrire du code de déclaration conforme, c'est-à-dire :

- déclarer explicitement toutes les variables [en utilisant des mots-clés `var`](../Concepts/variables.md#declaring-variables)
- déclarer explicitement tous les paramètres dans les prototypes de fonctions (c'est-à-dire en utilisant les mots-clés `Function` ou `Class constructor`) ou avec le mots-clé `#DECLARE` dans les méthodes (voir [Déclarer les paramètres](../Concepts/parameters.md#declaring-parameters).

#### Activer le typage direct

:::info

Le mode de typage direct est optionnel uniquement dans les projets convertis. Il est utilisé nativement dans les projets créés avec 4D 20 R7 et suivants.

:::

Sélectionnez l'option **Toutes les variables sont typées (typage direct)** dans le menu **Chemin de compilation** pour activer le mode de typage direct. Lorsque cette option est sélectionnée, les autres options de compatibilité deviennent inutiles et ne sont plus affichées.

L'utilisation de cette option est recommandée car elle offre flexibilité et efficacité. Le concept de typage direct suppose que tous les éléments sont déclarés directement à l'endroit où ils sont définis dans votre code. Vous devez simplement vous assurer que toutes vos variables sont déclarées en utilisant la syntaxe [`var`](../Concepts/variables.md#declaring-variables) et que les paramètres de vos méthodes et fonctions sont déclarés [dans leurs prototypes](../Concepts/parameters.md) (la fonctionnalité [Check Syntax](#check-syntax) peut vous aider à détecter les déclarations manquantes ou invalides).

## Warnings

Les warnings sont des messages spécifiques générés par le compilateur lorsqu'il vérifie la syntaxe. Ces messages sont destinés à attirer votre attention sur les déclarations qui pourraient entraîner des erreurs d'exécution. Ils n'empêchent pas la compilation.

Selon les circonstances et le style de programmation utilisé, ces warnings peuvent être plus ou moins pertinents. Vous pouvez activer ou désactiver les warnings dans la boîte de dialogue du compilateur et dans les éditeurs de code (éditeur de code 4D et VS Code), globalement via l'[onglet warnings](#warnings-tab) ou localement en utilisant [`//%W`](#disabling-and-enabling-warnings-locally).

### Onglet Warnings

![](../assets/en/Project/warnings-tab.png)

Cet onglet vous permet de définir globalement quels warnings doivent être affichés. A partir de la liste de tous les warnings possibles avec leur type, leur code et leur libellé localisé, classés par code.

Pour réduire la liste, vous pouvez rechercher des mots par libellés et codes de warning en utilisant la zone de texte **Recherche dans les codes et libellés** ou l'icône de loupe à gauche.

Par défaut, tous les types de warnings sont cochés et activés.

Lorsque vous modifiez le statut d'affichage d'un warning, l'information est stockée dans le fichier "warnings.json", placé dans le dossier Settings du projet.

Le bouton **Rétablir les paramètres d'usine** remet toutes les cases à cocher de statut d'affichage des warnings à leur valeur par défaut et supprime le fichier "warnings.json".

### Désactiver et activer localement les warnings

Vous pouvez contrôler les warnings dans des parties spécifiques de votre code en utilisant des commentaires spéciaux pour les désactiver ou les activer.

Pour désactiver les warnings, insérez les commentaires suivants avant et après la section de code devant ignorer les warnings :

```4d
// Avant la partie de code sélectionnée, utilisez
  //%W-<warning number>

// Après la partie de code sélectionnée, utilisez
  //%W+<warning number>
```

Pour réactiver les warnings dans une section de code, utilisez les commentaires suivants :

```4d
// Avant la partie de code sélectionnée, utilisez
  //%W+<warning number>

// Après la partie de code sélectionnée, utilisez
  //%W-<warning number>
```

Seuls les warnings comportant un numéro peuvent être désactivés ou activés. Les numéros des warnings sont spécifiés à la fin de chaque message dans la liste des erreurs de compilation ou dans la liste figurant dans l'onglet des warnings.
Par exemple, pour désactiver le warning suivant :

*1: Redefinition of variable $a (550.10)*

... il vous suffit d'écrire les commentaires suivants dans votre méthode 4D :

```4d
  var $a : Text
  $a:="hello world"
  
  //%W-550.10
  var $a : Text
  //%W+550.10
  
```

:::note

Les commentaires des warnings spéciaux sont prioritaires sur les paramètres d'affichage des warnings définis dans l'onglet des warnings.

:::

## Outils de compilation

### Fichier de symboles

Si vous cochez l'option [**Générer le fichier de symboles**](#symbol-file) dans les propriétés du compilateur, un fichier de symboles appelé `ProjectName_symbols.txt` est créé dans le [dossier Logs](../Project/architecture.md#logs) du projet lors de la compilation. Il est divisé en plusieurs parties :

#### Liste des variables process et interprocess

Ces deux listes contiennent quatre colonnes :

- Noms des variables et tableaux process et interprocess utilisés dans votre projet. Ces variables sont classées par ordre alphabétique.
- Le type de variable. Ce type a été déterminé par une directive de compilation, sinon il est déduit par le compilateur en fonction de l’utilisation de la variable. Si le type d'une variable ne peut être déterminé, la colonne est vide.
- Nombre de dimensions si la variable est un tableau.
- Référence au contexte dans lequel le compilateur a établi le type de la variable. Si la variable est utilisée dans plusieurs contextes, le contexte mentionné est celui utilisé par le compilateur pour déterminer son type.
  - Si la variable est trouvée dans une méthode base, son nom est inscrit comme il a été défini dans 4D, précédé de (M)\*.
  - Si la variable est trouvée dans une méthode projet, son nom est inscrit comme il a été défini dans 4D, précédé de (M).
  - Si la variable est trouvée dans un trigger, c’est le nom de la table qui est inscrit, précédé de (MT).
  - Si la variable est trouvée dans une méthode formulaire, le nom du formulaire est inscrit, précédé du nom de la table et de (MF).
  - Si la variable est trouvée dans une méthode objet, le nom de la méthode objet est inscrit précédé du nom du formulaire, du nom de la table et de la mention (MO).
  - Si la variable est un objet d’un formulaire, sans intervenir dans une quelconque méthode projet, méthode formulaire, trigger ou méthode objet, le nom du formulaire dans lequel elle apparaît est inscrit, précédé de la mention (F).
En fin de liste, vous trouvez la taille des variables process et interprocess en octets.

> Au moment de la compilation, le compilateur ne peut pas déterminer dans quel process une variable process donnée est utilisée. En effet, une variable process peut avoir une valeur différente dans chaque process. Toutes les variables process sont donc systématiquement dupliquées à chaque création de process : il convient de prendre garde à la taille mémoire qu’elles vont occuper. A noter que la taille des variables process est totalement indépendante de celle de la pile des process.

#### Liste des variables locales

La liste des variables locales est triée par méthode base, méthode projet, trigger, méthode formulaire et méthode objet en suivant le même ordre que dans 4D.

Cette liste contient trois colonnes :

- la liste des variables locales utilisées dans la méthode ;
- le type de la variable ;
- le nombre de dimensions du tableau, lorsque la variable est un tableau.

#### Liste complète des méthodes

A la fin du fichier sont réunies toutes vos méthodes base et projet avec :

- leur type (procédure ou fonction retournant une valeur)
- le type de leurs paramètres et du résultat renvoyé
- le nombre d'appels
- la propriété Thread Safe ou Thread Unsafe.

Ces informations apparaissent sous la forme suivante :

```
Procédure ou Fonction <Nom méthode>(type paramètres):
type résultat, nombre d'appels, Thread Safe ou Thread Unsafe
```

### Fichier d’erreurs

Vous pouvez choisir de générer ou non un fichier d'erreurs lors de la compilation en utilisant l'option [**Générer le fichier d'erreur**](#generate-error-file) dans les paramètres du compilateur. Le fichier d'erreur est automatiquement nommé `projectName_errors.xml` et est placé dans le [dossier Logs](../Project/architecture.md#logs) du projet.

Bien que les erreurs soient directement accessibles via la [fenêtre de compilation](#compilation), il peut être intéressant de disposer d’un fichier d’erreurs qu’il est alors possible de transmettre d’un poste à l’autre. Le fichier d’erreurs est généré au format XML afin de faciliter l’analyse automatique de son contenu. Il permet également la création d’interfaces personnalisées de présentation des erreurs.

Le fichier d’erreurs est plus ou moins long suivant le nombre d’erreurs et de warnings délivrés par le compilateur.

Le fichier d’erreurs est structuré ainsi :

- En tête de ce fichier se trouve la liste des erreurs et warnings, triée par méthode et dans leur ordre de création dans 4D.
- Sous la rubrique ***Erreurs générales*** sont regroupées toutes les impossibilités de typage et les ambiguïtés d’identité. Ces indications sont détaillées de la façon suivante :
  - le numéro de ligne dans la méthode (le numéro 0 est retourné pour les erreurs générales)
  - l’attribut warning indique si l’anomalie détectée est un warning (warning="true") ou une erreur (warning="false")
  - un diagnostic sur la nature de l’erreur

Si votre projet ne présente aucune erreur générale, le fichier ne comporte pas de section *Erreurs générales*.

Un fichier d’erreurs peut donc comporter trois types de messages :

- **Erreurs attachées à une ligne précise** : Ces erreurs vous sont indiquées accompagnées de leur contexte (la ligne où elles ont été détectées) et d’un commentaire. Elles apparaissent lorsque le compilateur rencontre une expression qui lui pose un problème, que ce soit de typage ou de syntaxe. Dans la fenêtre du compilateur, double-cliquez sur chaque erreur détectée afin d'ouvrir la méthode concernée directement dans l'éditeur de code 4D, la ligne contenant l'erreur étant mise en évidence.

- **Erreurs générales** : Il s’agit d’erreurs qui ne permettent pas le passage en passe de compilation. Le compilateur délivre une erreur générale dans deux cas :
  - Si le type d’une variable process ou interprocess n’a pas pu être déterminé.
  - Si deux objets de nature différente portent le même nom.

Ces erreurs sont dites générales parce qu’elles ne peuvent être rattachées à aucune méthode en particulier. En effet, le compilateur n’a pu procéder au typage nulle part dans la base pour le premier cas. Dans le second, il ne peut choisir d’associer un nom à un objet plutôt qu’à un autre.

- **Warnings** : Les warnings ne sont pas des erreurs. Ils n’empêchent pas la compilation de la base, il s’agit simplement de points sur lesquels le compilateur souhaite attirer votre attention parce qu’il y a un risque d’erreur. Dans la fenêtre de compilation, les warnings apparaissent en caractères italiques. Il vous suffit de double-cliquer sur le libellé d’un warning pour ouvrir la méthode concernée dans l'éditeur de code 4D à la ligne correspondante.

### Contrôle d’exécution

Le code généré par le compilateur de 4D vérifie automatiquement que chaque accès à un élément de tableau ou à un indice de chaîne est effectué à l'intérieur de la plage des éléments de tableau ou des caractères de la chaîne. Les accès hors plage (out of range) provoqueront des erreurs d'exécution.

Dans certains cas, vous pouvez souhaiter que le contrôle d’exécution ne s’applique pas sur des parties fiabilisées du code. En effet, notamment dans le cas de boucles répétées de nombreuses fois et lors de l’exécution de la base compilée sur des machines anciennes, ce contrôle peut ralentir sensiblement les traitements. Dans la mesure où vous avez la certitude que le code en question est fiable et ne peut provoquer d’erreur système, vous pouvez désactiver localement le contrôle d’exécution.

Pour cela, vous devez encadrer le code à exclure du contrôle d’exécution avec les commentaires spéciaux `//%R-` et `//%R+`. Le commentaire `//%R-` désactive le contrôle d’exécution et `//%R+` le réactive :

```4d
  // %R-  pour désactiver le contrôle d'exécution
 
 ... //Placez ici le code exclus du contrôle d'exécution
 
  // %R+  pour réactiver le contrôle d'exécution pour la suite de la méthode
```

## A propos des compilateurs

4D inclut deux compilateurs :

- un compilateur "classique", permettant de compiler du code natif pour les processeurs Intel/AMD ;
- un compilateur Silicon, permettant de compiler du code natif pour les processeurs Apple Silicon.

Le compilateur classique peut être utilisé sur n'importe quelle plate-forme, tandis que le compilateur Silicon peut uniquement être utilisé sur une machine Mac :

|                  |   Compilation pour Windows   |  Compilation pour Mac Intel  | Compilation pour Mac Silicon |
| ---------------- | :--------------------------: | :--------------------------: | :--------------------------: |
| Sous Windows     | &#10003; | &#10003; | &#10007; |
| Sous Mac Intel   | &#10003; | &#10003; | &#10003; |
| Sous Mac Silicon | &#10003; | &#10003; | &#10003; |

Les deux compilateurs sont intégrés dans 4D. Le compilateur adéquat est automatiquement sélectionné en fonction de l'option [Cible de compilation](#cible-de-compilation).

### Compilateur classique

Le compilateur classique génère du code compilé natif pour les processeurs Intel/AMD sur n'importe quelle machine. Il ne nécessite aucune configuration particulière.

Le code compilé qui en résulte est stocké dans le dossier [DerivedData](architecture.md#deriveddata) du projet.

### Compilateur Silicon

Le compilateur Silicon génère du code compilé natif pour les processeurs Apple Silicon tels que le *Apple M1*.

Le code compilé qui en résulte est stocké dans le dossier [Libraries](architecture.md#libraries) du projet.

#### Conditions requises

- **Ordinateur Apple** : Le compilateur Silicon peut uniquement être lancé sur une machine Apple.
- **Architecture projet de 4D** : Le compilateur Silicon est uniquement disponible pour les développements 4D utilisant l'[architecture projet](architecture.md).
- **Xcode ou Developer Tools**: Le compilateur Silicon fait appel au compilateur macOS open-source **Clang** pour compiler le projet à partir du code C++ à la [deuxième étape](#compilation-incrementale) de la compilation. *clang* nécessite des bibliothèques natives Apple, qui sont fournies soit par **Xcode** soit par **Developer Tools**.
  - **Si vous avez déjà installé** Xcode ou Developer Tools sur votre ordinateur, vous devez juste vous assurer que sa version est conforme aux spécifications de 4D.
  - **Si vous n'avez pas déjà installé** l'un de ces outils sur votre machine, il vous sera nécessaire d'en télécharger un depuis le site web Apple Developer.

> Nous recommandons **Xcode**, qui est plus simple à installer. Il est tout à fait possible d'installer **Developer Tools** qui est plus compact, mais son installation est un peu plus complexe.

Dans tous les cas, le compilateur Silicon de 4D vous avertira si votre configuration ne correspond pas aux conditions requises.

#### Compilation incrémentale

Le compilateur Silicon est incrémental, ce qui signifie que :

- Los de la compilation initiale, **toutes les méthodes 4D** sont compilées. Cette étape peut prendre un certain temps. Cependant, elle n'est nécessaire qu'une fois.
- Lors de toutes les compilations ultérieures, **seules les méthodes nouvelles ou modifiées** sont traitées, ce qui réduit considérablement la durée de compilation.

## Compilation from remote machines

You can compile a 4D application from a [remote 4D client](../Desktop/cs-connect.md#standard-connection-dialog) when it is connected in [Development mode](../Desktop/cs-connect.md#development-mode). On the client side, the compilation interface and principles are the same as those of single-user versions. Compilation can be triggered either from the **Design** menu or the tool bar, or from the compiler window itself.

Only one client machine can compile a project at a given time. Compilation by a client locks the feature for other remote machines. If another client machine attempts to compile the project at the same time, a warning message appears.

While one client machine is carrying out a compilation, the other client machines can continue to work and to modify code or any other structural element. The compiled code and the interpreted code will then be different, which means that it will be necessary to recompile the project subsequently.

The compiled code is sent in the project folder on the server gradually as compilation is carried out.

On the client side, after completion of the operation, it is possible to restart the server in interpreted mode or in compiled mode using the corresponding commands in the **Run** menu. When a 4D remote machine requests the restarting of the server in compiled/interpreted, the [standard server shutdown dialog box](../server/exit.md) appears. When the server has been restarted, the client at the origin of the restarting operation is automatically connected again. On the server side, restarting in compiled/interpreted requires the use of the [standard open file dialog box](../GettingStarted/creating.md#options) (pop-up menu associated with the **Open** button).

:::note

It is not possible to **build a custom 4D application** (single-user or client/server) from a remote connection. The [Application builder](../BuildApplication/overview.md) is not available in this environment (the menu command is dimmed) and the [`BUILD APPLICATION`](../commands/build-application) command is not supported.

:::