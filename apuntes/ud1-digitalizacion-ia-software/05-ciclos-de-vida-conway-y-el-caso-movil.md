# Digitalizar de extremo a extremo: ciclos de vida, ley de Conway y el caso móvil

## Conclusión primero

Aquí, digitalizar "de extremo a extremo" significa que el dato fluye sin cortes desde donde se produce
(un sensor, un cliente que pulsa "comprar") hasta donde se decide con él (una factura, un cuadro de
mando, un modelo de predicción). **Conseguirlo es un problema de organización y de método tanto como de tecnología**: hay que elegir
cómo se construye (de golpe o por iteraciones), y el resultado reproducirá la estructura de quien lo
construya. Y cuando uno de los extremos es un dispositivo que no siempre está conectado, la
arquitectura clásica cliente/servidor encaja peor.

## Ventajas de digitalizar de extremo a extremo

Comparado con una empresa en el peldaño 3 de la escalera de
[01](01-que-es-digitalizar.md), donde cada departamento tiene su propio sistema:

| Ventaja | Qué significa en concreto | Qué la hace posible |
|---|---|---|
| **Dato único** (*single source of truth*) | El peso de la báscula es el mismo número en producción, en almacén y en la factura | Integración: cada dato se captura una vez y el resto lo consulta |
| **Sin reintroducción** | Nadie teclea en el ERP lo que ya está en el SCADA | Conectores, APIs, MES |
| **Trazabilidad** | De una lata se sabe de qué captura salió, en qué línea se envasó y a quién se vendió | Identificadores que se propagan de sistema en sistema |
| **Visibilidad en tiempo real** | Dirección ve qué produce cada línea ahora, no en el informe del mes | Datos de planta que llegan a IT sin retardo |
| **Automatización de flujos** | Un pedido web genera la orden de fabricación, reserva material y programa el transporte sin intervención | Reglas de negocio ejecutadas sobre datos integrados |
| **Base para analítica e IA** | Predecir demanda, detectar fallos, optimizar rutas | Histórico completo, limpio y unido (ver [08](08-ia-datos-sectores-lenguajes.md)) |
| **Mejor servicio** | El cliente ve el estado de su pedido; soporte ve el historial completo | Datos compartidos entre departamentos |

Y los riesgos, que también hay que saber argumentar:

