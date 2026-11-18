---
marp: true
lang: es
theme: default
paginate: true
size: 16:9
footer: "DAOSP · UD1-08 · IA, datos, sectores y lenguajes"
style: |
  section { font-size: 28px; padding: 48px 64px; }
  section.portada { justify-content: center; }
  section.portada h1 { font-size: 56px; }
  section.idea { justify-content: center; font-size: 34px; }
  table { font-size: 22px; }
  pre { font-size: 22px; }
  footer { font-size: 15px; }
---

<!-- _class: portada -->
<!-- _paginate: false -->

# IA, datos, sectores y lenguajes

Por qué la IA necesita datos, dónde se aplica y con qué se programa

UD1 · apunte 08 · [texto completo](../08-ia-datos-sectores-lenguajes.md)

---

<!-- _class: idea -->

Un modelo de ML es **una función aprendida de datos**: sin datos no hay modelo, y con datos malos el modelo es malo.

Y para *usar* IA desde una aplicación no hace falta cambiar de lenguaje: es **una petición HTTP**.

---

## Por qué la IA necesita datos

- Entrenar es ajustar millones o billones de parámetros para que la salida se parezca a los ejemplos. Con pocos, el modelo **memoriza** (*sobreajuste*); con muchos y variados, **generaliza**.
- **Leyes de escala** (2020): en *deep learning*, el rendimiento mejora de forma predecible con el tamaño del modelo, los datos y el cómputo.
- Los LLM se entrenan con billones de *tokens*. Se investiga qué pasa cuando el texto público se agote o se llene de salidas de otros modelos.

---

## Cuatro matices

| Matiz | Consecuencia |
| --- | --- |
| Calidad antes que cantidad | Un millón de etiquetas mal puestas enseña los errores; limpiar datos se lleva buena parte del proyecto → [UD2-07](../../ud2-tecnologias-arquitectura/07-ciencia-de-datos.md) |
| Rendimientos decrecientes | Doblar los datos no dobla la calidad: hacen falta datos *distintos* |
| Sesgo | El modelo aprende las injusticias del histórico; seleccionar personal es alto riesgo → [10](../10-seguridad-y-regulacion.md) |
| No siempre se entrena | Con un LLM, los datos de la empresa van **en el contexto** (RAG): de "datos para entrenar" a "datos para consultar" |

---

## El volante de datos, y el lema del petróleo

```text
más usuarios → más datos → mejor modelo → mejor producto → más usuarios
```

- "Los datos son el nuevo petróleo", con dos objeciones: el petróleo se consume y los datos no; y el petróleo no lleva datos personales, que obligan por el mero hecho de conservarlos.

> Conservar datos personales que no se usan es **un coste y un riesgo** → RGPD en [10](../10-seguridad-y-regulacion.md).

---

## Cómo se convierte en dinero

| Mecanismo | Ejemplos | Dónde está el dinero |
| --- | --- | --- |
| **Predecir mejor** | Demanda, mantenimiento predictivo, fraude, abandono (*churn*) | Menos stock inmovilizado, menos paradas, menos fraude, clientes retenidos |
| **Automatizar** | Tickets de soporte, extracción de facturas y contratos, código | Horas de persona por tarea |
| **Personalizar** | Recomendación, precios dinámicos, publicidad dirigida | Consumo y margen; la mayor parte de los ingresos de Google y Meta |

> Predecir que una máquina fallará el jueves no vale nada si mantenimiento no tiene ventana el miércoles ni la pieza en almacén. Sin **un proceso que actúe sobre la predicción**, el proyecto no sale del piloto (en una encuesta de Gartner de 2022, solo el 54 % de los proyectos de IA pasaba a producción).

---

## Big Data: las V

| V | Qué mide | Ejemplo |
| --- | --- | --- |
| Volumen | No cabe en una máquina | Terabytes de registros de acceso al día |
| Velocidad | Ritmo de llegada y de respuesta | Aprobar una transacción de tarjeta en milisegundos |
| Variedad | Formatos heterogéneos | Correos, PDF, fotos de incidencias y la base del ERP, juntos |
| Veracidad | Ruido, incoherencia | Sensores descalibrados, formularios mal rellenados |
| Valor | Lo que se puede extraer | La que justifica las demás |

Las tres primeras son de Laney (META Group, 2001); el resto, añadidos posteriores que el propio Laney no considera parte de la definición.

---

## "Big" es relativo a las herramientas

- Un CSV de 10 GB **no** es Big Data: se procesa en un portátil con DuckDB.
- 10 TB diarios de logs **sí**: exigen almacenamiento y procesamiento distribuidos (Hadoop, Spark, almacenes en la nube como BigQuery, Snowflake o Databricks) → [UD2-08](../../ud2-tecnologias-arquitectura/08-almacenamiento-y-cloud-computing.md).

---

## Sectores con implantación relevante

Eurostat, 2025: usa IA el 20 % de las empresas de la UE con 10 o más empleados; información y comunicaciones (62,5 %) y actividades profesionales, científicas y técnicas (40,4 %) van muy por delante.

| Sector | Aplicaciones consolidadas |
| --- | --- |
| Software | Búsqueda, recomendación |
| Finanzas y seguros | Fraude, *scoring*, tarificación |
| Comercio | Recomendación, demanda, logística |
| Sanidad | Imagen médica, fármacos |
| Industria | Inspección visual, mantenimiento predictivo |
| Transporte | Asistencia a la conducción, rutas |

