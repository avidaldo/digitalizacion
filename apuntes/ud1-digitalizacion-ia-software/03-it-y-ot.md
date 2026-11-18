# IT y OT: dos mundos con una frontera que se mueve

## Conclusión primero

**IT** (*Information Technology*) es la tecnología que gestiona información: bases de datos, ERP,
correo, webs. **OT** (*Operational Technology*) es la tecnología que controla procesos físicos:
autómatas, sensores, robots, sistemas de supervisión. Fueron mundos separados,
con gente distinta, prioridades distintas y redes distintas. La digitalización industrial consiste
precisamente en **conectarlos**, y ahí es donde aparecen los problemas interesantes: la frontera entre
ambos no está fija, y cada tecnología nueva (Ethernet industrial, IoT, *edge computing*, IA en
planta) la desplaza.

## Qué hay en cada lado

```mermaid
flowchart LR
  subgraph OT["OT — planta"]
    S["Sensores y<br>actuadores"] --> PLC["PLC / controlador"]
    PLC --> SCADA["SCADA / HMI<br>(supervisión)"]
    R["Robots, cintas,<br>máquinas"] --> PLC
    MES["MES<br>(ejecución de fabricación)"]
  end
  subgraph FRONTERA["Frontera"]
    DMZ["DMZ industrial /<br>pasarela"]
  end
  subgraph IT["IT — negocio"]
    ERP["ERP"] --> BI["BI / analítica"]
    CRM["CRM"] --> BI
    ERP --> WEB["Web, apps,<br>portal de clientes"]
  end
  SCADA --> MES --> DMZ --> ERP
```

**OT, de abajo arriba:**

- **Sensores y actuadores.** Un sensor mide (temperatura, presión, posición, peso); un actuador actúa
  (abre una válvula, arranca un motor). Son el nivel físico.
- **PLC** (*Programmable Logic Controller*, autómata programable). Un ordenador industrial
  robustecido que ejecuta un programa de control en ciclos de milisegundos: lee entradas, aplica
  lógica, escribe salidas. Se programa en lenguajes de la norma IEC 61131-3 (diagrama de contactos,
  texto estructurado). Siemens, Rockwell/Allen-Bradley, Schneider, Omron.
- **DCS** (*Distributed Control System*). Sistema de control para procesos continuos grandes (química, refinería, energía).
- **SCADA** (*Supervisory Control And Data Acquisition*) y **HMI** (*Human-Machine Interface*). El
  software de supervisión: pantallas sinópticas de la planta, alarmas, históricos. El HMI es la
  interfaz del operador; el SCADA supervisa toda la instalación.
- **Historian.** Base de datos de series temporales para las lecturas de los sensores.
- **Robots industriales, cobots, AGV/AMR.** Robots de brazo (soldadura, pintura, paletizado);
  *cobots* que trabajan junto a personas sin jaula; vehículos de almacén guiados (AGV) o
  autónomos (AMR).

**IT, de arriba abajo:** lo descrito en [02](02-la-empresa-por-dentro.md): ERP, CRM, BI, ofimática,
correo, webs, aplicaciones móviles, bases de datos relacionales.

**En la frontera:**

- **MES** (*Manufacturing Execution System*). Recibe órdenes de fabricación del ERP, las reparte a las
  máquinas, recoge de la planta cuánto se ha producido y con qué calidad, y lo devuelve al ERP. Por su función es software de gestión, como el de IT; por su posición en la red, el modelo de Purdue (siguiente apartado) lo coloca en el lado de planta, por debajo de la DMZ.
- **DMZ industrial / pasarela.** Zona de red intermedia con cortafuegos a ambos lados, para que IT y
  OT intercambien datos sin que un ataque en la web de la empresa llegue a la prensa hidráulica.

## El modelo de Purdue: la frontera tiene nombre y número

