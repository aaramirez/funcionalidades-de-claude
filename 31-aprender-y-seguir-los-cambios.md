---
titulo: "Aprender, pedir ayuda y seguir los cambios"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 31 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Aprender, pedir ayuda y seguir los cambios

*Irene Castaño convoca, el primer lunes de cada mes, una revisión de quince minutos: ¿qué cambió en Claude y qué de lo que sabemos ya no es cierto? Celia, Óscar, Germán y Adrián traen cada uno la fuente que usan. Este capítulo recorre esas fuentes oficiales: los cursos de Claude Academy, el centro de ayuda y las cuatro documentaciones, el registro de cambios, las notas de versión de la API, la página de estado, la comunidad y los canales para reportar un problema. Harás un laboratorio de detective de novedades y dos prácticas con las páginas reales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html.

El primer lunes de cada mes, **Irene Castaño** reúne durante quince minutos a quienes en la empresa de servicios ficticia más usan Claude. **Celia Bastidas** trae lo que leyó en el centro de ayuda; **Óscar Lizarazo**, lo que vio en el registro de cambios sobre Claude para Excel; **Germán Toledo**, la página de estado, porque una mañana la aplicación no respondía en plena visita; y **Adrián Cuéllar**, las notas de versión de la **API** (*Application Programming Interface*, la puerta por la que los programas usan Claude). La regla es una sola: lo que alguien dice que «Claude hace» se anota con la fuente y la fecha, y se descarta si la fuente no es oficial. Este capítulo es la lista de esas fuentes y el método para usarlas.

**Actualizado al 26 de diciembre de 2026.** Una advertencia que en este capítulo es el tema: todo lo que dice el curso sobre el producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, y cuando leas esto algo ya habrá cambiado. La [documentación vigente y el registro de cambios](https://claude.com/changelog) mandan sobre cualquier texto, incluido este.

## Un producto que cambia cada semana: cómo no quedarse con información vieja

Un mapa de papel de una ciudad en obras sirve para el primer día. A la semana ya hay calles cerradas, y quien sigue el mapa llega al lugar equivocado con toda confianza. Un producto que cambia cada semana es esa ciudad.

> **Imagínalo así.** El mapa de papel y el navegador con tránsito en vivo. Un video, una publicación o un capítulo de curso (este incluido) son el mapa de papel: útiles para entender el barrio, pero con fecha. La documentación oficial y el registro de cambios son el tránsito en vivo: dicen qué está cerrado hoy.

El mes de este curso lo muestra. Entre el 8 y el 21 de diciembre de 2026, solo en las páginas oficiales que se revisaron para este curso, ocurrió esto: la política de uso de Anthropic se actualizó (8 de diciembre); Duet salió de la vista previa de investigación (10 de diciembre) y el asistente de Claude dentro de los cursos de Academy se activó por defecto (10 de diciembre); Dispatch se retiró (11 de diciembre); el sitio independiente de Claude Design cerró y su función pasó a Claude (14 de diciembre); y el 16 de diciembre, los túneles **MCP** (*Model Context Protocol*) pasaron a estar disponibles en Enterprise, la telemetría OpenTelemetry de la API salió de beta y llegó una versión beta pública del **SDK** (*Software Development Kit*, kit de desarrollo) de Rust; el 17, Claude Sheets, Whiteboards y Motion pasaron a estar disponibles en general; el 18, también la transferencia de archivos con conectores y las skills que entregan los servidores MCP; y el 21 llegaron los modelos Claude Opus 5.6 y Sonnet 5.6. Cada uno invalida una frase que alguien habrá aprendido en un video de la semana anterior.

*Diagrama: **Diciembre de 2026 en una línea de tiempo.** Una línea que va del 8 al 21 de diciembre y termina en el día en que lees esto, con nueve marcas: el 8, la política de uso; el 10, Duet fuera de la vista previa y el asistente de Academy activo por defecto; el 11, Dispatch retirado; el 14, el sitio aparte de Claude Design cerrado; el 16, túneles MCP en Enterprise, OpenTelemetry de la API fuera de beta y SDK de Rust en beta pública; el 17, Sheets, Whiteboards y Motion estables; el 18, archivos por conectores y skills de servidores MCP estables; el 21, Opus 5.6 y Sonnet 5.6; y hoy, con la pregunta «¿qué habrá cambiado ya?».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html#31-diagrama-1))

Por eso el método de la revisión mensual de Irene tiene tres hábitos: toda afirmación sobre el producto se anota con su **fuente y su fecha**; se prefiere la **fuente oficial más cercana a la función** (la página de la función antes que un resumen); y se asume que lo que no se revisó en el último mes **puede haber cambiado**. En una fuente de terceros, incluso bien intencionada, esa fecha casi nunca se ve: durante la preparación de este curso, un sitio de terceros todavía decía que Duet estaba en vista previa con lista de espera, cuando la documentación oficial dice que salió de ella el 10 de diciembre.

## Claude Academy: los cursos oficiales y el asistente dentro de los cursos

**Claude Academy** (`academy.claude.com`) es el sitio de cursos gratuitos de Anthropic. Según la página de cursos leída el 16 de diciembre de 2026, tiene unos treinta cursos. Ejemplos, con la duración que indica la página:

- Para empezar: **Claude 101** (2,5 horas), **Introducción a Claude Cowork** y **Introducción a Claude Tag**.
- Para quien programa: **Claude Code 101**, **Claude Code in action**, **Claude Platform 101**, dos cursos de **MCP** (introducción y avanzado), **subagentes**, **Agent Skills** y **Building with the Claude API** (9 horas). También hay cursos de **Amazon Bedrock** (8 horas) y de **Google Cloud** (8,5 horas), que complementan el capítulo [28](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html).
- Para administradores: **Deploying Claude Enterprise with confidence** (2,5 horas), que acompaña al capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html).
- Para todas las áreas: la familia **AI Fluency**, sobre cómo colaborar con la IA de forma eficaz, ética y segura (el marco y los fundamentos duran unas 4 horas, y hay versiones para educadores, estudiantes, organizaciones sin fines de lucro, pequeñas empresas y otros).

