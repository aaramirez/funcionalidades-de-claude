---
titulo: "Búsqueda web, Research y búsqueda en tus fuentes"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 05 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Búsqueda web, Research y búsqueda en tus fuentes

*Celia Bastidas, supervisora del centro de atención, tiene que decidir cómo compensar a los clientes cuando un técnico no llega a una visita. Puede preguntarle a Claude lo que ya sabe, pedirle que busque un dato en la web o encargarle un informe con varias fuentes. Este capítulo explica las tres formas, cuándo conviene cada una, cómo se busca dentro de las fuentes de la organización y, sobre todo, cómo se comprueba una cita antes de usarla. Harás dos laboratorios: uno para elegir la forma de buscar y otro para cazar citas mal resumidas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html.

**Celia Bastidas** supervisa el centro de atención de la empresa de servicios ficticia: 90 agentes y unos 40.000 contactos al mes. Esta semana llegó el reclamo R2: un cliente esperó toda la mañana del 9 de diciembre y el técnico nunca apareció. Celia quiere proponer una regla clara de compensación para estos casos y se pregunta qué hacen otras empresas de servicios por suscripción. Tiene delante a Claude, el asistente de inteligencia artificial (*artificial intelligence*, IA) de Anthropic, y tres maneras de pedirle ayuda: que responda con lo que sabe, que busque en la web o que arme un informe con varias fuentes. Elegir bien ahorra tiempo y uso del plan, y revisar lo que vuelve evita llevar a una reunión una cifra mal copiada.

**Actualizado al 21 de diciembre de 2026.** Una advertencia, una sola vez en este capítulo. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana: la documentación vigente manda sobre este texto, y el [registro de cambios](https://claude.com/changelog) dice qué se movió. Lo que no lleva enlace es explicación de este curso. La empresa y las personas del ejemplo son ficticias y los datos, sintéticos.

## Preguntarle a un compañero, ir a la biblioteca o encargar un informe: tres formas de buscar

Imagina que Celia necesita saber algo y tiene tres opciones. Puede **preguntarle a un compañero** con experiencia: responde en el momento, con lo que sabe y razonando, pero no sale a mirar nada. Puede **ir a la biblioteca**: busca un dato concreto en una o dos fuentes y vuelve con la referencia. O puede **encargar un informe** a alguien que pasará unos minutos reuniendo fuentes, comparándolas y entregando un documento con la bibliografía. Las tres sirven, y ninguna es mejor que las otras: cada una resuelve un tipo de pregunta.

> **Imagínalo así.** El compañero, la biblioteca y el informe. Pensar con Claude es preguntarle a un compañero: razona con lo que ya sabe. La búsqueda web es ir a la biblioteca por un dato y volver con la cita. Research es encargar un informe: alguien se encierra un rato, consulta muchas fuentes y te entrega un documento con referencias.

En Claude, las tres corresponden a funciones con nombre propio. El **pensamiento extendido** (*extended thinking*) hace que Claude razone más antes de responder, sin salir a buscar. La **búsqueda web** (*web search*) le da una herramienta para consultar la web y responder con **citas** (*citations*, los enlaces a las fuentes). **Research** (*deep research*, investigación profunda) encadena muchas búsquedas, en la web y en tus aplicaciones conectadas, y entrega un informe largo. La guía oficial de Anthropic sobre cuándo usar cada una fija el orden de magnitud: la búsqueda web resuelve preguntas de «una o dos llamadas a herramientas»; Research, las que piden «cinco o más llamadas a herramientas en 1 a 3 minutos» (fuente: [cuándo usar búsqueda web, pensamiento extendido y Research](https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research)). Una **llamada a una herramienta** (*tool call*) es cada vez que Claude consulta algo fuera de sí mismo, por ejemplo una búsqueda o la apertura de una página.

*Diagrama: **Tres formas de buscar.** Tres columnas. Preguntarle a un compañero es pensar con lo que Claude ya sabe, sin buscar. Ir a la biblioteca es la búsqueda web: una o dos consultas y una respuesta con citas. Encargar un informe es Research: cinco o más consultas en 1 a 3 minutos, en la web y en tus conectores, con un informe citado que además gasta el límite más rápido.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-diagrama-1))

Hay un cuarto hábito que no es una función: **decir con precisión qué buscar**. Claude busca mejor cuando sabes qué quieres. «Busca en la web» no es lo mismo que «busca prácticas de compensación por visitas técnicas no realizadas en empresas de servicios por suscripción, publicadas en el último año».

