---
id: project-dependencies
title: Project dependencies
slug: /commands/project-dependencies
displayed_sidebar: docs
---

<!--REF #_command_.Project dependencies.Syntax-->**Project dependencies** ( {*projectFile* : 4D.File} ) : Object<!-- END REF-->
<!--REF #_command_.Project dependencies.Params-->
<div class="no-index">

| Parameter | Type |  | Description |
| --- | --- | --- | --- |
| projectFile | 4D.File | &#8594;  | .4DProject or .4dz file whose dependencies must be resolved. If omitted, the current project is used. |
| Function result | Object | &#8592; | Object containing the root project file and its dependencies in compilation order. |
</div>
<!-- END REF-->

<div class="no-index">
<details><summary>History</summary>

|Release|Changes|
|---|---|
|21 R6|Added|

</details>
</div>

## Description

**Project dependencies**<!--REF #_command_.Project dependencies.Summary--> returns the current project's dependencies, or the dependencies of the project file passed in *projectFile*.<!-- END REF--> The dependencies are returned in the order required to [compile them](../../Project/compiler.md#compile-components) before the root project.

The command uses the project's [`dependencies.json` file](../../Project/components.md#dependenciesjson) to determine the dependency order. In a dependency graph where multiple components depend on the same component, the shared dependency is returned only once and before its dependents. Dependency cycles do not prevent the command from returning a result; they are reported as warnings.

:::note

The command does not retrieve, download, or install dependencies. Dependency retrieval remains the responsibility of the dependency manager.

:::

The command throws a [standard 4D error](../../Concepts/error-handling.md) if the root project's `dependencies.json` file exists but cannot be read, contains invalid JSON, or has an invalid manifest structure (these errors are not returned in a dependency's `errors` collection).

## Function result

The object returned by **Project dependencies** contains the following properties:

| Property | Type | Description |
| --- | --- | --- |
| projectFile | 4D.File or Null | Root project file to compile last (`.4DProject` or `.4dz`). Same value as passed in the *projectFile* parameter or current project file if omitted. `Null` if none was found. |
| dependencies | Collection | Dependencies in the order required for compilation. Each dependency is listed once. |
| dependencies[].projectFile | 4D.File or Null | `.4DProject` or `.4dz` file for the dependency. `Null` if the dependency is not available. |
| dependencies[].name | Text | Dependency project name. |
| dependencies[].errors | Collection | Errors for this dependency. These can describe a corrupted or invalid component, a network failure while retrieving it, or a missing component folder. |
| dependencies[].warnings | Collection | Non-blocking dependency issues. This property is returned only when at least one warning is present. Warnings can report inconsistencies, dependency cycles, and warnings recorded by the dependency manager.|


:::tip Related blog post

[Compile 4D project dependencies in the right order using code](https://blog.4d.com/compile-4d-project-dependencies-in-the-right-order-using-code)

:::


## Example

Compile the interpreted dependencies in the required order, then compile the root project with those dependencies declared as components:

```4d
var $dependency : Object

// Resolve the current project's dependencies in compilation order
var $deps:=Project dependencies

// Compile each available dependency before the project that uses it
For each ($dependency; $deps.dependencies)	
		// Skip dependencies that could not be resolved or have errors.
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

// Compile the root project
var $options:={components: $deps.dependencies; targets: ["x86_64_generic"]}
$result:=Compile project($deps.projectFile; $options)
If ($result.success)
	ALERT("Project compiled successfully.")
Else 
	ALERT("Failed to compile the root project.")
End if  

```

## See also

[Compile project](../commands/compile-project)   
[COMPONENT LIST](../commands/component-list)
[Monitoring Project Dependencies](../../Project/components.md#monitoring-project-dependencies-monitoring-project-dependencies)

## Properties

|  |  |
| --- | --- |
| Command number | 1868 |
| Thread safe | yes |



