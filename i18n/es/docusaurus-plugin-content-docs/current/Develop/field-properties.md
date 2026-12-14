---
id: structure-fields
title: Campos
---

<!-- INCLUDE my.section.id.Desc -->

### Class

![](../assets/en/Develop/inspector-class.png)

Esta propiedad está disponible para campos de tipo **Objeto** (en los proyectos 4D únicamente). Permite definir un **campo de tipo clase de objeto**, mejorando la compleción de código, la verificación de sintaxis y la validación en tiempo de ejecución al escribir código que incluya campos objeto.

Puede introducir cualquier nombre de clase válido en esta propiedad, incluyendo:

- Clases usuario (por ejemplo, `cs.MyClass`)
- Clases 4D integradas (por ejemplo, `4D.File`, `4D.Folder`)
- las clases [exposed](../Extensions/develop-components.md#sharing-of-classes) definidas por componentes (por ejemplo, `cs.MyComponent.MyClass`)

Si introduce un nombre de clase inválido, se activa una advertencia y se rechaza la entrada.

:::note

Las [**clases no transmisibles**](../Concepts/dt_object.md#streaming-support), como [las clases del modelo de datos ORDA](../ORDA/ordaClasses.md), [los identificadores de archivo](../API/FileHandleClass.md), [el servidor web](../API/WebServerClass.md)... no pueden asociarse a campos objeto.

:::

En su código, al asignar un valor a un campo de tipo clase de objeto, 4D verifica que pertenece a la clase declarada. Si no es así o si el objeto no tiene clase, se produce un error. El acceso a atributos desconocidos también provocará errores de sintaxis.

Para recuperar el nombre de la clase asociada en tiempo de ejecución, utilice la propiedad [`classID`](../API/DataClassClass.md#attributename), por ejemplo `ds.MyTable.MyField.classID`.

:::tip Entrada de blog relacionada

[Tipificación más estricta de objetos basada en clases](https://blog.4d.com/stricter-class-based-typing-for-objects/)

:::

### Clase `4D.Vector`

Si asigna `4D.Vector` como la clase de un campo de tipo Object, define un **campo vectorial**. Estos campos almacenan vectores y pueden utilizarse para consultar datos mediante funcionalidades de IA. Consulte la documentación de la [clase `4D.Vector`](../API/VectorClass.md) para ver cómo realizar consultas con vectores.

Tenga en cuenta que el [componente **4D Embedding Studio**](https://corner.4d.com/component/4d-embedding-studio) puede ayudarle a configurar y actualizar sus campos 4D.Vector.

Cuando se asigna la clase `4D.Vector` a un campo de tipo Object, aparece un icono específico como tipo de campo en el editor de estructuras: ![](../assets/en/Develop/ai-icon.png)

:::tip Entrada de blog relacionada

[Indexación vectorial en 4D: búsqueda de similitud más rápida para campos vectoriales 4D](https://blog.4d.com/vector-indexing-in-4d-faster-similarity-search-for-4d-vector-fields)

:::

