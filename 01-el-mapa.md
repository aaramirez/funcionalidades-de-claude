---
titulo: "El mapa: un modelo y muchas puertas"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 01 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# El mapa: un modelo y muchas puertas

*Cinco personas de la misma empresa abren Claude el mismo lunes y ninguna ve la misma pantalla: Celia, desde el navegador; Óscar, dentro de Excel; Germán, desde el celular; Adrián, en la terminal; e Irene, en la consola de administración. Este capítulo dibuja el mapa de todo el curso: qué es el modelo y qué son los productos que lo usan, cuáles son las cuatro familias y las superficies, qué significan estable, beta y vista previa, y dónde comprobar que algo sigue vigente. Harás dos laboratorios: un mapa que se toca y un clasificador de etiquetas.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html.

Es lunes 14 de diciembre de 2026. En la empresa de servicios ficticia, que vende un servicio por suscripción a hogares y pequeños comercios (800 empleados, 150.000 clientes), cinco personas abren Claude por cinco puertas distintas. **Celia Bastidas**, supervisora del centro de atención, lo abre en el navegador para redactar la respuesta a un reclamo. **Óscar Lizarazo**, analista de finanzas, lo tiene en una barra lateral de Excel. **Germán Toledo**, jefe de técnicos en la calle, le habla desde el celular. **Adrián Cuéllar**, desarrollador, le escribe en la terminal. **Irene Castaño**, de seguridad y gobierno, decide desde la consola de administración qué se enciende para todos. Los datos de la empresa son inventados y se dice así en todo el curso. Lo que sí es real es el producto, una herramienta de inteligencia artificial (*artificial intelligence*, IA): este capítulo es el mapa para no perderse en él.

**Actualizado al 26 de diciembre de 2026.** **Una advertencia que vale para todo el curso.** Lo que se dice del producto se verificó en la documentación oficial de Anthropic el **16 de diciembre de 2026** y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana: la documentación vigente manda sobre este texto, y el [registro de cambios](https://claude.com/changelog) (*changelog*) dice qué cambió desde entonces.

## Un motor y muchos vehículos: el modelo y los productos que lo usan

Un motor no se maneja: se maneja un auto, un camión o una lancha, y los tres pueden llevar el mismo motor. El **modelo** (*model*) es el motor: un programa de inteligencia artificial que lee texto, imágenes y archivos, y escribe respuestas. Se llama **Claude** y lo fabrica Anthropic. Los **productos** son los vehículos: cada uno le pone al motor una cabina distinta, con sus pedales, sus puertas con llave y su límite de velocidad.

> **Imagínalo así.** El motor y los vehículos. Claude, el modelo, es el motor. El chat de la web es un auto familiar, Excel es una camioneta de reparto, Claude Code es un tractor para el campo de un programador y la API (la puerta por la que los programas le piden cosas a Claude) es el motor suelto, en una caja, para quien quiere armar su propia máquina. Cambiar de vehículo no cambia lo que sabe el motor; cambia lo que puedes hacer con él y quién te deja hacerlo.

Esto explica cosas que confunden. Si Celia le pide a Claude, en el chat, que lea una carpeta de su computadora y no puede, no es porque «Claude no sepa»: es porque esa puerta no le da acceso a las carpetas. Si Adrián le pide lo mismo en la terminal, sí puede. Mismo motor, otra cabina. Y por eso, cuando alguien diga «Claude no puede hacer X», la pregunta correcta es: **¿en qué producto y en qué plan?**

*Diagrama: **El motor y los vehículos.** Arriba, una caja con el modelo (la familia Claude 5: Fable, Opus, Sonnet y Haiku). Cuatro flechas bajan a cuatro vehículos: las apps de Claude, Claude Code, la plataforma para desarrolladores y Claude en otras herramientas. Cada vehículo muestra con quién lo usa la empresa ficticia: Celia y Germán en las apps, Adrián en Claude Code y en la API, Óscar en Excel e Irene en la consola. Lo que cambia entre vehículos es lo que el producto deja hacer, no el motor.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-diagrama-1))

Una aclaración de vocabulario: los **modelos** (Fable, Opus, Sonnet y Haiku) tienen su propio capítulo, el [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html). Aquí basta saber que existen varios motores de distinto tamaño y que las puertas les ponen nombre y límite.