El **modelo de Purdue** ([Williams, 1989](http://www.pera.net/Pera/PurdueReferenceModel/ReferenceModel.html)) organiza todo lo anterior en niveles. La norma [**ISA-95**](https://www.isa.org/standards-and-publications/isa-standards/isa-95-standard) (2000) se basa en él para definir cómo se integra la planta con el ERP. La tabla sigue la versión de las guías de ciberseguridad industrial ([NIST SP 800-82r3](https://csrc.nist.gov/pubs/sp/800/82/r3/final)), que añaden la DMZ como nivel 3.5:

| Nivel | Qué hay | Escala de tiempo | Mundo |
|---|---|---|---|
| 0 | Proceso físico: sensores, actuadores | milisegundos | OT |
| 1 | Control: PLC, DCS | milisegundos–segundos | OT |
| 2 | Supervisión: SCADA, HMI | segundos–minutos | OT |
| 3 | Operaciones de planta: MES, historian, planificación detallada | segundos–días | OT |
| 3.5 | DMZ industrial | — | frontera |
| 4 | Negocio: ERP, correo, BI | días–meses | IT |
| 5 | Red corporativa / Internet | — | IT |

La utilidad del modelo no es memorizar los niveles sino ver dos cosas: (1) que el **tiempo** que
importa en cada nivel es distinto — un PLC que tarda 2 segundos en reaccionar puede ser un accidente, un ERP
que tarda 2 segundos en abrir una factura es normal — y (2) que la **frontera está entre los niveles 3 y 4**: es la interfaz que normaliza ISA-95 y donde se pone la DMZ; digitalizar es hacer pasar por ella datos de planta hacia arriba y órdenes hacia abajo.

## Diferencias

| Dimensión | IT | OT |
|---|---|---|
| **Qué gestiona** | Información | Procesos físicos |
| **Prioridad de seguridad** | Confidencialidad e integridad de los datos ([NIST SP 800-82r3](https://csrc.nist.gov/pubs/sp/800/82/r3/final), tabla 1) | Seguridad de las personas; después, protección del proceso |
| **Consecuencia de un fallo** | Pérdida de datos, dinero, reputación | Daño físico, lesiones, contaminación, explosión |
| **Ciclo de vida del equipo** | 3-5 años | 10-15 años o más, a menudo con sistemas operativos sin soporte (NIST SP 800-82r3) |
| **Actualizaciones** | Frecuentes, automáticas, se reinicia | Raras, planificadas en paradas de mantenimiento; un reinicio puede parar una línea |
| **Tiempo real** | *Best effort*: si tarda un poco más, no pasa nada | Determinista: la respuesta debe llegar dentro de un plazo fijo, siempre |
| **Protocolos** | TCP/IP, HTTP, TLS | Modbus, PROFINET, EtherNet/IP, OPC UA, CAN, MQTT (para IoT) — muchos sin cifrado ni autenticación porque se diseñaron para redes aisladas |
| **Quién lo gestiona** | Departamento de IT | Ingeniería, mantenimiento, el fabricante de la máquina |
| **Cultura** | El cambio es normal | "No toques lo que funciona"; el cambio es un riesgo |
| **Modelo de seguridad tradicional** | Perímetro + identidad (usuario/contraseña, MFA) | Aislamiento físico (*air gap*): la red de planta no se conecta a nada |
| **Datos** | Transaccionales: pedidos, facturas, clientes | Series temporales |
| **Regulación** | RGPD, contabilidad, fiscal | Normas de seguridad de máquinas, sanitarias, medioambientales |

## Similitudes, y por qué convergen

- **Ambos son software ejecutándose en ordenadores.** Un PLC moderno ejecuta un sistema operativo de tiempo real, y algunos modelos admiten Linux; un SCADA es una aplicación con base de datos y clientes; OPC UA es una arquitectura cliente/servidor (y de publicación/suscripción) con cifrado y certificados X.509. Las competencias de un desarrollador aplican en ambos mundos.
- **Ambos usan la misma tecnología de red**: Ethernet industrial [va sustituyendo](https://www.hms-networks.com/news/news-details/15-06-2026-annual-hms-report-2026) a los buses de campo; MQTT (un protocolo de mensajería ligero pensado para IoT) se usa en planta y en la
  nube.
- **Ambos se atacan.** Con la conexión desapareció el *air gap*. Casos de referencia: [*Stuxnet*](https://docs.broadcom.com/doc/security-response-w32-stuxnet-dossier-11-en)
  (2010, malware que dañó centrifugadoras iraníes manipulando PLC Siemens); [*Triton/Trisis*](https://cloud.google.com/blog/topics/threat-intelligence/attackers-deploy-new-ics-attack-framework-triton) (2017,
  ataque a los sistemas de seguridad de una planta petroquímica); [*Colonial Pipeline*](https://www.govinfo.gov/content/pkg/CHRG-117shrg46569/html/CHRG-117shrg46569.htm) (2021,
  *ransomware* en la red IT de un oleoducto estadounidense — la empresa paró el oleoducto por
  precaución porque no podía garantizar que OT no estuviera afectado, y hubo escasez de gasolina en la costa este durante días). El tercero es el más instructivo: el ataque fue en IT y la parada, en OT.
- **Ambos convergen en el dato.** La razón económica de conectar IT y OT es que los datos de planta
  (cuánto produce cada máquina, cuándo falla, cuánta energía consume) tienen valor en el negocio
  (planificar, mantener, facturar). Es el tema de [06](06-extremo-a-extremo.md).

El término para esta convergencia es **IIoT** (*Industrial Internet of Things*): sensorizar máquinas
y llevar sus datos a plataformas de IT (a menudo en la nube) para analizarlos. Y **sistema
ciberfísico** (*cyber-physical system*): un sistema en el que el software y el proceso físico están
tan acoplados que no tiene sentido separarlos (un coche autónomo, una línea de envasado con visión
artificial).

## La frontera se mueve

Este es el punto conceptual del módulo aplicado a IT/OT. Dónde termina IT y empieza OT depende de la
tecnología del momento:

- **Hasta los 80:** frontera nítida. El control ya era digital (PLC desde finales de los 60, [DCS desde 1975](https://www.yokogawa.com/library/resources/yokogawa-technical-reports/centum-history/)), pero funcionaba en redes y buses propios, con poca conexión con los ordenadores de la oficina.
- **Años 90-2000:** SCADA y HMI pasan a PC con Windows; aparece el MES como puente con el ERP, e ISA-95 (2000) normaliza esa interfaz; Ethernet industrial empieza a sustituir a los buses de campo. La frontera es una pasarela.
- **2010-2020:** IIoT y nube. Los datos de la planta se analizan en un centro de datos a mil
  kilómetros. ¿Dónde está la frontera si el historian está en AWS?
- ***Edge computing* e IA en planta:** Un modelo de visión artificial que detecta defectos se ejecuta en un PC industrial al pie de la línea (OT por localización), pero se entrena en la nube con herramientas de IT y se despliega con contenedores Docker. A ese PC se le puede llamar "servidor", pero lo es como máquina, no necesariamente como rol: con la cámara y con la nube es él quien inicia la conversación, es decir, el cliente, y con el PLC depende del protocolo ([04](04-front-back-cliente-servidor.md) separa las dos acepciones). El PLC "virtual" es software en un servidor genérico, también en el sentido de máquina. La frontera ya no es un lugar: es una decisión de diseño.

En el software también se mueve una frontera, la del reparto de trabajo entre cliente y servidor, y oscila: [UD2-05](../ud2-tecnologias-arquitectura/05-donde-vive-la-logica.md) recorre ese péndulo, y [04](04-front-back-cliente-servidor.md) explica por qué no es la misma frontera que la de frontend/backend. Su *edge* ("cerca del usuario") no es el de la planta ("cerca de la máquina"); [UD2-04](../ud2-tecnologias-arquitectura/04-edge-fog-mist.md) recoge las acepciones.

## Tecnologías típicas de planta y de negocio

Basta reconocer qué es cada pieza y a qué lado pertenece; no hace falta entrar en detalle técnico.

**En planta (OT):**

| Tecnología | Para qué |
|---|---|
| PLC / DCS | Control de máquinas y procesos |
| SCADA / HMI | Supervisión y operación |
| MES | Ejecución y seguimiento de la producción |
| Sensores IoT / IIoT y pasarelas | Captura de datos de máquinas antiguas ("retrofit") |
| Robots, cobots, AGV/AMR | Manipulación, transporte interno |
| Visión artificial | Inspección de calidad, guiado de robots |
| Gemelo digital | Modelo virtual de la máquina o planta alimentado con datos reales, para simular y predecir (ver [UD2-01](../ud2-tecnologias-arquitectura/01-tecnologias-habilitadoras.md)) |
| Mantenimiento predictivo | Modelos que anticipan el fallo a partir de vibración, temperatura, consumo |
| Fabricación aditiva (impresión 3D) | Prototipos, utillaje, piezas de repuesto bajo demanda |
| Realidad aumentada | Instrucciones de montaje o mantenimiento superpuestas sobre la máquina |
| Protocolos: OPC UA, Modbus, PROFINET, MQTT | Comunicación máquina-máquina y máquina-IT |

**En negocio (IT):**

| Tecnología | Para qué |
|---|---|
| ERP, CRM, BI | Gestión integrada, relación con clientes, análisis |
| Ofimática y colaboración en la nube | Documentos, correo, videollamada |
| Comercio electrónico y portales | Venta y autoservicio del cliente |
| RPA (*Robotic Process Automation*) | Programas que imitan a una persona haciendo clics para conectar sistemas que no tienen API; automatización "de pegamento" (ver [09](09-ia-para-el-desarrollo-de-software.md)) |
| Firma electrónica, facturación electrónica | Trámites sin papel |
| Analítica de datos e IA | Previsión, segmentación, asistentes |
| Ciberseguridad (identidad, MFA, copias, SIEM) | Protección de todo lo anterior |

Lo relevante para un desarrollador: la columna "Tecnología" de la tabla de negocio es la lista de sistemas con los que una aplicación nueva puede tener que **integrarse**. En el proyecto, el mapa de
integración debe indicar con cuál de ellos se conecta cada área digitalizada.

## Para pensar

- Un hospital: ¿la bomba de infusión conectada a la red es IT u OT? ¿Y el monitor de constantes que
  envía alarmas al móvil de la enfermera? ¿Qué prioridad de seguridad aplica?
- Un coche moderno tiene decenas de unidades de control (OT) y una pantalla con apps, mapas y
  actualizaciones por Internet (IT) en la misma red interna. ¿Dónde se pone la DMZ? ¿Qué pasó en el
  caso del [Jeep Cherokee](https://www.ioactive.com/pdfs/IOActive_Remote_Car_Hacking.pdf) (2015, investigadores tomaron el control del coche a distancia, por la red móvil)?
- ¿Tiene sentido hablar de OT en una empresa de software? ¿Qué sería lo más parecido (el centro de
  datos, los sistemas de despliegue en producción)? ¿Comparten la cultura de "no toques lo que
  funciona"?
- El PC de visión al pie de la línea: ¿con quién habla y quién inicia cada conversación? ¿En cuál de ellas es servidor? Y un sensor con Modbus TCP, que solo contesta cuando le preguntan, ¿es cliente o servidor?