- **Proyectos que fracasan a lo grande.** Lidl [abandonó en 2018 la implantación de SAP tras siete años](https://www.computerwoche.de/article/2777764/lidl-stoppt-millionenschweres-sap-projekt-fuer-warenwirtschaft.html); Hershey [sirvió tarde e incompletos los pedidos de Halloween de 1999](https://www.sec.gov/Archives/edgar/data/0000047111/000004711100000070/0000047111-00-000070.txt) al arrancar su nuevo ERP, y lo arrancó todo de golpe (*big bang*) en plena temporada; Revlon [comunicó en 2018](https://www.sec.gov/Archives/edgar/data/0000887921/000088792118000006/rev2018q110-q.htm) que el arranque de SAP en EE. UU. le impedía servir a varios grandes clientes.
- **Acoplamiento.** Cuando todo está conectado, un fallo se propaga. Un ataque en IT puede obligar a parar la planta (Colonial Pipeline, [03](03-it-y-ot.md)).
- **Dependencia de proveedor.** El sistema que lo integra todo es difícil de sustituir.
- **Rigidez.** Un proceso automatizado de punta a punta es más difícil de cambiar que uno con
  personas en medio que improvisan. Las excepciones que antes resolvía alguien "a ojo" ahora hay que
  programarlas.

La conclusión de la lista de riesgos es la pregunta del resto del apunte: **¿cómo se construye
esto sin que sea un *big bang*?**

## Ciclos de vida: cascada, iterativo, ágil — y por qué "no todo es ágil"

Un ciclo de vida es el orden en que se hacen las actividades de un proyecto de software (entender
qué se quiere, diseñar, construir, probar, entregar, mantener) y cuántas veces se repiten.

**Cascada** (*waterfall*): las fases en secuencia, cada una termina antes de empezar la siguiente.
Requisitos → diseño → implementación → pruebas → despliegue → mantenimiento. Winston Royce la
describió en 1970 en un [artículo](https://web.archive.org/web/2017/http://www-scf.usc.edu/~csci201/lectures/Lecture11/royce1970.pdf) que la presentaba como *arriesgada* y proponía iterar; la industria
[adoptó el diagrama y olvidó la advertencia](https://doi.org/10.1109/MC.2003.1204375). Variante formalizada: el **modelo en V** (cada fase de
construcción tiene enfrente su fase de prueba), habitual en automoción.

**Iterativo e incremental**: construir una versión pequeña que funcione, aprender de ella, ampliar.
El **modelo en espiral** (Boehm, 1986) añade análisis de riesgos en cada vuelta.

**Ágil**: nombre paraguas ([Manifiesto Ágil](https://agilemanifesto.org/history.html), 2001) para métodos iterativos con entregas frecuentes,
equipo autoorganizado y requisitos que se aceptan cambiantes. **[Scrum](https://scrumguides.org/scrum-guide.html)** (iteraciones fijas de un mes o menos, *sprints*, con responsabilidades y eventos definidos) y **Kanban** (flujo continuo con límite de trabajo en curso) son dos de ellos. **DevOps** y **entrega continua** llevan la iteración hasta el
despliegue: cada cambio pasa por integración y pruebas automáticas y puede llegar a producción el
mismo día.

```mermaid
flowchart LR
  subgraph C["Cascada"]
    direction LR
    R1["Requisitos"] --> D1["Diseño"] --> I1["Construcción"] --> T1["Pruebas"] --> E1["Entrega"]
  end
  subgraph A["Iterativo / ágil"]
    direction LR
    S1["Iteración 1<br>(req→dis→cons→prueba→entrega)"] --> S2["Iteración 2"] --> S3["Iteración 3"] --> S4["..."]
  end
```

**Cuándo encaja cada uno** — lo que se pide argumentar en la sección 7 del informe:

| Favorece cascada / modelo en V | Favorece iterativo / ágil |
|---|---|
| Requisitos conocidos, estables y verificables (una norma, un contrato, una especificación de hardware) | Requisitos inciertos o que se descubren usando el producto |
| Coste del error muy alto e irreversible (un marcapasos, el control de un avión, una planta química) | Coste del error bajo y reversible (una web, una app interna) |
| Regulación que exige documentación completa antes de operar | Sin regulación de proceso |
| Contrato a precio cerrado con un proveedor externo | Equipo interno o contrato por tiempo y materiales |
| Componentes físicos con plazos de fabricación largos | Todo es software |
| Cliente que no puede o no quiere participar cada dos semanas | Cliente disponible para revisar cada iteración |

Ejemplos aplicados: el sistema de trazabilidad sanitaria de una conservera tiene requisitos fijados
por reglamento: cascada o modelo en V para el núcleo
regulado. Su tienda online es puro iterativo: se lanza mínima y se mejora con lo que hacen los
usuarios. **La misma empresa, dos ciclos de vida** — y un informe de digitalización serio dice cuál
para qué.

El híbrido tiene nombre irónico, *water-scrum-fall* ([Forrester, 2011](https://www.forrester.com/report/water-scrum-fall-is-the-reality-of-agile-for-most-organizations-today/RES60109)): cascada en
la planificación de arriba (presupuesto anual, fechas comprometidas), Scrum en el equipo de
desarrollo, cascada otra vez en el despliegue (ventanas de cambio, comités). Los marcos de "ágil a
escala" (como SAFe) intentan reconciliarlo y reciben críticas por burocratizar lo que pretendían
aligerar. Saber que existen y por qué se discuten es suficiente.

## La ley de Conway

> Las organizaciones que diseñan sistemas están obligadas a producir diseños que son copias de las
> estructuras de comunicación de esas organizaciones. — [Melvin Conway, 1968](https://www.melconway.com/Home/Committees_Paper.html).

Formulación práctica: **si cuatro equipos construyen un compilador, sale un compilador de cuatro
pasadas.** El sistema reproduce las fronteras de comunicación de quien lo construye, porque una
interfaz entre módulos solo puede ser tan buena como la conversación entre las personas que los
hacen.

Consecuencias directas para este módulo:

- Departamentos que no se hablan producen sistemas que no se integran. La ventaja "dato único" de la
  tabla anterior no se consigue con un conector: se consigue cuando comercial y almacén acuerdan qué
  es un "pedido". La tecnología llega después.
- Un equipo de "los de front" y otro de "los de back" produce una API que refleja la fricción entre
  ambos; un equipo por funcionalidad produce funcionalidades completas. Los **microservicios** [aplican la ley de Conway deliberadamente](https://martinfowler.com/articles/microservices.html): equipos pequeños y autónomos → servicios
  pequeños y autónomos (los "equipos de dos pizzas" de Amazon).
- **Maniobra inversa de Conway**: si se quiere una arquitectura concreta, organizar los equipos
  para que la produzcan. [*Team Topologies*](https://teamtopologies.com/key-concepts) (2019) da un vocabulario: equipos alineados a un
  flujo de valor (*stream-aligned*), equipos de plataforma, equipos habilitadores y equipos de
  subsistema complicado.

Para el proyecto, la ley de Conway convierte el organigrama de la sección 1 del informe en un dato de
arquitectura: si la empresa tiene dos departamentos enfrentados, el sistema que se proponga tenderá a tener
una frontera ahí, y hay que decidir si se respeta o se cambia la organización
y quién podrá operar el resultado.

## El caso móvil: cuando un extremo no está siempre conectado

Una aplicación móvil parece el cliente perfecto de una arquitectura cliente/servidor: interfaz en el
dispositivo, datos en la API. Si tiene que funcionar sin red, [encaja mal](https://developer.android.com/topic/architecture/data-layer/offline-first).

**Qué rompe el modelo clásico:**

1. **Conectividad intermitente.** El usuario entra en un ascensor, en un túnel, en un almacén sin
   cobertura. Si tiene que funcionar sin cobertura, necesita datos locales: una base de datos en el dispositivo (SQLite vía Room en Android, Core
   Data/SwiftData en iOS, Drift en Flutter).
2. **Sincronización y conflictos.** Si hay datos locales y datos en el servidor, hay que sincronizar, y si dos dispositivos modifican lo mismo sin conexión, hay conflicto. Estrategias: "gana la última escritura" (simple, pierde datos), registro de operaciones que se reproducen (*event log*), estructuras de datos que se fusionan sin conflicto (**CRDT**, como las de las bibliotecas Automerge y Yjs; [Figma usa una variante inspirada en ellas](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/) con el servidor como árbitro). No hay solución universal; cada dominio tiene la suya.
3. **El servidor inicia conversaciones.** Las notificaciones *push* invierten el sentido: el
   servidor avisa al dispositivo. Técnicamente pasan por un servicio de la plataforma (FCM de Google,
   APNs de Apple), así que hay un tercero en medio de la arquitectura.
4. **No se despliega cuando se quiere.** Una web se actualiza al instante para todos; una app pasa por la revisión de la tienda y no todos los usuarios actualizan a la vez: conviven versiones distintas. La API tiene que ser **compatible hacia atrás** y estar versionada.
5. **Recursos del dispositivo.** Batería, datos móviles, almacenamiento. Sincronizar todo cada
   segundo no es una opción.
6. **Cómputo local.** Modelos de IA en el dispositivo (reconocimiento de imagen, dictado, modelos de lenguaje pequeños) hacen que parte de la "inteligencia" viva en el cliente por
   privacidad y latencia (ver [UD2-04](../ud2-tecnologias-arquitectura/04-edge-fog-mist.md)).

**A qué se parece entonces:**

```mermaid
flowchart LR
  subgraph DEV["Dispositivo"]
    UI["Interfaz"] --> L["Lógica local"] --> LDB[("BD local<br>SQLite")]
    L --> SYNC["Motor de<br>sincronización"]
  end
  SYNC <-- "cuando hay red:<br>cambios en ambos sentidos" --> API["API"]
  API --> DB[("BD central")]
  PUSH["Servicio push<br>(FCM / APNs)"] -. "aviso" .-> L
  API -. "solicita aviso" .-> PUSH
```

Se parece más a una **aplicación de escritorio con sincronización** que a un cliente ligero: tiene su
propia capa de datos, su propia lógica, y el servidor es un punto de encuentro, no la única fuente de
verdad en cada instante. Es el modelo que los clientes de correo [usan desde los años 90](https://www.rfc-editor.org/rfc/rfc1733) (el cliente descarga, trabaja local, sincroniza) y el que propone el [*local-first*](https://www.inkandswitch.com/essay/local-first/).

**La analogía que un alumno de DAM ya conoce: Git.** Git es esta arquitectura. Cada
copia es completa y funciona sin red (*commit* local); la sincronización es explícita (*push*,
*pull*); los conflictos se detectan y se resuelven en el momento de fusionar (*merge*), no se evitan;
el servidor (GitHub) es un punto de encuentro, no el dueño de los datos. Quien entiende por qué Git
funciona así entiende por qué una app móvil que funciona sin red se parece a Git y no a un navegador.

Lo que Git no resuelve es la coordinación entre personas: quién hace qué, quién revisa y cuándo un cambio está listo. Esa capa — *issues*, *pull requests*, revisión — la añade la plataforma, y está en [11](11-trabajo-en-equipo-con-github.md).

**Consecuencia para el proyecto:** si la empresa elegida tiene un extremo móvil (repartidores,
operarios de planta con tableta, comerciales en ruta, clientes con app), la sección 5 del informe
tiene que decir qué datos viven en el dispositivo, cómo se sincronizan y qué pasa en conflicto. "Se
conecta a la API" no es una arquitectura.

## Para pensar

- Un hospital quiere digitalizar la historia clínica de punta a punta. ¿Cascada o ágil? ¿Para qué
  parte cada uno? ¿Qué pasa con la ley de Conway entre los servicios médicos que no se hablan?
- Una app de reparto: el repartidor marca "entregado" sin cobertura y, antes de que sincronice,
  el cliente cancela el pedido desde la web. ¿Qué gana? ¿Quién decide? ¿Es un problema técnico o de
  negocio?
- Si un agente de IA genera código mucho más rápido, ¿sigue teniendo sentido un sprint de dos semanas? ¿Qué parte del ciclo de vida se convierte en el cuello de botella?
- Buscar un fracaso reciente de implantación de software (ERP, sistema público, banca) y clasificar
  su causa: ¿ciclo de vida, organización, tecnología?