Si te interesa cómo funciona por dentro un modelo de lenguaje (los *tokens*, que son los trozos de texto en que un modelo divide lo que lee; las probabilidades; por qué a veces se equivoca), eso lo trata el curso [«IA generativa»](https://aaramirez.github.io/ia-generativa/). Aquí damos el modelo por sabido y miramos los productos.

## Las cuatro familias de productos

La documentación oficial de Anthropic está repartida en cuatro sitios, y esa división es la mejor pista de cómo se organizan los productos. Este curso usa las mismas cuatro familias:

1. **Las apps de Claude** (*Claude apps*): lo que usa cualquier persona. El chat, los proyectos, los artefactos, la búsqueda, Cowork (que ejecuta tareas largas), Duet (un agente que se adelanta) y todo lo que se ve en `claude.ai`, en la app de escritorio y en el celular. Los capítulos 4 a 19 son de esta familia.
2. **Claude Code**: un agente para escribir software. Lee el proyecto de un programador, propone cambios, ejecuta pruebas y corrige. Sus capítulos son del 20 al 24.
3. **La plataforma para desarrolladores** (*Claude Platform*): la API (*Application Programming Interface*, interfaz de programación de aplicaciones: la puerta por la que un programa le hace pedidos a Claude, sin pantalla ni botones), la consola (el panel web donde se administra esa cuenta), el Agent SDK (*Software Development Kit*, kit de desarrollo de software: piezas para armar un agente propio) y Managed Agents (agentes alojados en la plataforma de Anthropic), para quien construye productos propios con Claude. Capítulos 25 a 28.
4. **Claude en otras herramientas**: los complementos de Microsoft 365 (Excel, Word, PowerPoint y Outlook), la barra lateral de Google Docs, Sheets y Slides, la extensión de Chrome, Claude Tag en Slack y Claude Meetings en Google Meet. Son Claude que llega a donde ya trabajas. Se ven en los capítulos 15 (Office y Google), 16 (Slack y Meetings) y 18 (Chrome).

Hay una quinta cosa que atraviesa las cuatro: la **administración**. Quien administra Claude en una organización (en la empresa ficticia, Irene) decide qué productos y funciones se encienden y para quién. Es la parte 7 del curso.

*Diagrama: **Las cuatro familias y la capa de administración.** Cuatro columnas: apps de Claude (chat, proyectos, artefactos, Cowork, Duet), Claude Code (terminal, editor, escritorio, web), plataforma para desarrolladores (API, Agent SDK, Managed Agents, consola) y Claude en otras herramientas (Office, Google, Chrome, Slack, Meetings). Debajo de las cuatro, una franja ancha: administración (planes, políticas, datos). Cada columna lleva el nombre del sitio donde está su documentación.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-diagrama-2))

Dos advertencias de nombres. Primera: **Claude Code** y las apps comparten el límite de uso de tu plan, pero son productos distintos (el capítulo [2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) lo explica). Segunda: la **API** se factura aparte de los planes de las apps: pagar un plan de chat no te da créditos de API, salvo lo que cada plan incluya, y esos son temas del capítulo 2 y del 25.

## Las superficies: dónde se abre Claude

Una **superficie** (*surface*) es el lugar concreto donde abres un producto: una pantalla, una ventana, una barra lateral. Es la palabra que usa este curso para «la puerta». La lista vigente a diciembre de 2026, según la ayuda oficial:

