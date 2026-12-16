---
id: structure-indexes
title: Índices
---

Puede asociar índices con campos que utiliza frecuentemente para buscar y ordenar. Por ejemplo, puede indexar LastName, CompanyName o ProductName si planea buscar o ordenar entidades usando estos atributos. También utiliza esta propiedad para campos que establecen relaciones entre las tablas.

Cuando un índice está asociado con un campo, 4D crea una tabla de índice interna para el campo. Esta tabla permite a 4D realizar búsquedas y ordenaciones rápidas en ese campo. Al buscar o ordenar en un campo indexado, 4D se mueve a través de datos secuencialmente, examinando cada registro en el orden. La indexación permite a 4D realizar búsquedas y ordenar los datos sin tener que revisar todos los registros.

Puede indexar campos de tipo Alpha, Text, Date, Time, Boolean, Integer, Long integer, Integer 64 bits, Real, Picture y Object. A medida que añade y elimina registros, 4D actualiza automáticamente su tabla de índices. Si crea un índice para un campo que ya existe, 4D indexa automáticamente los datos existentes. Puede especificar tantos campos indexados como desee. Los índices también se reconstruyen durante operaciones específicas, como la conversión de bases de datos anteriores o la [compactación de datos](../MSC/compact.md).

Cada tabla de índices puede contener hasta:

- 128 mil millones de llaves para los índices Alpha, Text y Float
- 256 mil millones de llaves para otros tipos de índice (datos escalares)

No indexar todos los campos. Un índice aumenta el tamaño de la base de datos, usando más espacio en el disco. Utilizar muchos índices también aumenta el tiempo necesario para guardar un registro desde que 4D actualiza la tabla con cada validación de registro.

Los campos indexados se muestran en el tipo **negrita** en el editor de estructura.

## Tipos de índices

4D ofrece diferentes tipos de índices. La elección entre los diferentes tipos se basa generalmente en el resultado esperado y el tipo de datos presentes en el campo. There are several main types of indexes:

