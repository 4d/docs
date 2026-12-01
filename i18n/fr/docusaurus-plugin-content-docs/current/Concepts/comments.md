---
id: comments
title: Commentaires
---

## Principes de base

Les commentaires sont des lignes d’instructions inactives. Ces lignes ne sont pas interprétées par le programme (4D n’applique aucun style spécifique à l’intérieur de la ligne de commentaire) et ne sont pas exécutées lorsque la méthode est appelée. Des fonctionnalités spécifiques s'appuient sur les commentaires pour documenter et baliser votre code.

Voici deux manières de créer des commentaires :

- `//` pour créer une ligne de commentaire
- `/* ... */` pour les commentaires sur une seule ligne ou sur plusieurs lignes.

Les deux styles de commentaires peuvent être utilisés simultanément.

### Commentaires sur une seule ligne (`//commentaire`)

Insérez les caractères `//` au début de la ligne ou après une instruction pour ajouter une ligne de commentaire. Exemple :

```4d
//Ceci est un commentaire
For($vCounter;1;100) //Début de la boucle
  //commentaire
  //commentaire
  //commentaire
End for
```

### Commentaires en ligne ou multilignes (`/*comment*/`)

Encadrez le contenu avec les caractères `/*` ... `*/` pour créer des blocs de commentaires en ligne ou multi-lignes. Les blocs de commentaire en ligne et multi-lignes commencent par `/*` et se terminent par `*/`.

- Les **lignes de commentaires en ligne** - peuvent être insérées n'importe où dans le code. Exemple :

```4d
For /* ligne de commentaire */ ($vCounter;1;100)
 ...
End for
```

- Les **blocs de commentaires multi-lignes** permettent de commenter un nombre illimité de lignes. Les blocs de commentaires peuvent être imbriqués (ce qui est utile, étant donné que l'éditeur de code 4D prend en charge les blocs condensés). Exemple :

```4d
For ($vCounter;1;100)
/*
commentaires  
	/*
	autres commentaires
	*/
*/
...
End for
```

## Commentaires de description de syntaxe

Les commentaires peuvent servir à décrire la syntaxe de vos méthodes, fonctions de classe ou constructeurs.

- Pour une méthode, écrivez le bloc de commentaire dans les premières lignes de la méthode. Dans l'éditeur de code 4D, les commentaires sont affichés dans ses [infobulles](../code-editor/write-class-method.md#help-tips) (les 5 premières lignes sont affichées).
- Pour une fonction de classe ou un constructeur, placez le bloc de commentaires immédiatement au-dessus de la déclaration `Function` ou `Class constructor`. Les commentaires s'affichent avec la signature dans l'aide du code 4D et dans VS Code (détails de complétion, astuces d'aide et aide relative à la signature). Ajoutez un commentaire spécifique pour chaque paramètre en utilisant la syntaxe `// $paramName: <text>` (voir ci-dessous).

Exemple :

```4d

// Ajoute ou met à jour une dépendance locale (URL de fichier) dans l'objet "dependencies" du fichier d'environnement
// $folder: dossier de la dépendance à enregistrer
// $optionalName: nom facultatif de la dépendance (par défaut : nom complet du dossier)
#DECLARE($folder : 4D.Folder; $optionalName : Text)

//...code

```

Le bloc de commentaires est régi par les règles suivantes :

- Il est composé de lignes `//` et/ou d'un bloc `/* */`. Chaque ligne d'un bloc `/* */` est traitée comme une ligne `//`, et les marqueurs `/*` et `*/` ne s'affichent pas.
- Dans le cas d'une fonction de classe ou d'un constructeur, le commentaire doit être placé immédiatement au-dessus de la déclaration. Une ligne vide entre le bloc de commentaires et la déclaration rompt cette association : seule la signature s'affiche.
- Chaque bloc de commentaires n'est associé qu'à la déclaration suivante, même s'il est écrit juste après le code de la fonction précédente.
- Seul le code enregistré est pris en compte : lorsque vous modifiez un commentaire, l'aide à la rédaction affiche le nouveau texte seulement une fois la classe enregistrée.
- Le texte s'affiche sous forme de texte brut : les balises Markdown telles que `**` ou `*` s'affichent telles qu'elles ont été saisies.

#### Exemple 1

Vous souhaitez documenter une fonction et ses paramètres afin qu'ils s'affichent dans l'éditeur de code :

```4d
// Classe : Invoice

// Renvoie le prix TTC
// $rate: taux de taxe à appliquer (20 pour 20 %)
Function priceWithTaxes($rate : Real) : Real
	return This.price*(1+($rate/100))
```

Lorsque vous tapez `$invoice.priceWithTaxes(` dans une méthode, l'aide affiche la signature avec :

```
Renvoie le prix TTC
Le taux est taxe en pourcentage

$rate: taux de taxe à appliquer (20 pour 20 %)
```

#### Exemple 2

Vous souhaitez documenter le constructeur d'une classe à l'aide d'un bloc `/* */` :

```4d
// Class: Counter
property value : Integer
property name : Text

/*
Creates a counter starting at a value
$start: initial value of the counter
{$name}: name of the counter
*/
Class constructor($start : Integer; $name : Text)
	This.value:=$start
	This.name:=$name || "default name"
```

Vous pouvez afficher :

![tips](../assets/en/Concepts/comments-tips.png)

## Commentaires pour des fonctionnalités spécifiques

### Marqueurs de navigation dans le code

Les marqueurs de navigation dans le code, tels que `MARK:`, `TODO:` et `FIXME:`, sont insérés sous forme de commentaires. Voir [Balisage manuel](../code-editor/write-class-method.md#manual-tagging).

