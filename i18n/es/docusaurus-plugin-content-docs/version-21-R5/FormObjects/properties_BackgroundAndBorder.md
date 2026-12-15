---
id: propertiesBackgroundAndBorder
title: Fondo y borde
---

## Color de fondo alternado

Permite definir un color de fondo diferente para las líneas o columnas impares de un list box. Por defecto, la opción *Automático* es seleccionada para las columnas de los list boxes: la columna utiliza el color alternativo de fondo definido al nivel del list box.

También puede definir esta propiedad utilizando el comando [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors).

#### Gramática JSON

| Nombre        | Tipos de datos | Valores posibles                                                        |
| ------------- | -------------- | ----------------------------------------------------------------------- |
| alternateFill | string         | todos los valores css; "transparent"; "automatic"; "automaticAlternate" |

#### Objetos soportados

[List Box](listbox_overview.md) - [Columna List Box](listbox-column.md)

#### Comandos

[`OBJECT GET RGB COLORS`](../commands/object-get-rgb-colors) - [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors)

---

## Color de fondo / Color de relleno

Define el color de fondo o el color de relleno de un objeto. Se puede definir para algunos objetos estándar (propiedad JSON `fill`) o para los [objetos de "estilo personalizado"](#custom-button-custom-check-box-or-custom-radio-button) (propiedad JSON `borderFillColor`).

:::note

La propiedad **Color de fondo** se denomina **Color de fondo** en los objetos [List box](listbox_overview.md), [Columna de List box](listbox-column.md) y [Pie de List box](listbox-header-footer.md#footers).

:::

### Objetos estándar

En el caso de una columna list box, por defecto se selecciona *Automático*: la columna utiliza el color de fondo definido al nivel del list box.

#### Gramática JSON

| Nombre | Tipos de datos | Valores posibles                         |
| ------ | -------------- | ---------------------------------------- |
| fill   | string         | un valor css; "transparent"; "automatic" |

#### Objetos soportados

[Lista jerárquica](list_overview.md) - [Entrada](input_overview.md) - [List Box](listbox_overview.md) - [Columna List Box](listbox-column.md) - [Pie List Box](listbox-header-footer.md#footers) - [Óvalo](shapes_overview.md#oval) - [Rectángulo](shapes_overview.md#rectangle) - [Área de texto](text.md)

#### Comandos

[`LISTBOX Get row color`](../commands/listbox-get-row-color) - [`LISTBOX SET ROW COLOR`](../commands/listbox-set-row-color) - [`OBJECT GET RGB COLORS`](../commands/object-get-rgb-colors) - [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors)

### Botón personalizado, casilla de selección personalizada o botón radio personalizado

Esta propiedad le permite asignar un atributo de color de fondo a los [botones personalizados](./button_overview.md#custom), [casillas de selección personalizadas](./checkbox_overview.md#custom), o [botones radio personalizados](./radio_overview.md#custom). Además, los [botones personalizados](./button_overview.md#custom) deben tener el [estilo de línea de borde "personalizado"](#border-line-style). En otros contextos, esta propiedad se ignora.

#### Gramática JSON

| Nombre          | Tipos de datos | Valores posibles                         |
| --------------- | -------------- | ---------------------------------------- |
| borderFillColor | string         | un valor css; "transparent"; "automatic" |

#### Objetos soportados

[Botón Personalizado](./button_overview.md#custom) (con el [estilo de borde "Personalizado"](#border-line-style) - [Casilla de selección personalizada](checkbox_overview.md#custom) - [Botón de radio personalizado](radio_overview.md#custom)

#### Comandos

[`OBJECT GET RGB COLORS`](../commands/object-get-rgb-colors) - [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors)

#### Ver también

[Transparente](#transparente)

---

## Expresión color de fondo {#background-color-expression}

`List box de tipo colección y de tipo selección de entidades`

Una expresión o una variable (no se pueden utilizar variables array) para aplicar un color de fondo personalizado a cada línea del list box. La expresión o la variable se evaluará para cada línea mostrada y debe devolver un valor de color RGB. Para más información, consulte la descripción del comando [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors).

También puede establecer esta propiedad utilizando el comando [`LISTBOX SET PROPERTY`](../commands/listbox-set-property) con la constante `lk background color expression`.

> Con los list box de tipo colección o selección de entidades, esta propiedad también puede definirse utilizando una [Meta Info Expression](properties_Text.md#meta-info-expression).

#### Gramática JSON

| Nombre        | Tipos de datos | Valores posibles                                 |
| ------------- | -------------- | ------------------------------------------------ |
| rowFillSource | string         | Una expresión que devuelve un valor de color RGB |

#### Objetos soportados

[List Box](listbox_overview.md) - [Columna List Box](listbox-column.md)

#### Comandos

[`LISTBOX Get property`](../commands/listbox-get-property) - [`LISTBOX SET PROPERTY`](../commands/listbox-set-property)

---

## Color del borde {#border-color}

Permite definir el color del borde. El efecto de esta propiedad varía ligeramente dependiendo del tipo de objeto al que se aplique.

- **objetos con las propiedades de texto**: [botones](./button_overview.md) (todos los estilos excepto "Personalizado", ver más abajo), [listas jerárquicas](list_overview.md), [campos de entrada](input_overview.md), [list boxes](listbox_overview.md), [indicadores de progreso](./progressIndicator.md), [reglas](./ruler.md) y [áreas de texto](text.md).  
Por defecto, el color del borde de estos objetos se establece automáticamente en función de su propiedad [**color de fuente**](./properties_Text.md#font-color). Esta configuración por defecto corresponde a la opción **Idéntica a la fuente** en la Lista de Propiedades (la propiedad `borderColor` no está definida en JSON).  
Puede separar estas dos propiedades definiendo un valor de color para la propiedad "Color de borde" del objeto (solo disponible cuando la propiedad [**estilo de línea de borde**](#border-line-style) está **Normal** (`solid` en la propiedad JSON) o **puntado**).

- **objects without text properties**: [4D View Pro areas](viewProArea_overview.md), [4D Write Pro areas](writeProArea_overview.md), [button grids](buttonGrid_overview.md), [picture buttons](pictureButton_overview.md), [picture pop-up menus](picturePopupMenu_overview.md), [plug-in areas](pluginArea_overview.md), [subforms](subform_overview.md), [spinners](spinner.md), [splitters](splitters.md), [steppers](stepper.md), [web areas](webArea_overview.md).  
La propiedad color del borde permite definir el color de los bordes. El valor de color por defecto es "Automático", es decir, el borde se muestra con el color definido automáticamente por su sistema operativo.

- **Botones personalizados**: [botones personalizados](./button_overview.md#custom) con [estilo de borde personalizado](#border-line-style), [casillas de selección personalizadas](./checkbox_overview.md#custom) y [botones de opción personalizados](./radio_overview.md#custom).  
En este caso, la propiedad de color del borde define el color de un borde *interior*, que es un atributo del objeto en sí mismo no una propiedad de decoración. Este borde interior también puede tener un [ancho](#border-width) (solo se muestra si el ancho es mayor que 0).

#### Gramática JSON

| Nombre      | Tipos de datos | Valores posibles                         |
| ----------- | -------------- | ---------------------------------------- |
| borderColor | string         | un valor css; "transparent"; "automatic" |

#### Objetos soportados

[4D View Pro area](viewProArea_overview.md) - [4D Write Pro area](writeProArea_overview.md) - [Button](./button_overview.md) - [Button Grid](buttonGrid_overview.md) - [Check Box ("custom" style)](checkbox_overview.md#custom) - [Hierarchical List](list_overview.md) - [Input](input_overview.md) - [List Box](listbox_overview.md) - [Picture Button](pictureButton_overview.md) - [Picture Pop-up Menu](picturePopupMenu_overview.md) - [Plug-in Area](pluginArea_overview.md) - [Progress Indicator](./progressIndicator.md) - [Radio Button ("custom" style)](radio_overview.md#custom) - [Ruler](./ruler.md) - [Text Area](text.md) - [Spinner](spinner.md) - [Splitter](splitters.md) - [Stepper](stepper.md) - [Subform](subform_overview.md) - [Web Area](webArea_overview.md)

#### Comandos

[`OBJECT GET RGB COLORS`](../commands/object-get-rgb-colors) - [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors)

#### Ver también

[Color de línea](#line-color) (para formas)

## Estilo de línea de borde {#border-line-style}

Permite definir un estilo para el borde del objeto. Las siguientes opciones están disponibles (no todas las opciones son posibles, dependiendo del objeto):

| Estilo             | Objetos (\*)                                            | Descripción                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------ | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ninguno            | all                                                                        | Los objetos aparecen sin borde.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Plano              | all                                                                        | Los objetos aparecen enmarcados con una línea continua de 1 pt. línea de borde. (valor json "solid)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Punteado           | all                                                                        | Los objetos aparecen enmarcados con una línea punteada de 1 pt. línea de borde.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Elevado            | all                                                                        | Los objetos aparecen enmarcados con un efecto 3D.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Hundido            | all                                                                        | Los objetos aparecen enmarcados con un efecto 3D en relieve.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Doble              | all                                                                        | Los objetos aparecen enmarcados con una línea doble, es decir, dos líneas continuas de 1 pt. líneas separadas por un píxel.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Sistema            | todos *excepto* [botones](button_overview.md) y [campos de texto](text.md) | Los objetos se muestran con un borde según las especificaciones gráficas del sistema operativo.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Sistema redondeado | [entradas](input_overview.md)                                              | En macOS, los objetos aparecen con un efecto de borde nativo del sistema denominado "Liquid Glass" (para más información sobre Liquid Glass, consulte [esta entrada del blog 4D](https://blog.4d.com/the-new-macos-tahoe-design-comes-to-your-4d-applications/)). Incluye un borde interior definido por el sistema, el radio de las esquinas, el color del borde gris y el relleno interior. Tenga en cuenta que el aspecto "Liquid Glass" *no* se utiliza en un objeto de entrada multilínea si la [propiedad de barras de desplazamiento](./properties_Appearance.md#vertical-scroll-bar) está activada (en este caso se utiliza "System").<br/> En Windows, este estilo es similar al "Sistema" durante la ejecución. |
| Personalizado      | [botones personalizados](./button_overview.md#custom)                      | Activa el estilo de borde interior, que incluye un conjunto de propiedades adicionales: [Color de fondo](#fill-color), [Color del borde](#border-color), [Ancho del borde](#border-width) y [Radio de las esquinas](#corner-radius). <br/>![](../assets/en/FormObjects/custom-button.png)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

(\*) "all" significa "todos los objetos soportados" listados a continuación.

:::tip Entradas de blog relacionadas

- [Personalizar los botones, botones de opción y casillas de selección con las propiedades de fondo y borde](https://blog.4d.com/customize-buttons-radio-buttons-and-check-boxes-with-background-and-border-properties).
- [De a los objetos de su formulario el color de borde que se merecen](https://blog.4d.com/give-your-form-objects-the-border-color-they-deserve)
- [Elija el estilo de entrada nativo adecuado para su interfaz en macOS](https://blog.4d.com/choose-the-right-native-input-style-for-your-interface-on-macos)

:::

#### Gramática JSON

| Nombre      | Tipos de datos | Valores posibles                                                                             |
| ----------- | -------------- | -------------------------------------------------------------------------------------------- |
| borderStyle | text           | "custom", "dotted", "double", "none", "raised", "solid", "sunken", "system", "systemRounded" |

#### Objetos soportados

[Área 4D View Pro](viewProArea_overview.md) - [Áreas 4D Write Pro](writeProArea_overview.md) - [Botones](button_overview.md) - [Rejilla de botones](buttonGrid_overview.md) - [Lista jerárquica](list_overview.md) - [Entrada](input_overview.md) - [List Box](listbox_overview.md) - [Botón imagen](pictureButton_overview.md) - [Menú emergente con imagen](picturePopupMenu_overview.md) - [Área Plug-in](pluginArea_overview.md) - [Indicador de progreso](progressIndicator.md) - [Regla](ruler.md) - [Spinner](spinner.md) - [Stepper](stepper.md) - [Subformulario](subform_overview.md) - [Área de texto](text.md) - [Área web](webArea_overview.md)

#### Comandos

[`OBJECT Get border style`](../commands/object-get-border-style) - [`OBJECT SET BORDER STYLE`](../commands/object-set-border-style)

#### Ver también

[Tipo de línea punteada](#dotted-line-type) (formas)

---

## Ancho del borde {#border-width}

Permite definir el ancho del borde interior para:

- los [botones personalizados](./button_overview.md#custom) con el [estilo de borde "personalizado"](#border-line-style),
- las [casillas de selección personalizadas](./checkbox_overview.md#custom),
- los [botones radio personalizados](./radio_overview.md#custom).

En otros contextos, esta propiedad se ignora.

El valor se expresa en píxeles.

#### Gramática JSON

| Nombre      | Tipos de datos | Valores posibles                                                            |
| ----------- | -------------- | --------------------------------------------------------------------------- |
| borderWidth | number         | Valor entero (píxeles). Valor mínimo = 0 |

#### Objetos soportados

[Botón personalizado)](./button_overview.md#custom) (con [Estilo de línea de borde "Personalizado" (#border-line-style)) - [Casilla de selección personalizada)](checkbox_overview.md#custom) - [Botón radio personalizado](radio_overview.md#custom)

---

## Radio de redondeo

<details><summary>Historia</summary>

| Lanzamiento | Modificaciones                                                             |
| ----------- | -------------------------------------------------------------------------- |
| 21 R5       | Soporte para botones, botones radio y casillas de selección personalizados |
| 19 R7       | Soporte para entradas y áreas de texto                                     |

</details>

Define la redondez de las esquinas (en píxeles) del objeto. Por defecto, el valor del radio es de 0 píxeles. Puede cambiar esta propiedad para dibujar objetos redondeados con formas personalizadas:

![](../assets/en/FormObjects/shape_rectangle.png)

El valor mínimo es 0, en este caso se dibuja un objeto estándar no redondeado.
El valor máximo depende del tamaño del rectángulo (no puede superar la mitad del tamaño del lado más corto del rectángulo) y se calcula dinámicamente.

En las [áreas de texto](./text.md) y las [áreas de entrada](./input_overview.md):

- la propiedad de radio de la esquina solo está disponible con los [estilos de línea de borde](#border-line-style) "ninguno", "sólido" o "punteado",
- la redondez de la esquina se dibuja **fuera** del área del objeto (el objeto aparece más grande en el formulario pero su [ancho](./properties_CoordinatesAndSizing.md#width) y [alto](./properties_CoordinatesAndSizing.md#height) no se amplían).

![](../assets/en/FormObjects/radius-text.png)

En los [botones personalizados](./button_overview.md#custom) (con un [estilo de borde personalizado](#border-line-style)), las [casillas de selección personalizadas](checkbox_overview.md#custom) y los [botones de opción personalizados](radio_overview.md#custom), el radio de las esquinas se dibuja **al interior** del área del objeto.

![](../assets/en/FormObjects/custom-button.png)  
![](../assets/en/FormObjects/custom-radius-runtime.png)

#### Gramática JSON

| Nombre       | Tipos de datos | Valores posibles          |
| ------------ | -------------- | ------------------------- |
| borderRadius | integer        | mínimo: 0 |

#### Objetos soportados

[Botón (estilo "personalizado")](./button_overview.md#custom) (con estilo de borde ["personalizado"](#border-line-style)) - [Casilla de selección (estilo "personalizado")](checkbox_overview.md#custom) - [Entrada](input_overview.md) - [Rectángulo](shapes_overview.md#rectangle) - [Área de texto](text.md) - [Botón de radio (estilo "personalizado")](radio_overview.md#custom)

#### Comandos

[OBJECT GET CORNER RADIUS](../commands/object-get-corner-radius) - [OBJECT SET CORNER RADIUS](../commands/object-set-corner-radius)

---

## Tipo de línea punteada {#dotted-line-type}

Describe el tipo de línea punteada como una secuencia de puntos blancos y negros.

#### Gramática JSON

| Nombre          | Tipos de datos             | Valores posibles                                                                                                                                 |
| --------------- | -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| strokeDashArray | arrays numéricos o cadenas | Ej. "6 1" o \[6,1\] para una secuencia de 6 puntos negros y 1 punto blanco |

#### Objetos soportados

[Rectángulo](shapes_overview.md#rectangle) - [Óvalo](shapes_overview.md#oval) - [Línea](shapes_overview.md#line)

---

## Ocultar líneas vacías finales

Controla la visualización de las líneas vacías adicionales añadidas en la parte inferior de un objeto list box. Por defecto, 4D añade esas líneas adicionales para llenar el área vacía:

![](../assets/en/FormObjects/property_hideExtraBlankRows1.png)

Puede eliminar estas líneas vacías seleccionando esta opción. La parte inferior del objeto del list box se deja vacía:

![](../assets/en/FormObjects/property_hideExtraBlankRows2.png)

#### Gramática JSON

| Nombre             | Tipos de datos | Valores posibles |
| ------------------ | -------------- | ---------------- |
| hideExtraBlankRows | boolean        | true, false      |

#### Objetos soportados

[List Box](listbox_overview.md)

#### Comandos

[`LISTBOX Get property`](../commands/listbox-get-property) - [`LISTBOX SET PROPERTY`](../commands/listbox-set-property)

---

## Color de línea

Designa el color de las líneas del objeto.
El color puede ser especificado por:

- un nombre de color - como "red"
- un valor HEX - como "# ff0000"
- un valor RVA - como "rgb (255,0,0)"

También puede definir esta propiedad utilizando el comando [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors).

#### Gramática JSON

| Nombre | Tipos de datos | Valores posibles                         |
| ------ | -------------- | ---------------------------------------- |
| stroke | string         | un valor css, "transparent", "automatic" |

:::note

Esta propiedad también está disponible para objetos con propiedades de texto, en cuyo caso designa tanto el [color de la fuente](properties_Text.md#font-color) como las líneas del objeto, salvo que se haya utilizado la propiedad [color del borde](#border-color).

:::

#### Objetos soportados

[Línea](shapes_overview.md#line) - [Óvalo](shapes_overview.md#oval) - [Rectángulo](shapes_overview.md#rectangle)

#### Comandos

[`OBJECT GET RGB COLORS`](../commands/object-get-rgb-colors) - [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors)

---

## Ancho de línea

Designa el grosor de una línea.

#### Gramática JSON

| Nombre      | Tipos de datos | Valores posibles                                                                                                |
| ----------- | -------------- | --------------------------------------------------------------------------------------------------------------- |
| strokeWidth | number         | 0 para el ancho más pequeño en un formulario impreso, o cualquier valor de entero < 20 |

#### Objetos soportados

[Línea](shapes_overview.md#line) - [Óvalo](shapes_overview.md#oval) - [Rectángulo](shapes_overview.md#rectangle)

---

## Array colores de fondo {#row-background-color-array}

`List boxes de tipo array`

El nombre de un array para aplicar un color de fondo personalizado a cada línea o columna del list box.

Debe introducirse el nombre de un array Entero largo. Cada elemento de este array corresponde a una línea del list box (si se aplica al list box) o a una celda de la columna (si se aplica a una columna), por lo que el array debe tener el mismo tamaño que el array asociado a la columna. Puede utilizar las constantes descritas en el comando [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors). Puede utilizar las constantes del tema <a href="https://doc.4d.com/4Dv20/4D/20.1/SET-RGB-COLORS.302-6481080.en.html">SET RGB COLORS</a>.

Por ejemplo, dado un list box en el que las líneas tienen un color gris/gris claro alternado, definido en las propiedades del list box. También se ha definido para el list box un array de color de fondo con el fin de cambiar a naranja claro el color de las líneas en las que al menos un valor es negativo:

```4d
 <>_BgndColors{$i}:=0x00FFD0B0 // naranja
 <>_BgndColors{$i}:=-255 // valor por defecto
```

![](../assets/en/FormObjects/listbox_styles1.png)

A continuación, quiere colorear las celdas con valores negativos en naranja oscuro. A continuación, quiere colorear las celdas con valores negativos en naranja oscuro. Los valores de estos arrays tienen prioridad sobre los definidos en las propiedades del list box, así como los del array de color de fondo general:

```4d
 <>_BgndColorsCol_3{2}:=0x00FF8000 // naranja oscuro
 <>_BgndColorsCol_2{5}:=0x00FF8000
 <>_BgndColorsCol_1{9}:=0x00FF8000
 <>_BgndColorsCol_1{16}:=0x00FF8000
```

![](../assets/en/FormObjects/listbox_styles2.png)

Puede obtener el mismo resultado utilizando los comandos [`LISTBOX SET ROW FONT STYLE`](../commands/listbox-set-row-font-style) y [`LISTBOX SET ROW COLOR`](../commands/listbox-set-row-color). Tienen la ventaja de permitirle omitir el tener que predefinir arrays de estilo/color para las columnas: en su lugar son creadas dinámicamente por los comandos.

#### Gramática JSON

| Nombre        | Tipos de datos | Valores posibles                                    |
| ------------- | -------------- | --------------------------------------------------- |
| rowFillSource | string         | El nombre de un array entero largo. |

#### Objetos soportados

[List Box](listbox_overview.md) - [Columna List Box](listbox-column.md)

#### Comandos

[`LISTBOX Get array`](../commands/listbox-get-array) - [`LISTBOX GET ARRAYS`](../commands/listbox-get-arrays)

---

## Transparente

Define el fondo del list box como "Transparent". Cuando se define, se ignora cualquier [color de fondo alternativo](#alternate-background-color) o [color de fondo](#background-color--fill-color) definido para la columna.

#### Gramática JSON

| Nombre | Tipos de datos | Valores posibles |
| ------ | -------------- | ---------------- |
| fill   | text           | "transparent"    |

#### Objetos soportados

[List Box](listbox_overview.md)

#### Comandos

[`OBJECT GET RGB COLORS`](../commands/object-get-rgb-colors) - [`OBJECT SET RGB COLORS`](../commands/object-set-rgb-colors)

#### Ver también

[Color de fondo / Color de relleno](#background-color--fill-color)

