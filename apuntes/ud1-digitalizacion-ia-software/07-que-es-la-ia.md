# Qué es "la IA": IA clásica, Machine Learning, Deep Learning, LLM

## Conclusión primero

"Inteligencia artificial" es un término paraguas que ha cambiado de contenido cada década. Hoy, en una conversación corriente, "la IA" significa a menudo un **modelo de lenguaje** (un LLM) o un producto construido sobre uno; en un artículo académico significa un campo de investigación que nace en [1956](http://jmc.stanford.edu/articles/dartmouth/dartmouth.pdf). Para un desarrollador, la distinción que importa no es la de
las siglas sino la de **cómo se comporta el software**: el software tradicional ejecuta reglas
escritas por alguien y es determinista; un modelo de *machine learning* ha aprendido una función a
partir de datos y es estadístico; un LLM es un caso particular que produce texto y tiene propiedades
(no determinismo, alucinación, sensibilidad al contexto) que cambian cómo se diseña, se prueba y se
protege una aplicación.

## Etapas de la IA

| Época | Nombre | Qué era "la IA" | Ejemplo |
|---|---|---|---|
| 1956-1990 | IA simbólica, "GOFAI" (*good old-fashioned AI*) | Manipulación de símbolos y reglas lógicas escritas a mano; búsqueda en espacios de estados | Sistemas expertos (MYCIN, diagnóstico médico con reglas *si-entonces*), Prolog, LISP, ajedrez por búsqueda |
| 1990-2010 | *Machine learning* estadístico | Aprender una función de los datos en vez de escribir reglas | Filtros de spam, máquinas de vectores soporte, árboles de decisión, *random forests*, recomendadores |
| 2012-2017 | *Deep learning* | Redes neuronales profundas entrenadas con GPU sobre grandes conjuntos de datos | [AlexNet](https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) (2012, visión), reconocimiento de voz, traducción automática |
| 2017-2022 | Transformers, modelos preentrenados | Una arquitectura (el [*transformer*](https://arxiv.org/abs/1706.03762), 2017) que escala con datos y cómputo; modelos de lenguaje cada vez mayores | BERT, GPT-2, [GPT-3](https://arxiv.org/abs/2005.14165) (2020) |
| 2022-2024 | IA generativa, LLM | Modelos que producen texto, imagen, código; [ChatGPT](https://openai.com/index/chatgpt/) (noviembre de 2022) los hace de uso público | ChatGPT, Claude, Gemini, Llama, Stable Diffusion |
| Desde 2024 | Agentes, modelos con razonamiento, multimodalidad | LLM que usan herramientas en bucle; modelos que ["piensan" antes de responder](https://openai.com/index/learning-to-reason-with-llms/); texto, imagen, audio y vídeo en el mismo modelo | Agentes de código, asistentes que navegan y ejecutan tareas |

Dos observaciones sobre la tabla:

- **El "efecto IA"**: cuando algo funciona, deja de llamarse IA. El ajedrez y el cálculo de rutas en un GPS fueron IA y hoy son "software". El término señala la frontera de lo que aún sorprende.
- **La IA clásica no ha desaparecido.** El planificador de rutas de un almacén, el motor de reglas
  de una aseguradora, la búsqueda de un motor de ajedrez siguen siendo IA simbólica y siguen siendo
  la herramienta correcta para sus problemas. Un LLM no sustituye a un algoritmo de optimización; en
  todo caso lo llama.

## Las siglas anidadas, y las que no lo están

```mermaid
flowchart TB
  subgraph IA["Inteligencia artificial (el campo)"]
    SIM["IA simbólica: reglas, búsqueda,<br>planificación, lógica"]
    subgraph ML["Machine learning: aprender de datos"]
      CL["ML clásico: regresión, árboles,<br>SVM, k-means, gradient boosting"]
      subgraph DL["Deep learning: redes neuronales profundas"]
        CNN["Visión (CNN)"]
        subgraph TR["Transformers"]
          LLM["LLM: modelos de lenguaje"]
          MM["Modelos multimodales"]
        end
      end
    end
  end
```

- **IA** es el campo: hacer que las máquinas realicen tareas que asociamos con la inteligencia.
- **Machine learning** (ML, aprendizaje automático): el subcampo en el que el comportamiento se
  *aprende* de datos en vez de programarse. Un programa de ML no es un programa que sabe clasificar
  gatos: es un programa que, dados muchos ejemplos etiquetados, produce otro programa (el modelo)
  que clasifica gatos.
- **Deep learning** (DL, aprendizaje profundo): ML con redes neuronales de muchas capas. Su ventaja
  es que aprende las características relevantes por sí mismo (no hay que decirle qué mirar en la
  imagen). Su coste es que necesita muchos más datos y cómputo.
- **LLM** (*large language model*): una red neuronal de tipo *transformer* entrenada para predecir
  el siguiente fragmento de texto (*token*) dada una secuencia. De ese objetivo aparentemente tonto
  emergen la capacidad de conversar, resumir, traducir, programar. GPT, Claude, Gemini, Llama,
  Mistral, Qwen, DeepSeek son LLM.

Y lo que **no** está anidado, y suele confundirse:

- **Big Data** no es IA. Es un conjunto de tecnologías y prácticas para almacenar y procesar datos
  que no caben en una máquina (ver [08](08-ia-datos-sectores-lenguajes.md)). La IA moderna necesita
  Big Data para entrenarse; Big Data no necesita IA para existir — un informe de ventas agregado
  sobre diez mil millones de filas es Big Data sin una sola neurona.
- **Análisis de datos / ciencia de datos** no es lo mismo que IA. Es la disciplina de extraer conclusiones de
  datos, con estadística, visualización, consultas y, cuando conviene, modelos de ML. Un `GROUP BY`
  en SQL es análisis de datos. Un contraste de hipótesis es análisis de datos. Ninguno es IA (ver
  [UD2-07](../ud2-tecnologias-arquitectura/07-ciencia-de-datos.md)).
- **Estadística** y ML se solapan tanto que la diferencia es en parte [de tradición y de enfoque](https://doi.org/10.1214/ss/1009213726): la regresión lineal es estadística de [1805](https://www.york.ac.uk/depts/maths/histstat/legendre2.pdf) y también el primer algoritmo de muchos cursos de ML.

Relación entre las cuatro, en una frase cada una: **Big Data** es la infraestructura que
permite tener los datos; **el análisis de datos** es lo que se hace con ellos para entenderlos; **el
ML/DL** es un conjunto de técnicas de análisis que producen modelos predictivos; **la IA** es el
campo que engloba esas técnicas y otras (simbólicas) con el objetivo de automatizar tareas
cognitivas.

## Software determinista frente a modelo de ML frente a LLM

Esta es la distinción que un desarrollador necesita, porque cambia cómo se prueba, se depura y se
protege una aplicación.

| | Software tradicional | Modelo de ML clásico | LLM |
|---|---|---|---|
| **Cómo se construye** | Se programa: alguien escribe las reglas | Se entrena: se ajustan parámetros con datos etiquetados | Se preentrena con texto masivo, luego se ajusta con ejemplos y preferencias humanas |
| **Mismo input → mismo output** | Sí, por definición | Sí, una vez entrenado (la inferencia es determinista) | En la práctica no: se muestrea con aleatoriedad (*temperatura*); incluso a temperatura 0 hay variación por detalles numéricos del hardware y el procesamiento en lote |
| **Por qué da esa salida** | Se puede leer el código | Parcialmente explicable (importancia de variables, árboles) o casi nada (redes profundas) | No explicable como una traza de ejecución; se puede pedir que "razone" y hay técnicas de interpretabilidad útiles, pero [ese texto no garantiza](https://www.anthropic.com/research/reasoning-models-dont-say-think) que refleje cómo se llegó a la respuesta |
| **Qué pasa fuera de lo previsto** | Error, excepción, comportamiento definido | Predicción de baja calidad, a menudo sin aviso (*fuera de distribución*) | Produce texto plausible aunque sea falso: **alucinación** |
| **Cómo se prueba** | Pruebas unitarias: entrada conocida, salida esperada | Métricas sobre un conjunto de prueba: precisión, *recall*, error | **Evaluaciones** (*evals*): conjuntos de casos con criterios de calidad, a menudo juzgados por otro LLM; no hay "la salida correcta" sino "salidas aceptables" |
| **Cómo se cambia** | Se edita el código | Se reentrena con más o mejores datos | Se cambia el *prompt*, el contexto que se le da (RAG), las herramientas, o se ajusta (*fine-tuning*) |
| **Coste por ejecución** | Despreciable | Bajo | Significativo y proporcional al texto (ver [UD2-02](../ud2-tecnologias-arquitectura/02-sostenibilidad-coste-y-mercados.md)) |
| **Memoria entre ejecuciones** | La que se programe | Ninguna | **Ninguna**: cada llamada empieza de cero; "recordar" es reenviar la conversación entera en cada petición |
| **Superficie de ataque** | Inyección SQL, XSS, etc. | Envenenamiento de datos de entrenamiento, ejemplos adversarios | Inyección de *prompt*, fuga de instrucciones, uso indebido de herramientas ([10](10-seguridad-y-regulacion.md)) |

La fila "memoria" merece énfasis porque contradice la intuición de quien usa un chat: el modelo no
recuerda nada. La aplicación de chat guarda el historial y lo reenvía completo cada vez; el "contexto"
(*context window*) es la cantidad máxima de texto que cabe en una petición, y cuando se llena, algo
se recorta. Los resúmenes y la memoria externa existen para gestionar esa limitación ([09](09-ia-para-el-desarrollo-de-software.md)).

**Qué es un LLM en tres frases técnicas.** Un modelo con miles de millones de parámetros (pesos
numéricos) que, dada una secuencia de *tokens* (fragmentos de texto), calcula una distribución de
probabilidad sobre cuál es el siguiente. Generar una respuesta es repetir eso token a token,
eligiendo cada vez uno (el más probable o uno muestreado al azar según la temperatura) y añadiéndolo
a la secuencia. El "conocimiento" está comprimido en los pesos y se fijó en el momento del
entrenamiento (*fecha de corte*); todo lo posterior tiene que llegarle en el contexto.

## Taxonomía mínima del ML clásico

Para reconocer de qué habla alguien cuando dice "usamos IA":

- **Supervisado**: se aprende de ejemplos etiquetados. *Clasificación* (¿spam o no? ¿qué defecto
  tiene esta pieza?) y *regresión* (¿cuánto venderemos mañana? ¿cuánto vale esta casa?).
- **No supervisado**: sin etiquetas; se buscan estructuras. *Agrupamiento* (segmentar clientes),
  *reducción de dimensionalidad*, *detección de anomalías*.
- **Por refuerzo**: un agente aprende por prueba y error con recompensas. Juegos, robótica, control; y una de las fases finales de entrenamiento de los LLM (por ejemplo, aprendizaje por refuerzo con retroalimentación humana, [RLHF](https://arxiv.org/abs/2203.02155)).
- **Generativo**: produce contenido (texto, imagen, código); los LLM y los modelos de imagen lo son.

**Cuándo usar qué**, la decisión que se pide en el proyecto (herramienta de IA aplicable, y cuándo no):

| Problema | Herramienta correcta | Por qué no un LLM |
|---|---|---|
| Decidir si conceder un crédito con 30 variables numéricas | Regla de negocio o *gradient boosting* sobre datos tabulares | Explicabilidad exigida por regulación (RGPD, art. 22; [10](10-seguridad-y-regulacion.md)); en datos tabulares, [los árboles superan a las redes profundas](https://arxiv.org/abs/2207.08815) |
| Detectar fraude en transacciones | ML clásico + reglas | Latencia de milisegundos, coste por transacción, determinismo |
| Predecir la demanda de la semana que viene | Series temporales (ARIMA, Prophet, *gradient boosting*) | El LLM no está hecho para eso |
| Clasificar 10 000 correos de soporte por tema | LLM (o un clasificador clásico si hay datos etiquetados y se quiere barato) | — |
| Extraer campos de facturas en PDF con formatos variados | LLM multimodal | La variedad de formatos mata a las reglas |
| Responder preguntas sobre la documentación interna | LLM con RAG | — |
| Optimizar la ruta de 40 furgonetas | Investigación operativa (algoritmos de optimización) | Es un problema de optimización matemática; un LLM inventaría una ruta plausible |
| Calcular el IVA de una factura | Código | Determinismo absoluto; un LLM puede equivocarse y no se sabrá cuándo |

La última fila resume el criterio: **si el problema tiene una respuesta correcta calculable, se
calcula**. El LLM entra donde la entrada es lenguaje o imagen con variedad que no se puede
enumerar, y donde una respuesta aproximada revisable vale más que ninguna.

## Qué LLM: proveedores, gamas, esfuerzo y contexto

Decidido que la herramienta es un LLM, queda elegir cuál y cómo usarlo, y no hay "el mejor modelo": hay una elección en cuatro ejes — **gama** (capacidad frente a coste y velocidad), **esfuerzo** de razonamiento, **contexto** y **dónde se ejecuta** — que cada herramienta deja ajustar y que conviene adaptar a cada tarea. Los nombres concretos cambian cada pocos meses; lo que se mantiene es qué se elige.

**Pesos cerrados o abiertos.** Unos modelos solo se usan por API o en los productos de su fabricante (GPT de OpenAI, Claude de Anthropic, Gemini de Google); otros tienen **pesos abiertos**, descargables con licencias variadas (Llama de Meta, Mistral, Qwen de Alibaba, DeepSeek), y se ejecutan con Ollama o LM Studio ([UD2-04](../ud2-tecnologias-arquitectura/04-edge-fog-mist.md)) o en nubes de terceros. Un mismo fabricante puede ofrecer de los dos tipos: Google publica Gemma y OpenAI [gpt-oss](https://openai.com/index/introducing-gpt-oss/) con pesos abiertos.

**Gamas: más grande no siempre es mejor.** Cada proveedor ofrece su familia en varios tamaños, a [precios muy distintos](https://platform.claude.com/docs/en/about-claude/pricing).

| Gama | Ejemplos | Para qué |
|---|---|---|
| Pequeña y rápida | Haiku, Gemini Flash | Clasificar, extraer, resumir, autocompletar; subagentes que leen mucho; respuestas en segundos |
| Intermedia | Sonnet y equivalentes | El trabajo diario de programación con un alcance claro |
| Grande | Opus y las gamas altas de GPT y Gemini | Depurar un fallo difícil, decisiones de arquitectura, tareas largas con poca supervisión |

Un matiz: lo que se compara no es el coste por petición sino el coste por tarea terminada — un modelo barato que necesita tres intentos no sale barato.

**Esfuerzo: cuánto piensa antes de responder.** Los modelos con razonamiento generan texto interno (*thinking*) antes de la respuesta visible. El **esfuerzo** (*effort*) regula cuánto: más esfuerzo da mejores resultados en problemas difíciles, a cambio de más *tokens* — que [se pagan como salida](https://platform.claude.com/docs/en/build-with-claude/extended-thinking) aunque la herramienta solo muestre un resumen o nada — y más espera, con rendimientos decrecientes y el riesgo de "pensar de más" en lo sencillo. Cada proveedor lo llama a su manera: *reasoning effort* en OpenAI, *effort* en Anthropic, nivel o presupuesto de *thinking* en Google. La [documentación de Claude Code](https://code.claude.com/docs/en/model-config), por ejemplo, orienta así:

| Nivel | Cuándo |
|---|---|
| Bajo | Intercambios rápidos que se revisan uno a uno: una lluvia de ideas, un primer borrador, renombrar algo |
| Medio | El trabajo diario con alcance claro |
| Alto | Cuando importa verificar o hay casos límite probables: arreglar un fallo en código existente |
| Máximo | Problemas difíciles que se quiere que el agente resuelva solo; puede pensar de más, y conviene probarlo antes de adoptarlo |

**Contexto: más grande no es más fácil.** La ventana de contexto (la fila "memoria" de la tabla anterior) llega al millón de *tokens* en algunos modelos — varios libros —, pero llenarla tiene tres costes. Cada vuelta reenvía todo, así que el coste y la espera crecen con la conversación ([UD2-02](../ud2-tecnologias-arquitectura/02-sostenibilidad-coste-y-mercados.md)). Los modelos encuentran peor la información en contextos largos, sobre todo si está en medio ([Liu et al., 2023](https://arxiv.org/abs/2307.03172)). Y cuando la ventana se llena, la herramienta resume la conversación (*compacta*) y los detalles se pierden. De ahí la práctica: una conversación por tarea, los ficheros pertinentes en vez del repositorio entero, conversación nueva al cambiar de tema, y revisar los resúmenes antes de seguir ([09](09-ia-para-el-desarrollo-de-software.md)).

La regla práctica que resume la sección: **la gama y el esfuerzo se suben cuando el problema es difícil y equivocarse cuesta más que esperar; el contexto se mantiene pequeño y pertinente siempre.**

## Importancia presente y futura

**Presente.** La IA generativa se usa en redacción, resumen, búsqueda, desarrollo de software (autocompletado, agentes de código, revisión) y atención al cliente (chatbots con acceso a datos). Fuera de la IA generativa, la implantación es más antigua: recomendación, publicidad, riesgo, logística, detección de fraude, mantenimiento predictivo, inspección visual. En ciencia, AlphaFold, que predice la estructura de las proteínas, dio a sus autores parte del [Nobel de Química de 2024](https://www.nobelprize.org/prizes/chemistry/2024/press-release/). La inversión en centros de datos y chips para IA hace crecer su consumo eléctrico ([AIE, *Energy and AI*](https://www.iea.org/reports/energy-and-ai)) y alimenta el debate sobre sostenibilidad ([UD2-02](../ud2-tecnologias-arquitectura/02-sostenibilidad-coste-y-mercados.md)); la UE regula sus riesgos con el Reglamento de IA ([10](10-seguridad-y-regulacion.md)).

**Futuro.** No hay consenso, y se debate más abajo. Para un futuro desarrollador, la posición razonable es práctica: las herramientas existen y [se usan en la industria](https://survey.stackoverflow.co/2025/ai). Lo que no cambia es que hay que entender lo que se revisa. Este módulo lo desarrolla en [09](09-ia-para-el-desarrollo-de-software.md).

## Para pensar

- "Nuestro termostato tiene IA." ¿Qué probabilidad hay de que sea un LLM, un modelo de ML clásico,
  una regla *si-entonces* o marketing? ¿Cómo se sabría?
- Un motor de ajedrez [venció en 1997 al campeón del mundo](https://www.ibm.com/history/deep-blue). ¿Era IA entonces? ¿Lo es ahora? ¿Qué
  dice eso sobre el término?
- Una empresa dice "usamos IA para detectar fraude" y en realidad usa un árbol de decisión entrenado
  en 2015. ¿Miente? ¿Cambiaría la respuesta si lo dijera en 2015?
- ¿Aceleración, meseta o burbuja? Defender cada una de las tres posiciones sobre el futuro de la IA con un hecho comprobable.
- Si un LLM da una respuesta distinta cada vez, ¿cómo se hace una prueba unitaria de una función que
  lo llama? ¿Qué se prueba realmente?
- ¿En qué tarea concreta del propio ciclo formativo un LLM es claramente la herramienta correcta, y
  en cuál es claramente la incorrecta?
- Renombrar una variable en 40 ficheros; encontrar por qué una prueba falla una de cada diez veces; resumir un PDF de 200 páginas. ¿Qué gama, qué esfuerzo y cuánto contexto para cada tarea? Justificar con el coste, la espera y cómo se comprueba el resultado.
