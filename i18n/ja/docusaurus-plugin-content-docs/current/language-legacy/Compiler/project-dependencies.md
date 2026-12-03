---
id: project-dependencies
title: Project dependencies
slug: /commands/project-dependencies
displayed_sidebar: docs
---

<!--REF #_command_.Project dependencies.Syntax-->**Project dependencies** ( {*projectFile* : 4D.File} ) : Object<!-- END REF-->
<!--REF #_command_.Project dependencies.Params-->
<div class="no-index">

| 引数          | 型       |         | 説明                                                         |
| ----------- | ------- | ------- | ---------------------------------------------------------- |
| projectFile | 4D.File | &#8594; | 依存関係を解決する .4DProject または .4dz ファイル。 省略時はカレントのプロジェクトが使用されます。 |
| 戻り値         | Object  | &#8592; | ルートプロジェクトファイルと、コンパイル順に並べられたその依存関係を格納するオブジェクト               |

</div>
<!-- END REF-->

<div class="no-index">
<details><summary>履歴</summary>

| リリース  | 内容 |
| ----- | -- |
| 21 R6 | 追加 |

</details>
</div>

## 説明

**Project dependencies**<!--REF #_command_.Project dependencies.Summary--> は、カレントプロジェクトの依存関係、または *projectFile* に渡されたプロジェクトファイルの依存関係を返します。<!-- END REF-->依存関係は、ルートプロジェクトよりも前に[コンパイルする](../../Project/compiler.md#compile-components)ために必要な順序で返されます。

このコマンドは、プロジェクトの [`dependencies.json` ファイル](../../Project/components.md#dependenciesjson)を使用して依存関係の順序を決定します。 複数のコンポーネントが同じコンポーネントに依存している依存関係グラフでは、共有される依存関係は一度だけ、かつそれに依存するものよりも前に返されます。 依存関係の循環があってもコマンドは結果を返します。循環は警告として報告されます。

:::note

このコマンドは、依存関係の取得、ダウンロード、インストールは行いません。 依存関係の取得は、引き続き依存関係マネージャーが担当します。

:::

ルートプロジェクトの `dependencies.json` ファイルが存在するものの、読み取れない、無効な JSON が含まれている、またはマニフェストの構造が無効である場合、このコマンドは[標準の 4D エラー](../../Concepts/error-handling.md)を生成します (これらのエラーは、依存関係の `errors` コレクションには返されません)。

## 戻り値

**Project dependencies** が返すオブジェクトには、以下のプロパティが含まれます:

| プロパティ                      | 型              | 説明                                                                                                                       |
| -------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------ |
| projectFile                | 4D.File または Null | 最後にコンパイルされるルートプロジェクトファイル (`.4DProject` または `.4dz`)。 *projectFile* 引数に渡された値と同じです。省略時はカレントのプロジェクトファイルです。 見つからなかった場合は `Null`。 |
| dependencies               | Collection     | コンパイルに必要な順序で並べられた依存関係。 各依存関係は一度だけ一覧に含まれます。                                                                               |
| dependencies[].projectFile | 4D.File または Null | 依存関係の `.4DProject` または `.4dz` ファイル。 依存関係が利用できない場合は `Null`。                                                                |
| dependencies[].name        | Text           | 依存関係のプロジェクト名。                                                                                                            |
| dependencies[].errors      | Collection     | この依存関係に関するエラー。 コンポーネントの破損や無効、取得時のネットワーク障害、コンポーネントフォルダーの欠落などが該当します。                                                                       |
| dependencies[].warnings    | Collection     | 処理を妨げない依存関係の問題。 このプロパティは、警告が 1 つ以上ある場合にのみ返されます。 警告には、不整合、依存関係の循環、依存関係マネージャーが記録した警告が含まれます。                                                |

:::tip 関連するブログ記事

[Compile 4D project dependencies in the right order using code](https://blog.4d.com/compile-4d-project-dependencies-in-the-right-order-using-code)

:::

## 例題

解釈型の依存関係を必要な順序でコンパイルし、それらの依存関係をコンポーネントとして宣言してルートプロジェクトをコンパイルします:

```4d
var $dependency : Object

// カレントプロジェクトの依存関係をコンパイル順に解決します
var $deps:=Project dependencies

// 利用可能な各依存関係を、それを使用するプロジェクトよりも前にコンパイルします
For each ($dependency; $deps.dependencies)	
		// 解決できなかった依存関係、またはエラーのある依存関係はスキップします。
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

// ルートプロジェクトをコンパイルします
var $options:={components: $deps.dependencies; targets: ["x86_64_generic"]}
$result:=Compile project($deps.projectFile; $options)
If ($result.success)
	ALERT("Project compiled successfully.")
Else 
	ALERT("Failed to compile the root project.")
End if  

```

## 参照

[Compile project](../commands/compile-project)  
[COMPONENT LIST](../commands/component-list)  
[Monitoring Project Dependencies](../../Project/components.md#monitoring-project-dependencies-monitoring-project-dependencies)

## プロパティ

|  |  |
| --- | --- |
| コマンド番号 | 1868 |
| スレッドセーフである | yes |