| Superficie | Qué es | Estado |
|---|---|---|
| `claude.ai` (web) | El chat y Cowork en el navegador (Chrome, Edge, Firefox y Safari) | Estable |
| App de escritorio para Windows y macOS | Chat, Cowork, pestaña Code, navegador integrado y uso de la computadora | Estable (el uso de la computadora es beta en Team y Enterprise) |
| App de escritorio para Linux | Ubuntu 22.04 o más nuevo y Debian 12 o más nuevo; no actualiza sola y no tiene uso de la computadora | **Beta** |
| Apps de iOS y Android | Chat, voz, tareas de Cowork y Duet aparte | Estable |
| Apple Watch | Hablar con Claude y aprobar acciones desde la muñeca (watchOS 26 o más nuevo) | Estable |
| Claude en Chrome | Extensión con panel lateral | Estable, con una advertencia de riesgo |
| Complementos de Microsoft 365 | Excel, Word, PowerPoint y Outlook | Estable |
| Claude en Google Docs, Sheets y Slides | Barra lateral desde Google Workspace Marketplace | **Beta** |
| Claude Tag en Slack | `@Claude` en canales y mensajes directos; solo en los planes Team y Enterprise | Disponible, sin etiqueta de beta |
| Claude Meetings en Google Meet | Participante visible de la reunión; solo en los planes Team y Enterprise | **Beta** |
| Terminal, editores y consola | Claude Code y la plataforma para desarrolladores | Estable (con partes beta) |

La app de escritorio es la que más funciones agrega: según la ayuda oficial de instalación, trae chat, Cowork y Code, además de navegador integrado, uso de la computadora y extensiones de escritorio, y en Mac, la entrada rápida (*Quick entry*). Los planes pagos agregan más (Cowork y Code necesitan un plan de pago). El capítulo [12](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html) la mira con detalle.

*Diagrama: **Las superficies de un vistazo.** Un mapa de tres anillos. En el centro, el modelo. En el primer anillo, las superficies de las apps: web, escritorio (Windows, macOS, Linux en beta), iOS, Android y Apple Watch. En el segundo, Claude en otras herramientas: Chrome, Microsoft 365, Google Docs, Sheets y Slides (beta), Slack y Google Meet (beta). En el tercero, las superficies de quienes desarrollan: la terminal y los editores con Claude Code, y la API con su consola. Las que están en beta llevan un borde de color de aviso y la palabra BETA.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-diagrama-3))

Para sentir cómo cambia lo que se puede hacer según la puerta, usa el primer laboratorio. Elige una superficie y mira qué funcionalidades trae y cuáles no.

> **Laboratorio interactivo: El mapa interactivo**
>
> Haz clic en una superficie (web, escritorio, móvil, Excel, Slack, terminal o API) y mira, en la columna de la derecha, qué funcionalidades tiene (conversar, editar en tu archivo, delegar tareas largas, artefactos, voz, conectores y trabajar con código), cuáles solo tiene en parte y cuáles la documentación no menciona. La lectura te dice el estado y el plan de esa superficie al 26-12-2026. Es un resumen del curso: la tabla completa con plan y estado de cada funcionalidad está en el capítulo 32.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-lab-1

Fíjate en que ninguna superficie lo hace todo. Eso no es un defecto: es la razón de que este curso exista, y del último capítulo, [«¿Qué uso para qué?»](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html).

## La experiencia unificada: el chat y Cowork en una sola conversación

Hasta hace poco, el chat y Cowork (la función que hace tareas de varios pasos y entrega archivos terminados) eran dos lugares distintos: elegías uno antes de escribir. Según la ayuda oficial, hoy son **una sola experiencia**, en despliegue escalonado: escribes en una conversación, y cuando la tarea necesita ejecutar código o trabajar con archivos, Claude la mueve a la nube. Lo anterior se llama «Legacy» en la documentación.

Cómo saber si ya la tienes: si la caja de mensaje **no** muestra opciones separadas «Chat» y «Cowork», tienes la unificada. En Pro, Max y Ultra no hay ajustes ni vuelta atrás. En Team y Enterprise depende de que el administrador tenga activado «Chat and Cowork unified» (chat y Cowork unificados). Los detalles de esa política los ve el capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html), y Cowork tiene su capítulo, el [17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html).

Existe además un **«look nuevo»** (*new look*) de la web y la app de escritorio: un rediseño con barra lateral de «Pinned» (fijados), «Recents» (recientes), «Projects» (proyectos), «Library» (biblioteca) y «Explore» (explorar), y búsqueda con Ctrl o Cmd más K. Está en **beta**, con despliegue gradual, para Free, Pro, Max y Ultra; Team y Enterprise todavía no. Por eso dos compañeros pueden ver pantallas distintas y tener la misma versión del producto.