- **Índice estándar:** estos son índices de un solo campo utilizados para acelerar las operaciones estándar de bases de datos (búsquedas y ordenes).
- **Composite indexes:** These indexes store the combined values of two or more fields that are often searched for together, for example LastName+FirstName.
- **Índice de palabras clave:** estos índices solo están disponibles para campos de tipo Alfa, Texto e Imagen. Su objetivo es facilitar la búsqueda rápida dentro del texto o, en el caso de las imágenes, entre las palabras clave asociadas a las imágenes.
- **Object Standard indexes:** For Object type fields only. These indexes store all paths in object fields.
- **Vector indexes**: For Object type fields only. These indexes are designed to accelerate AI-based queries on Object fields storing [embeddings](./field-properties.md#4dvector-class).

### Índices estándar

A standard index is intended to accelerate database operations (a *standard* index refers to a generic index as opposed to a *keyword* or *composite* index which is specialized).

For standard indexes associated to scalar data, 4D offers two types of architectures: B-Tree and Cluster B-Tree.

- **B-Tree:** Índice de tipo B-Tree estándar. Este tipo de índice polivalente satisface la mayoría de los requisitos de indexación.
- **B-Clúster B-Tree:** índice de tipo B-Tree usando clusters. Esta arquitectura es más eficiente cuando el índice no contiene un gran número de llaves, es decir, cuando los mismos valores ocurren frecuentemente en los datos.

:::note

Un índice B-Tree asociado a un campo de tipo Texto almacena los primeros 1024 caracteres del campo (máximo). Por lo tanto, en este contexto, las búsquedas de cadenas que contengan más de 1024 caracteres fallarán.

:::

When you select an index for scalar data fields, 4D also provides the **Automatic** option. En este caso, 4D selecciona automáticamente la arquitectura de acuerdo con el tipo de datos en cuestión.

### Índices compuestos

Los índices compuestos almacenan los valores combinados de dos o más campos para cada entrada. El ejemplo clásico es un índice compuesto basado en los campos FirstName+LastName. La búsqueda de “Peter Smith” se optimizará en comparación con una búsqueda estándar (buscando “Smith” y luego buscando “Peter”).

4D aprovecha automáticamente los índices compuestos durante consultas y ordenaciones. Por ejemplo, si existe un índice compuesto “City+ZipCode”, se utilizará en el caso de una consulta del tipo “lastname=carter and city=new york y zipcode =102@”.

En el editor de estructuras, los índices compuestos solo se pueden crear usando el cuadro de diálogo de creación de índices. Para una descripción detallada de este cuadro de diálogo, consulte la sección "Crear un índice" a continuación.

### Keywords indexes

Puede utilizar un tipo específico de índice con los campos Alfa, Texto e Imagen: un índice de palabras claves.

- Cuando asocia este tipo de índice con un campo Alfa o Texto, el texto almacenado en el campo se indexará palabra por palabra. Todas las palabras serán indexadas incluso si tienen sólo 1 o 2 caracteres. Este tipo de índice acelerará las búsquedas de palabras clave posteriores entre los campos de texto de una manera dramática.  
  Es posible asociar tanto un índice estándar como un índice de palabras clave con los campos Alfa y Texto (cuando se almacena en los registros). 4D usará el índice apropiado dependiendo del contexto.

- Cuando asocia este tipo de índice con un campo Imagen, las búsquedas entre las palabras claves asociadas con las imágenes (metadatas) se aceleran considerablemente. Aviso: los índices de palabras claves se basan exclusivamente en metadatos del tipo IPTC/Keywords. Estos tipos de metadatos son soportados en particular por los formatos TIFF y JPEG (tenga en cuenta que BMP, PNG y GIF no los soportan). Otros tipos de metadatos no se gestionan mediante la indexación.  
  Los índices de palabras clave para las imágenes se actualizan automáticamente por 4D cada vez que se guarda el campo Imagen (cuando se crea o modifica un registro, cuando se importan datos, y así sucesivamente). Los metadatos de tipo IPTC/Keywords son indexados automáticamente por 4D cuando se encuentran en la imagen (no es necesario ejecutar el comando [`SET PICTURE METADATA`](../commands/set-picture-metadata) para incluirlos en el índice del campo Imagen).

Puede utilizar el comando [`DISTINCT VALUES`](../commands/distinct-values) para obtener la lista de palabras claves que contiene un índice de palabras claves.

Para utilizar los índices de palabras claves de imágenes o de texto, se emplea el operador [`%`](../Concepts/dt_string.md#keywords): este operador debe incluirse en las fórmulas de consulta o de ordenación para poder utilizar específicamente un valor de índice. Por ejemplo:

```4d
QUERY([PICTURES];[PICTURES]Photos %"cats")
// busca fotos relacionadas con la palabra clave gatos
```

Esto funciona de la misma manera para todos los comandos de consulta y ordenación: [`QUERY BY FORMULA`](../commands/query-by-formula), [`QUERY SELECTION`](../commands/query-selection), [`ORDER BY`](../commands/order-by), etc.

### Object Standard index

The Object standard index is available for any Object type field, regardless of whether that field has a defined class or not. When it is selected, all attribute paths are automatically indexed.

:::tip Entrada de blog relacionada

[Object Standard: a Real Name for Object Field Indexes](http://blog.4d.com/object-standard-a-real-name-for-object-field-indexes)

:::

### Índice vectorial

Un índice vectorial puede asociarse a un campo de tipo Object asociado a una `[clase](./field-properties.md#4dvector-class) `4D.Vector\`. En este caso, están disponibles las siguientes opciones:

![](../assets/en/Develop/vector-index.png)

- **Coseno**: el índice vectorial está optimizado para cálculos de [similitud coseno](../API/VectorClass.md#understanding-the-different-vector-computations).
- **Dot**: el índice vectorial está optimizado para cálculos de [similitud dot](../API/VectorClass.md#understanding-the-different-vector-computations).
- **Euclidiano**: el índice vectorial está optimizado para cálculos de [distancia euclidiana](../API/VectorClass.md#understanding-the-different-vector-computations).

Puede seleccionar uno o más tipos de índice para sus campos vectoriales, el índice apropiado se utilizará automáticamente dependiendo del cálculo efectuado. Por motivos de optimización, se recomienda seleccionar únicamente los tipos de índice necesarios.

:::tip

Selecting the [**Object Standard**](#object-standard-index) index in addition to vector index(es) can significantly speed up processing, especially when the field contains null vectors.

:::

:::tip Entrada de blog relacionada

[Indexación vectorial en 4D: búsqueda de similitud más rápida para campos vectoriales 4D](http://blog.4d.com/vector-indexing-in-4d-faster-similarity-search-for-4d-vector-fields)

:::

:::warning Limitación: índices vectoriales y transacciones

Los índices vectoriales no son compatibles con el [procesamiento de transacciones](../Develop/transactions). Cuando los registros indexados por vector son insertados, actualizados o eliminados en una transacción, los cambios correspondientes en el índice no son validados ni anulados con la transacción. Como resultado, el índice vectorial puede volverse inconsistente con el estado de la base de datos después de una anulación, y los resultados de búsqueda pueden no reflejar los datos guardados.

:::

## Lista de índices

El botón ![](../assets/en/Develop/index-list.png) de la barra de herramientas en el editor de estructuras muestra la ventana Lista de índices. Esta ventana muestra la lista de todos los índices de la estructura, independientemente de su tipo:

![](../assets/en/Develop/index-window.png)

La lista de índices se puede utilizar para ver las propiedades principales de los índices:

- **Tipo:** tipo de índice. Each type of index (Automatic, B-tree, Cluster B-tree, Keyword, Object Standard, Euclidean, Cosine, Dot) is depicted with a different icon.
- **Descripción:** tabla y campo(s) del índice. Para un índice compuesto, esta lista contiene todos los campos del índice.
- **Nombre:** nombre del índice. Esta propiedad se utiliza, sobre todo, en los comandos del lenguaje. Puede cambiar o añadir un nombre de índice haciendo doble clic en esta columna.

El botón **[+]** muestra el cuadro de diálogo de la propiedad de índice y le permite editar el índice seleccionado o agregar un nuevo índice cuando ningún índicen se seleccionó.  
El botón **[-]** elimina el índice seleccionado (aparece un cuadro de diálogo de confirmación).  
Este botón sirve, sobre todo, para eliminar índices compuestos.

Dos comandos adicionales están disponibles en el menú asociado con el botón de la herramienta (activado cuando se selecciona un índice:

- **Edición:** muestra las propiedades del índice seleccionado en el cuadro de diálogo de las propiedades del índice (ver el párrafo siguiente). Este comando tiene el mismo efecto que hacer doble clic en una línea de la lista (excepto en el área del nombre).
- **Reconstruir:** se puede utilizar para eliminar y reconstruir el índice seleccionado. Al seleccionar este comando, aparece un cuadro de diálogo de confirmación.

## Creación de un índice

Para crear directamente un **índice estándar**:

1. Seleccione un campo y luego elija un valor en el menú "Index" de la **paleta Inspector**.  
**OR**  
Right-click on the field then select a value from the **Index>** submenu of the context menu.

Para crear un **índice compuesto** o cualquier otro tipo de índice usando el cuadro de diálogo de creación de índice:

1. Seleccione varios campos mientras mantiene presionada la tecla **Mayús** (para selección adyacente) o **Ctrl** (Windows) o **Comando** (macOS), luego haga clic derecho en uno de los campos y seleccione **Nuevo índice compuesto. .** en el menú contextual.  
**OR**  
Select the **New Index...** in the context menu of the table or select **Index** in the add objects menu of the [Structure editor toolbar](./structure-editor.md#toolbar).

A continuación, aparece el cuadro de diálogo de configuración del índice.

![](../assets/en/Develop/index-add.png)

Contiene los siguientes elementos:

- **Tabla:** lista de todas las tablas de la base de datos. Seleccione en este menú la tabla a la que pertenecerá el índice asociado.
- **Nombre:** campo para introducir el nombre del índice. Este nombre se utiliza en los comandos del lenguaje 4D.
- **Tipo:** menú de selección del tipo de índice a crear. Si mantiene la opción "Automático", 4D elegirá automáticamente el tipo de índice de acuerdo con el contenido del campo.
- **Lista de campos:** esta área se utiliza para especificar los campos asociados con el índice. Puede contener un campo por defecto dependiendo de la selección actual en el editor.

Para agregar un campo al índice, haga clic en el botón **[+]**. Fields of the selected table that are compatible with the selected index type are listed so that you can choose the field to be added to the index.

- Si desea crear un índice compuesto, añada cada campo que se incluirá en el índice sucesivamente. Una vez completada la lista, puede reordenar los campos usando los botones de flecha o usando arrastrar y soltar.
- Si crea un índice compuesto basado en los campos de la llave primaria, asegúrese de poner los campos en el mismo orden en la llave primaria y en el índice.
- Si ha seleccionado el tipo de “Índice de palabras claves”, sólo se pueden seleccionar los campos Alpha, Texto o Imagen. También en este caso, solo puede incluir un campo en el índice.

Para eliminar un campo del índice, selecciónelo en la lista y haga clic en el botón **[-]**.

Una vez configurado el índice, haga clic en **OK** para generarlo.

## Eliminación de un índice en el editor de estructuras

Puede eliminar índices que ya no son útiles. Esto se puede hacer directamente en el editor de estructura o mediante la ventana [Lista de índices](#index-list).

Para eliminar un índice estándar en el editor de estructuras

1. Right-click on the field associated with the index you want to delete, then uncheck the corresponding index name in the **Index>** submenu of the context menu.  
**OR**  
Double-click on the field associated with the index, then choose **None** in the Standard menu or uncheck the corresponding index option.

Index associated with **Unique** fields cannot be deleted directly, you must first uncheck the **Unique** attribute for the field.

La eliminación (y visualización) de un índice compuesto solo se puede efectuar desde la ventana Lista de índices, ver arriba.

## Reindexación de un campo

Puede reindexar un campo en cualquier momento; en otras palabras, reconstruir la(s) tabla(s) de índices asociados a él, de acuerdo con los datos presentes. Esto puede resultar útil en el caso del mantenimiento de aplicaciones.

La reindexación se puede llevar a cabo usando el comando **Rebuild** en la ventana [Lista de índices](#index-list).

Tenga en cuenta que modificar el [lenguaje de datos](../settings/database.md#text-comparison) o ciertas operaciones de mantenimiento como la  [compactación](../MSC/compact.md) también causará la reconstrucción de los índices.
