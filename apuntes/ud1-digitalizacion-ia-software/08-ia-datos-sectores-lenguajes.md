# IA y datos: por qué la IA necesita datos, dónde se aplica y con qué se programa

## Conclusión primero

Un modelo de *machine learning* es una función aprendida de datos: sin datos no hay modelo, con datos malos hay un modelo malo, y con más datos (hasta cierto punto) hay un modelo mejor. La rentabilidad no viene de "tener IA" sino de tres mecanismos concretos: predecir mejor (menos stock, menos paradas, menos fraude), automatizar tareas de coste alto y personalizar a escala. Para entrenar y analizar, el lenguaje dominante es Python, que llama a bibliotecas escritas en C++ y CUDA; pero *consumir* IA desde una aplicación se hace en cualquier lenguaje, con una llamada HTTP.

## Por qué la IA necesita datos

**El mecanismo.** Entrenar un modelo es ajustar millones (o billones) de parámetros para que su
salida se parezca a los ejemplos. Cada ejemplo aporta información; con pocos ejemplos el modelo
memoriza en vez de generalizar (*sobreajuste*); con muchos y variados, aprende patrones que
funcionan con datos nuevos. En *deep learning* esto se ha cuantificado: el rendimiento mejora de forma predecible con el tamaño del modelo, la cantidad de datos y el cómputo ([**leyes de escala**](https://arxiv.org/abs/2001.08361), 2020). Los LLM se entrenan con [billones de *tokens*](https://ai.meta.com/blog/meta-llama-3/), y se investiga qué pasa cuando el texto público [se agote](https://arxiv.org/abs/2211.04325) o [se contamine con salidas de otros modelos](https://doi.org/10.1038/s41586-024-07566-y).

**Los matices que un desarrollador debe conocer:**

- **Calidad antes que cantidad.** Un millón de registros con etiquetas mal puestas produce un modelo
  que aprende los errores. En ML clásico, preparar y limpiar los datos se lleva una parte grande del tiempo de un proyecto ([UD2-07](../ud2-tecnologias-arquitectura/07-ciencia-de-datos.md)).
- **Rendimientos decrecientes.** Doblar los datos no dobla la calidad. A partir de cierto punto,
  más datos del mismo tipo no aportan; hacen falta datos *distintos*.
- **Sesgo.** El modelo aprende lo que hay en los datos, incluidas las injusticias históricas. Un
  modelo de selección de personal entrenado con las contrataciones pasadas de una empresa reproduce
  sus preferencias pasadas. Esto es lo que el AI Act clasifica como alto riesgo
  ([10](10-seguridad-y-regulacion.md)).
- **No todo problema necesita entrenar.** Con los LLM se puede usar un modelo ya entrenado y darle *los datos propios* en el contexto (RAG, [09](09-ia-para-el-desarrollo-de-software.md)), sin entrenarlo ni ajustarlo (*fine-tuning*). Los datos siguen siendo la clave, pero pasan de ser datos para entrenar a datos para consultar.

**El volante de datos** (*data flywheel*): más usuarios → más datos → mejor modelo → mejor producto → más usuarios. Al lema "los datos son el nuevo petróleo" se le hacen dos objeciones: el petróleo se consume y los datos no; y el petróleo no lleva datos personales, que generan obligaciones por el mero hecho de conservarlos ([10](10-seguridad-y-regulacion.md)). Conservar datos personales que no se usan es un coste y un riesgo.

## Cómo se convierte en rentabilidad

| Mecanismo | Ejemplo | Dónde está el dinero |
|---|---|---|
| **Predecir mejor** | Previsión de demanda en retail y distribución | Menos stock inmovilizado, menos roturas de stock, menos caducados |
| | Mantenimiento predictivo en planta | Cada hora de parada no planificada evitada en una línea de envasado o una turbina |
| | Detección de fraude en pagos | Cada transacción fraudulenta bloqueada; cada legítima no bloqueada por error |
| | Predicción de abandono (*churn*) | [Retener a un cliente cuesta menos que captar uno nuevo](https://hbr.org/2014/10/the-value-of-keeping-the-right-customers) |
| **Automatizar** | Clasificación y respuesta de tickets de soporte | Horas de agente por ticket |
| | Extracción de datos de documentos (facturas, contratos) | Horas de administrativo por documento |
| | Generación y revisión de código | Ver [09](09-ia-para-el-desarrollo-de-software.md) |
| **Personalizar** | Recomendación de productos y contenidos | [Una parte relevante del consumo](https://doi.org/10.1145/2843948) en las grandes plataformas llega por recomendación |
| | Precios dinámicos | Margen por unidad en función de demanda y competencia |
| | Publicidad dirigida | La mayor parte de los ingresos de Google y [Meta](https://investor.atmeta.com/investor-news/press-release-details/2025/Meta-Reports-Fourth-Quarter-and-Full-Year-2024-Results/default.aspx) |

Lo que separa el discurso de la realidad: la rentabilidad exige que exista un **proceso que actúe sobre la predicción**. Predecir que una máquina fallará el jueves no vale nada si mantenimiento no tiene una ventana el miércoles ni la pieza en almacén. La IA es el último eslabón de la cadena de extremo a extremo de [05](05-ciclos-de-vida-conway-y-el-caso-movil.md); sin los eslabones anteriores (datos integrados, procesos definidos) es un proyecto que no sale del piloto. En una [encuesta de Gartner de 2022](https://www.gartner.com/en/newsroom/press-releases/2022-08-22-gartner-survey-reveals-80-percent-of-executives-think-automation-can-be-applied-to-any-business-decision), de media, solo el 54 % de los proyectos de IA pasaba del piloto a producción.

## Las características de Big Data

"Big Data" se define en torno a las **V**:

| V | Qué mide | Ejemplo |
|---|---|---|
| **Volumen** | Cantidad: no cabe en una máquina | Los registros de acceso de un sitio web grande: terabytes al día |
| **Velocidad** | Ritmo de llegada y de respuesta exigida | Lecturas de sensores de una planta; transacciones de tarjeta que hay que aprobar en milisegundos |
| **Variedad** | Formatos heterogéneos: tablas, texto, imagen, logs, vídeo | Correos, PDF, fotos de incidencias y la base de datos del ERP, juntos |
| **Veracidad** | Fiabilidad, ruido, incoherencia | Sensores descalibrados, formularios mal rellenados |
| **Valor** | Lo que se puede extraer | La que justifica las otras cuatro |

Las tres primeras vienen de una nota de [Doug Laney (META Group, 2001)](https://community.aiim.org/blogs/doug-laney/2012/08/25/deja-vvvu-gartners-original-volume-velocity-variety-definition-of-big-data); veracidad y valor se añadieron después, y el propio Laney advierte que esas V añadidas no forman parte de la definición. Lo importante es entender que "big" es **relativo a las herramientas**: un CSV de 10 GB se procesa en un portátil con DuckDB; 10 TB diarios de logs exigen almacenamiento y procesamiento distribuidos (Hadoop, Spark o almacenes en la nube como BigQuery, Snowflake o Databricks; [UD2-08](../ud2-tecnologias-arquitectura/08-almacenamiento-y-cloud-computing.md)).

## Sectores con implantación más relevante

La estadística oficial de la UE es la [encuesta de Eurostat sobre el uso de IA en las empresas](https://ec.europa.eu/eurostat/statistics-explained/index.php?title=Use_of_artificial_intelligence_in_enterprises): en 2025 usaba IA el 20 % de las empresas de 10 o más empleados, con información y comunicaciones (62,5 %) y actividades profesionales, científicas y técnicas (40,4 %) muy por delante del resto. La encuesta no cubre finanzas, sanidad, agricultura ni administración pública. Aplicaciones consolidadas por sector:

| Sector | Aplicaciones consolidadas |
|---|---|
| **Tecnología y software** | Búsqueda, recomendación, publicidad, moderación de contenido |
| **Finanzas y seguros** | Detección de fraude, *scoring* de crédito, *trading* algorítmico, tarificación |
| **Comercio y distribución** | Recomendación, previsión de demanda, optimización logística, precios dinámicos |
| **Sanidad y farmacia** | Análisis de imagen (radiología, dermatología), descubrimiento de fármacos |
| **Industria manufacturera** | Inspección visual, mantenimiento predictivo, control de calidad, planificación |
| **Automoción y transporte** | Asistencia a la conducción (ADAS), optimización de rutas, gestión de flotas |
| **Marketing y medios** | Segmentación, atribución, personalización |
| **Telecomunicaciones** | Optimización de red, detección de averías, *churn* |
| **Energía** | Previsión de demanda y generación renovable, gestión de red |
| **Agricultura** | Visión para clasificar fruta |
| **Servicios profesionales y legal** | Revisión documental, búsqueda |
| **Administración pública** | Detección de fraude fiscal |

El desarrollo de software, el sector del título, forma parte de información y comunicaciones, el sector con más uso de IA en la encuesta de Eurostat ([09](09-ia-para-el-desarrollo-de-software.md)).

## Lenguajes de programación en IA

Hay que distinguir tres capas, porque la respuesta "Python" es verdad y es incompleta:

```mermaid
flowchart TB
  A["Capa de aplicación: consumir IA desde un producto<br>cualquier lenguaje — Java, Kotlin, C#, TypeScript, Swift, Python — vía HTTP/SDK"]
  B["Capa de investigación y modelado: entrenar, evaluar, experimentar<br>Python (PyTorch, JAX, scikit-learn, pandas, Hugging Face), R, Julia"]
  C["Capa de motor: los cálculos que hacen posible lo anterior<br>C++, CUDA (GPU NVIDIA), Rust, Triton; llama.cpp, ONNX Runtime, vLLM"]
  A --> B --> C
```

| Lenguaje | Papel | Dónde se ve |
|---|---|---|
| **Python** | Lengua franca del modelado. No es rápido: es el pegamento que llama a bibliotecas escritas en C++/CUDA | PyTorch, TensorFlow/Keras, JAX, scikit-learn, pandas, NumPy, Hugging Face Transformers, LangChain, notebooks |
| **C++ / CUDA** | El motor. CUDA es la plataforma de NVIDIA para programar sus GPU | Núcleo de PyTorch, TensorRT, llama.cpp (inferencia de LLM en CPU/GPU de consumo) |
| **Rust** | Algunas herramientas recientes del ecosistema | [Tokenizadores de Hugging Face](https://github.com/huggingface/tokenizers), motores de inferencia (Candle), bases de datos vectoriales (Qdrant) |
| **R** | Estadística académica y bioestadística | Análisis, visualización (ggplot2) |
| **Julia** | Cómputo científico de alto rendimiento con sintaxis cómoda | Simulación, optimización |
| **SQL** | Los datos viven en bases de datos; algunos almacenes en la nube ejecutan ML dentro de SQL | BigQuery ML, Snowflake |
| **Java / Scala** | Ecosistema de Big Data ([Spark está escrito en Scala](https://github.com/apache/spark)); ML en empresas Java (DJL, Spring AI) | Pipelines, integración de LLM en aplicaciones empresariales |
| **JavaScript / TypeScript** | Aplicaciones sobre LLM; modelos en el navegador | Vercel AI SDK, LangChain.js, TensorFlow.js, ONNX Runtime Web, Transformers.js |
| **Kotlin / Swift** | IA en el dispositivo móvil | ML Kit, Core ML, modelos locales en la app |
| **LISP, Prolog** | Los lenguajes de la IA simbólica clásica | — |

**Lo que esto significa para un alumno de DAM:** no hace falta cambiar de lenguaje para "hacer IA". Integrar un LLM en una aplicación Kotlin, Java o C# es una llamada HTTP a una API (o un SDK oficial), con las mismas técnicas que cualquier otra integración: manejo de errores, tiempos de espera, reintentos, coste, y las cautelas específicas de [10](10-seguridad-y-regulacion.md). Python aparece cuando hay que entrenar, evaluar o analizar datos.

**Qué es, en concreto, "una llamada HTTP a una API" de un LLM.** La misma petición REST que se ve con PokeAPI en [04](04-front-back-cliente-servidor.md), con tres diferencias: el método es `POST`, porque se envía un cuerpo; lleva una **clave de API** que identifica a quien paga; y la respuesta dice cuántos *tokens* se han consumido. Una petición mínima a la API de Anthropic (las de OpenAI o Google tienen la misma forma, con otros nombres de campo):

```http
POST https://api.anthropic.com/v1/messages
x-api-key: <clave secreta: vive en el servidor, nunca en el cliente>
anthropic-version: <versión de la API>
content-type: application/json

{
  "model": "<id del modelo>",
  "max_tokens": 1000,
  "system": "Clasifica el correo en una categoría: pedido, incidencia o spam. Responde solo la categoría.",
  "messages": [
    { "role": "user", "content": "Hola, el pedido 4512 llegó con una lata abollada." }
  ]
}
```

Y la respuesta, resumida (los números son ilustrativos):

```json
{
  "role": "assistant",
  "model": "<id del modelo>",
  "content": [ { "type": "text", "text": "incidencia" } ],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 48, "output_tokens": 4 }
}
```

`content` es una lista de bloques: con el razonamiento activo puede llegar antes un [bloque de tipo `thinking`](https://platform.claude.com/docs/en/build-with-claude/extended-thinking), así que el código busca el bloque de tipo `text` en vez de leer siempre el primero. Cada campo conecta con algo ya visto:

- **La clave va en el backend.** Si una app llama al proveedor directamente desde el navegador o el móvil, la clave es pública, por mucho que se ofusque (tabla «Dónde vive cada lógica» de [04](04-front-back-cliente-servidor.md)).
- **Por defecto, la API no recuerda nada.** Para seguir una conversación se reenvía la lista `messages` entera en cada petición (la fila "memoria" de [07](07-que-es-la-ia.md)), y por eso el coste crece con cada turno.
- **`usage` es la factura.** Entrada y salida se cobran por separado y a precios distintos ([UD2-02](../ud2-tecnologias-arquitectura/02-sostenibilidad-coste-y-mercados.md)), y `model` es la gama elegida ([07](07-que-es-la-ia.md)).
- **La respuesta no es determinista.** El mismo correo puede clasificarse distinto otro día, o con otra redacción ("Incidencia."). El código que la recibe comprueba que sea una de las tres categorías antes de usarla: "nunca confíes en el cliente", aplicado ahora al modelo (manejo inseguro de la salida, [10](10-seguridad-y-regulacion.md)).

**¿Y el *prompt* es un lenguaje de programación?** No en sentido estricto: no tiene sintaxis formal
ni semántica definida, y el mismo texto produce resultados distintos con modelos distintos. Pero
hay un continuo: los *prompts* se versionan, se prueban y se componen como código; hay bibliotecas
([DSPy](https://arxiv.org/abs/2310.03714)) que los optimizan automáticamente; y las **salidas estructuradas** (pedir JSON con un esquema)
convierten la respuesta del modelo en algo que el código puede procesar de forma fiable. La posición
razonable: el *prompt* no es código, pero se gestiona como código.

## Para pensar

- Una PYME con 8 años de historial de ventas en un ERP quiere "poner IA para predecir ventas".
  ¿Qué pregunta hay que hacer antes de aceptar el encargo? ¿Y qué proyecto es en realidad?
- Si los LLM se han entrenado con "todo Internet", ¿por qué siguen necesitando *los datos de la
  empresa*? ¿Qué relación con los datos es esa?
- "Python es lento, así que la IA debería hacerse en C++." Argumentar por qué esa frase es y no es
  verdad.
- Buscar un producto que anuncie "con IA" y clasificar en qué sector está, qué tipo de modelo
  probablemente usa y qué datos ha necesitado. ¿Podría hacerse sin esos datos?
- Comparar la llamada a PokeAPI de [04](04-front-back-cliente-servidor.md) con la llamada al LLM de este apunte. ¿Qué es igual (protocolo, formato, códigos de estado)? ¿Qué cambia (coste, secreto, determinismo)? ¿Qué debería hacer el código si el modelo responde "Creo que es una incidencia" en vez de "incidencia"?