> **En la práctica.** Cuando un manual, un video o este curso dicen «haz clic en tal botón» y tú no lo ves, antes de pensar que te falta algo, comprueba tres cosas: tu plan, si la función está en beta con despliegue gradual y si tu administrador la apagó. En la empresa ficticia, Celia aprende a decirlo así en el canal de ayuda: «Estoy en el plan X, en la app Y, y no veo Z».

## Estable, beta y vista previa: qué significa cada etiqueta y qué riesgo implica

Anthropic marca el estado de cada funcionalidad. Las tres etiquetas que importan, con una analogía de restaurante:

- **Estable** (*GA*, *generally available*, disponible para todos): el plato está en la carta. Se espera que funcione, que se mantenga y que cambie con aviso. Es lo que conviene usar para trabajo que otros dependen.
- **Beta**: el plato del día. Funciona y se puede pedir, pero la cocina todavía lo está afinando: puede cambiar de ingredientes, tener fallas o estar solo para algunos clientes. Se usa, pero sin apoyar en él un proceso que no pueda fallar.
- **Vista previa de investigación** (*research preview*): una prueba de la cocina para cocineros curiosos. Es lo más nuevo y lo menos garantizado: puede cambiar mucho o desaparecer.

Esa es la explicación del curso; Anthropic usa las etiquetas en sus páginas y no hace falta que coincida palabra por palabra con esta analogía. Lo que sí es un dato oficial: **la lista oficial de funciones en beta y vista previa**, que Anthropic mantiene en una página de ayuda, incluye al 26 de diciembre de 2026, entre las dirigidas a usuarios, a Explore, los perfiles de Claude, la instalación de artefactos como apps, los widgets, Claude 3D Builds (diseñar objetos para imprimir en 3D), Personal Finance, la transferencia de archivos con conectores en Claude Code en la web, iniciar sesión con Claude en otras apps, la nueva versión de Proyectos, Claude Meetings, la escritura rápida (*Quick write*) y la traducción en vivo. Ninguna figura marcada «research preview» en esa lista.

Las etiquetas se mueven, y tres casos recientes lo muestran. El 17 de diciembre de 2026, **Claude Sheets, Claude Whiteboards, Claude Motion**, las consultas certificadas y el compartir en vivo de Claude Data salieron de beta y pasaron a estables. **Duet**, el agente que se adelanta, salió de vista previa de investigación el 10 de diciembre de 2026 y ahora es estable (en Enterprise, en beta privada). Y **Dispatch**, que mandaba mensajes al computador desde el celular, se **retiró** el 11 de diciembre de 2026 y lo reemplazan los proyectos nuevos y Cowork en la nube. Las funciones cambian de etiqueta y también se retiran. Ser estable no quiere decir que todos la tengan ya: algunas llegan por partes y en Enterprise varias se activan por defecto más tarde, el 6 de enero de 2027.

*Diagrama: **La escalera de las etiquetas.** Tres peldaños que suben de izquierda a derecha: vista previa de investigación (lo más nuevo, puede cambiar mucho o irse), beta (funciona, pero se afina y puede estar solo para algunos) y estable (disponible para todos, con cambios avisados). Debajo de cada peldaño, un ejemplo al 26 de diciembre de 2026: Duet salió de vista previa el 10 de diciembre; 3D Builds, Meetings y Explore están en beta; Claude Sheets, Whiteboards y Motion (estables desde el 17 de diciembre), Cowork en la nube y Claude para Excel son estables. A un lado, una flecha punteada hacia «Retirado» con el caso de Dispatch (11 de diciembre).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-diagrama-4))

**El riesgo de cada etiqueta, en práctica.** Una función beta se prueba con datos de ejemplo y se muestra a otros con la advertencia «esto puede cambiar». Una función estable se enseña al equipo. Y cuando una función beta decide algo con dinero o con datos de clientes, hay una persona que la revisa. El segundo laboratorio te deja ordenar quince funcionalidades en esas cuatro cajas (estable, beta, vista previa y retirada) y compararlas con lo que dice la documentación.

> **Laboratorio interactivo: Clasificador de etiquetas**
>
> Elige una funcionalidad de la lista y asígnale una etiqueta: estable, beta, vista previa de investigación o retirada. El laboratorio compara tu elección con la documentación oficial del 26-12-2026 y te explica el porqué. Al final, la lectura cuenta cuántas acertaste y qué dato sorprende más: en la lista oficial de beta no hay ninguna función en vista previa de investigación.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-lab-2

