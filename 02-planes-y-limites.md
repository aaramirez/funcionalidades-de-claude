---
titulo: "Planes, límites de uso y créditos"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 02 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Planes, límites de uso y créditos

*Óscar Lizarazo, analista de finanzas, lleva tres horas con Claude armando el análisis de cobros de noviembre cuando aparece un aviso: se está acercando a su límite. No es un error: Claude mide el uso, y el uso depende de qué modelo, qué esfuerzo y cuánto contexto. Este capítulo explica los planes (Free, Pro, Max, Ultra, Team, Enterprise, Educación y Gobierno), los límites de 5 horas y semanales, los créditos y qué se cobra aparte. Harás dos laboratorios: un simulador de consumo y un recomendador de plan.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html.

**Óscar Lizarazo** es analista de finanzas en la empresa de servicios ficticia. Esta semana prepara el cierre de cobros de noviembre: 150.000 clientes, una tarifa promedio de US$30, US$4,50 millones facturados. Lleva una conversación larguísima con Claude, con tres hojas de cálculo adjuntas, el modelo más potente y el **esfuerzo** (*effort*, cuánta atención le pone Claude a cada respuesta) en su nivel más alto, «Max» (que no es el plan Max: es un ajuste de la conversación). De pronto aparece un aviso de que se acerca al límite. Óscar se pregunta si hizo algo mal. No: pidió mucho, y Claude gasta según lo que se le pide. Hasta el 30 de noviembre la empresa estaba en un piloto con el plan **Team**, para 40 personas. El 1 de diciembre migró al plan **Enterprise**, con 800 asientos. Este capítulo explica qué cambió, con los planes y los límites de Claude, para que Óscar (y tú) sepan qué mirar.

**Actualizado al 21 de diciembre de 2026.** Lo que se dice aquí del producto se verificó en la documentación oficial el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Los precios son de Estados Unidos, en dólares, leídos el 16 de diciembre de 2026 en [`claude.com/pricing`](https://claude.com/pricing). Planes, cifras y nombres cambian; la página oficial vigente manda.

## Un plan de celular con minutos: por qué Claude mide el uso y no los mensajes

Un plan de celular no te cuenta cuántas llamadas hiciste, sino cuántos minutos hablaste. Una llamada de un minuto y una de una hora son «una llamada», pero no gastan lo mismo. Claude funciona igual: no mide **mensajes**, mide **uso** (*usage*). Un «hola» gasta casi nada y un análisis de tres hojas de cálculo con razonamiento profundo gasta mucho.

> **Imagínalo así.** El plan de celular. Los planes de Claude son planes de minutos, no de llamadas. Lo que consumes depende de cuánto hablas (la longitud y la complejidad de la conversación), con quién (el modelo que eliges), con cuánta atención (el nivel de esfuerzo) y de los servicios extra que usas (herramientas, conectores, archivos).

La ayuda oficial de límites lo dice con esas palabras: el uso depende de la **longitud y la complejidad de la conversación**, de las **funciones** que usas, del **modelo** que eliges y del **esfuerzo** que seleccionas; y las herramientas y los conectores gastan muchos **tokens** (*tokens*, los trozos de texto en que un modelo divide lo que lee y escribe; una palabra son más o menos uno o dos). Por eso este capítulo y el [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html) van de la mano: el modelo y el esfuerzo son las dos perillas que más mueven la factura.

Hay dos clases de límite, y conviene no mezclarlas:

- Los **límites de uso** (*usage limits*): cuánto puedes usar Claude en un periodo. Los planes de pago tienen un **límite de sesión de 5 horas** y **límites semanales**.
- Los **límites de longitud** (*length limits*): cuánto cabe en una sola conversación. Es la **ventana de contexto**, que el capítulo 3 explica.

*Diagrama: **Qué gasta uso.** Una balanza con dos platos. En el plato liviano: una pregunta corta, un modelo pequeño, esfuerzo bajo, sin archivos. En el pesado: una conversación larga, un modelo grande, esfuerzo máximo, tres archivos adjuntos y herramientas. Debajo, cuatro perillas que mueven la balanza: la longitud de la conversación, el modelo, el esfuerzo y las funciones que se usan.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html#02-diagrama-1))

## Los planes individuales: Free, Pro, Max (5 veces Pro) y Ultra (el antiguo Max 20x)

Los planes individuales son para una persona con una cuenta propia, bajo los términos de consumidor (el capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) explica qué cambia en privacidad).

