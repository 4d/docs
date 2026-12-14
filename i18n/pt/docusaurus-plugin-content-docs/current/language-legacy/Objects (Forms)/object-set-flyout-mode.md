---
id: object-set-flyout-mode
title: OBJECT SET FLYOUT MODE
slug: /commands/object-set-flyout-mode
displayed_sidebar: docs
---

<!--REF #_command_.OBJECT SET FLYOUT MODE.Syntax-->**OBJECT SET FLYOUT MODE** ( * ; *object* : Text ; *mode* : Text )<br/>**OBJECT SET FLYOUT MODE** ( *object* : Variable, Field ; *mode* : Text )<!-- END REF-->
<!--REF #_command_.OBJECT SET FLYOUT MODE.Params-->
<div class="no-index">

## Parâmetros

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| * | Operador | &#8594; | Se especificado, *objectName* é um nome de objeto de formulário |
| object | Text, Variable, Field | &#8594;  | Nome do objeto lista suspensa (se * for especificado) ou <br/>Variável ou campo (se * for omitido) |
| mode | Text | &#8594; | Modo flyout: "automatic", "popup" ou "pulldown" |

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

<!--REF #_command_.OBJECT SET FLYOUT MODE.Summary-->**OBJECT SET FLYOUT MODE** define o modo de exibição flyout de um objeto lista suspensa em tempo de execução.<!-- END REF-->

:::note

No Windows, este comando requer que o [modo de renderização FluentUI](../../FormEditor/forms.md#fluent-ui-rendering) seja utilizado. 

:::


No parâmetro *mode* você pode usar uma das seguintes constantes:

| Constante      |  Valor | Comentário   |
| ------------- | ------ | ------- |
| `Flyout automatic`|"automatic"|pop-up ou pulldown, dependendo do SO e da fonte de dados (legado)|
| `Flyout pop up` |"popup"|modo flyout pop-up|
| `Flyout pull down`|"pulldown"|modo flyout tipo menu|

Consulte [Modo flyout](../../FormObjects/properties_Display.md#flyout-mode) para mais informações sobre os modos de exibição. 

Se você especificar o parâmetro opcional *\**, indica um nome de objeto (uma string) em *object*. Se omitir o parâmetro opcional \*, indica um campo ou uma variável em *object*. Neste caso, você especifica uma referência de campo ou variável de formulário.

Quando chamado com um valor suportado, a aparência do objeto é atualizada imediatamente; não é necessário atualizar o formulário.

Se *mode* for qualquer outro valor de texto, nenhum erro será gerado, o valor será ignorado e o modo flyout atual permanecerá inalterado.

## Exemplo

```4d
// Força o modo pull-down
OBJECT SET FLYOUT MODE(*; "myDrop"; Flyout pull down)

// Depois, retorna ao comportamento automático legado
OBJECT SET FLYOUT MODE(*; "myDrop"; Flyout automatic)
```

## Veja também

[OBJECT Get flyout mode](../commands/object-get-flyout-mode)  
[Drop-down List](../../FormObjects/dropdownList_Overview.md)  
[Flyout mode](../../FormObjects/properties_Display.md#flyout-mode)

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1869 |
| Thread safe | não |
