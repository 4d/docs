---
id: object-get-flyout-mode
title: OBJECT Get flyout mode
slug: /commands/object-get-flyout-mode
displayed_sidebar: docs
---

<!--REF #_command_.OBJECT Get flyout mode.Syntax-->**OBJECT Get flyout mode** ( * ; *object* : Text ) : Text<br/>**OBJECT Get flyout mode** ( *object* : Variable, Field ) : Text<!-- END REF-->
<!--REF #_command_.OBJECT Get flyout mode.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| * | Operador | -> | Se especificado, *objectName* é um nome de objeto de formulário |
| object | Text, Variable, Field | &#8594;  | Nome do objeto drop-down list (se * for especificado) ou <br/>Variável ou campo (se * for omitido) |
| Resultado da função | Text | <- | Modo flyout atual |

</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Criado|

</details>
</div>

## Descrição

<!--REF #_command_.OBJECT Get flyout mode.Summary-->**OBJECT Get flyout mode** retorna o modo flyout atual de um objeto drop-down list.<!-- END REF--> 

Se você especificar o parâmetro opcional *\**, você indica um nome de objeto (uma string) em *object*. Se você omitir o parâmetro opcional \*, você indica um campo ou uma variável em *object*. Neste caso, você especifica uma referência de campo ou variável de formulário.


O modo flyout atual de uma drop-down list pode ter sido [definido no nível do formulário](../../FormObjects/properties_Display.md#flyout-mode) na lista de propriedades, ou para o processo atual usando o comando [`OBJECT SET FLYOUT MODE`](../commands/object-set-flyout-mode).

Os seguintes valores podem ser retornados:

| Constante      |  Valor | Comentário   |
| ------------- | ------ | ------- |
| `Flyout automatic`|"automatic"|pop-up ou pulldown, dependendo do SO e da fonte de dados (legado)|
| `Flyout pop up` |"popup"|modo flyout pop-up|
| `Flyout pull down`|"pulldown"|modo flyout tipo menu|


Veja [Flyout mode](../../FormObjects/properties_Display.md#flyout-mode) para mais informações.  


## Exemplo

```4d
var $mode : Text
$mode:=OBJECT Get flyout mode(*; "myDrop")
```

## Veja também 

[OBJECT SET FLYOUT MODE](../commands/object-set-flyout-mode)  
[Drop-down List](../../FormObjects/dropdownList_Overview.md)  
[Flyout mode](../../FormObjects/properties_Display.md#flyout-mode)


## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1870 |
| Thread safe | não |