- **Free** (gratis, US$0): chat en la web, el escritorio y el celular, búsqueda web, creación de archivos y ejecución de código, memoria, conectores, artefactos, Docs y Design. Desde el 17 de diciembre de 2026 se suman, en despliegue gradual, [Sheets](https://claude.com/changelog/claude-sheets-is-generally-available) (hojas de cálculo) y [Whiteboards](https://claude.com/changelog/claude-whiteboards-is-now-generally-available) (pizarras compartidas, que en Free no se pueden compartir por enlace ni invitación). Uso limitado cada 5 horas y por semana, solo los modelos Sonnet y Haiku (sin Opus ni Fable) y hasta 5 proyectos.
- **Pro**: US$20 al mes pagando mes a mes, o US$17 al mes pagando el año por adelantado (US$200). Más uso que Free, el modelo Opus, Claude Code (el agente para programar), Cowork (el que ejecuta tareas largas), proyectos, Research (la investigación profunda), Claude en Chrome, Microsoft 365 y tareas programadas, además de créditos de uso. Los modelos **Fable** (los más capaces) no vienen incluidos en el límite: se pagan con créditos.
- **Max**: US$100 al mes, solo mensual. Es **cinco veces el uso de Pro**, cada 5 horas y cada semana. Incluye Fable hasta el 50 % del límite semanal, US$100 al mes en créditos de la API (*Application Programming Interface*, la puerta por la que los programas usan Claude; se paga aparte, ver capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html)), acceso anticipado y prioridad.
- **Ultra**: US$200 al mes. Es el plan que antes se llamaba **Max 20x**. La ayuda oficial de Ultra lo describe como diez veces el uso semanal de Pro y **sin límite de 5 horas** en cuentas verificadas, con US$200 al mes en créditos de la API.

Una duda de nombres que conviene aclarar: si has leído «Max 20x» en artículos viejos, es el actual Ultra. Ojo con los números: «Max 20x» decía 20, la ayuda de Ultra dice 10 veces el uso semanal de Pro y la de Max dice 5 veces. La ayuda no explica por qué el múltiplo se expresa distinto, así que el curso usa el que dice la ayuda vigente de cada plan y te manda a su página oficial para confirmarlo. Y las cifras de «cuántas veces Pro» se dicen como múltiplos: Anthropic no publica cuántos mensajes ni cuántos tokens son un límite, solo cuántas veces el de Pro.

*Diagrama: **La escalera de los planes individuales.** Cuatro columnas de altura creciente: Free (US$0, Sonnet y Haiku), Pro (US$20 mensual o US$17 anual, Opus, Claude Code, Cowork; Fable con créditos), Max (US$100, cinco veces Pro, Fable hasta el 50 % del límite semanal) y Ultra (US$200, el antiguo Max 20x, sin límite de 5 horas en cuentas verificadas). Una flecha hacia arriba dice «más uso, mismo producto».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html#02-diagrama-2))

## Los planes de organización: Team, Enterprise, Educación y Gobierno

Cuando el trabajo es de un grupo, la cuenta la compra la organización, con términos comerciales, administración central y un administrador que decide qué se enciende. Hay cuatro familias:

**Team** (de 2 a 150 personas). Tiene dos clases de asiento que se pueden mezclar: **Standard** a US$20 por persona al mes con pago anual (US$25 mes a mes) y **Premium** a US$100 (US$125). Según la ayuda, el asiento Standard rinde 1,25 veces el de Pro por sesión y el Premium, 6,25 veces. Incluye Claude Code, Duet (el agente que se adelanta a tus tareas; capítulo [19](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html)), Design, Slides, Docs, Sheets, Whiteboards, Motion (animaciones), Data, Microsoft 365, Claude Tag (el Claude que vive en Slack; capítulo [16](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html)), búsqueda empresarial, inicio de sesión único (*SSO*, *Single Sign-On*) y facturación central. **No incluye** roles personalizados, aprovisionamiento automático (*SCIM*, *System for Cross-domain Identity Management*), registros de auditoría, API de cumplimiento, retención personalizada ni HIPAA (la ley estadounidense que protege los datos de salud). La página de precios habla además de «hasta US$500 al mes en créditos de la API agrupados»; el artículo del plan solo dice «créditos mensuales» sin cifra. Es una de las contradicciones entre fuentes: para Team, confía en la página de precios en vivo.

