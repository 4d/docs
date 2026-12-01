---
id: project-dependencies
title: Project dependencies
slug: /commands/project-dependencies
displayed_sidebar: docs
---

<!--REF #_command_.Project dependencies.Syntax-->**Project dependencies** ( {*projectFile* : 4D.File} ) : Object<!-- END REF-->
<!--REF #_command_.Project dependencies.Params-->
<div class="no-index">

| Parámetros  | Tipo    |         | Descripción                                                                                                                         |
| ----------- | ------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| projectFile | 4D.File | &#8594; | Archivo .4DProject o .4dz cuyas dependencias deben resolverse. Si se omite, se utiliza el proyecto actual.                          |
| Resultado   | Object  | &#8592; | Objeto que contiene el archivo del proyecto raíz y sus dependencias en orden de compilación.                                        |

</div>
<!-- END REF-->

<div class="no-index">
<details><summary>Historia</summary>

| Lanzamiento | Modificaciones |
| ----------- | -------------- |
| 21 R6       | Añadido        |

</details>
</div>

## Descripción

**Project dependencies**<!--REF #_command_.Project dependencies.Summary--> devuelve las dependencias del proyecto actual, o las dependencias del archivo de proyecto pasado en *projectFile*.<!-- END REF--> Las dependencias se devuelven en el orden requerido para [compilarlas](../../Project/compiler.md#compile-components) antes del proyecto raíz.

El comando utiliza el [archivo `dependencies.json`](../../Project/components.md#dependenciesjson) del proyecto para determinar el orden de las dependencias. En un grafo de dependencias donde varios componentes dependen del mismo componente, la dependencia compartida se devuelve una sola vez y antes de sus dependientes. Los ciclos de dependencias no impiden que el comando devuelva un resultado; se notifican como advertencias.

:::note

El comando no recupera, descarga ni instala dependencias. La recuperación de dependencias sigue siendo responsabilidad del gestor de dependencias.

:::

El comando genera un [error estándar de 4D](../../Concepts/error-handling.md) si el archivo `dependencies.json` del proyecto raíz existe pero no se puede leer, contiene JSON no válido o tiene una estructura de manifiesto no válida (estos errores no se devuelven en la colección `errors` de una dependencia).

## Resultado

El objeto devuelto por **Project dependencies** contiene las siguientes propiedades:

| Propiedad                  | Tipo            | Descripción                                                                                                                                                                                                                                                     |
| -------------------------- | --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| projectFile                | 4D.File o Null  | Archivo del proyecto raíz que se compila en último lugar (`.4DProject` o `.4dz`). Mismo valor que el pasado en el parámetro *projectFile*, o archivo del proyecto actual si se omite. `Null` si no se encontró ninguno.                                          |
| dependencies               | Collection      | Dependencias en el orden requerido para la compilación. Cada dependencia aparece una sola vez.                                                                                                                                                                  |
| dependencies[].projectFile | 4D.File o Null  | Archivo `.4DProject` o `.4dz` de la dependencia. `Null` si la dependencia no está disponible.                                                                                                                                                                   |
| dependencies[].name        | Text            | Nombre del proyecto de la dependencia.                                                                                                                                                                                                                          |
| dependencies[].errors      | Collection      | Errores de esta dependencia. Pueden describir un componente dañado o no válido, un fallo de red al recuperarlo o una carpeta de componente que falta.                                                                                                           |
| dependencies[].warnings    | Collection      | Problemas no bloqueantes de la dependencia. Esta propiedad solo se devuelve cuando hay al menos una advertencia. Las advertencias pueden indicar incoherencias, ciclos de dependencias y advertencias registradas por el gestor de dependencias.                 |

:::tip Artículo de blog relacionado

[Compile 4D project dependencies in the right order using code](https://blog.4d.com/compile-4d-project-dependencies-in-the-right-order-using-code)

:::

## Ejemplo

Compilar las dependencias interpretadas en el orden requerido y, a continuación, compilar el proyecto raíz declarando esas dependencias como componentes:

```4d
var $dependency : Object

// Resolver las dependencias del proyecto actual en orden de compilación
var $deps:=Project dependencies

// Compilar cada dependencia disponible antes del proyecto que la utiliza
For each ($dependency; $deps.dependencies)	
		// Omitir las dependencias que no se pudieron resolver o que tienen errores.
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

// Compilar el proyecto raíz
var $options:={components: $deps.dependencies; targets: ["x86_64_generic"]}
$result:=Compile project($deps.projectFile; $options)
If ($result.success)
	ALERT("Project compiled successfully.")
Else 
	ALERT("Failed to compile the root project.")
End if  

```

## Ver también

[Compile project](../commands/compile-project)  
[COMPONENT LIST](../commands/component-list)  
[Monitoring Project Dependencies](../../Project/components.md#monitoring-project-dependencies-monitoring-project-dependencies)

## Propiedades

|  |  |
| --- | --- |
| Número de comando | 1868 |
| Hilo seguro | yes |