El primer laboratorio es la decisión que Celia toma varias veces por semana. Lee las doce preguntas, elige una de las tres formas y compara con la recomendación y con lo que cuesta cada forma en consultas, tiempo y uso.

> **Laboratorio interactivo: ¿Busco, pienso o investigo?**
>
> Doce preguntas del trabajo de la empresa ficticia y tres botones: buscar en la web, pensar sin buscar o investigar con Research. Después de elegir, ves la recomendación según la guía oficial, el porqué y una tabla con las consultas, el tiempo y el uso relativo de cada forma. Puedes saltar entre preguntas con los números y empezar de nuevo. Cuatro preguntas piden cada forma.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-lab-1

Fíjate en que, en el laboratorio, elegir siempre Research parece seguro y no lo es: tarda minutos, gasta el límite más rápido (lo explica el capítulo [2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html)) y para una pregunta puntual devuelve un informe que nadie pidió.

## La búsqueda web: respuestas con citas, páginas que Claude abre y quién puede desactivarla

Cuando una pregunta se beneficia de información actual, Claude invoca una herramienta de búsqueda y apoya su respuesta en contenido de la web. Mientras busca ves un indicador, y la respuesta sintetiza varias fuentes. Según la ayuda oficial, cada respuesta con búsqueda trae citas, con enlaces directos a las fuentes y, cuando corresponde, las frases relevantes, para que puedas comprobar lo que afirma (fuente: [activar y usar la búsqueda web](https://support.claude.com/en/articles/10684626-enable-and-use-web-search)).

Con la búsqueda web activada, Claude también puede **abrir una página** concreta si le das la dirección (en inglés, *web fetch*): lee su contenido completo en lugar de solo los resultados de un buscador. Conviene saberlo porque un artículo largo ocupa mucho espacio en la conversación: en el plan gratuito, la ayuda advierte que abrir un artículo largo consume buena parte de la **ventana de contexto** (*context window*, la cantidad de texto que Claude puede tener presente a la vez; el capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html) la explica) y del límite de uso.

¿Cómo se enciende? Depende de la experiencia. En la versión clásica del chat hay una opción «Web search» (búsqueda web) en el menú «+», abajo a la izquierda. En la **experiencia unificada** de Claude, donde el chat y Cowork son una sola conversación (el capítulo [1](https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html) la presenta), ya no hay interruptor: Claude busca cuando le conviene. Para forzarla basta decirlo: «busca en la web…». La ayuda recomienda además pedir varias fuentes para tener un cuadro más completo y verificar lo importante en fuentes de autoridad.

Dos detalles de privacidad que la ayuda menciona: las imágenes de los resultados vienen de Bing y se rigen por la política de privacidad de Microsoft, y Claude puede deducir tu **ubicación aproximada** a partir de tu dirección IP (*Internet Protocol*, el número que identifica tu conexión) para dar resultados locales.

¿Quién puede apagarla? En Team y Enterprise, la búsqueda web se habilita para toda la organización en «Organization settings > Capabilities» (Configuración de la organización > Capacidades), por una persona con rol de Owner (propietario) o Primary Owner (propietario principal: hay uno solo por organización), y después los miembros la usan en cada chat. En la empresa ficticia, **Irene Castaño**, de seguridad y gobierno, decidió que la búsqueda web esté activada para todo el personal. El capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) muestra esa consola.

### Práctica (en el navegador): Una búsqueda con citas, y cada cita abierta

Necesitas una cuenta gratuita de Claude (plan Free) o la de tu organización. Usa solo datos públicos: nada de tu empresa.

