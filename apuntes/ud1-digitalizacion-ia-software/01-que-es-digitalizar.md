# Qué es digitalizar

## La idea en una frase

Digitalizar un proceso es rediseñarlo para que el dato se capture **una sola vez**, en el punto en
el que se produce, y **fluya sin intervención manual** hasta cada sitio donde se necesita. Ese
énfasis importa porque en los procesos no digitalizados el mismo dato suele reescribirse varias
veces: alguien lo apunta en papel, luego lo pasa a Excel, luego otro lo copia al ERP. Tener
ordenadores ayuda, pero no basta para decir que una empresa está digitalizada; convertir papel en
PDF tampoco. Lo que distingue un proceso digitalizado es que el dato *circula* y *se puede
consultar* sin que una persona lo vuelva a teclear ni haya que preguntarle a nadie.

## Tres términos en inglés, dos en español

En inglés se suelen distinguir tres términos, aunque cada fuente los define con matices distintos:

| Término (inglés) | Qué es | Ejemplo | Cambia el proceso |
|---|---|---|---|
| **Digitization** (digitización) | Convertir información analógica a formato digital | Escanear facturas, grabar un audio en MP3 | No — el proceso es el mismo, cambia el soporte |
| **Digitalization** (digitalización) | Usar tecnología digital para cambiar cómo se hace un proceso | La factura llega por API al ERP y se contabiliza sin que nadie la lea | Sí — el flujo de trabajo se rediseña |
| **Digital transformation** (transformación digital) | Cambiar el modelo de negocio o la organización gracias a lo digital | Un fabricante de motores [cobra por hora de vuelo](https://www.rolls-royce.com/media/our-stories/discover/2017/totalcare.aspx) en vez de vender el motor, con los datos de cada motor en servicio | Sí — cambia qué vende la empresa y cómo se organiza |

En castellano "digitalización" cubre las dos primeras, así que cuando alguien dice "hemos digitalizado el archivo" cabe preguntar cuál de las dos quiere decir.

## El caso: una empresa "con ordenadores" no está digitalizada

Una gestoría de veinte empleados. Cada uno tiene un PC. Los clientes mandan las facturas por correo
electrónico como PDF o foto. Un administrativo abre cada correo, lee la factura y teclea importe,
proveedor y fecha en una hoja de cálculo compartida en una carpeta de red. A fin de mes, otra persona
copia esos datos al programa de contabilidad. Si un cliente llama para preguntar si su IVA
trimestral ya está calculado, hay que localizar a la persona que lleva su expediente.

Todos los datos están en formato digital. Nada está digitalizado:

- El mismo dato (el importe de una factura) se teclea **tres veces**: en la factura original del
  proveedor, en la hoja de cálculo y en el programa de contabilidad. Cada tecleo es una oportunidad
  de error.
- El **estado** del proceso ("¿está calculado el IVA de este cliente?") no existe como dato: vive en
  la cabeza de una persona.
- El proceso es **idéntico** al de hace treinta años con papel. La carpeta física es ahora un
  directorio; la máquina de escribir es Excel.

La misma gestoría, digitalizada: el cliente sube la factura a un portal (o su programa de facturación
la envía por API); un sistema de **OCR** extrae los campos y los valida contra el NIF del proveedor; el
apunte contable se genera automáticamente y queda pendiente de revisión; un panel muestra en tiempo
real qué clientes tienen el trimestre cerrado. El dato entra una vez y fluye. La persona que antes
tecleaba ahora revisa excepciones.

**Test rápido para saber si un proceso está digitalizado.** Basta con responder a cinco preguntas:

1. ¿Algún dato se introduce a mano más de una vez?
2. ¿Hay un papel, un PDF o un correo electrónico que alguien tiene que *leer* para que el proceso
   avance?
3. ¿Se puede saber el estado del proceso ahora mismo sin preguntar a una persona?
4. ¿Si la persona que lo lleva está de baja, el proceso sigue?
5. ¿Los datos que genera se pueden analizar en conjunto (todos los clientes, todo el año) sin
   copiarlos a mano a otro sitio?

Cada "sí" en las preguntas 1-2 y cada "no" en las 3-5 señala un punto sin digitalizar, tenga los ordenadores que tenga.

## Niveles de madurez

No hay un modelo único de madurez digital; esta escalera es una simplificación:

```mermaid
flowchart LR
  P1["1. Papel y<br>procesos manuales"] --> P2["2. Ofimática aislada<br>(Excel, Word, correo)"]
  P2 --> P3["3. Sistemas departamentales<br>(islas: contabilidad, nóminas, almacén)"]
  P3 --> P4["4. Integración<br>(ERP, APIs, dato único)"]
  P4 --> P5["5. Dato como activo<br>(analítica, IA, decisiones basadas en datos)"]
  P5 --> P6["6. Modelo de negocio digital<br>(producto/servicio nuevo)"]
```

Lo importante de la escalera no son los nombres de los peldaños sino dos observaciones:

- **El salto difícil es del 3 al 4**, porque exige acordar definiciones comunes: qué es exactamente un cliente, un pedido o un producto, y quién manda sobre cada dato.
- **Los peldaños 5 y 6 son donde entra la IA basada en datos propios**: un modelo de predicción de demanda necesita el histórico de ventas limpio, único y accesible.

## Las revoluciones industriales y el término "Industria 4.0"

| Revolución | Época | Tecnología habilitadora | Qué cambió |
|---|---|---|---|
| 1ª | finales s. XVIII | Máquina de vapor, mecanización | Producción mecánica |
| 2ª | finales s. XIX | Electricidad, cadena de montaje | Producción en masa |
| 3ª | años 70 del s. XX | Electrónica, PLC, informática | Automatización programable |
| 4ª | s. XXI | Sistemas ciberfísicos, IoT, nube, datos, IA | Producción conectada y basada en datos |

"Industria 4.0" (*Industrie 4.0*) es un término que [se presentó en la feria de Hannover de 2011](https://en.acatech.de/allgemein/the-fourth-industrial-revolution-and-the-term-industry-5-0-a-critique-by-the-research-council-industrie-4-0-and-the-plattform-industrie-4-0/) como proyecto de la estrategia de alta tecnología del gobierno alemán: es una estrategia industrial, no un estándar técnico. En España el programa equivalente se llamó [*Industria Conectada 4.0*](https://www.lamoncloa.gob.es/serviciosdeprensa/notasprensa/Documents/230715-Iconectada.pdf) (ver [UD2-01](../ud2-tecnologias-arquitectura/01-tecnologias-habilitadoras.md)). La Comisión Europea [introdujo en 2021 "Industria 5.0"](https://research-and-innovation.ec.europa.eu/research-area/industry/industry-future_en) (centrada en la persona, sostenible, resiliente), que presenta como construida sobre la 4.0.

## Repercusión por sector

| Sector | Qué se ha digitalizado | Consecuencia visible |
|---|---|---|
| Banca | Operativa completa por app; scoring automático de crédito | Neobancos sin sucursales |
| Comercio | Inventario en tiempo real, omnicanalidad (tienda + web + app con el mismo stock) | Comercio electrónico |
| Industria | Sensorización de máquinas, mantenimiento predictivo, trazabilidad | Menos paradas no planificadas; fabricantes que venden horas de uso |
| Agricultura | Sensores de humedad, drones, riego automatizado | Agricultura de precisión: menos agua y fertilizante |
| Sanidad | Historia clínica electrónica, receta electrónica, imagen digital | El dato del paciente sigue al paciente entre centros |
| Logística | Trazabilidad del envío, optimización de rutas | El cliente ve el camión en el mapa |
| Administración pública | Sede electrónica, certificado digital, cita previa | Trámites sin ventanilla |
| **Software** | CI/CD, nube, control de versiones, IA asistida | (Ver siguiente apartado) |

## El propio sector del software también se digitaliza

Puede parecer que el sector del software está digitalizado por definición. No: su **proceso de
producción** ha pasado por la misma escalera que cualquier otro.

- Sin esas prácticas, el código se copiaba a un servidor por FTP a mano y las pruebas las hacía una persona siguiendo un documento Word. Es el peldaño 2: herramientas digitales, proceso manual.
- El control de versiones (**Git**) es la digitalización del *dato* del sector: el código y su historia se capturan una vez y fluyen (clonar, ramas, revisión). Las *issues* y las *pull requests* digitalizan la coordinación del equipo: quién hace qué y en qué estado está se consulta sin preguntar a nadie ([11](11-trabajo-en-equipo-con-github.md)). La integración continua digitaliza las pruebas; el despliegue continuo digitaliza la entrega; la infraestructura como código digitaliza el servidor mismo.
- La IA generativa (UD1, [09](09-ia-para-el-desarrollo-de-software.md)) es el peldaño 5 aplicado al propio sector: el código, los tickets, la documentación y los logs son datos con los que se entrena y a los que se aplica un modelo.

Esta lectura importa para el proyecto: cuando un alumno propone digitalizar una empresa, está
proponiendo *también* un proceso para desarrollar y operar ese software, y ese proceso tiene su propio
nivel de madurez (ver ciclos de vida en [05](05-ciclos-de-vida-conway-y-el-caso-movil.md)).

## Casos límite y material de debate

**Digitalizar no es rediseñar.** Con firma electrónica, un gasto que necesita cuatro firmas sucesivas ya no espera a que el papel viaje entre despachos, pero sigue esperando a cuatro personas. Si esas firmas son un control necesario, no se quitan; lo que se rediseña es cómo se cumple: firmas en paralelo, menos firmas para importes pequeños o comprobaciones automáticas donde hoy firma alguien. Es la idea de la [reingeniería de procesos](https://hbr.org/1990/07/reengineering-work-dont-automate-obliterate): usar la tecnología para rediseñar el proceso, no para automatizar el que ya existe.

**A veces el papel gana.** Las listas de comprobación quirúrgicas, las comandas de una cocina en hora
punta o el cuaderno de un operario con guantes en una planta a -20 °C son procesos en los que la
interfaz de papel puede ser más rápida, más robusta y más barata que una pantalla. Digitalizar no es un
valor en sí mismo: es una decisión de coste/beneficio, y la respuesta puede ser "no" o "todavía no".

**Digital no es lo mismo que *online*.** Un sistema de control de una depuradora puede estar
totalmente digitalizado y no tener conexión a Internet por decisión de seguridad. Confundir
"digitalizar" con "poner en la nube" es un error de categoría (ver
[UD2-05](../ud2-tecnologias-arquitectura/05-donde-vive-la-logica.md)).

**Coste y dependencia.** Una empresa que digitaliza sobre un proveedor único (un ERP concreto, una
nube concreta) gana eficiencia y pierde autonomía. Las decisiones de digitalización son también
decisiones de a quién se le da poder sobre el negocio. Se retoma con el *lock-in* en
[UD2-03](../ud2-tecnologias-arquitectura/03-niveles-y-funciones-de-la-nube.md).

**Digitalización sin dato.** Un kiosco de autopedido en un restaurante de comida rápida es digitalización de la interfaz con el cliente; si el pedido se imprime en cocina y nadie lo almacena, el restaurante no ha ganado ningún dato con el que mejorar. La versión completa registra qué se pide, a qué hora, cuánto tarda y qué se devuelve — y esa es la diferencia entre el peldaño 3 (un sistema aislado) y el 5 (el dato como activo).