El desarrollo de software está dentro de información y comunicaciones → [09](../09-ia-para-el-desarrollo-de-software.md).

---

## Lenguajes: tres capas

```text
APLICACIÓN  consumir IA desde un producto, en cualquier lenguaje:
            Java, Kotlin, C#, TypeScript, Swift, Python, vía HTTP o SDK
MODELADO    entrenar, evaluar, experimentar:
            Python (PyTorch, JAX, scikit-learn, pandas), R, Julia
MOTOR       los cálculos que hacen posible lo anterior:
            C++, CUDA, Rust, Triton (llama.cpp, ONNX Runtime, vLLM)
```

- "La IA se hace en Python" es verdad e incompleto: Python es **el pegamento** que llama a bibliotecas escritas en C++ y CUDA.
- SQL, porque los datos viven en bases de datos; Kotlin y Swift llevan modelos al dispositivo móvil.

---

## Lo que significa para un alumno de DAM

- No hace falta cambiar de lenguaje para "hacer IA": integrar un LLM en Kotlin, Java o C# es **una llamada HTTP**, o un SDK oficial.
- Con las técnicas de cualquier integración — errores, tiempos de espera, reintentos, coste — y las cautelas propias de [10](../10-seguridad-y-regulacion.md).
- Python aparece al entrenar, evaluar o analizar datos.

---

## La llamada a un LLM es una petición REST

La de PokeAPI en [04](../04-front-back-cliente-servidor.md), con tres diferencias: `POST` con cuerpo, una **clave de API** que identifica a quien paga y una respuesta que dice cuántos *tokens* se han gastado. OpenAI y Google usan la misma forma.

```http
POST https://api.anthropic.com/v1/messages
x-api-key: <clave secreta: vive en el servidor, nunca en el cliente>
anthropic-version: <versión de la API>
content-type: application/json

{ "model": "<id del modelo>", "max_tokens": 1000,
  "system": "Clasifica: pedido, incidencia o spam. Solo la categoría.",
  "messages": [
    { "role": "user", "content": "El pedido 4512 llegó con una lata abollada." } ] }
```

---

## La respuesta, y lo que enseña

```json
{ "role": "assistant", "model": "<id del modelo>",
  "content": [ { "type": "text", "text": "incidencia" } ],
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 48, "output_tokens": 4 } }
```

| Campo | Lo que enseña |
| --- | --- |
| `x-api-key` | La clave vive en el backend: en el navegador o el móvil es pública → [04](../04-front-back-cliente-servidor.md) |
| `messages` | Por defecto, la API no recuerda: se reenvía la conversación entera, y cada turno cuesta más → [07](../07-que-es-la-ia.md) |
| `usage`, `model` | La factura: entrada y salida a precios distintos, según la gama → [UD2-02](../../ud2-tecnologias-arquitectura/02-sostenibilidad-coste-y-mercados.md) |
| `content` | Se busca el bloque `text` (antes puede llegar uno `thinking`) y se **valida** la categoría → [10](../10-seguridad-y-regulacion.md) |

---

## ¿Es el *prompt* un lenguaje de programación?

- **No en sentido estricto**: no tiene sintaxis formal ni semántica definida, y el mismo texto da resultados distintos con modelos distintos.
- **Pero hay un continuo**: los *prompts* se versionan, se prueban y se componen como código; hay bibliotecas (DSPy) que los optimizan solas; y las **salidas estructuradas** — JSON con un esquema — convierten la respuesta en algo que el código procesa de forma fiable.

> El *prompt* no es código, pero **se gestiona como código**.

---

## Cómo se conecta

| Con | La relación |
| --- | --- |
| [01](../01-que-es-digitalizar.md) Qué es digitalizar | La IA vive en los peldaños 5 y 6, y no se llega sin integrar los datos |
| [04](../04-front-back-cliente-servidor.md) Front/back | La llamada al LLM es REST; la clave es lógica que vive en el servidor |
| [05](../05-ciclos-de-vida-conway-y-el-caso-movil.md) Extremo a extremo | La IA es el último eslabón de la cadena |
| [07](../07-que-es-la-ia.md) Qué es la IA | Gama, *tokens* y falta de memoria, vistos en una petición real |
| [09](../09-ia-para-el-desarrollo-de-software.md) IA para el desarrollo | Con un campo `tools`, esta petición es una vuelta del bucle de un agente: el modelo pide y el código ejecuta |
| [10](../10-seguridad-y-regulacion.md) Seguridad | Sesgo, alto riesgo y datos que salen hacia un proveedor |
| [UD2-08](../../ud2-tecnologias-arquitectura/08-almacenamiento-y-cloud-computing.md) Almacenamiento y nube | Dónde y cómo se almacenan los datos a gran escala |

---

## Para pensar

- Una PYME con ocho años de ventas en un ERP quiere "poner IA para predecir ventas". ¿Qué hay que preguntar antes de aceptar el encargo? ¿Qué proyecto es en realidad?
- Si los LLM se han entrenado con "todo Internet", ¿por qué siguen necesitando *los datos de la empresa*? ¿Qué relación con los datos es esa?
- "Python es lento, así que la IA debería hacerse en C++." ¿Por qué es y no es verdad?
- El modelo responde "Creo que es una incidencia" en vez de "incidencia". ¿Qué debe hacer el código? ¿Qué tiene que ver con "nunca confíes en el cliente"?
