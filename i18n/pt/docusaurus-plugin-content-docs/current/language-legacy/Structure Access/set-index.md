---
id: set-index
title: SET INDEX
slug: /commands/set-index
displayed_sidebar: docs
---

<!--REF #_command_.SET INDEX.Syntax-->**SET INDEX** ( *campo* : Field ; *indice* : Boolean, Integer {; *} )<!-- END REF-->
<!--REF #_command_.SET INDEX.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| campo | Field | &#8594; | campo para o qual criar ou apagar o índice |
| indice | Boolean, Integer | &#8594; | True = criar índice, False = apagar índice, ou<br/>Criar um índice do tipo: -1 = palavras chaves, 0 = por padrão, 1 = B-Tree padrão, 3 = B-Tree cluster, 4 = Cosine, 5 = Dot, 6 = Euclidean, 7 = Object standard |
| * | Operator | &#8594; | Índice assincrônico se * for passado |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Novo valor para índice padrão de objeto|
|21 R5|Suporte para índices vetoriais Cosine, Dot, Euclidean|
|11 SQL|Modificado|
|<6|Criado|

</details>
</div>

## Nota de compatibilidade 

<!--REF #_command_.SET INDEX.Summary-->**SET INDEX**, apesar de ser um comando herdado, ainda é compatível e pode permanecer em sua aplicação, não é necessário voltar a escrever o código existente. Entretanto, é melhor usar [CREATE INDEX](../commands/create-index) y [DELETE INDEX](../commands/delete-index) para administrar os índices porque oferecem mais funcionalidades.<!-- END REF--> 

## Descrição 

<!--REF #_command_.SET INDEX.Summary-->O comando SET INDEX aceita duas sintaxes:  
* Se passa um booleano no parâmetro *índice*, o comando cria ou apaga o índice de campo.
* Se passa um inteiro no parâmetro *índice*, o comando cria um índice do tipo especificado.<!-- END REF-->

**índice = Booleano**  
Para indexar o campo, passe True em *índice*. O comando cria um índice do tipo "por padrão". Se o índice já existir, o comando não faz nada.  
Se passar False em *índice*, o comando apagará todos os índices (não-compostos e não-palavras-chaves) associados ao campo. Se o índice não existir, o comando não faz nada.  
  
**índice = Inteiro**  
Nesse caso, o comando cria um [índice do tipo especificado](../../Develop/structure-indexes.md#types-of-indexes) por *Campo*. Pode passar uma das seguintes constantes:

| Constante            | Tipo          | Valor | Comentário    |
| -------------------- | ------------- | ----- | ----- |
| Cluster BTree Index  | Inteiro longo | 3     | Índice do tipo B-Tree usando clusters. Este tipo de índice é otimizado quando o índice contém poucas palavras-chave, ou seja, quando os mesmos valores ocorrem frequentemente nos dados. |
| Default Index Type   | Inteiro longo | 0     | O 4D especifica o tipo de índice (excluindo índices de palavras-chave) que é o mais otimizado de acordo com o conteúdo do campo.  |
| Keywords Index       | Inteiro longo | -1   | Permite indexação palavra por palavra do conteúdo do campo. Este tipo de índice só pode ser usado com campos do tipo Texto ou Alfa. |
| Standard BTree Index | Inteiro longo | 1     | Índice padrão do tipo B-Tree. Este tipo de índice multiuso é usado em versões anteriores do 4D  |
| Vector cosine index | Inteiro longo | 4    | Índice otimizado para consultas de IA usando [cosine similarity](../../API/VectorClass.md#cosinesimilarity) |
| Vector dot index | Inteiro longo | 5    | Índice otimizado para consultas de IA usando [dot similarity](../../API/VectorClass.md#dotsimilarity)  |
| Vector euclidean index | Inteiro longo | 6    | Índice otimizado para consultas de IA usando [euclidean distance](../../API/VectorClass.md#euclideandistance)  |
| Object standard index | Inteiro longo | 7    | Índice padrão para campos objeto  |


:::note

Um índice B-Tree associado a um campo de tipo texto armazena como máximo os primeiros 1024 caracteres do campo. Portanto, nesse contexto, as pesquisas nas strings que contenham mais de 1024 caracteres falharão.

:::

SET INDEX não indexará registros bloqueados; o comando esperará que o registro seja desbloqueado.

  
O parâmetro opcional *\** indica uma indexação asincrônica (simultânea). Uma indexação assincrônica permite ao método chamante continuar sua execução imediatamente depois da chamada, não importa se a indexação tenha terminado ou não. Entretanto, a execução será interrompida se um comando requerer a indexação.

**Notas:**

* Os índices criados por este comando não têm nomes. Não podem ser apagados pelo comando [DELETE INDEX](../commands/delete-index) utilizando a sintaxe baseada no nome.
* Este comando não permite criar ou apagar índices compostos.
* Este comando não permite apagar um índice de palavras chaves criado pelo comando [CREATE INDEX](../commands/create-index)

## Nota para lançamento 

Dado que este comando modifica a estrutura do banco de dados, não pode ser utilizado no contexto de uma aplicação empacotada de apenas leitura (arquivo .4dc instalado na pasta *Arquivos de programa* ou arquivo .4dz).

## Exemplo 1 

O exemplo abaixo indexa o campo *\[Clientes\]ID*: 

```4d
 UNLOAD RECORD([Clientes])
 SET INDEX([Clientes]ID;True)
```

## Exemplo 2 

Suponha que queira indexar o campo *\[Clientes\]Nome* em modo assincrônico:

```4d
 SET INDEX([Clientes]Nome;True;*)
```

## Exemplo 3 

O exemplo abaixo indexa o campo *\[Books\]Summary*: 

```4d
 SET INDEX([Books]Summary;Keywords Index)
```

## Ver também 

[CREATE INDEX](../commands/create-index)  
[DELETE INDEX](../commands/delete-index)  
[GET FIELD PROPERTIES](../commands/get-field-properties)  
[ORDER BY](../commands/order-by)  
[QUERY](../commands/query)  

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 344 |
| Thread-seguro | yes |


