---
id: overview
title: 4D-Embedding-Studio
---

# 4D-Embedding-Studio

## Generalidades {#overview}

4D Embedding Studio es un componente para definir, procesar y mantener vectores de embedding de IA directamente en las entidades de sus dataclasses 4D. 

Puede utilizar el componente sin escribir una sola línea de código: seleccione atributos de sus dataclasses para construir las frases que se vectorizarán y especifique el modelo que se utilizará. Para cada entidad, el componente llama a la API de embedding y almacena los valores `4D.Vector` resultantes. Configure el planificador de embeddings para (re)calcular los vectores de sus datos a intervalos fijos o bajo demanda. 

Después puede utilizar la función [`query()` por vector](https://developer.4d.com/docs/API/DataClassClass#query-by-vector-similarity) de ORDA para consultar sus datos utilizando la semántica.

Si desea tener más control sobre sus embeddings, el componente ofrece una amplia API que le permite personalizar cada paso del proceso de vectorización de datos, gestionar el planificador e integrar funcionalidades RAG (*Retrieval Augmented Generation*) de alto rendimiento en su aplicación 4D.


## Requisitos {#requirements}

- [4D-AIKit](https://github.com/4d/4D-AIKit) (cargado automáticamente como dependencia). 
- Proyecto 4D (21 R5 o posterior) con la siguiente configuración:
  - un alias de modelo válido 
  - una dataclass con un atributo `4D.Vector` (campo objeto a nivel de la base de datos).


## Inicio rápido {#quick-start}

**1. Añada un campo de tipo Objeto a la tabla y asócielo a la clase `4D.Vector`.**  
**2. Seleccione **Embedding Studio...** en el menú **Diseño** para mostrar la ventana de Embedding Studio.**  

![menu](../assets/en/embedding-studio/menu.png)  

**3. Para cada atributo `4D.Vector` listado, escriba una frase descriptiva basada en los atributos de la dataclass.**  
Utilice el menú contextual para insertar los atributos apropiados.  
Esta frase se vectorizará para cada entidad.  
**4. Seleccione un alias de modelo (o cree uno nuevo).**   
**5. Seleccione "Ejecutar ahora" para lanzar la vectorización de sus datos o configure el planificador.**   


## Guía del usuario {#user-guide}

### Configuración de la dataclass {#configuring-the-dataclass}

Para utilizar la interfaz de 4D Embedding Studio, debe crear al menos un atributo objeto asociado a una clase `4D.Vector` en su datastore. Esto debe hacerse a nivel de la base de datos (solo los atributos de almacenamiento pueden ser embeddings).

En el editor de estructura, añada un campo Objeto a la dataclass (tabla) cuyas entidades desee consultar mediante IA e introduzca ["4D.Vector" como clase](https://developer.4d.com/docs/Develop/structure-fields#class). 

#### Soporte de dirty flag {#dirty-flag-support}

En una aplicación de producción, los datos rara vez son estáticos. Si un embedding se basa en el valor de un atributo que ha cambiado (por ejemplo, la descripción de un producto), queda obsoleto y puede dejar de ser relevante. Por defecto, 4D invalida automáticamente los embeddings afectados y los marca para su recálculo.

Si no utiliza un campo dirty flag (ver más abajo), 4D simplemente sustituye cualquier vector invalidado por `Null`. Por lo tanto, ya no se utiliza en las búsquedas hasta su próximo cálculo. Esta opción es adecuada para las aplicaciones que dan prioridad a la coherencia estricta: es mejor no devolver ningún resultado que basarse en un embedding que ya no corresponde a los datos actuales.

O bien, puede añadir a la estructura un campo Booleano llamado `<vectorName>_dirty` (por ejemplo, "myVector_dirty"). En este caso, cuando se requiere una actualización, este campo se establece en `True` y el vector asociado se conserva hasta que se recalcule. Su aplicación puede entonces elegir seguir utilizando este vector temporalmente o excluirlo mediante un filtro sobre `dirty = False`. El flag se borra automáticamente tras un guardado correcto.
Esta estrategia favorece la continuidad del servicio y le permite identificar con precisión los vectores que esperan ser recalculados. Si su lógica de negocio requiere un control total, también puede desactivar la invalidación automática y gestionar usted mismo este ciclo de vida.

*Nota: ciertas modificaciones, como un cambio de modelo, requieren que los vectores se sustituyan inmediatamente.* 


### Creación de un embedding {#creating-an-embedding}

Cuando selecciona **Embedding Studio...** en el menú **Diseño**, se muestra la ventana de Embedding Studio. 

La lista de la izquierda muestra todos los atributos de clase `4D.Vector` definidos en el datastore. Puede añadir tantos atributos vector como desee por dataclass. 

Una marca de verificación (✓) en la columna Dirty Flag indica que un [campo booleano `<vectorName>_dirty`](#dirty-flag-support) está asociado al campo vector.  

**Nota:** cualquier cambio en la estructura de la base de datos requerirá que reinicie la aplicación 4D para que 4D Embedding Studio liste valores actualizados.

#### Redacción de una frase descriptiva {#writing-a-descriptive-sentence}

Para crear o editar un embedding, seleccione el atributo a configurar en esta lista y escriba la definición del embedding en el área "Frase descriptiva" del lado derecho. Utilice el menú asociado para construir la frase y añadir referencias a los atributos disponibles de la dataclass con la sintaxis `{attribute_name}`. 

La frase debe construir un texto que describa la entidad tal como lo haría una persona. El embedding podrá así capturar la semántica y no solo los valores de los atributos. 

Por ejemplo, para una dataclass `Product` con muchos atributos como el nombre y la categoría, podría escribir: 
"The {name} product is a {category} from the {brand} brand. Description: {description}. Key features: {features}."

![menu](../assets/en/embedding-studio/studio-interface.png)


### Selección de un modelo {#selecting-a-model}

Una vez que haya definido su atributo vector, elija el modelo que se utilizará para generar el embedding. La lista de modelos incluye los **alias de modelo** que definió en las [Propiedades del proyecto](https://developer.4d.com/docs/settings/ai#model-aliases). 

La elección del modelo es importante porque determina la relevancia y la calidad de sus embeddings. También deberá proporcionar este modelo en cada consulta sobre los datos de la dataclass para que la comparación se realice con el mismo modelo. 

### Invalidar automáticamente al guardar {#auto-invalidate-on-save}

Cuando esta opción está marcada (por defecto), los embeddings se invalidan automáticamente cuando al menos uno de los atributos de su definición ha sido modificado y la entidad se ha guardado correctamente. 

Sin embargo, es posible que desee gestionar la invalidación de forma personalizada utilizando la [API de 4D Embedding Studio](#api-guide). En este caso, desmarque esta opción para desactivar el mecanismo automático.

### Cálculo de embeddings {#calculating-embeddings}

Los embeddings se calculan enviando una solicitud al modelo de IA, que devuelve el resultado de la vectorización, el cual se almacena a continuación en el atributo `4D.Vector` de la dataclass. 4D gestiona automáticamente esta operación y la optimiza calculando únicamente los vectores necesarios. Cada vector se procesa de forma independiente. Así, un error en un elemento no interrumpe el recálculo de los demás. Los elementos que fallen se reintentarán automáticamente en la siguiente ejecución. Los recálculos se realizan de forma asíncrona, sin bloquear a los usuarios.
 
Estos cálculos pueden realizarse **bajo demanda** o **programarse a intervalos regulares** mediante el planificador del componente 4D Embedding Studio. 

**Nota:** también puede personalizar los cálculos de embeddings por dataclass o por entidad utilizando la [API de 4D Embedding Studio](#api-guide).

#### Bajo demanda {#on-demand}

Para lanzar un cálculo de embeddings, seleccione **Ejecutar ahora** en el menú situado en la parte inferior de la ventana de 4D Embedding Studio. Este elemento está desactivado si el datastore no contiene ningún embedding por calcular. Una vez iniciado, puede seleccionar **Cancelar ejecución** en cualquier momento. 

#### Planificador {#scheduler}

Puede configurar el planificador del componente 4D Embedding Studio para ajustar la frecuencia de cálculo a las necesidades de su aplicación. 

**Importante:** el planificador necesita un proceso worker de 4D para ejecutarse. Puede iniciarlo manualmente con fines de prueba (botón **Iniciar ahora** en el cuadro de diálogo del planificador), pero para asegurarse de que haya un worker disponible cada vez que se abra la aplicación, debe configurarlo. Puede:
- seleccionar la opción **Ejecutar el método "On Host Database Event" de los componentes** en las [Propiedades del proyecto](https://developer.4d.com/docs/settings/security#options)
- o escribir el siguiente código en su código de inicio:

```4d
  //at startup
cs.EmbeddingStudio.Scheduler.me.start()
```

El planificador le permite definir el intervalo de tiempo entre dos cálculos. Seleccione la pestaña correspondiente a sus necesidades y haga clic en **Guardar**.
- **Nunca**: el planificador está desactivado y nunca se ejecuta
- **A intervalos regulares**: define el intervalo de tiempo entre cada cálculo a partir de una hora especificada. 
- **Una vez al día**: el cálculo se realiza todos los días a una hora determinada.


### Creación de consultas con embeddings {#building-queries-with-embeddings}

Una vez que haya definido embeddings en su datastore, puede empezar a [consultar sus dataclasses utilizando funcionalidades basadas en IA](https://developer.4d.com/docs/API/DataClassClass#query-by-vector-similarity). Solo debe asegurarse de utilizar el mismo modelo en la definición de su embedding y en la cadena de consulta.

Por ejemplo, suponiendo que:

• ha definido un atributo `4D.Vector` llamado "product_vector" en la dataclass Products utilizando la frase: "The {name} is in the {category} category. It has these {features} features and can be used for {usage}."  
• desea encontrar los productos que "can be used safely outside". 

Puede escribir:

```4d
// Retrieve the model alias from the embedding definition, configured in 4D Embedding Studio
var $settings:=cs.EmbeddingStudio.Settings.new()
var $definition:=$settings.find("Products"; "product_vector")

// Compute the vector of the query with the same model
var $result:=cs.EmbeddingStudio.StudioEmbedder.new().embed("products that can be used safely outside"; $definition)
var $vector:=$result.vector

  //search with default metric (cosine)
var $products:=ds.Products.query("product_vector > :1 order by product_vector desc"; {vector : $vector})

```

Si utiliza un campo dirty, simplemente añada un criterio para excluir los vectores que esperan ser recalculados:

```4d
var $products:=ds.Products.query("product_vector > :1 and product_vector_dirty = false order by product_vector desc"; {vector : $vector})
```


## Guía de la API {#api-guide}

### Inicio rápido {#quick-start-1}

**1. Configure sus vectores** en `Settings/embeddings.json`:

```json
{
  "batchSize": 50,
  "definitions": [
    {
      "dataclassName": "Students",
      "vectorName": "student_vector_1",
      "modelAlias": "text-embedding",
      "phrase": "Student {firstName} {lastName}, enrolled in {program}",
      "autoInvalidate": true
    }
  ]
}
```

**2. Ejecute el pipeline completo** (todas las definiciones, todos los registros):

```4d
var $p:=cs.EmbeddingStudio.Process.new()
var $r:=$p.process()

If ($r.success)
    ALERT("Updated "+String($r.entitiesUpdated)+" entities in "+String($r.duration)+" ms")
End if
```

**3. Procese una sola entidad al guardar** (por ejemplo, en un trigger o un hook REST):

```4d
var $p:=cs.EmbeddingStudio.Process.new()
$p.processEntity($entity)
```



### Referencia de clases {#class-reference}

| Clase | Descripción |
|---|---|
| [Process](Classes/Process.md) | Orquestador principal: punto de entrada para todas las operaciones por lotes y por entidad. |
| [Scheduler](Classes/Scheduler.md) | Planificador de recálculo automatizado: tarea en segundo plano, forzar/cancelar y estado en tiempo de ejecución. |
| [StudioEmbedder](Classes/StudioEmbedder.md) | Genera y calcula embeddings bajo demanda utilizando sus definiciones guardadas, por ejemplo para construir el vector de una consulta de búsqueda. No se persiste nada. |
| [Settings](Classes/Settings.md) | Carga y guarda el archivo de configuración `embeddings.json`. |
| [Definition](Classes/Definition.md) | Describe un campo vector: dataclass, nombre del campo, alias de modelo y plantilla de frase. |
| [Embedder](Classes/Embedder.md) | Envoltorio ligero de la API de embeddings de AIKit con lógica de reintento/backoff. |
| [EmbedderResult](Classes/EmbedderResult.md) | Envoltorio tipado que normaliza las respuestas de la API: vectores, métricas de uso, estado de la limitación de velocidad. |
| [ProcessResult](Classes/ProcessResult.md) | Devuelto por cada función por lotes: estadísticas y desglose de errores. |
| [ProcessError](Classes/ProcessError.md) | Entrada tipada en `ProcessResult.errors`: ámbito, severidad, código, ref, mensaje, reintentable. |
| [ProcessErrorCode](Classes/ProcessErrorCode.md) | Catálogo singleton de códigos de error legibles por máquina y su severidad/capacidad de reintento por defecto. |
| [Phrase](Classes/Phrase.md) | Motor de plantillas `{variable}` ligero utilizado para construir texto a partir de los atributos de una entidad. |



### Ver también {#see-also}

Artículo del blog: [Vectorize your data effortlessly with 4D Embedding Studio](https://blog.4d.com/vectorize-your-data-effortlessly-with-4d-vector-studio)