La página no menciona certificados; sí hay insignias (*badges*) en los informes de los administradores. El curso hermano «IA generativa» (`/ia-generativa/`) explica cómo funciona un modelo de lenguaje; Academy enseña a usar los productos de Anthropic. Se complementan, no se repiten.

**Claude in Academy** es un asistente dentro de los cursos que responde dudas sobre el contenido que estás viendo. Para las organizaciones de Team y Enterprise está activo por defecto desde el 10 de diciembre de 2026, salvo con claves propias de cifrado (*CMEK*, *Customer-Managed Encryption Keys*) o con la ley estadounidense de privacidad escolar (*FERPA*, *Family Educational Rights and Privacy Act*) para escuelas K-12, y queda bloqueado con HIPAA (la ley estadounidense de privacidad de datos de salud). La organización puede gestionarlo con una política (capítulo 29). Desde el 21 de diciembre de 2026, además, las organizaciones Enterprise que cumplan las condiciones pueden leer con la **Admin API** (la API de administración) quién tomó y quién completó los cursos (fuente: [inscripciones de Academy](https://platform.claude.com/docs/en/manage-claude/academy-enrollments)).

## El centro de ayuda y las cuatro documentaciones: cuál abrir para qué

Anthropic publica la documentación en varios sitios, y abrir el equivocado es la causa más común de no encontrar nada. Son cuatro sitios, más la página de precios.

| Quiero saber… | Abre | Qué hay ahí |
|---|---|---|
| Cómo se usa una función de las apps (chat, Cowork, conectores, planes, administración) | **Centro de ayuda**, `support.claude.com` | 15 colecciones; se puede buscar por plan |
| Documentos más largos de las apps, de Cowork y de los conectores | **Documentación de Claude**, `claude.com/docs` | Visiones generales, con un índice para lectores automáticos en `claude.com/docs/llms.txt` |
| Cómo funciona Claude Code | **Documentación de Claude Code**, `code.claude.com/docs` | Plataformas, permisos, extensiones, administración, referencia de comandos |
| Cómo se programa contra la API | **Documentación de la plataforma**, `platform.claude.com/docs` | Modelos, precios, herramientas, agentes, nubes, administración |
| Cuánto cuesta cada plan | **Precios**, `claude.com/pricing` | Planes individuales y de organización |

El centro de ayuda se organiza en colecciones por tema: Claude, Pro, Max y Ultra, Team y Enterprise, identidad (inicio de sesión único y aprovisionamiento de cuentas), Cowork, Claude Code, Desktop, las apps móviles, la API y la consola, los conectores, Claude en Chrome, Educación, privacidad y aspectos legales, salvaguardas y Amazon Bedrock. Dos trucos que ayudan:

- **Mira siempre la fecha y el plan** de la página: un artículo puede describir una función que tu plan no tiene.
- **Pídele a Claude que lea la página contigo.** Los sitios de documentación tienen un índice pensado para lectores automáticos (el archivo `llms.txt` de cada sitio) y, en la documentación de la plataforma, cada página existe también en texto simple agregando `.md` al final de la dirección. Pega el texto o la dirección en una conversación y pregúntale; pero la respuesta de Claude no reemplaza a la página, y se comprueba contra ella.

*Diagrama: **Qué sitio abrir.** Cuatro recuadros en una fila, uno por documentación: el centro de ayuda (cómo usar las apps y administrar la organización), la documentación de Claude (visiones generales de producto), la de Claude Code (terminal, permisos, extensiones) y la de la plataforma (API, modelos, precios y nubes). Debajo, otras tres fuentes: el centro de privacidad, la página de precios y la página de estado.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html#31-diagrama-2))

## El registro de cambios, las notas de versión de la API, la página de estado y el blog

Estas son las fuentes del «tránsito en vivo».

- **El registro de cambios** (*changelog*, `claude.com/changelog`). Entradas casi diarias, con etiquetas (por ejemplo «GA», *generally available*, disponible para todos; «Beta», «Admin controls» y «Security and compliance») que dicen el estado de lo que cambió. Las antiguas notas de versión del centro de ayuda redirigen aquí. En Claude Code, el comando `/changelog` (antes `/release-notes`) muestra lo nuevo de la herramienta.
- **Las notas de versión de la plataforma** (*release notes*, `platform.claude.com/docs/en/release-notes/overview`). Los cambios de la API, de los modelos y de las bibliotecas, con fecha. Aquí se ve, por ejemplo, la versión vigente de la API (`2026-10-21`). Las fechas de retiro de modelos están en la página de **retiro de modelos** (*model deprecations*); la documentación indica que los modelos públicos se retiran con al menos 60 días de aviso.
- **La página de estado** (`status.claude.com`). Dice si el servicio funciona **ahora**. Tiene componentes separados: claude.ai, la consola de la plataforma, la API, Claude Code, Cowork, Claude for Government y las nubes de terceros. Se puede suscribir a los avisos por correo, mensaje de texto, Slack, Teams, *webhook* (un aviso automático que el sitio envía a una dirección de tu empresa cuando hay una incidencia) o RSS (un formato para recibir novedades de un sitio sin visitarlo).
- **El blog y las noticias** (`anthropic.com/news` y `anthropic.com/research`). Anuncios y publicaciones de investigación; útiles para entender el porqué, no para saber qué está activo en tu plan.

Cada fuente responde una pregunta distinta, y confundirlas es el error típico: la página de estado no dice si una función existe; el registro de cambios no dice si el servicio está caído.

### Práctica (en el navegador): Lee el registro de cambios como lo haría Irene

No necesitas cuenta. Abre el [registro de cambios](https://claude.com/changelog).

1. Anota tres entradas de los últimos siete días: la fecha, el nombre de la función y las etiquetas que lleva.
2. Busca en la página la entrada sobre Dispatch (11 de diciembre de 2026) y anota qué lo reemplaza.
3. Busca una entrada con la etiqueta «Admin controls» y anota a qué plan se refiere.

**Qué observar:** cuántas entradas hay por semana y cuántas dicen «Beta» frente a «GA». Observa también si alguna entrada contradice algo que ya sabías: ese es el cambio que se anota en la revisión del lunes.

### Práctica (en el navegador): Mira la página de estado y suscríbete en tu cabeza

No hace falta cuenta: abre [status.claude.com](https://status.claude.com) y no te suscribas (la suscripción pide correo; solo lee las opciones).

1. Anota los componentes que lista (claude.ai, la plataforma, la API, Claude Code…) y el estado de cada uno hoy.
2. Busca las opciones de suscripción y anota por cuáles medios se puede recibir un aviso.
3. Elige una incidencia pasada de la lista de historial y anota cuánto duró y qué componentes afectó.

**Qué observar:** que el estado es por componente: puede estar caída la API y bien claude.ai. Para Germán, que trabaja desde el celular, eso decide si el problema es del servicio o de su conexión.

## La comunidad, los embajadores y cómo reportar un problema o una vulnerabilidad

La **comunidad** (`claude.com/community`) reúne eventos y talleres. Los **embajadores** son líderes de la comunidad (más de 200) que organizan talleres y hackatones con apoyo de Anthropic en créditos de API, y hay un programa aparte de embajadores de campus para estudiantes. Es un lugar para aprender de gente que ya usa Claude, no una fuente de verdad sobre el producto: lo que dice un compañero se comprueba en la documentación.

Cuando algo falla, el canal depende del problema:

- **El servicio no responde.** Primero la página de estado. Si todos los componentes están bien, el problema es local: tu conexión, tu navegador o la configuración de la organización.
- **Una función no está o dice «no activada».** Pregúntale a quien administra Claude (capítulo 29). En Team y Enterprise, la organización puede designar un **contacto de ayuda interno** y **contactos de soporte humano** para hablar con Anthropic.
- **Una respuesta es mala o dañina.** Las valoraciones de las respuestas (el pulgar) son una forma de avisar, y los administradores pueden permitir o no que los miembros envíen esa retroalimentación.
- **Una vulnerabilidad de seguridad.** Existe un artículo oficial de **divulgación pública de vulnerabilidades**, y la colección de Salvaguardas incluye el **programa de recompensas de seguridad del modelo** (*bug bounty*). No se publica el detalle de una vulnerabilidad en un foro ni en un video.
- **Contenido que viola la política de uso.** La colección de Salvaguardas explica cómo se denuncia y cómo se apela una decisión.

*Diagrama: **A quién avisar.** Cinco filas, cada una con un problema y su canal: el servicio no responde, la página de estado; una función no está disponible, el administrador de la organización; una respuesta es mala, el pulgar o la retroalimentación; una vulnerabilidad, la divulgación pública de vulnerabilidades y el programa de recompensas; contenido que viola la política de uso, las salvaguardas. Una flecha final recuerda que una vulnerabilidad no se publica en un foro.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html#31-diagrama-3))

## Cómo verificar que una funcionalidad de este curso sigue vigente

Cada capítulo de este curso trae al final una lista de **documentación oficial**: esa es la ruta de verificación. El método de cinco pasos es el que sigue Irene en su revisión:

1. **Identifica la afirmación** («Duet está en vista previa», «Pro cuesta US$20 al mes»).
2. **Elige la fuente que corresponde** a lo que afirmas: el precio, en la página de precios; el estado de una función, en el registro de cambios o en su artículo; un modelo, en la documentación de la plataforma; que el servicio funcione, en la página de estado.
3. **Lee la fecha de la fuente** y compárala con la del curso (26 de diciembre de 2026).
4. **Busca el nombre de la función en el registro de cambios**: si hubo una entrada después de esa fecha, esa entrada manda.
5. **Si sigue la duda, pruébalo** en tu propia cuenta con datos de ejemplo, y anota el plan que tienes: una función puede existir y no estar en tu plan.

*Diagrama: **El ciclo de verificación.** Cinco pasos en círculo: identificar la afirmación, elegir la fuente que corresponde, leer su fecha, buscar el nombre en el registro de cambios y, si hay duda, probarlo con datos de ejemplo en tu propia cuenta. Una flecha lleva del paso cinco a «anotar fuente y fecha» y vuelve al primer paso el mes siguiente.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html#31-diagrama-4))

> **Laboratorio interactivo: Detective de novedades**
>
> Hay seis afirmaciones sobre Claude, algunas ya no vigentes. Para cada una, elige en qué fuente oficial la comprobarías y si sigue vigente, y pulsa «Comprobar». El laboratorio dice si elegiste la fuente adecuada, qué decía la fuente el 26-12-2026 y por qué las demás fuentes no responden esa pregunta. Al final cuenta tus aciertos.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/31-aprender-y-seguir-los-cambios.html#31-lab-1

> **En la práctica.** Irene anota cada revisión en una hoja con cinco columnas: la afirmación, la fuente, la fecha de la fuente, si sigue vigente y quién actualiza el material de formación interno. En diciembre de 2026 la hoja tuvo cuatro filas que corregir: la de Dispatch (retirado), la de Duet (ya no es vista previa), la de Claude Design (ya no tiene sitio aparte) y la del asistente de Academy (activo por defecto para la organización, con una política para apagarlo). Con esas cuatro correcciones, el material que Celia le da a los nuevos agentes quedó al día, y la regla se quedó: «sin fuente y fecha, no se enseña».

## Documentación oficial: academy.claude.com, support.claude.com, claude.com/changelog y status.claude.com

- [Claude Academy: cursos](https://academy.claude.com/courses): los cursos gratuitos de Anthropic.
- [Centro de ayuda](https://support.claude.com/en/): las colecciones de ayuda de las apps, la administración y los planes.
- [Documentación de Claude](https://claude.com/docs/llms.txt): el índice de la documentación de claude.com para lectores automáticos.
- [Documentación de Claude Code](https://code.claude.com/docs/en/overview): visión general y referencia.
- [Documentación de la plataforma](https://platform.claude.com/docs/en/home): la API, los modelos y las nubes.
- [Registro de cambios](https://claude.com/changelog): las novedades con su etiqueta de estado.
- [Notas de versión de la plataforma](https://platform.claude.com/docs/en/release-notes/overview): los cambios de la API con fecha.
- [Retiro de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations): qué modelos están activos, deprecados o retirados.
- [Página de estado](https://status.claude.com): el estado del servicio por componente.
- [Precios](https://claude.com/pricing): los planes individuales y de organización.

La idea clave: **Ante la duda, la fuente es la documentación oficial con fecha, no un video ni una publicación de terceros.**

### Pruébate

- **¿Qué fuente usarías para saber si la API está caída ahora mismo y cuál para saber si una función existe?**
  Respuesta: La página de estado (`status.claude.com`) dice si el servicio funciona ahora, por componente. El registro de cambios y la documentación de la función dicen si existe, desde cuándo y con qué etiqueta (GA o beta).
- **¿Cuáles son las cuatro documentaciones y para qué sirve cada una?**
  Respuesta: El centro de ayuda (apps y administración), la documentación de Claude en claude.com/docs (visiones generales), la de Claude Code y la de la plataforma (API, modelos, precios y nubes).
- **Un video dice que Dispatch permite encargar tareas desde el celular. ¿Cómo compruebas que sigue vigente?**
  Respuesta: Buscas «Dispatch» en el registro de cambios: la entrada del 11 de diciembre de 2026 dice que se retiró y lo reemplazan la nueva versión de Projects (beta) y Cowork en la nube.
- **¿Por qué una página de ayuda puede describir una función que tú no ves?**
  Respuesta: Porque las funciones dependen del plan y de las políticas de la organización: la función puede existir y no estar en tu plan o estar apagada por el administrador.
- **¿Con cuánto aviso se retiran los modelos públicos de la API?**
  Respuesta: Con al menos 60 días de aviso, según la documentación de la plataforma.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **SLA** (*Service Level Agreement*, acuerdo de nivel de servicio) y en qué se diferencia de lo que muestra una página de estado?
   Pista: busca «SLA vs uptime status page».
2. ¿Qué es un **webhook** y en qué se diferencia de consultar una página cada cierto tiempo?
   Pista: busca «webhook vs polling».
3. ¿Qué es una **divulgación coordinada de vulnerabilidades** y por qué no se publican de inmediato?
   Pista: busca «coordinated vulnerability disclosure».
4. ¿Qué es el **versionado semántico** (por ejemplo, 2.22.0) y qué dice cada número?
   Pista: busca «semantic versioning explicación».
5. ¿Por qué algunas versiones de API se identifican con una **fecha** (como `2026-10-21`) en lugar de un número?
   Pista: busca «API versioning by date».

### Para saber más

- [Curso «IA generativa»: cómo funciona un modelo de lenguaje](https://aaramirez.github.io/ia-generativa/) · curso hermano
- [Curso «IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [Capítulo 29 de este curso: administrar la organización](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) · en este curso
- [Comunidad de Claude](https://claude.com/community) · comunidad oficial
- [Embajadores de la comunidad](https://claude.com/community/ambassadors) · programa oficial
- [Divulgación pública de vulnerabilidades (inglés)](https://support.claude.com/en/articles/11427875-public-vulnerability-reporting) · referencia oficial