1. Escribe: «Busca en la web qué cambió en Claude esta semana y dame tres novedades, cada una con su fuente».
2. Abre cada enlace de las citas en una pestaña nueva.
3. En otra pestaña, abre el [registro de cambios](https://claude.com/changelog) y busca las mismas novedades.
4. Anota la fecha de cada fuente y si lo que dijo Claude coincide con el texto.

**Qué observar:** cuántas de las tres novedades aparecen tal cual en el registro de cambios y cuántas Claude las tomó de un tercero. Observa también si alguna cita no abre o no dice lo que la respuesta le atribuye: es el tema de la sección de verificación.

## Research (`/deep-research`): búsquedas encadenadas en la web y en tus conectores, con un informe citado

Research no es una búsqueda más larga: es otro modo de trabajar. Según la ayuda oficial, investiga una pregunta en profundidad: hace varias búsquedas que se apoyan unas en otras, decide su siguiente paso según lo que encuentra, explora ángulos distintos y recorre las preguntas abiertas de forma sistemática (fuente: [usar Research en Claude](https://support.claude.com/en/articles/11088861-use-research-on-claude)). El resultado es un informe más largo, con citas.

*Diagrama: **El recorrido de Research.** Celia escribe el encargo. Claude arma un plan y entra en un ciclo: busca en la web o en los conectores, lee, decide la siguiente búsqueda y repite cinco veces o más. Después sintetiza lo encontrado y entrega un informe con citas. Research usa Opus 5.5 con respaldo en Opus 4.8; en el móvil solo busca en la web.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-diagrama-2))

**Cómo se pide.** En el Claude unificado se invoca con el comando `/deep-research` o desde el menú «+» > «Research». Si Claude no investiga, la ayuda sugiere insistir con una frase como «usa la herramienta de Research para…». En la versión clásica, Research exige tener la búsqueda web encendida.

**Qué consulta.** La web y las herramientas conectadas, incluidos los conectores de Google Workspace (Gmail, Google Calendar y Google Docs) y otros que estén habilitados para ese chat. Según la ayuda, usa las herramientas de los conectores sin pedir aprobación cada vez, y no puede usar las de servidores **MCP** (*Model Context Protocol*, protocolo de contexto de modelos) locales configurados en Claude Desktop. Los **conectores** (*connectors*) y el MCP son el tema del capítulo [13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html). En la app móvil, Research busca solo en la web y se salta los conectores sin avisar: si quieres incluirlos, empieza el encargo en la web o en el escritorio.

**Dónde está y qué modelo usa.** Research está disponible en los planes de pago (Pro, Max, Ultra, Team y Enterprise), en la web, en el escritorio y en el móvil. Corre sobre Claude Opus 5.5, con respaldo en Opus 4.8, sin importar qué modelo elegiste para la conversación. Aunque Opus 5.6 salió el 21 de diciembre de 2026, la [ayuda de Research](https://support.claude.com/en/articles/11088861-use-research-on-claude) sigue indicando Opus 5.5. En Team y Enterprise, si un administrador apagó ambos modelos Opus para tu rol, Research falla. Está catalogado como funcionalidad estable (*generally available*, GA). Consume el mismo límite de uso que una conversación normal, pero más rápido, porque recupera muchas fuentes y escribe una respuesta extensa. La ayuda no publica cuánto tarda; la guía de cuándo usar cada función habla de 1 a 3 minutos. En la empresa ficticia, Research está activado para los supervisores de Atención, Finanzas, Desarrollo y Seguridad y TI (tecnologías de la información); Celia lo tiene porque es supervisora.

Un buen encargo de Research es como un buen encargo a una persona: dice la pregunta, los criterios y el formato.

### Prompt para la IA: Encargo de Research: compensación por visita no realizada

```
Investiga qué prácticas siguen las empresas de servicios por suscripción cuando no cumplen una visita técnica programada: aviso previo, compensación y reprogramación. Usa fuentes públicas y recientes. Compáralas en una tabla con el enlace de cada una y separa lo que está comprobado de lo que es opinión. Revisa además la política de visitas en la carpeta compartida de Atención y dime en qué se diferencia de lo que encontraste. Termina con una lista de lo que no pudiste confirmar.
```

Fíjate en la última línea del pedido: pedirle a Claude **lo que no pudo confirmar** es una forma barata de que el informe muestre sus propias dudas. Y en la penúltima: mezclar la web con una carpeta de la empresa solo funciona si ese conector está conectado y Celia tiene acceso a esa carpeta.

### Práctica (en el navegador): Lee cómo se invoca Research y qué límites tiene

No necesitas cuenta. Abre la ayuda oficial [Usar Research en Claude](https://support.claude.com/en/articles/11088861-use-research-on-claude) y, en otra pestaña, la guía [Cuándo usar búsqueda web, pensamiento extendido y Research](https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research).

1. Anota en qué planes está Research y en qué superficies (web, escritorio, móvil).
2. Anota qué modelo usa y qué pasa en el móvil con los conectores.
3. En la guía, anota cuántas llamadas a herramientas y cuánto tiempo da para Research y para la búsqueda web.
4. Escribe una pregunta de tu trabajo que justifique Research y otra que no, y di por qué.

**Qué observar:** que la ayuda de Research no promete un tiempo, pero la guía sí da una escala (1 a 3 minutos), y que las limitaciones del móvil cambian lo que obtienes. Observa también la fecha de cada página: es la que manda sobre este capítulo.

## La búsqueda empresarial (*enterprise search*) en las fuentes conectadas de la organización

La web pública no contiene lo que más le interesa a Celia: cómo decidió el equipo el mes pasado, qué dice el manual de la empresa o qué prometió un proveedor por correo. Para eso existe la **búsqueda empresarial** (*enterprise search*). Es un proyecto ya armado, llamado «Ask {nombre de la organización}» (algo así como «Pregunta a la organización»), que aparece en la barra lateral de Claude y busca en las herramientas de trabajo conectadas (fuente: [usar la búsqueda empresarial](https://support.claude.com/en/articles/12489464-use-enterprise-search)).

Conviene precisar tres cosas.

- **Dónde está.** Es una función de Team y Enterprise. Funciona en la app de escritorio y no está en las apps de iOS ni Android. Viene activada por defecto en la configuración de administración, y un Owner puede apagarla en «Organization settings > Capabilities» (Configuración de la organización > Capacidades).
- **Qué hace falta.** Un Owner debe terminar la configuración inicial antes de que los demás la usen. Allí conecta las herramientas: los conectores de **documentos** y de **chat** son obligatorios y el de **correo** es recomendado. Cada persona se autentica después con su cuenta en cada servicio que quiera buscar; con más conectores, los resultados son más completos.
- **Qué devuelve.** Claude busca en las fuentes conectadas y entrega una respuesta sintetizada, con citas. Las fuentes pueden ser Slack, Microsoft 365 (incluido SharePoint), Gmail o Google Drive, y conectores personalizados si la organización lo permite.

*Diagrama: **La búsqueda empresarial.** Celia abre el proyecto «Ask {nombre de la organización}». Claude consulta con los permisos de Celia las fuentes conectadas: documentos (obligatorio), chat (obligatorio) y correo (recomendado), y responde con citas. Debajo, dos reglas: cada persona entra con su propia cuenta y no se copia nada; Claude consulta en el momento.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-diagrama-3))

Esa consulta recorre un camino corto, que el siguiente diagrama muestra paso a paso y que es parecido al de Research, pero sin ciclo: una sola ronda de consultas con los permisos de quien pregunta.

*Diagrama: **El recorrido de una pregunta a «Ask».** Léelo de arriba abajo, con una línea de vida por participante: Celia, Claude en el proyecto «Ask» y las fuentes conectadas. Paso 1: Celia pregunta nombrando fuentes y fechas. Paso 2: Claude consulta cada fuente con los permisos de Celia. Paso 3: las fuentes devuelven solo lo que ella ya puede ver. Paso 4: Claude compara y señala contradicciones. Paso 5: responde con citas. Paso 6: Celia abre cada cita y comprueba. A la derecha, las cuatro fases.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-diagrama-6))

La regla de seguridad más importante: **los resultados reflejan solo lo que tú ya puedes ver en los sistemas originales**. Según la ayuda, la búsqueda empresarial no indexa los datos conectados para responder; las respuestas se arman con llamadas por MCP en el momento y cada persona usa sus propias credenciales. La excepción son los conectores personalizados que usan una credencial compartida: ahí, quienes los usan ven todo lo que esa credencial puede ver. Las consultas cuentan en el límite del plan, las conversaciones son privadas salvo que las compartas y, en Enterprise, se aplican las políticas de retención de datos de la organización.

En la empresa ficticia, Irene activó los conectores aprobados de Microsoft 365 y de Slack para todos. Celia le pide a «Ask» algo que ninguna búsqueda web contesta:

### Prompt para la IA: Pregunta a la búsqueda empresarial

```
En las carpetas compartidas de Atención y en el canal de supervisoras de Slack, ¿qué se decidió este año sobre compensar una visita técnica que no se realizó? Dame la fecha de cada decisión y el enlace de cada fuente. Si hay decisiones que se contradicen, dilo.
```

Para mejorar los resultados, la ayuda recomienda nombrar las fuentes, poner rangos de fechas, combinar fuentes y dividir las consultas complejas en pasos, como se hace en el pedido de arriba.

## Cómo verificar una cita y por qué una fuente citada puede estar mal resumida

Tener una cita no es lo mismo que tener razón. Una respuesta con enlaces **parece** más confiable, y esa apariencia es el riesgo. Una afirmación puede fallar de tres maneras aunque la fuente exista:

1. **El resumen cambió una cifra**, un plazo o un nombre. La fuente dice 40 % y el informe, 70 %.
2. **Cambió el alcance.** La fuente dice «se recomienda» y el informe, «es obligatorio»; la fuente habla de «algunas empresas» y el informe, de «todas».
3. **La fuente no es de primera mano o ya no está vigente.** Es el comentario de alguien sobre un estudio, una versión vieja de una política o una página que cambió.

Un modelo de lenguaje puede resumir mal por la misma razón por la que a veces inventa datos: produce el texto que parece más probable, no copia la fuente. El curso [«IA generativa»](https://aaramirez.github.io/ia-generativa/) explica ese funcionamiento y las **alucinaciones** (*hallucinations*, respuestas que suenan seguras pero son falsas). Las citas ayudan precisamente porque te dan con qué contrastar, pero la comparación la haces tú. La ayuda de búsqueda web lo dice sin rodeos: verifica la información importante con fuentes de autoridad.

*Diagrama: **Tres pasos para verificar una cita.** Una afirmación del informe lleva un número de cita. Paso 1: ¿existe la fuente? Paso 2: ¿dice lo mismo, con el mismo número y el mismo alcance? Paso 3: ¿es de primera mano y está vigente? Si la fuente dice otra cosa, se corrige el informe; si lo confirma, se usa la cifra y se anota la fecha en que se leyó.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-diagrama-4))