**Enterprise**. US$20 por persona al mes con contrato anual **más el uso a las tarifas de la API**: es un modelo por asiento más consumo. El autoservicio pide un mínimo de 20 asientos y, con ventas, 50 o más. Agrega límites de gasto, roles personalizados, SCIM, auditoría, la API de cumplimiento, retención personalizada, lista de direcciones IP (*Internet Protocol*, las direcciones de las computadoras en la red) permitidas, claves de cifrado propias, inferencia solo en Estados Unidos y HIPAA. No tiene límites de uso por asiento: tiene **límites de gasto** (más abajo).

**Claude para Educación**: plan institucional para estudiantes, docentes y personal, con modo de aprendizaje y créditos de la API; su precio no es público. Hay además un acceso gratuito para docentes verificados de escuelas de Estados Unidos.

**Claude para Gobierno**: una oferta con certificación FedRAMP High (*Federal Risk and Authorization Management Program*, el programa federal estadounidense que certifica la seguridad en la nube; «High» es su nivel más alto) basada en la app de escritorio, prepagada y sin mínimo de asientos; no incluye la web ni el móvil. Enterprise y la API no tienen FedRAMP.

### El caso de la empresa ficticia

El piloto de tres meses fue con **Team** para 40 personas: 35 asientos Standard y 5 Premium (para el grupo de desarrollo, que usa más). Con los precios de lista, pagando mes a mes, eran 35 × US$25 + 5 × US$125 = **US$1.500 al mes**. El 1 de diciembre de 2026 la empresa migró a **Enterprise** con **800 asientos**: 800 × US$20 = **US$16.000 al mes** en asientos, más el uso a tarifas de la API. Se contrató con ventas, porque pasa de 50 asientos. Con los asientos solos no alcanza para saber el costo: hay que poner un tope al uso, y de eso trata la siguiente sección.

## El límite de sesión de 5 horas, el límite semanal y el límite aparte de los modelos Fable

En los planes individuales y en Team, el uso se mide con dos relojes:

- **Sesión de 5 horas** (*session limit*). Empieza cuando mandas tu **primer mensaje** y se reinicia cinco horas después. Es como un tanque que se llena de nuevo cada 5 horas.
- **Límite semanal** (*weekly limit*). Cuenta todo el uso de la semana, con todos los modelos. El día y la hora de reinicio son fijos para tu cuenta.
- **Límite aparte de Fable**. En Max, Ultra y los asientos Premium, los modelos Fable tienen además su propio límite semanal: la ayuda dice que van incluidos hasta el 50 % del límite semanal. En Pro y en los asientos Standard, Fable se paga con créditos de uso.

Todo ese uso sale de la misma bolsa, entre productos: **claude.ai, la app de escritorio y Claude Code cuentan contra el mismo límite**. Si Adrián gasta la mañana en Claude Code, tiene menos en el chat esa tarde.

En **Enterprise** no hay reloj de 5 horas por asiento. Hay **límites de gasto** en dólares: de la organización, de cada grupo y de cada usuario, con alertas al 75 % y al 90 % y reinicio el día 1 de cada mes a las 00:00 UTC (*Coordinated Universal Time*, hora universal coordinada). Si una persona tiene un límite propio, prevalece sobre el del grupo. Irene, la administradora de la empresa ficticia, fijó límites por persona (valores ilustrativos de este curso):

| Grupo | Personas | Límite mensual por persona | Tope si todos lo gastaran |
|---|---|---|---|
| Atención | 95 | US$25 | US$2.375 |
| Técnicos | 130 | US$15 | US$1.950 |
| Finanzas (Óscar) | 12 | US$60 | US$720 |
| Desarrollo | 25 | US$200 | US$5.000 |
| Seguridad y TI | 8 | US$100 | US$800 |
| Resto del personal | 530 | US$20 | US$10.600 |
| **Total** | **800** |  | **US$21.445** |

Nadie gasta todo el límite, pero el total es la cifra que Irene le presenta a la directora de operaciones como el máximo posible, además de los US$16.000 de asientos.

*Diagrama: **Dos relojes y un tope.** A la izquierda, el reloj de la sesión de 5 horas, que arranca con el primer mensaje, y el reloj semanal, que reinicia el mismo día cada semana; los dos son de Pro, Max, Ultra y Team, y Ultra verificado no tiene el de 5 horas. En el centro, una caja de Fable con su límite aparte. A la derecha, el esquema de Enterprise: tope de la organización, tope de cada grupo, tope de cada persona, con alertas al 75 % y al 90 % y reinicio el día 1 a las 00:00 UTC.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html#02-diagrama-3))

