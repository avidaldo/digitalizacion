# Sostenibilidad, coste y nuevos mercados: la economía de las THD y de los tokens

## Conclusión primero

Las tecnologías digitales tienen dos relaciones opuestas con la sostenibilidad: **permiten** ahorrar recursos en casi todos los sectores (menos desplazamientos, menos desperdicio, menos energía por unidad producida) y **consumen** recursos por sí mismas a una escala que ha dejado de ser despreciable — los centros de datos, y dentro de ellos la IA, son ya [un factor en la planificación eléctrica de varios países](https://www.iea.org/reports/energy-and-ai/executive-summary). Para un desarrollador, la versión práctica de este debate es el **coste por token**: un LLM cobra por cantidad de texto, cada vuelta de un agente reenvía todo el contexto, y diseñar una aplicación con IA sin pensar en eso produce facturas y consumos que nadie previó. Y de todo lo anterior salen mercados nuevos: no solo lo que se vende con la tecnología, sino la propia tecnología como mercado.

## Las dos caras de la sostenibilidad

**Lo que las THD permiten ahorrar**:

| Ámbito | Mecanismo | Ejemplo |
|---|---|---|
| Energía | Redes eléctricas inteligentes que casan generación renovable y demanda; gestión de edificios | Contadores inteligentes, previsión de producción eólica con ML |
| Industria | Mantenimiento predictivo (no se cambia lo que no falla), optimización de procesos, menos rechazos por calidad | Una línea con visión artificial que detecta el defecto en la primera pieza y no en el lote |
| Transporte | Optimización de rutas, cargas completas, flotas compartidas | Software de rutas en reparto; menos km vacíos |
| Agricultura | Riego y fertilización de precisión | Sensores de humedad por parcela |
| Trabajo | Reuniones y trabajo remoto | Menos desplazamientos ([con matices](https://doi.org/10.1073/pnas.2304099120)) |
| Materiales | Impresión 3D bajo demanda, simulación antes de fabricar | Menos prototipos físicos, menos stock obsoleto |
| Desmaterialización | Servicios en vez de bienes | Música, prensa, software sin soporte físico |

**Lo que las THD consumen** (la cara que hay que conocer para no repetir eslóganes):

- **Electricidad de los centros de datos.** Las estimaciones de la [Agencia Internacional de la Energía](https://www.iea.org/reports/energy-and-ai/executive-summary) sitúan el consumo de los centros de datos en torno al 1,5 % de la electricidad mundial en 2024, con previsión de más que duplicarse para 2030, impulsado sobre todo por la IA. En Irlanda la cifra supera el 20 % del consumo eléctrico medido ([CSO](https://www.cso.ie/en/releasesandpublications/ep/p-dcmec/datacentresmeteredelectricityconsumption2025/keyfindings/)).
- **Agua.** La refrigeración evaporativa de centros de datos consume agua; hay conflictos locales documentados en [España](https://www.iagua.es/noticias/redaccion-iagua/meta-ultima-en-talavera-un-centro-de-datos-de-1-000-me-que-se-abastecera-de-agua-del-tajo-por-la-red-municipal), [Chile](https://www.cooperativa.cl/noticias/site/artic/20240227/pags-amp/20240227154401.html), [Países Bajos](https://datacenterdynamics.com/en/news/drought-stricken-holland-discovers-microsoft-data-center-slurped-84m-liters-of-drinking-water-last-year) y [EE. UU.](https://www.rcfp.org/litigation/city-of-the-dalles-v-rogoway/)
- **Entrenamiento e inferencia de IA.** Entrenar un modelo grande ([Llama 3.1](https://github.com/meta-llama/llama-models/blob/main/models/llama3_1/MODEL_CARD.md)) consume una cantidad de energía equivalente a la de miles de hogares durante un año; pero el consumo *acumulado* de la **inferencia** (responder a millones de usuarios cada día) [supera al del entrenamiento](https://arxiv.org/abs/2204.05149). El consumo por petición depende del modelo, del tamaño del contexto y de la longitud de la respuesta.
- **Hardware.** Fabricar chips es intensivo en energía, agua y materiales; los aceleradores de IA se renuevan cada pocos años; los residuos electrónicos son uno de los flujos de residuos que más crecen ([OMS](https://www.who.int/news-room/fact-sheets/detail/electronic-waste-(e-waste))).
- **El efecto rebote (paradoja de Jevons).** Cuando una tecnología abarata un recurso, puede consumirse más de él. Que un modelo sea diez veces más eficiente no garantiza que se consuma diez veces menos.

**Software verde** (*green software*) es la respuesta en el lado del desarrollador: medir el consumo, usar la energía cuando y donde es más limpia (*carbon-aware computing*: ejecutar los trabajos por lotes cuando hay excedente renovable), dimensionar correctamente la infraestructura, elegir lenguajes y algoritmos eficientes cuando el volumen lo justifica, y — en IA — elegir el modelo más pequeño que resuelve el problema. La [Green Software Foundation](https://blogs.microsoft.com/blog/2021/05/25/accenture-github-microsoft-and-thoughtworks-launch-the-green-software-foundation-with-the-linux-foundation-to-put-sustainability-at-the-core-of-software-engineering/) (Linux Foundation) publica patrones y una [métrica de intensidad de carbono del software](https://greensoftware.foundation/standards/sci/).

## La economía de los tokens

Un LLM comercial se paga **por token**, y entender ese modelo de coste es tan necesario como
entender el de la nube.

**Qué es un token.** Un fragmento de texto, típicamente entre un carácter y una palabra. En inglés, una palabra son ~1,3 tokens ([OpenAI](https://help.openai.com/en/articles/4936856-what-are-tokens-and-how-to-count-them)); en español, [algo más](https://proceedings.neurips.cc/paper_files/paper/2023/hash/74bb24dca8334adce292883b4b651eda-Abstract.html), porque los tokenizadores se entrenaron sobre todo con inglés. El código también cuesta tokens, y los espacios de indentación cuentan.

**Cómo se cobra.** Por millón de tokens, con precios distintos para **entrada** (lo que se envía: instrucciones, contexto, historial) y **salida** (lo que el modelo genera), y la salida es varias veces más cara. Los precios varían mucho entre un modelo pequeño y uno frontera y cambian a menudo; no tiene sentido memorizar cifras concretas, sí el orden de magnitud y el mecanismo.

**Por qué una conversación cuesta cada vez más.** El modelo no tiene memoria
([UD1-07](../ud1-digitalizacion-ia-software/07-que-es-la-ia.md)): en cada turno se reenvía la
conversación entera. El turno 20 de un chat paga los 19 anteriores como entrada. Un agente que da
50 vueltas de bucle con un contexto de 100 000 tokens envía 5 millones de tokens de entrada aunque
"solo" haya generado unos miles de salida.

**Ejemplo de cálculo** con precios hipotéticos redondos (3 € por millón de tokens de entrada, 15 €
por millón de salida, un modelo de gama alta):

| Escenario | Entrada | Salida | Coste |
|---|---|---|---|
| Una pregunta suelta con 500 tokens de contexto y 300 de respuesta | 500 | 300 | 0,006 € |
| Un chat de 30 turnos con contexto creciente hasta 20 000 tokens | ~300 000 acumulados | ~10 000 | ~1,05 € |
| Una tarea de agente de código: 60 vueltas, contexto medio de 80 000 tokens | 4 800 000 | 30 000 | ~14,85 € |
| Clasificar 100 000 correos de soporte con un modelo pequeño (0,1 € / 0,4 € por millón), 400 tokens cada uno | 40 000 000 | 5 000 000 | ~6 € |

La tercera fila es la que sorprende: sin límites configurados un agente en bucle puede consumir sin fin (OWASP lo lista como riesgo: [consumo ilimitado](https://genai.owasp.org/llmrisk/llm102025-unbounded-consumption/), [UD1-10](../ud1-digitalizacion-ia-software/10-seguridad-y-regulacion.md)). La cuarta muestra lo contrario: **elegir el modelo adecuado** convierte un proceso masivo en algo barato.

**Mecanismos para controlar el coste**, que son a la vez mecanismos de sostenibilidad:

| Mecanismo | Qué hace |
|---|---|
| **Enrutado de modelos** | Un modelo pequeño para tareas fáciles, uno grande solo cuando hace falta |
| **Caché de *prompt*** | Los proveedores cobran mucho menos por la parte del contexto que se repite entre llamadas (instrucciones, documentos) |
| **Procesamiento por lotes** | Tareas no urgentes con descuento y entrega en horas |
| **Contexto mínimo** | Enviar lo relevante (RAG bien hecho) en vez de todo |
| **Salida estructurada y corta** | Pedir JSON con lo justo, no prosa |
| **Límites y presupuestos** | Tope de tokens por petición, por usuario, por día; alertas |
| **Modelos locales** | Sin pago por *token*, a cambio de coste fijo de hardware y menos capacidad ([04](04-edge-fog-mist.md)) |

**Cuotas y créditos.** Los planes de suscripción (Copilot, los chats de pago) no muestran un precio por *token*, pero lo repercuten: limitan el uso de los modelos avanzados por periodo, y agotado el cupo se espera al periodo siguiente o se paga aparte. Es la razón por la que este módulo demuestra agentes en proyección y practica con capa gratuita y local.

**Nube y coste**, la versión general del mismo problema: el modelo de pago por uso de la nube ([03](03-niveles-y-funciones-de-la-nube.md)) convierte el gasto de capital (comprar servidores) en gasto operativo (alquilar por hora), lo que es una ventaja de flexibilidad y un riesgo de sorpresa. [**FinOps**](https://www.finops.org/about/) es la disciplina de gestionar el coste de la nube como se gestiona el rendimiento: medir, atribuir a equipos, optimizar continuamente. Las sorpresas típicas: tráfico de salida (*egress*), recursos olvidados encendidos, almacenamiento que nadie borra, y facturas de API de LLM.

## Nuevos mercados generados por las THD

Las THD no solo cambian sectores existentes: también crean mercados que antes no existían y
transforman o destruyen otros.

**Mercados nuevos:**

| Mercado | Qué se vende | Lo hizo posible |
|---|---|---|
| Nube y SaaS | Infraestructura y software por suscripción | Virtualización, Internet de alta capacidad |
| Economía de las aplicaciones | Apps, compras dentro de la app, suscripciones móviles | *Smartphones* y tiendas de aplicaciones ([2008](https://www.apple.com/newsroom/2008/07/10iPhone-3G-on-Sale-Tomorrow/)) |
| Economía de plataformas | Intermediación entre oferta y demanda con comisión (Uber, Airbnb, Glovo, Amazon Marketplace) | Móvil, geolocalización, pagos digitales |
| Economía de datos | Datos, analítica, publicidad dirigida; intermediarios de datos | Big Data, rastreo, IA |
| IA como servicio | Acceso a modelos por API; agentes; herramientas para construir con IA | LLM, nube con GPU |
| Infraestructura de IA | Chips, centros de datos, energía para IA | Demanda de cómputo |
| Ciberseguridad | Productos y servicios gestionados de seguridad | Todo lo anterior conectado |
| IoT y servicios conectados | Producto + servicio (el coche que se actualiza, la máquina con contrato de rendimiento) | Sensores, conectividad |
| Fabricación bajo demanda | Piezas personalizadas, repuestos impresos | Fabricación aditiva |
| Economía de creadores | Contenido monetizado directamente | Plataformas, pagos, herramientas de creación (incluida IA generativa) |

**Mercados transformados o destruidos:** fotografía química (Kodak), videoclubs (Blockbuster), agencias de viajes físicas, enciclopedias impresas, prensa en papel, telefonía fija, taxis (en disputa).

## Para pensar

- Un agente de código que cuesta 15 € por tarea frente a una hora de un desarrollador. ¿Cuándo
  compensa? ¿Qué pasa con el cálculo si el agente tiene que repetir la tarea tres veces? ¿Y si el
  resultado hay que revisarlo una hora?
- "La IA ayuda a reducir emisiones." Encontrar un caso en el que sea verdad, uno en el que sea
  falso, y explicar qué los distingue.
- Una aplicación con chat integrado que la empresa ofrece gratis a sus usuarios. Diseñar qué
  límites hay que poner para que un usuario no cueste más de lo que aporta. ¿Qué pasa si alguien
  automatiza peticiones?
- ¿Es la "economía de plataformas" un mercado nuevo o un intermediario nuevo en un mercado viejo?
  ¿Cambia la respuesta según se mire desde el taxista, el pasajero o la plataforma?