La rutina para cada afirmación que vaya a decidir algo es corta: abrir el enlace, buscar la frase, comparar la cifra y el alcance, anotar la fecha. Las afirmaciones que no importan (un dato de contexto) pueden recibir una revisión más ligera; las que justifican un gasto, una compensación o una política, no.

> **Laboratorio interactivo: Revisor de citas**
>
> Un informe de Claude sobre cómo compensar una visita técnica no realizada trae cinco citas. Abre cada una para ver la fuente simulada, compara con lo que afirma el informe y marca si está bien o mal resumida. Dos de las cinco están mal. Al pulsar «Revisar mi respuesta» ves cuántas encontraste, si diste falsas alarmas y qué cambió en cada una.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-lab-2

Observa lo que enseña el laboratorio: las cinco fuentes existían, y nadie las habría descubierto con solo mirar la lista de enlaces. El error estaba **entre** la fuente y la frase del informe. Por eso, en los informes de Research, una buena costumbre es pedirle a Claude que cite la frase exacta de la fuente al lado de cada cifra: así la comparación toma segundos.

> **En la práctica.** Celia adopta una regla de equipo: ningún número que viene de un informe de Claude entra a un documento de la empresa sin haber abierto su fuente y anotado la fecha. Las agentes ven la regla en una línea de las instrucciones de su proyecto («Atención: reclamos», capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html)): «Cada cifra lleva su enlace y su fecha de lectura». Es un hábito del curso, no una función de Claude.