### Práctica (en el navegador): Mira cómo se anuncia un cambio

No necesitas cuenta de Claude. Abre en el navegador el [registro de cambios de Claude](https://claude.com/changelog) y, en otra pestaña, la página de ayuda [Funciones disponibles en beta y vista previa](https://support.claude.com/en/articles/14503520-available-beta-and-research-preview-features).

1. En el registro de cambios, busca la entrada más reciente que lleve la etiqueta de estable, otra de beta y otra de administración, y anota su fecha.
2. Busca una entrada que diga que una función **sale** de beta o de vista previa.
3. En la página de funciones en beta, elige una que te interese y compara su estado con lo que dice la entrada del registro.
4. Anota en una línea la fecha de hoy y qué cambió desde el 26 de diciembre de 2026.

**Qué observar:** que cada entrada del registro lleva fecha y etiqueta, y que esas etiquetas son las del capítulo. Observa si algo cambió de estado desde este capítulo; si pasó, la página oficial manda.

## Cómo cambia Claude cada semana: el registro de cambios, las notas de la API y cómo comprobar que algo sigue vigente

Un producto que cambia cada semana se parece a la cartelera de un cine: lo que está hoy puede no estar el viernes. Hay tres sitios para mirar, cada uno para un público:

- El **registro de cambios** de las apps y de Claude Code: `claude.com/changelog`. Tiene una entrada por día, con etiquetas como «GA», «Beta», «Admin controls» o «Security and compliance». Si buscas las «notas de versión» (*release notes*) de las apps en la ayuda, te redirige allí.
- Las **notas de versión de la plataforma** (*API release notes*): `platform.claude.com/docs/en/release-notes/overview`, para quien desarrolla con la API.
- La **página de estado** (*status page*): `status.claude.com`. No dice qué cambió, sino si el servicio funciona ahora: claude.ai, la consola, la API, Claude Code, Cowork y las nubes de terceros. Se puede suscribir por correo, SMS (mensajes de texto), Slack, Teams, *webhook* (un aviso automático que la página envía a otro programa) o RSS (*Really Simple Syndication*, un formato de avisos de novedades).

Para comprobar que algo de este curso sigue vigente, el método de tres pasos: (1) busca la funcionalidad en el registro de cambios y mira la fecha de la última entrada que la nombra; (2) abre la página oficial de la funcionalidad, que casi siempre trae su estado y su plan; (3) si ambas se contradicen, manda la que tenga la fecha más reciente, y si no puedes decidir, pregúntale a quien administra tu organización. El capítulo [31](https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html) amplía este método.

*Diagrama: **Cómo comprobar que algo sigue vigente.** Tres pasos de izquierda a derecha: buscar la funcionalidad en el registro de cambios y leer la fecha de su última entrada, abrir su página oficial y leer estado y plan, y comparar las dos fechas. Una bifurcación a la derecha: si coinciden, «sigue vigente»; si se contradicen, «manda la más reciente», y si no se puede decidir, «preguntar al administrador». Abajo, la página de estado aparte, con la pregunta «¿funciona ahora?».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/01-el-mapa.html#01-diagrama-5))

Un caso real de este método en la propia documentación: entre las fuentes de este curso hay datos que se contradicen. La página de precios dice que el plan Pro cuesta US$17 al mes si se paga por año y US$20 si se paga mes a mes; el artículo del plan dice US$20 (el precio mensual). No hay error: son dos formas de pagar. Lo que sí difiere entre fuentes son los créditos de la API que incluye Team: la página de precios habla de hasta US$500 al mes agrupados y el artículo del plan solo dice «créditos mensuales», sin cifra. El capítulo 2 lo dice con prudencia.

## Documentación oficial: los cuatro sitios y qué hay en cada uno

Anthropic reparte su documentación en cuatro sitios, uno por familia. Todos son públicos y se leen sin cuenta:

- [`claude.com/docs`](https://claude.com/docs): documentación de las apps y de productos como Cowork, conectores, skills, plugins, los agentes de Office y Claude Tag. Tiene un índice para lectores de máquinas en [`llms.txt`](https://claude.com/docs/llms.txt).
- [`support.claude.com`](https://support.claude.com/en/): el centro de ayuda, organizado en colecciones (Claude, planes de Pro, Max y Ultra, Team y Enterprise, Claude Desktop, apps móviles, conectores, Claude en Chrome, privacidad y más). Es donde está casi todo lo que se hace con un clic.
- [`code.claude.com/docs`](https://code.claude.com/docs): la documentación de Claude Code, con su instalación, sus superficies y su configuración.
- [`platform.claude.com/docs`](https://platform.claude.com/docs): la documentación de la plataforma para desarrolladores: modelos, precios, la API, herramientas y agentes.

Además, la [página de producto](https://claude.com/product/overview) muestra la oferta vista por un comprador, y la [página de precios](https://claude.com/pricing) los planes.

La idea clave: **Claude es un modelo; lo que cambia de una puerta a otra es lo que el producto le deja hacer.**

### Pruébate

- **Celia le pide a Claude, en el chat web, que revise una carpeta de su computadora y no puede. Adrián se lo pide en la terminal y sí. ¿Por qué?**
  Respuesta: Porque Claude, el modelo, es el mismo: lo que cambia es el producto. La terminal de Claude Code trabaja sobre los archivos del proyecto; el chat web no tiene acceso a las carpetas de su computadora.
- **¿Cuáles son las cuatro familias de productos?**
  Respuesta: Las apps de Claude, Claude Code, la plataforma para desarrolladores (Claude Platform) y Claude en otras herramientas (Office, Google, Chrome, Slack y Meetings). La administración atraviesa a las cuatro.
- **¿Qué diferencia hay entre una función estable y una en beta?**
  Respuesta: La estable está disponible para todos y se espera que se mantenga, con cambios avisados. La beta funciona pero se está afinando: puede cambiar, tener fallas o no estar para todos.
- **¿Qué pasó con Duet el 10 de diciembre de 2026 y con Dispatch el 11?**
  Respuesta: Duet salió de la vista previa de investigación y pasó a estable (en Enterprise, beta privada). Dispatch se retiró y lo reemplazan los proyectos nuevos y Cowork en la nube.
- **Una guía de internet dice que algo funciona de una manera y la ayuda oficial dice otra. ¿Cuál manda?**
  Respuesta: La documentación oficial más reciente, mirando la fecha, y el registro de cambios para ver si hubo un cambio.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Por qué los modelos de lenguaje miden el texto en **tokens** y no en palabras?
   Pista: busca «tokenización qué es» y mira el curso «IA generativa».
2. ¿Qué es una **clave de API** y por qué se trata con el mismo cuidado que una contraseña?
   Pista: busca «API key qué es y cómo protegerla».
3. ¿En qué se diferencia que una página de estado te **avise** (por correo, SMS o webhook) de que tú la **revises** cada tanto?
   Pista: busca «push vs pull notificaciones».
4. Si una función se despliega de forma gradual, ¿cómo puede saber el soporte de una empresa quién la tiene y quién no? ¿Qué es un **interruptor de funciones** (*feature flag*)?
   Pista: busca «feature flag qué es».

### Para saber más

- [Claude Academy: cursos oficiales gratuitos de Anthropic (inglés)](https://academy.claude.com/) · cursos
- [Dónde se puede acceder a Claude, en la ayuda oficial (inglés)](https://support.claude.com/en/articles/8461763-where-can-i-access-claude) · referencia
- [Claude Desktop: instalación, versiones y canales de actualización (inglés)](https://support.claude.com/en/articles/10065433-install-claude-desktop) · referencia
- [El «look nuevo» de Claude, en la ayuda oficial (inglés)](https://support.claude.com/en/articles/18694317-get-started-with-the-new-look-in-claude) · referencia
- [Claude para Apple Watch (inglés)](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch) · referencia
- [Chat y Cowork son un solo Claude (inglés)](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude) · referencia
- [«IA generativa»: cómo funciona un modelo de lenguaje](https://aaramirez.github.io/ia-generativa/) · curso hermano
- [«Artefactos interactivos en Claude»: pedir, iterar y la galería](https://aaramirez.github.io/artefactos-en-claude/) · curso hermano
