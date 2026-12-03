---
id: project-dependencies
title: Dependências do projeto
slug: /commands/project-dependencies
displayed_sidebar: docs
---

<!--REF #_command_.Project dependencies.Syntax-->**Project dependencies** ( {*projectFile* : 4D.File} ) : Object<!-- END REF-->
<!--REF #_command_.Project dependencies.Params-->
<div class="no-index">

| Parâmetro | Tipo |  | Descrição |
| --- | --- | --- | --- |
| projectFile | 4D.File | &#8594;  | Arquivo .4DProject ou .4dz cujas dependências devem ser resolvidas. Se omitido, o projeto atual é utilizado. |
| Resultado da função | Object | &#8592; | Objeto contendo o arquivo do projeto raiz e suas dependências na ordem de compilação. |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Histórico</summary>

|Versão|Alterações|
|---|---|
|21 R6|Adicionado|

</details>
</div>

## Descrição

**Project dependencies**<!--REF #_command_.Project dependencies.Summary--> retorna as dependências do projeto atual, ou as dependências do arquivo de projeto passado em *projectFile*.<!-- END REF--> As dependências são retornadas na ordem necessária para [compilá-las](../../Project/compiler.md#compile-components) antes do projeto raiz.

O comando utiliza o arquivo [`dependencies.json` do projeto](../../Project/components.md#dependenciesjson) para determinar a ordem das dependências. Em um grafo de dependências onde múltiplos componentes dependem do mesmo componente, a dependência compartilhada é retornada apenas uma vez e antes de seus dependentes. Ciclos de dependência não impedem o comando de retornar um resultado; eles são reportados como avisos.

:::note

O comando não recupera, baixa ou instala dependências. A obtenção das dependências permanece sob responsabilidade do gerenciador de dependências.

:::

O comando lança um [erro padrão do 4D](../../Concepts/error-handling.md) se o arquivo `dependencies.json` do projeto raiz existir mas não puder ser lido, contiver JSON inválido ou tiver uma estrutura de manifesto inválida (esses erros não são retornados na coleção `errors` de uma dependência).

## Resultado da função

O objeto retornado por **Project dependencies** contém as seguintes propriedades:

| Propriedade | Tipo | Descrição |
| --- | --- | --- |
| projectFile | 4D.File ou Null | Arquivo de projeto raiz a ser compilado por último (`.4DProject` ou `.4dz`). Mesmo valor passado no parâmetro *projectFile* ou arquivo do projeto atual se omitido. `Null` se nenhum for encontrado. |
| dependencies | Collection | Dependências na ordem necessária para compilação. Cada dependência é listada uma vez. |
| dependencies[].projectFile | 4D.File ou Null | Arquivo `.4DProject` ou `.4dz` da dependência. `Null` se a dependência não estiver disponível. |
| dependencies[].name | Text | Nome do projeto da dependência. |
| dependencies[].errors | Collection | Erros para esta dependência. Podem descrever um componente corrompido ou inválido, falha de rede ao recuperá-lo ou ausência da pasta do componente. |
| dependencies[].warnings | Collection | Problemas de dependência não bloqueantes. Esta propriedade é retornada apenas quando pelo menos um aviso está presente. Avisos podem relatar inconsistências, ciclos de dependência e avisos registrados pelo gerenciador de dependências.|

:::tip Post relacionado no blog

[Compile as dependências do projeto 4D na ordem correta usando código](https://blog.4d.com/compile-4d-project-dependencies-in-the-right-order-using-code)

:::


## Exemplo

Compile as dependências interpretadas na ordem necessária e, em seguida, compile o projeto raiz com essas dependências declaradas como componentes:

```4d
var $dependency : Object

// Resolve as dependências do projeto atual na ordem de compilação
var $deps:=Project dependencies

// Compile cada dependência disponível antes do projeto que a utiliza
For each ($dependency; $deps.dependencies)	
		// Pule dependências que não puderam ser resolvidas ou possuem erros.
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

// Compile o projeto raiz
var $options:={components: $deps.dependencies; targets: ["x86_64_generic"]}
$result:=Compile project($deps.projectFile; $options)
If ($result.success)
	ALERT("Project compiled successfully.")
Else 
	ALERT("Failed to compile the root project.")
End if  

```

## Veja também

[Compile project](../commands/compile-project)   
[COMPONENT LIST](../commands/component-list)
[Monitoramento de dependências do projeto](../../Project/components.md#monitoring-project-dependencies-monitoring-project-dependencies)

## Propriedades

|  |  |
| --- | --- |
| Número do comando | 1868 |
| Thread safe | sim |