## Comparación: búsqueda web, pensamiento extendido y Research, según la guía oficial de cuándo usar cada uno

La guía oficial reparte las tres funciones así (fuente: [cuándo usar cada una](https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research)). Las filas «Costo en uso» y «Ejemplo de Celia» son explicación de este curso.

|  | Búsqueda web | Pensamiento extendido | Research |
|---|---|---|---|
| Sirve para | Preguntas de hecho que toman una o dos llamadas a herramientas | Razonamiento complejo que no necesita información reciente | Reunir información de forma exhaustiva: cinco o más llamadas en 1 a 3 minutos |
| Qué entrega | Respuesta con citas | Respuesta pensada con más cuidado, sin salir a buscar | Informe largo que sintetiza varias fuentes, con citas |
| Ejemplos oficiales | El clima, una empresa concreta, titulares recientes | Optimizar un algoritmo, analizar un dilema ético | Comparar competidores, actualizar un documento interno con información de la web, priorizar pendientes según calendario y correo |
| Qué consulta | La web | Nada fuera de la conversación | La web y tus conectores |
| Planes | Todos (en Team y Enterprise lo habilita el administrador) | Según el modelo | Pro, Max, Ultra, Team y Enterprise |
| Costo en uso (curso) | Bajo | Bajo a medio, sube con el esfuerzo | Alto: gasta el límite más rápido |
| Ejemplo de Celia | El precio vigente de un plan | Redactar la respuesta del reclamo R3 con la política pegada | Las prácticas del mercado para el reclamo R2 |

También se pueden combinar: la guía dice que el pensamiento extendido ayuda a Claude a planear su enfoque y que Research hace la recolección amplia. Y hay una cuarta vía que no entra en la tabla pero conviene recordar: la búsqueda empresarial, para lo que está en tus propias herramientas.

