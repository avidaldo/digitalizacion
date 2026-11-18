# La empresa por dentro: departamentos, sistemas y roles

## Conclusión primero

Una empresa es un conjunto de departamentos que intercambian información, y cada departamento acaba teniendo un sistema informático que refleja cómo trabaja. Digitalizar la empresa entera consiste en hacer que esos sistemas se hablen, y eso exige cambiar también cómo se hablan los departamentos. **Tecnología y organización se condicionan mutuamente**: un ERP [impone un proceso](https://hbr.org/1998/07/putting-the-enterprise-into-the-enterprise-system); un organigrama en silos tiende a producir sistemas en silos. Para un desarrollador esto significa que el organigrama de la empresa cliente es parte del análisis técnico, no un dato administrativo.

## Los departamentos típicos

Organigrama funcional de una empresa mediana con producción propia. Las empresas de servicios o de software no tienen planta:

```mermaid
flowchart TB
  DG["Dirección general"]
  DG --> FIN["Finanzas y<br>administración"]
  DG --> RRHH["Recursos<br>humanos"]
  DG --> COM["Comercial y<br>marketing"]
  DG --> OPS["Operaciones /<br>producción"]
  DG --> IT["IT / Sistemas"]
  DG --> IDI["I+D / Producto"]
  OPS --> LOG["Logística y<br>almacén"]
  OPS --> CAL["Calidad"]
  OPS --> MAN["Mantenimiento"]
  COM --> ATC["Atención al<br>cliente"]
  FIN --> COMP["Compras"]
```

Cada departamento tiene una función, un vocabulario, unos indicadores y unos sistemas típicos:

| Departamento | Función | Sistema típico |
|---|---|---|
| Finanzas / administración | Contabilidad, facturación, tesorería, fiscal | **ERP** (módulo financiero), banca electrónica |
| Recursos humanos | Contratación, nóminas, formación, prevención | **HRIS** / software de nóminas, control horario |
| Comercial / ventas | Captación, presupuestos, pedidos | **CRM**, configurador de ofertas |
| Marketing | Marca, campañas, web, redes | CMS, herramientas de *email marketing*, analítica web |
| Atención al cliente / soporte | Incidencias, reclamaciones, garantías | *Ticketing* (*help desk*), centralita |
| Operaciones / producción | Fabricar el producto o prestar el servicio | **MES**, SCADA, planificación (APS) |
| Logística / almacén | Recepción, stock, expedición | **WMS** / SGA, TMS |
| Compras | Proveedores, aprovisionamiento | ERP (módulo compras), **SRM** |
| Calidad | Normas, trazabilidad, auditorías | **LIMS**, gestión documental |
| Mantenimiento | Que las máquinas funcionen | **GMAO** / CMMS |
| IT / sistemas | Que todo lo anterior funcione | Monitorización, *service desk*, gestión de identidades |
| I+D / producto | Diseñar lo que se vende | **PLM**, CAD, gestión de proyectos, control de versiones |

Lo importante no es memorizar las siglas sino entender el patrón: cada departamento acaba teniendo
una herramienta que refleja su manera de trabajar, y el problema difícil aparece cuando hay que hacer
que todas esas herramientas compartan datos y reglas.

**Siglas de sistemas de gestión** (una frase cada uno; el ciclo tiene un módulo dedicado que no se
presupone aquí):

- **ERP** (*Enterprise Resource Planning*): sistema central que integra finanzas, compras, ventas,
  inventario y a menudo producción sobre una base de datos común. SAP, Oracle, Microsoft Dynamics,
  **Odoo**, Sage. Es el sistema que, cuando se implanta, obliga a la empresa a unificar procesos.
- **CRM** (*Customer Relationship Management*): gestión de la relación comercial — contactos,
  oportunidades, historial. Salesforce, HubSpot, Dynamics.
- **MES** (*Manufacturing Execution System*): sigue la producción en planta en tiempo real (qué
  orden está en qué máquina, cuánto lleva hecho). Conecta la planta (OT) con el ERP (IT); ver
  [03](03-it-y-ot.md).
- **WMS / SGA** (*Warehouse Management System* / sistema de gestión de almacén): ubicaciones, stock,
  picking.
- **HRIS** (*Human Resources Information System*): datos de empleados, nóminas, ausencias.
- **PLM** (*Product Lifecycle Management*): diseño y versiones del producto físico.
- **BI** (*Business Intelligence*): cuadros de mando y análisis sobre los datos de los anteriores.
  Power BI, Tableau, Looker, Metabase.

## Qué departamentos constituyen entornos IT

IT y OT clasifican tecnologías, no departamentos ([03](03-it-y-ot.md)): IT es la tecnología que gestiona información; OT, la que controla procesos físicos. Para decir qué departamentos constituyen entornos IT hace falta, por tanto, un criterio, y el que se usa aquí es el de sus sistemas: un departamento es un entorno IT si todos sus sistemas son sistemas de información, y un entorno mixto si además trabaja sobre equipos OT. Con la tabla anterior:

- **Entornos IT:** finanzas, RRHH, comercial, marketing, atención al cliente, compras e I+D. Sus sistemas son ERP, CRM, HRIS, *ticketing*, PLM, CAD y ofimática.
- **Entornos mixtos:** producción y mantenimiento; también logística y calidad cuando el almacén está automatizado o la inspección se hace en la línea. Combinan sistemas de gestión IT (GMAO, WMS, LIMS) con equipos OT (PLC, robots, sensores, AGV), y la producción pasa además por el MES, el sistema que conecta la planta con el ERP ([03](03-it-y-ot.md)).

**El departamento de IT** ("los de sistemas": infraestructura, puestos de trabajo, redes, identidades, soporte) no coincide con los entornos IT. Administra los sistemas de información de toda la empresa, pero en la industria la OT suele depender de [ingeniería o de mantenimiento](https://doi.org/10.6028/NIST.SP.800-82r3). Cuando la red de planta se conecta a la corporativa, decidir quién responde de ella es una de las fricciones de la convergencia IT/OT.

En una empresa de software casi todos los departamentos son entornos IT, incluido el de producción, porque lo que produce es software. Si hay algo parecido a OT, está en otro sitio (última pregunta de [03](03-it-y-ot.md)).

## Los roles de un equipo de desarrollo de software

El departamento de producto o ingeniería de una empresa de software (o el equipo de desarrollo
interno de cualquier empresa grande) tiene su propia estructura de puestos:

| Puesto | Qué hace | Tecnologías habituales |
|---|---|---|
| **Desarrollador frontend** | Interfaz de usuario: lo que se ve y con lo que se interactúa | HTML/CSS/JS-TS, React, Angular, Vue, Svelte |
| **Desarrollador backend** | Lógica de negocio, persistencia, APIs, integración | Java/Kotlin (Spring), C# (.NET), Python (Django/FastAPI), Node/TS, Go, PHP, bases de datos |
| **Desarrollador *full-stack*** | Ambos lados | Las dos filas anteriores |
| **Desarrollador móvil** | Aplicaciones para iOS/Android | Kotlin, Swift, Flutter, React Native, Kotlin Multiplatform |
| **Ingeniero de QA / *tester*** | Calidad: pruebas manuales y automatizadas | Frameworks de test, Playwright/Cypress, herramientas de carga |
| **Ingeniero DevOps** | Que el software se despliegue y funcione en producción: CI/CD, infraestructura, monitorización. "DevOps" nació como cultura (unir desarrollo y operaciones) antes que como puesto | Docker, Kubernetes, Terraform, nube, pipelines |
| **Ingeniero de datos** | Pipelines, almacenes, calidad del dato | SQL, Spark, Airflow, dbt, nube |
| **Científico de datos / analista de datos** | Análisis, modelos, cuadros de mando | Python/R, notebooks, BI |
| **Ingeniero de ML / de IA** | Poner modelos en producción o construir aplicaciones sobre LLM | PyTorch, APIs de modelos, RAG, evaluación |
| **Diseñador UX / UI** | Investigación de usuario, diseño de interacción, diseño visual | Figma, prototipos |
| ***Product owner* / *product manager*** | Decidir qué se construye y en qué orden | Herramientas de gestión (Jira, Linear), datos de uso |
| **Arquitecto de software** | Decisiones estructurales: qué piezas, cómo se comunican, qué tecnología | Diagramas, documentos de decisión |
| ***Tech lead*** | Referente técnico del equipo; revisa, decide, desbloquea | — |
| ***Scrum master* / *agile coach*** | Facilitar el proceso ágil | — |

**El organigrama del equipo condiciona el sistema que produce.** Un equipo dividido en "los de front" y "los de back" con un jefe cada uno tiende a producir una API con fricción en el medio; un equipo por funcionalidad, funcionalidades verticales. Es la [ley de Conway](https://www.melconway.com/Home/Committees_Paper.html), desarrollada en [05](05-ciclos-de-vida-conway-y-el-caso-movil.md).

## Tecnología y organización se condicionan mutuamente

La relación va en las dos direcciones.

**La tecnología cambia la organización.**

- Implantar un ERP [obliga a unificar procesos](https://hbr.org/1998/07/putting-the-enterprise-into-the-enterprise-system): si contabilidad y almacén usaban códigos de producto distintos, alguien tiene que ceder (casos en [05](05-ciclos-de-vida-conway-y-el-caso-movil.md)).
- Aparecen roles nuevos: CIO (*Chief Information Officer*, responsable de sistemas), CTO (*Chief
  Technology Officer*, responsable de tecnología de producto — en una empresa de software es el
  puesto técnico más alto; en una industrial, a veces ni existe), CDO (*Chief Data Officer* o
  *Chief Digital Officer*: la misma sigla para dos puestos distintos), DPO (*Data Protection Officer*, [obligatorio por el RGPD en ciertos casos](https://www.boe.es/buscar/doc.php?id=DOUE-L-2016-80807), art. 37; ver [10](10-seguridad-y-regulacion.md)).
- Desaparecen tareas (teclear facturas) y aparecen otras (revisar excepciones, mantener el sistema).
- La comunicación cambia de canal: de la llamada al ticket, de la reunión al panel. Esto es
  organización tanto como tecnología.

**La organización condiciona la tecnología.**

- Departamentos que no se hablan producen sistemas que no se hablan (silos de datos). La integración
  técnica no arregla la falta de acuerdo sobre qué significa "pedido".
- *Shadow IT* (sistemas y servicios que se usan [sin conocimiento ni aprobación del departamento de IT](https://www.incibe.es/empresas/blog/shadow-it-lo-que-hay-en-la-sombra-de-tu-organizacion)): cuando IT es lento o restrictivo, un departamento puede contratar su propio SaaS con la tarjeta de empresa, y aparecen datos de clientes en herramientas que IT no conoce ni controla. Es un síntoma organizativo con consecuencias de seguridad (ver [10](10-seguridad-y-regulacion.md)).
- IT centralizado (un departamento decide todo, coherente pero lento) frente a descentralizado (cada
  área elige, ágil pero fragmentado): es una decisión de organización que condiciona la arquitectura.
- Una empresa que factura por proyectos necesita un software que gire en torno al proyecto; una que factura por suscripción, en torno al cliente.

**Ejemplo integrador (hipotético).** Una cadena de clínicas dentales decide "digitalizarse". Compra un software de
gestión de clínicas. En cada clínica, la recepcionista sigue llevando la agenda en papel porque el
software es lento y "así lo ve de un vistazo". Los dentistas dictan el historial y una auxiliar lo
transcribe al final del día. La central pide informes mensuales, que cada clínica prepara a mano en
Excel a partir de lo que hay en el software (incompleto) y en el papel (completo). Diagnóstico: la
tecnología se ha implantado sin cambiar la organización — nadie decidió que la agenda de papel
desaparece, nadie formó a los dentistas para dictar en el sistema, nadie definió que el informe
mensual se genera solo. Lo que hace falta no es mejor software: es una decisión organizativa
(agenda única, obligatoria, en el sistema) y formación. Este patrón — el software está pero el proceso no cambió — es uno de los que hay que buscar en el proyecto.

## Para pensar

- Si "cliente" significa cosas distintas en cinco departamentos, ¿debe la base de datos tener una tabla `Cliente` o cinco? ¿Quién decide?
- ¿Es preferible que IT elija las herramientas de toda la empresa (coherencia) o que cada departamento elija las suyas (rapidez)? Buscar un ejemplo en el que cada opción haya fallado.
- En una empresa de 15 personas, ¿qué roles de la tabla de desarrollo existen de verdad y cuáles hace la misma persona? ¿Qué se pierde?
