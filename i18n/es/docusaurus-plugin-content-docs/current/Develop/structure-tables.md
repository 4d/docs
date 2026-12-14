---
id: structure-tables
title: Tablas
---

Las tablas son la base de cada base de datos 4D. Cada tabla define una colección de registros que comparten el mismo conjunto de campos y propiedades. En el editor de estructuras, las tablas se representan como objetos gráficos que puede crear, renombrar o eliminar, y cuyos atributos puede configurar individualmente.

Utilizando las herramientas proporcionadas por 4D, puede:

- Definir tablas y administrar sus llaves y relaciones primarias
- Definir y editar propiedades a nivel de tabla como triggers, visibilidad y replicación
- Controlar las reglas de nombres y organizar las tablas en carpetas para facilitar el mantenimiento

## Creación de una tabla

Puede crear una nueva tabla directamente en la ventana de la estructura, o a través de un cuadro de diálogo. La creación directa es más rápida; pero la creación usando el cuadro de diálogo le permite especificar ciertos parámetros de la tabla y cancelar la operación cuando sea necesario. También puede crear tablas usando copiar y pegar.

- Para crear una nueva tabla directamente:

1. Haga clic derecho en un área vacía de la ventana del editor de estructuras, luego seleccione **Agregar tabla...** en el menú contextual.  
**O**  
En el menú añadir objetos de la [Barra de herramientas del editor de estructuras](./structure-editor.md#toolbar), elija la opción Tabla.

4D crea la tabla directamente en el editor de estructuras. A continuación, puede cambiar su nombre, añadir campos, etc.

:::note

Si quiere poner la tabla en una carpeta específica, necesita usar la Página principal del Explorador.

:::

- Para crear una nueva tabla usando el cuadro de diálogo "Nueva tabla":

1. Elija **Nueva > Tabla...** en el menú **Archivo** (o en el botón **Nuevo** de la barra de herramientas 4D).  
**O**  
En la página de tablas del explorador, haga clic en el botón **\[+]**.

Aparece el cuadro de diálogo "Nueva tabla". 4D nombra la primera tabla `Table_1` y luego los números secuencialmente:

![](../assets/en/Develop/new-table.png)

2. (opcional) Modifica el [nombre de la tabla](../Concepts/identifiers.md#tables-and-fields) que quiere crear.
3. (opcional) Especifique la carpeta en la que desea colocar la nueva tabla.  
De forma predeterminada, la tabla se coloca en el nivel más alto de la jerarquía de carpetas ("Nivel superior"). Las carpetas se gestionan en la página principal del explorador.
4. Haga clic en **OK** para validar.  
4D crea una nueva imagen de tabla. Se convierte en la imagen de tabla seleccionada en la ventana del editor de estructuras.

- Para crear una nueva tabla copiando y pegando:

1. Seleccione y copie la(s) tabla(s) a duplicar.
2. Pegue la(s) tabla(s) en la ventana del editor de estructuras.

La tabla se pega con todos sus campos y propiedades.

## Renombrar una tabla

Puede renombrar tablas en cualquier momento. Si ha utilizado el nombre de tabla antiguo en un método, 4D lo cambia automáticamente al nuevo nombre siempre que el método esté cerrado. Si el método está abierto, debe hacer los cambios usted mismo. Cada nombre de tabla debe ser único en la base de datos.

Puede renombrar una tabla directamente en el editor de estructuras, en el explorador, o usando la paleta Inspector.

Para renombrar una tabla directamente (Editor de estructura o página Tablas del Explorador), **haga clic dos veces** en el nombre de la tabla (si la tabla ya está seleccionada, haga clic una vez) para que pase al modo de edición:

![](../assets/en/Develop/table-rename.png)

Introduzca el nuevo nombre y haga clic fuera de la tabla.

Para renombrar una tabla usando la paleta Inspector del editor de estructuras, haga doble clic en el nombre de la tabla (o seleccione **Propiedades de la tabla..** en el menú contextual de la tabla) e introduzca el nuevo nombre en el área "Nombre".

![](../assets/en/Develop/table-rename-2.png)

4D muestra el nombre y las propiedades de la tabla seleccionada en la paleta Inspector. Esta paleta también indica el número de la tabla. Si la paleta Inspector ya está abierta pero muestra las propiedades de otra tabla u otro objeto, sólo tiene que seleccionar la imagen de la tabla deseada y la paleta mostrará sus propiedades.

## Eliminando una tabla

Puede eliminar tablas de su base de datos. Hay dos maneras de borrar tablas en 4D: **eliminación permanente** (la tabla y sus datos son realmente eliminados de la base de datos) y **eliminación no permanente** (la tabla simplemente se pone en la Papelera del Explorador y puede ser recuperada de forma continua).

:::info

También puede eliminar tablas usando el [motor SQL de 4D](https://doc.4d.com/4Dv21/4D/21/4D-SQL-Reference.100-7649299.en.html).

:::

### Eliminación permanente

Para eliminar permanentemente una o más tablas de la base de datos en el editor de estructuras:

Seleccione la(s) tabla(s) a eliminar, luego elija **Limpiar** del menú **Editar** o elija **Eliminar** en el menú contextual de la tabla.

Un cuadro de diálogo de advertencia le pedirá que confirme la operación. Cuando haga clic en **OK**, 4D realiza las siguientes operaciones:

- La tabla se elimina permanentemente de la estructura. Todos los datos asociados a la tabla se eliminan permanentemente del archivo de datos.
- Cualquier método de activación asociado con la tabla se elimina.
- Los formularios y las listas asociadas a la tabla se transforman en formularios de proyecto y se colocan en la papelera del Explorador.

### Eliminación no permanente

La eliminación no permanente de una tabla consiste en ponerla en la papelera del proyecto (al que se puede acceder a través del Explorador), al igual que los mecanismos de eliminación de archivos implementados por Windows y macOS.

La tabla entonces ya no aparece en los editores 4D y su contenido se vuelve inaccesible, pero todavía se puede recuperar siempre y cuando no se vacíe la Papelera.

Para mover una o varias tablas a la Papelera desde el Editor de estructura, elija el comando Mover a la Papelera en el menú contextual de la tabla o seleccione las tablas que desea eliminar y presione la tecla **Suprimir** o **Retroceso**. Aparece un cuadro de diálogo de confirmación. Si hace clic en **OK**, la tabla pasa a la papelera. Se puede recuperar en cualquier momento desde la Página Papelera del Explorador.

### Números de tablas eliminadas

Cuando se elimina una tabla, las otras tablas de la base de datos no se renumeran, para evitar poner en peligro la estabilidad de la base de datos. Por lo tanto, es posible, por ejemplo, tener una base de datos con tres tablas numeradas 2, 4 y 5.

Tenga en cuenta que los números de tablas eliminadas permanentemente se reutilizan cuando las nuevas tablas se crean de forma simultánea.

## Propiedades de la tabla

Puede configurar varias propiedades para tablas usando la **paleta Inspector** o, para ciertas propiedades, usando el menú contextual de las tablas.

### Triggers

Una [trigger](./triggers) es un método que se ejecuta automáticamente cuando ocurren ciertos eventos relacionados con la tabla. Los eventos trigger pueden establecerse en la **paleta Inspector** o utilizando el menú contextual asociado con la tabla (clic derecho en el área de título de la tabla). Revise cada evento para el cual quiere [activar el trigger](./triggers#activating-and-creating-a-trigger).

Puede acceder al trigger de una tabla directamente desde el editor de estructuras haciendo clic en la **Editar. .** botón en la paleta Inspector o seleccionando **Editar método...** en el submenú contextual. También puede crear y mostrar triggers con la **página Métodos** del Explorador.

La [barra de información](./structure-editor.md#information-bar) del **Editor de estructuras** indica los triggers que están activados para cada tabla.

### Atributos

Puede establecer diferentes atributos para configurar la apariencia y el comportamiento general de cada tabla.

#### Invisible

Esta opción le permite hacer una tabla invisible en el modo Aplicación y para plug-ins. Puede activar esta opción para tablas auxiliares o tablas que no se utilicen temporalmente.

Hacer invisible una tabla le permite limitar las operaciones que un usuario puede realizar en una tabla haciendo que la tabla y sus campos sean invisibles en todos los editores y algunos cuadros de diálogo que aparecen en el entorno de la aplicación. Tampoco puede ser utilizado por plug-ins.

Los editores y los cuadros de diálogo correspondientes en el entorno de la aplicación incluyen lo siguiente:

- Todos los editores de consulta
- Ordenar por editor
- [Editor de etiquetas](../Desktop/labels.md)
- Editor de informes rápidos
- Cuadros de diálogo para exportar e importar datos
- Editor de fórmulas

En cada uno de estos editores, el usuario no puede ver o elegir la tabla o cualquiera de sus campos. Por ejemplo, el usuario no puede incluir ningún campo de una tabla invisible en un informe o etiqueta.

:::note Notas

- Al utilizar estos editores, los usuarios tienen la opción de guardar sus especificaciones (por ejemplo, la consulta o ordenación que crearon) en los archivos de disco. En este caso, todas las tablas o campos especificados que posteriormente se hagan invisibles pueden ser utilizados en la operación.
- Los usuarios pueden escribir los nombres de las tablas invisibles y los campos en el cuadro de diálogo.
- También es posible establecer este atributo para cada campo individualmente.

:::

Las tablas y campos invisibles se muestran en *cursiva* en la ventana del editor de estructuras.

#### Color de la imagen de la tabla

Un color puede ser atribuido a cada tabla. Usar colores ayuda a organizar la estructura de una gran base de datos. Por ejemplo, puede usar un color para todas las tablas que se relacionan con los clientes y otra para tablas que se relacionan con el inventario.

:::note

También es posible atribuir un color a cada campo individualmente, así como a cada relación.

:::

Para establecer el color de una o más tablas, haga su selección y luego elija el color utilizando:

- El botón **Color** de la barra de herramientas del editor de estructuras
- El comando **Color** en el menú contextual de las tablas
- La opción **Color** en la **paleta Inspector**

La opción **Automática** puede utilizarse para aplicar el color original estándar a la tabla.

#### Exponer como recurso REST

Esta opción controla si la [tabla está expuesta a solicitudes REST](../REST/configuration.md#exposing-tables).

:::note Notas

- También puede establecer esta opción en el nivel de cada campo de la tabla.
- Esta opción se utiliza en el contexto de las [funcionalidades de almacenamiento remoto de ORDA](../ORDA/remoteDatastores.md).

:::

#### Registros eliminados definitivamente

Esta opción le permite optimizar la eliminación de una selección de registros realizados utilizando el comando [`DELETE SELECTION`](../commands/delete-selection).

Cuando 4D elimina una selección, los marcadores de registro también se eliminan. Un marcador de registro es un encabezado adjunto al registro que contiene información relacionada con este registro. Eliminar marcadores y registros es más lento que eliminar sólo registros. En algunos casos, puede ser deseable no eliminar automáticamente los marcadores de registro.

Para acelerar el borrado de una selección grande hecha utilizando el comando [`DELETE SELECCION`](../commands/delete-selection), anule la selección de **Registros definitivamente eliminados**. No se eliminarán los marcadores de registro. Esta opción no puede ser definida por programación.

#### Habilitar replicación

:::info Obsoleto

Los mecanismos de replicación y sincronización usando SQL están obsoletos a partir de 4D 20 R3. Todavía son soportados, pero ahora se recomienda usar la [función de sello global basado en ORDA](../ORDA/global-stamp.md), proporcionando una solución flexible y robusta para implementar replicación y sincronización en 4D.

:::

#### Incluída en el archivo de registro

De forma predeterminada, esta opción se marca para todas las nuevas tablas creadas y para todas las tablas en bases de datos convertidas. Marque esta opción para que las operaciones realizadas en los datos de la tabla sean incluidas en el [archivo de registro de la base de datos](../Backup/log.md) (cuando se genere).

Esta opción generalmente debe ser chequeada para la mayoría de las tablas. Sin embargo, para fines de optimización, puede desmarcarlo, por ejemplo para tablas temporales o tablas utilizadas para importar datos.

Es importante tener en cuenta que esta opción sólo indica que los datos de la tabla deben ser almacenados si la base de datos utiliza un archivo de registro; no permite el procedimiento diario de transacciones en sí mismo a nivel de base de datos.

:::note Notas

- Esta opción se graba cuando la tabla no tiene una llave primaria.
- 4D muestra un icono de advertencia a la derecha de la opción **Incluir en archivo de registro** cuando no se cumplen las condiciones requeridas. Mientras se muestre este icono, el diario de transacciones aún no está habilitado.

:::

#### Cifrable

Esta opción controla si los datos almacenados en la tabla deben ser cifrados en el disco cuando [el cifrado del archivo de datos está habilitado](../MSC/encrypt.md).

Dado que el cifrado/descifrado puede llevar mucho tiempo, seleccionar las tablas para cifrar le permite optimizar el rendimiento de las bases de datos cifradas. Por ejemplo, sólo se pueden establecer las tablas que contienen datos personales como **Encriptable**.

Tenga en cuenta que esta opción marca tabla(s); no realiza ninguna operación de cifrado o descifrado. Para cifrar o descifrar tabla(s) seleccionadas en el archivo de datos, debe usar el comando [MSC](../MSC/encrypt.md) o llamar al [`Encrypt data file`](../commands/encrypt-data-file).

:::warning

- Cuando modifica el valor de esta opción para una tabla en una base de datos ya cifrada, también debe usar el comando [MSC](../MSC/encrypt.md) o llamar a [`Encrypt data file`](../commands/encrypt-data-file) para preservar la consistencia de los datos. De lo contrario, no se le permitirá guardar datos en la tabla modificada (los errores serán devueltos por 4D al intentar guardar registros).
- El cifrado de datos almacenados fuera del archivo de datos no es administrado por esta opción.

:::

### Comentarios

El área **Comentarios** de la **paleta Inspector** le permite almacenar información adicional sobre la tabla. Estos comentarios están disponibles para todos los desarrolladores. Tenga en cuenta que cada campo y cada relación tiene su propio área de comentarios.

### SQL

- El menú "Esquemas" lista todos los esquemas SQL especificados en la base de datos. Puede usar este menú para establecer el esquema al que pertenecerá la tabla (también es posible modificar esta propiedad mediante comandos SQL). Cada base de datos tiene al menos un esquema, llamado **DEFAULT_SCHEMA**. Por defecto, todas las tablas pertenecen a este esquema. Para obtener más información sobre esquemas SQL, consulte la [sección **Esquemas**](https://doc.4d.com/4Dv21/4D/21/4D-SQL-engine-implementation.300-7649386.en.html#148386) en la guía de referencia *4D SQL*.
- El área de información indica si el nombre de la tabla respeta las reglas relativas a la nomenclatura SQL (por ejemplo, a diferencia de 4D, SQL no permite que un nombre de campo contenga espacios).

### Llaves primarias

Una llave primaria designa los campo(s) utilizados para identificar de forma única los registros en una tabla. Definir una llave primaria es necesario para las [funcionalidades del registro](../Backup/log.md).

Cree, edite y/o elimine las llaves primarias directamente usando el menú contextual del editor de estructuras o el [Administrador de llaves primarias](#primary-key-manager).

> **Nota:** las llaves primarias también pueden establecerse usando el lenguaje SQL mediante la cláusula **PRIMARY KEY** seguida por la lista de columnas.

#### Reglas para el uso de campos llave primaria

Los campos llave primaria deben manejarse con cuidado para garantizar la integridad de los datos en todo momento. En particular, un campo llave primaria debe respetar las siguientes reglas:

- no debe estar vacío,
- debe ser único,
- una vez creado, (en principio) nunca debe ser modificado, especialmente si:
  - [funcionalidades de sello global](../ORDA/global-stamp.md) están habilitadas,
  - [funcionalidad REST (o similar)](../REST/gettingStarted.md) está habilitada,
  - la base de datos se sincroniza periódicamente (copia de seguridad o réplica lógica usando el [archivo de registro](../Backup/log.md)).

Modificar el valor del campo llave primaria es altamente desaconsejado, incluso si 4D lo permite para casos de uso específicos.  
Si es absolutamente necesario modificar un valor de llave primaria (p.e. ha usado un campo de número de seguridad social como llave primaria y se han introducido valores incorrectos), es preferible deshabilitar (eliminar) la llave primaria actual y añadir un nuevo campo usado como llave primaria con asignación automática.

Los campos llave primaria pueden ser de tipo entero largo o formato UUID (tipo alfa). En la mayoría de los casos, recomendamos el formato UUID con la opción Auto UUID activada. Aunque el tipo entero largo ocupa menos espacio en disco, los UUIDs tienen muchas ventajas, por ejemplo, facilitando la fusión de bases de datos independientes, importación/exportación de datos, implementación de estrategias elaboradas de réplica/replicación o sincronización con sistemas externos.

#### Configurando llaves primarias

Para crear una llave primaria desde el editor de estructuras:

1. Seleccione los campos que componen la llave primaria de la tabla.
2. Haga clic derecho y elija **Crear llave primaria** en el menú contextual (este comando sólo se muestra para campos cuyo tipo es elegible para las llaves primarias).

No puede tener más de una llave primaria para cada tabla. Si ya se especificó una llave primaria, aparece un cuadro de diálogo de advertencia que indica que la llave primaria existente se desactivará.

La llave primaria se crea inmediatamente. Los campos incluidos en la llave primaria están *subrayados* en el editor y su descripción SQL muestra la palabra clave **PRIMARY KEY**.

Cuando crea una llave primaria en una tabla que ya contiene registros (usando un campo existente o agregando uno nuevo), 4D comprueba la conformidad de todos los valores presentes o realiza automáticamente operaciones de actualización:

- Los campo(s) pertenecientes a la llave primaria no pueden contener ningún valor duplicado. Si existen valores duplicados para la llave en los registros de la tabla, un cuadro de diálogo de advertencia parece indicar que no es posible crear la llave por esta razón.
- Si los valores duplicados están en blanco o son nulos (como en el caso de un campo clave añadido), puede marcar la opción de generación automática correspondiente (para campos Alpha o para campos Entero largo).  
En este caso, 4D examina todos los registros de la tabla y asigna automáticamente un valor calculado a cada llave primaria. Tenga en cuenta que este proceso es secuencial y puede requerir una cantidad significativa de tiempo si hay un número considerable de registros.

> **Nota:** las columnas pertenecientes a la llave primaria no aceptan valores NULL.

#### Eliminación de llaves primarias

Para eliminar una llave primaria de una tabla:

1. Haga clic derecho en la tabla que contiene la llave primaria y elija **Eliminar la llave primaria** en el menú contextual.
Aparece un cuadro de diálogo de confirmación. Haga clic en **OK** para eliminar la llave primaria.

#### Campo llave primaria por defecto

Cada nueva tabla creada en la base de datos contiene una llave primaria por defecto. Este campo, llamado **"ID"** por defecto, es de tipo Longint, y tiene, en particular, los siguientes atributos:

- Unique,
- Rechazar la introducción de valores NULL,
- Autoincremento,
- Índice automático.

Puede utilizar este campo tal cual, o cambiar su nombre y/o sus propiedades si lo desea (por ejemplo, puede querer utilizar un campo UUID). También puede eliminarlo si desea utilizar otro campos como llaves primarias. Sin embargo, se recomienda encarecidamente mantener al menos una llave primaria en cada tabla 4D.

:::note

En la [Página Estructura de las Preferencias](../Preferences/structure.md), puede modificar el nombre y el tipo de las llaves primarias que se crean por defecto.

:::

:::info

Las claves primarias por defecto no se añaden a las tablas que se crean con el comando SQL **CREATE TABLE**, o tablas que se importan en la base de datos.

:::

## Gestor de llaves primarias

El **gestor de llaves primarias** es una herramienta diseñada para facilitar la resolución de errores relacionados con la existencia de tablas sin llaves primarias, especialmente en el contexto de una base de datos con registro:

![](../assets/en/Develop/pk-manager.png)

Este asistente permite:

- diagnosticar la compatibilidad de cada tabla de la base de datos con el mecanismo de registro de 4D,
- proponer una corrección para cada tabla detectada que no sea compatible, concretamente mediante la creación de una llave primaria.

### Acceder al asistente

Hay dos formas de mostrar la ventana **Administrador de llaves primarias**:

- Desde la **ventana Error de llave primaria**: haga clic en el botón **Ejecutar el asistente** para que aparezca la ventana del asistente.

**Nota:** el gestor de llaves primarias se muestra en modo Diseño. Si la base de datos se inicia en modo Aplicación, el asistente no aparecerá de inmediato y tendrá que pasar al modo Diseño.

- Desde el **Editor de estructuras**: haga clic en el botón de la [barra de herramientas](./structure-editor.md#toolbar) de esta ventana para abrir el asistente.

### Cómo utilizar el asistente

La ventana **Gestor de llaves primarias** muestra una línea por cada tabla de la base de datos:

![](../assets/en/Develop/pk-1.png)

El asistente no tiene en cuenta las tablas que se encuentran en la Papelera.

El icono que aparece al principio de cada línea indica si la tabla requiere la atención del usuario:

| Icono                                  | Estado                                                                       | Descripción                                                                                                                                                                                                                                                                                                   |
| -------------------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![](../assets/en/Develop/pk-icon1.png) | OK                                                                           | Una llave primaria válida es definida para la tabla.                                                                                                                                                                                                                                          |
| ![](../assets/en/Develop/pk-icon2.png) | Sin llave primaria, campo(s) válido(s) | La tabla no tiene una llave primaria, pero contiene al menos un campo que podría convertirse la llave primaria.                                                                                                                                                                               |
| ![](../assets/en/Develop/pk-icon3.png) | Sin llave primaria, no hay campos elegibles                                  | La tabla no tiene una llave primaria ni ningún campo que pueda convertirse en ella (tendrá que crear un campo de llave primaria).                                                                                                                                          |
| ![](../assets/en/Develop/pk-icon4.png) | Atención                                                                     | La tabla no tiene una llave primaria pero no está en el registro (opción "Incluye en el archivo de registro" deshabilitada para la tabla). Es posible ocultar las tablas que se encuentren en este estado desmarcando la opción para mostrar advertencias. |

Para cada tabla registrada que no tenga una llave primaria, el asistente muestra un menú para definir la acción a realizar. Puedes elegir entre las siguientes opciones:

- **Ignorar:** no modifica la tabla. Los errores no se corrigen y el estado de la tabla no cambia. Utilice esta opción si desea intervenir más tarde, o si desea crear la llave primaria fuera del asistente. Esta opción resulta especialmente necesaria cuando se desea crear una llave primaria basada en varios campos de la tabla.

- **Utilizar un campo existente** (solo aparece en tablas que tengan al menos un campo que pueda servir como llave primaria): designa uno de los campos de la tabla como llave primaria. Cuando elige esta opción, el asistente sugiere el campo más apropiado por defecto. Si desea utilizar otro campo o si el asistente no puede identificar un campo particularmente apropiado (el asistente muestra *Seleccione un campo*), haga clic en el segundo menú de la línea para mostrar la lista de campos elegibles.

- **Crear un nuevo campo:** crea un nuevo campo llave primaria en la tabla. Este campo tendrá las mismas características que el que [se añade por defecto al crear una nueva tabla](#default-primary-key-field). Por defecto, el asistente propone crear un campo del tipo Longint, llamado “ID”. Puede modificar el nombre y el tipo de campos llaves primarias por defecto en las [Preferencias](../Preferences/structure.md#primary-key). También puede cambiar el nombre y/o tipo del campo directamente en la ventana principal del administrador de llaves primarias.

- **No registrar esta tabla:** desactiva la opción [**Incluir en el archivo de historial**](#include-in-log-file) para la tabla. Puede elegir esta opción en el caso de tablas temporales. Después de validar este cuadro de diálogo, se asigna a la tabla un estado de “Advertencia”.

Una vez que haya configurado los parámetros, haga clic en **Aplicar...** para aplicar los cambios a la base de datos o en **Cerrar** para cerrar el cuadro de diálogo sin modificar la base de datos. Al hacer clic en **Aplicar...**, aparece un cuadro de diálogo de confirmación que muestra las operaciones que se realizarán; puede confirmar o cancelar la operación.

Si ha designado campos existentes como llaves primarias, 4D comprueba cada tabla para asegurarse de que sus datos existentes respetan las reglas relativas a la singularidad y los valores nulos para este tipo de campo. Si, por ejemplo, un campo contiene valores duplicados o valores nulos, se genera un error. Tendrá que localizar y eliminar estas anomalías antes de poder activar el registro de los datos.

:::note

Para facilitar la corrección de los errores relacionados con las llaves primarias, los valores de las llaves primarias se muestran en la [página **Análisis de la actividad** del Centro de mantenimiento y seguridad](../MSC/analysis.md).

:::
