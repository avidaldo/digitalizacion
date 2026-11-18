# Ciencia de datos: etapas y objetivos en la empresa

## Conclusión primero

La ciencia de datos es la disciplina de responder preguntas de negocio con datos, combinando estadística, programación y conocimiento del dominio. Su proceso es un **ciclo**, no una secuencia: entender el problema, entender los datos, prepararlos ([la etapa que más tiempo consume](https://know.anaconda.com/rs/387-XNW-688/images/Anaconda-SODS-Report-2020-Final.pdf)), modelar, evaluar, desplegar y **monitorizar**, porque un modelo en producción se degrada cuando el mundo cambia. Los objetivos en la empresa se ordenan por ambición en cuatro niveles — describir qué pasó, explicar por qué, predecir qué pasará, prescribir qué hacer —; los dos primeros no necesitan ningún modelo de IA.

## Las etapas

El modelo de referencia es **CRISP-DM** (*Cross-Industry Standard Process for Data Mining*, [2000](https://www.kdnuggets.com/news/2000/n17/17i.html)); aquí la monitorización, que CRISP-DM [planifica dentro del despliegue](https://www.ibm.com/docs/en/SS3RA7_18.5.0/pdf/ModelerCRISPDM.pdf), va como etapa propia, como en las prácticas de operación de modelos (**MLOps**).

```mermaid
flowchart TB
  B["1. Comprensión del negocio<br>¿qué pregunta? ¿qué decisión cambia? ¿qué vale acertar?"] --> D["2. Comprensión de los datos<br>¿qué hay? ¿de dónde? ¿qué calidad? exploración (EDA)"]
  D --> P["3. Preparación de los datos<br>limpiar, unir, transformar, construir variables"]
  P --> M["4. Modelado<br>elegir técnica, entrenar, ajustar"]
  M --> E["5. Evaluación<br>¿resuelve la pregunta del paso 1? métricas, validación, sesgos"]
  E -->|"no"| B
  E -->|"sí"| DP["6. Despliegue<br>integrar en un sistema, un informe, un proceso"]
  DP --> MO["7. Monitorización<br>¿sigue funcionando? deriva de datos y de concepto"]
  MO -->|"se degrada"| D
  D --> B
  P --> D
  M --> P
```

| Etapa | Qué se hace | Quién | Herramientas | Lo que suele salir mal |
|---|---|---|---|---|
| **1. Comprensión del negocio** | Traducir "queremos usar los datos" a una pregunta concreta con una decisión detrás y un valor medible | Negocio + analista | Conversaciones, documentos | Saltársela: se construye un modelo excelente para una pregunta que no importa |
| **2. Comprensión de los datos** | Inventariar fuentes, cargar, explorar: distribuciones, valores ausentes, rarezas (**EDA**, análisis exploratorio) | Analista / científico | SQL, notebooks, pandas, visualización | Descubrir tarde que el dato clave no existe o es basura |
| **3. Preparación** | Limpiar (duplicados, ausentes, errores), unir fuentes, normalizar, construir variables derivadas (*feature engineering*), dividir en entrenamiento/prueba | Científico + ingeniero de datos | SQL, pandas, Spark, dbt | Fuga de información (*leakage*): usar en el entrenamiento un dato que en producción no se tendría, con resultados espectaculares y falsos |
| **4. Modelado** | Elegir y entrenar técnicas: desde una media móvil hasta *gradient boosting* o una red; ajustar hiperparámetros | Científico | scikit-learn, XGBoost, PyTorch, AutoML | Empezar por el modelo complejo sin una línea base simple con la que compararlo |
| **5. Evaluación** | Medir en datos no vistos con la métrica que corresponde a la decisión; comprobar sesgos, robustez, coste de los errores; volver al paso 1 si no sirve | Científico + negocio | Métricas, validación cruzada, análisis de errores | Optimizar la métrica equivocada (*accuracy* en un problema con el 1 % de positivos) |
| **6. Despliegue** | Que el resultado llegue a quien decide: un cuadro de mando, una API que devuelve la predicción, un proceso automático | Ingeniero de ML / backend | APIs, contenedores, orquestadores, BI | El modelo funciona en el notebook y no se integra nunca |
| **7. Monitorización** | Vigilar que los datos de entrada siguen pareciéndose a los del entrenamiento (**deriva de datos**) y que la relación que aprendió sigue siendo válida (**deriva de concepto**); reentrenar | Ingeniero de ML | Métricas en producción, alertas | No hacerla: el modelo sigue decidiendo con un mundo que ya cambió |

Las etapas **[no son secuenciales](https://www.ibm.com/docs/en/SS3RA7_18.5.0/pdf/ModelerCRISPDM.pdf)**. La evaluación devuelve a la comprensión del negocio (la pregunta estaba mal); el modelado devuelve a la preparación (falta una variable); la monitorización devuelve a los datos (el mundo cambió). Un proyecto de datos se planifica como iteraciones, y por eso encaja mejor con los ciclos iterativos de [UD1-05](../ud1-digitalizacion-ia-software/05-ciclos-de-vida-conway-y-el-caso-movil.md) que con una cascada — con la excepción de la etapa 1, que sí conviene cerrar antes de gastar.

**Con LLM:**

- Para muchos problemas de texto, las etapas 3-4 se comprimen: no se entrena, se escribe un *prompt* y se construye un conjunto de evaluación; las etapas 1, 5, 6 y 7 se mantienen.
- Los LLM se usan también *dentro* del proceso: generar SQL desde lenguaje natural, extraer estructura de documentos, generar datos sintéticos; no sustituyen las etapas 2-3.

## Objetivos de la ciencia de datos en la empresa

Los cuatro niveles de la analítica, en orden creciente de ambición, dificultad y valor por respuesta:

| Nivel | Pregunta | Herramienta típica | Necesita IA |
|---|---|---|---|
| **Descriptiva** | ¿Qué pasó? | Cuadros de mando, informes, SQL, BI | No |
| **Diagnóstica** | ¿Por qué pasó? | Análisis exploratorio, segmentación, estadística | No (a veces ML para encontrar factores) |
| **Predictiva** | ¿Qué pasará? | Modelos estadísticos o de ML: regresión, clasificación, series temporales | No siempre: estadística o ML |
| **Prescriptiva** | ¿Qué deberíamos hacer? | Optimización, simulación, sistemas de recomendación, experimentación (A/B) | A veces; y siempre un proceso que actúe |

Los dos últimos niveles solo aportan si existe un proceso que **actúe** sobre la predicción ([UD1-08](../ud1-digitalizacion-ia-software/08-ia-datos-sectores-lenguajes.md)).

**Objetivos concretos por departamento**, para reconocerlos y para el proyecto:

| Departamento | Objetivo | Nivel | Ejemplo |
|---|---|---|---|
| Dirección | Ver el negocio en un vistazo con datos fiables | Descriptiva | Un cuadro de mando con ventas, margen, caja, con datos del ERP sin retocar a mano |
| Comercial | Priorizar oportunidades; prever ventas | Predictiva | *Lead scoring*: qué contactos tienen más probabilidad de comprar |
| Marketing | Segmentar clientes; medir qué campaña funciona | Diagnóstica, prescriptiva | Segmentación por comportamiento; experimentos A/B |
| Operaciones / producción | Prever demanda; evitar paradas; controlar calidad | Predictiva | Previsión de demanda semanal; mantenimiento predictivo; detección de defectos |
| Logística | Optimizar rutas, stock, ubicaciones de almacén | Prescriptiva | Optimización de rutas (investigación operativa, no LLM) |
| Finanzas | Detectar fraude; prever tesorería; evaluar riesgo | Predictiva | Detección de anomalías en pagos; *scoring* de crédito ([alto riesgo en el AI Act](https://www.boe.es/buscar/doc.php?id=DOUE-L-2024-81079)) |
| Atención al cliente | Reducir tiempo de respuesta; anticipar abandono | Predictiva | Clasificación automática de tickets; predicción de *churn* |
| Recursos humanos | Prever rotación; planificar plantilla | Predictiva | Con cautela: decisiones laborales → alto riesgo en el AI Act ([UD1-10](../ud1-digitalizacion-ia-software/10-seguridad-y-regulacion.md)) |
| Producto (software) | Saber qué funcionalidades se usan; decidir qué construir | Descriptiva, prescriptiva | Analítica de producto; experimentos |
| Cualquiera | Convertir documentos no estructurados en datos | — | Extracción con LLM de facturas, contratos, correos |

**Cuándo no hacer ciencia de datos**, que también es un objetivo (decidir que no):

- No hay pregunta con una decisión detrás ("queremos un dashboard" sin saber para qué).
- No hay datos suficientes o son de mala calidad: primero el ciclo de vida
  ([06](06-dato-informacion-ciclo-de-vida.md)).
- [Una regla simple basta](https://developers.google.com/machine-learning/guides/rules-of-ml): "avisar si el stock baja de 10" no necesita un modelo.
- No hay verdad con la que evaluar: si nadie sabe qué es un resultado correcto, no se puede medir.
- El coste del error es inaceptable y el modelo no es explicable.

**Errores clásicos** que conviene reconocer en una presentación ajena o en la propia:

| Error | Qué es | Ejemplo |
|---|---|---|
| Correlación no es causalidad | Dos cosas varían juntas sin que una cause la otra | Las ventas de helado y los ahogamientos suben juntos: los une el verano |
| Fuga de información | Entrenar con un dato que en el momento de predecir no existiría | Predecir impagos usando el campo "fecha de reclamación" |
| Sesgo de supervivencia | Analizar solo lo que sobrevivió | Estudiar qué hacen los clientes fieles ignorando a los que se fueron |
| Ley de Goodhart | Cuando una métrica se convierte en objetivo, deja de ser buena métrica | Optimizar "tickets cerrados" produce tickets cerrados sin resolver |
| Sobreajuste | El modelo memoriza el ruido de los datos de entrenamiento | Perfecto en entrenamiento, inútil en producción |
| Métrica inadecuada | Medir lo fácil en vez de lo que importa | [99 % de *accuracy*](https://developers.google.com/machine-learning/crash-course/classification/accuracy-precision-recall) detectando fraude cuando el 99 % de las transacciones no lo son |

## Aplicación al proyecto

La sección de tratamiento de datos del informe responde, para el área elegida: qué pregunta de
negocio se quiere responder con datos (etapa 1); qué datos existen ya y cuáles habría que empezar a
capturar (etapa 2 y ciclo de vida); qué nivel de analítica es realista en un primer año
(descriptiva casi siempre); qué modelo, si alguno, tendría sentido después y con qué datos; y qué
personas o proveedores se encargarían. Un informe que propone "IA predictiva" para una empresa que
no tiene ni cuadro de mando fiable tiene un problema de etapa 1.

## Para pensar

- Un gimnasio quiere "predecir qué socios se darán de baja". Recorrer las siete etapas: ¿qué
  pregunta de negocio hay detrás? ¿Qué datos tiene? ¿Qué haría con la predicción? ¿Necesita un modelo
  o una regla ("no ha venido en 3 semanas")?
- Un modelo de previsión de demanda entrenado en 2019 y desplegado sin monitorización. ¿Qué pasó en [marzo de 2020](https://www.who.int/news-room/speeches/item/who-director-general-s-opening-remarks-at-the-media-briefing-on-covid-19---11-march-2020)? ¿Qué etapa lo habría detectado?
- ¿Qué pregunta de negocio del propio instituto se podría responder con analítica descriptiva usando
  datos que ya existen? ¿Cuál necesitaría un modelo? ¿Cuál no debería responderse nunca?