*Diagrama: **Árbol de decisión.** Primera pregunta: ¿necesito datos recientes o de fuera de esta conversación? Si no, se piensa con lo que Claude sabe. Si sí: ¿bastan una o dos consultas y sé qué buscar? Entonces búsqueda web. Si no, porque hay que comparar varias fuentes o mirar los conectores, Research. A un lado, ejemplos de Celia; abajo, la nota de que se pueden combinar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html#05-diagrama-5))

## Documentación oficial: búsqueda web, Research y búsqueda empresarial

- [Activar y usar la búsqueda web](https://support.claude.com/en/articles/10684626-enable-and-use-web-search): cómo funciona, citas, apertura de páginas, privacidad y control del administrador.
- [Usar Research en Claude](https://support.claude.com/en/articles/11088861-use-research-on-claude): cómo se inicia, qué consulta, modelos, planes y límites en el móvil.
- [Cuándo usar búsqueda web, pensamiento extendido y Research](https://support.claude.com/en/articles/11095361-when-should-i-use-web-search-extended-thinking-and-research): la guía oficial de elección, con ejemplos y escala de tiempo.
- [Usar la búsqueda empresarial](https://support.claude.com/en/articles/12489464-use-enterprise-search): el proyecto «Ask {organización}», sus conectores y sus permisos.

La idea clave: **Se pide una investigación cuando la respuesta necesita varias fuentes, y se revisa cada cita antes de usarla.**

### Pruébate

- **Celia quiere saber el precio vigente de un plan de Claude. ¿Qué forma de buscar le corresponde y por qué?**
  Respuesta: La búsqueda web: es un dato actual y puntual, de una o dos consultas, y la respuesta trae su cita. Research tardaría minutos y gastaría más uso para devolver un informe que nadie pidió; y el precio de verdad lo confirma la página oficial de precios.
- **¿Qué diferencia hay entre pedirle a Claude que busque y pedirle que piense con más esfuerzo?**
  Respuesta: Buscar trae información de fuera de la conversación, con citas; pensar con más esfuerzo hace razonar mejor lo que ya está en la conversación o en lo que Claude sabe, sin salir a buscar. Para un problema de razonamiento con datos propios, rinde más pensar.
- **¿Qué consulta Research y qué no puede usar?**
  Respuesta: La web y los conectores habilitados para el chat (como Gmail, Calendar y Docs); no puede usar las herramientas de servidores MCP locales de Claude Desktop, y en el móvil busca solo en la web.
- **¿Por qué la búsqueda empresarial no le muestra a Celia un documento al que ella no tiene acceso?**
  Respuesta: Porque cada persona usa sus propias credenciales en cada sistema, y los resultados reflejan solo lo que ya puede ver en ellos. Es distinto con un conector personalizado de credencial compartida: ahí todos ven lo que esa credencial pueda ver.
- **Un informe dice que «el 70 % de los clientes reclamó» y cita una fuente que existe. ¿Cómo comprobarlo?**
  Respuesta: Abriendo el enlace, buscando la frase y comparando la cifra y el alcance. Si la fuente dice 40 %, el resumen cambió el dato aunque la cita sea real. También se verifica que la fuente sea de primera mano y esté vigente.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo decide un motor de búsqueda el orden de los resultados y qué es el posicionamiento en buscadores (*Search Engine Optimization*, SEO)?
   Pista: busca «cómo funciona el posicionamiento en buscadores explicado para no técnicos».
2. ¿Qué es el sesgo de confirmación y cómo influye cuando le pides a una IA que busque «pruebas de que…»?
   Pista: busca «sesgo de confirmación ejemplos».
3. ¿Cómo se deduce una ubicación aproximada a partir de una dirección IP y qué tan exacta es?
   Pista: busca «geolocalización por dirección IP precisión».
4. ¿Qué es la lectura lateral y cómo ayuda a decidir si una página es confiable antes de citarla?
   Pista: busca «lectura lateral verificar fuentes en internet».

### Para saber más

- [Registro de cambios de Claude (inglés)](https://claude.com/changelog) · para ver qué cambió esta semana
- [«IA generativa»: cómo funciona un modelo de lenguaje y por qué alucina](https://aaramirez.github.io/ia-generativa/) · curso hermano
- [Capítulo 13 de este curso: conectores y MCP](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) · curso
- [Capítulo 4 de este curso: la conversación](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html) · curso