Para sentir cómo los modelos y el esfuerzo mueven el consumo, usa el simulador. Es un modelo de juguete: calcula cuántos tokens usa una tarea y qué cuesta a la tarifa de la API (que es como cobra Enterprise), y reparte esa cifra contra una sesión «de ejemplo» de cada plan.

> **Laboratorio interactivo: Simulador de consumo**
>
> Elige el modelo, el esfuerzo, cuántos mensajes tiene la conversación y cuántos PDF adjuntas, y mira cuánto gasta la tarea. La lectura te dice los tokens, el costo a tarifa de API del 21-12-2026, cuánto de la sesión de 5 horas y de la semana consume en el plan que elijas, y cuántas tareas como esa le caben al mes a una persona del grupo de Enterprise que elijas. El tamaño de las sesiones y las semanas es una escala inventada del curso: Anthropic no publica cuánto es un límite, solo cuántas veces el de Pro.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html#02-lab-1

El resultado es una lección práctica: cambiar de Fable a Sonnet, o del esfuerzo «Max» (el más alto, que no es el plan) a «High» (alto), baja el gasto a una fracción, y adjuntar tres PDF largos al principio de una conversación de 30 mensajes lo multiplica, porque cada mensaje **vuelve a leer** todo lo anterior.

## Cuando se acaba: créditos de uso, paquetes y la página Settings > Usage

Cuando llegas a un límite de sesión o semanal hay tres caminos, según la ayuda oficial: **esperar al reinicio**, **cambiar de plan** (los límites del plan nuevo aplican de inmediato) o seguir con **créditos de uso** (*usage credits*), si los activaste. Para los límites de longitud de una conversación, empieza una conversación nueva o usa un proyecto (capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html)).

Los **créditos de uso** (también llamados uso extra) permiten seguir trabajando a las tarifas de la API una vez agotado el límite. Se compran en Pro, Max y Ultra y, por asiento, en Team y Enterprise por asiento (con su [propio artículo](https://support.claude.com/en/articles/12005970-manage-usage-credits-for-team-and-seat-based-enterprise-plans)); tienen un tope mensual, recarga automática y alertas. Para **Pro, Max y Ultra**, la ayuda oficial del 16 de diciembre agrega dos reglas: los créditos comprados desde el 7 de diciembre de 2026 vencen a los 12 meses y no son reembolsables. Para Team y Enterprise, mira las condiciones en su artículo. También existen **paquetes de uso** (*usage bundles*), que se compran por adelantado; tienen su propio artículo de ayuda.

Para ver cuánto llevas, abre **Settings > Usage** (Ajustes > Uso; también en `claude.ai/settings/usage`). Muestra el uso de la «Current session» (sesión actual), cuánto falta para que se reinicie y la fecha del próximo reinicio semanal.

### Práctica (en el navegador): Mira tu medidor de uso

Si tienes cuenta de Claude, gratuita o la de tu organización, abre **Settings > Usage**. Si no tienes cuenta, lee el artículo de ayuda [Cómo funcionan los límites de uso y de longitud](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work) y responde por escrito. Usa solo datos de ejemplo, nunca datos de tu empresa.

1. Anota qué muestra la página: sesión actual, reinicio y límite semanal (si los hay en tu plan).
2. Haz una pregunta corta y una larga («Compara tres planes de celular en una tabla de seis columnas con ejemplos»), y mira cuánto cambia el medidor.
3. Busca en la ayuda dónde dice qué cosas gastan más uso.
4. Escribe una línea: qué cambiarías para gastar menos en una tarea larga.

**Qué observar:** que el medidor se mueve poco con una pregunta corta y mucho con una larga con herramientas. Observa también que lo que ves depende de tu plan: una cuenta gratuita muestra menos detalle que una de pago.

## Qué comparten Claude, la app de escritorio y Claude Code, y qué se cobra aparte

Dentro del plan, todo comparte la misma bolsa: el chat de la web, la app de escritorio y Claude Code (capítulos [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) en adelante). Cowork y Duet también gastan del plan: Duet no tiene costo extra, pero el trabajo en segundo plano cuenta en los límites semanales. Lo que **no** va dentro del plan y se factura por separado:

- **La Claude API** (capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html)): se paga por token, con una cuenta de la consola. Los planes Max, Ultra y Team traen créditos de la API, pero los créditos mensuales de Team no sirven en Claude, Code ni Cowork.
- **Claude Tag** (capítulo [16](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html)): se cobra **por uso**, del saldo de la organización y con un límite de gasto; no hay un cobro por asiento adicional. En la empresa ficticia ese tope es de US$500 al mes.
- **Managed Agents** (capítulo [27](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html)): los tokens a tarifa del modelo, más US$0,08 por hora de sesión activa.

*Diagrama: **Una bolsa y tres facturas aparte.** A la izquierda, la bolsa del plan: claude.ai, la app de escritorio y Claude Code, más Cowork y Duet, todas descontando del mismo límite. A la derecha, tres cajas con su propia factura: la API (por token), Claude Tag en Slack (por uso, con límite de gasto de la organización) y Managed Agents (tokens más US$0,08 por hora de sesión). Una flecha punteada dice «los créditos de la API de Team no se gastan en Claude, Code ni Cowork».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html#02-diagrama-4))

## Comparación: tabla de planes con precios, funcionalidades y controles de administración

| Plan | Precio en EE. UU. (16-12-2026) | Uso | Modelos Fable | Administración |
|---|---|---|---|---|
| **Free** | US$0 | Limitado cada 5 horas y por semana; solo Sonnet y Haiku | No | Ninguna |
| **Pro** | US$20 al mes o US$17 al mes pagando el año | Más que Free, con créditos de uso opcionales | Con créditos de uso | Ninguna |
| **Max** | US$100 al mes | 5 veces Pro | Hasta el 50 % del límite semanal | Ninguna |
| **Ultra** | US$200 al mes (antes Max 20x) | Semanal de 10 veces Pro; sin límite de 5 horas en cuentas verificadas | Incluido, con límite semanal propio | Ninguna |
| **Team** | Standard US$20 al mes (anual) o US$25; Premium US$100 o US$125; 2 a 150 asientos | Standard 1,25 veces Pro; Premium 6,25 veces | Premium hasta el 50 %; Standard con créditos | SSO, facturación central; sin SCIM, auditoría ni HIPAA |
| **Enterprise** | US$20 por asiento al mes con contrato anual más el uso a tarifas de API | Límites de gasto en dólares por organización, grupo y persona | Según el uso a tarifa de API | SCIM, auditoría, API de cumplimiento, retención personalizada, claves propias, HIPAA |
| **Educación** | Institucional, no público | Según el contrato | Según el contrato | Según el contrato |
| **Gobierno** | Prepago, sin mínimo de asientos | App de escritorio, sin web ni móvil | Según la oferta | FedRAMP High, SSO, SCIM, auditoría |

Esta tabla resume la documentación oficial leída el 16 de diciembre de 2026. Para Team, la página de precios y el artículo del plan no coinciden en algunos detalles: revisa la [página oficial](https://claude.com/pricing) antes de decidir. El segundo laboratorio te deja comparar el plan que recomienda cada situación frente a los demás.

> **Laboratorio interactivo: ¿Qué plan me conviene?**
>
> Responde cinco preguntas (para quién es, cuántas personas son, si necesitas Fable, si usarás Claude Code o Cowork a diario y si necesitas auditoría o retención personalizada) y mira el plan recomendado. Debajo, una tabla compara los demás planes con tu caso y dice por qué sí o por qué no. Las reglas del laboratorio vienen del inventario del 16-12-2026 y se escribieron de antemano; ninguna llama a Claude.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html#02-lab-2

> **En la práctica.** En la empresa ficticia, Irene no eligió Enterprise por la lista de funciones, sino por tres necesidades concretas: los límites de gasto por grupo, el control de quién usa Cowork y Claude Code, y la retención de datos. El paso de Team a Enterprise tiene su propio procedimiento en la ayuda oficial (se llama «migrar tu organización de Team a Enterprise»); la empresa lo hizo el 1 de diciembre. Cuando Óscar vio el aviso de límite esa semana, Irene le explicó que el límite de Finanzas es de US$60 por persona al mes, y que con el modelo y el esfuerzo que él había elegido una sola conversación gastaba una parte grande. Cambió a Sonnet con esfuerzo alto para el trabajo repetido y reservó Opus para el cierre.

## Documentación oficial: precios y artículos de cada plan y de límites de uso

- [Precios de Claude](https://claude.com/pricing): los planes y sus precios, leídos el 16-12-2026.
- [Cómo funcionan los límites de uso y de longitud](https://support.claude.com/en/articles/11647753-how-do-usage-and-length-limits-work): las sesiones de 5 horas, los límites semanales y Settings > Usage.
- [Administrar los créditos de uso de los planes de pago](https://support.claude.com/en/articles/12429409-manage-usage-credits-for-paid-claude-plans): topes, recarga automática y vencimiento.
- [Comprar paquetes de uso](https://support.claude.com/en/articles/14246112-buy-usage-bundles): los paquetes por adelantado.
- [Qué es el plan Pro](https://support.claude.com/en/articles/8325606-what-is-the-pro-plan), [el plan Max](https://support.claude.com/en/articles/11049741-what-is-the-max-plan) y [el plan Ultra](https://support.claude.com/en/articles/17728952-what-is-the-ultra-plan): qué incluye cada uno.
- [Qué es el plan Team](https://support.claude.com/en/articles/9266767-what-is-the-team-plan) y [qué es el plan Enterprise](https://support.claude.com/en/articles/9797531-what-is-the-enterprise-plan).
- [Guía de consumo de Enterprise](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide): límites de gasto por organización, grupo y usuario.
- [Los modelos Fable en tu plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan): cómo se incluyen o se pagan con créditos.

La idea clave: **El límite se gasta según el modelo, el esfuerzo y el contexto: elegir bien rinde más que pagar más.**

### Pruébate

- **¿Por qué Claude mide el uso y no los mensajes?**
  Respuesta: Porque no todos los mensajes gastan lo mismo: depende de la longitud y la complejidad de la conversación, del modelo, del esfuerzo y de las funciones que se usen. Es como un plan de minutos, no de llamadas.
- **Óscar trabaja en Enterprise con un límite de US$60 al mes. ¿Cuál es la diferencia con un límite de 5 horas?**
  Respuesta: Enterprise limita el gasto en dólares por organización, grupo y persona, con alertas al 75 % y 90 % y reinicio el día 1 a las 00:00 UTC. Los límites de 5 horas y semanales son de los planes individuales y de Team.
- **¿Qué plan es el antiguo «Max 20x»?**
  Respuesta: Ultra, a US$200 al mes. Es el que, en cuentas verificadas, no tiene límite de 5 horas.
- **Claude Code y el chat, ¿gastan de la misma bolsa? ¿Y la API?**
  Respuesta: Claude, la app de escritorio y Claude Code comparten el límite del plan. La API se factura aparte, por token.
- **La empresa tiene 800 asientos de Enterprise. ¿Cuánto paga solo en asientos al mes y qué falta sumar?**
  Respuesta: 800 × US$20 = US$16.000 al mes, más el uso a tarifas de API, que tiene el tope de los límites de gasto.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si el límite de la empresa se reinicia a las 00:00 UTC y tu ciudad está en UTC−5 (como Bogotá), ¿a qué hora local de qué día se reinicia?
   Pista: busca «zona horaria UTC-5 conversión».
2. Cuando una persona se va de la empresa, ¿qué pasa con su cuenta de Claude si hay SCIM y qué pasa si no lo hay?
   Pista: busca «SCIM deprovisioning offboarding».
3. ¿Qué diferencia hay entre los niveles Low, Moderate y High de **FedRAMP** y qué tipo de datos permite manejar cada uno?
   Pista: busca «FedRAMP Low Moderate High».
4. Si Pro cuesta US$20 al mes o US$200 pagando el año, ¿cuánto ahorras por año y qué pierdes si cancelas a los tres meses?
   Pista: busca «suscripción anual reembolso cancelación».

### Para saber más

- [Mejores prácticas para los límites de uso (inglés)](https://support.claude.com/en/articles/9797557-usage-limit-best-practices) · referencia
- [Colección «Uso y límites» del centro de ayuda (inglés)](https://support.claude.com/en/collections/18031876-usage-and-limits) · referencia
- [Colección de planes Pro, Max y Ultra (inglés)](https://support.claude.com/en/collections/5953830-pro-max-and-ultra-plans) · referencia
- [Colección de planes Team y Enterprise (inglés)](https://support.claude.com/en/collections/9387370-team-and-enterprise-plans) · referencia
- [«IA en la empresa»: cómo decide una organización adoptar la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
