---
titulo: "Skills y plugins: enseñarle a Claude cómo trabaja tu equipo"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 14 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Skills y plugins: enseñarle a Claude cómo trabaja tu equipo

*Celia Bastidas, supervisora del centro de atención de la empresa de servicios ficticia, quiere que sus 90 agentes respondan los reclamos con el mismo cuidado, sin que cada uno recuerde todos los pasos. Este capítulo explica qué es una skill y qué es un plugin, qué tipos hay, cómo se crea una skill, qué puede hacer la organización con ellas y en qué se diferencian de las instrucciones personales y de un proyecto. Harás dos laboratorios: armar la skill de respuesta a reclamos y decidir dónde va cada cosa.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html.

**Celia Bastidas** supervisa el centro de atención de la empresa de servicios ficticia: 90 agentes, unos 40.000 contactos al mes, y reclamos de tres clases que se repiten. **R1**: un cobro duplicado de noviembre (dos cargos de US$30). **R2**: una visita técnica que no se hizo (el cliente esperó toda la mañana del 9 de diciembre). **R3**: un cambio de plan sin aviso del nuevo precio (de US$30 a US$36). En el capítulo 7 armó el proyecto de Claude «Atención: reclamos», con los manuales del área. Ahora le falta otra cosa: que cada respuesta siga el mismo procedimiento (verificar, compensar según la política, cerrar con un plazo) sin que cada agente tenga que acordarse. Eso es lo que resuelve una **skill**.

**Actualizado al 26 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Los datos de los reclamos y las políticas de compensación son ejemplos sintéticos del curso.

## El manual de procedimientos que el asistente lee solo cuando lo necesita: qué es una skill

Una empresa ordenada tiene un manual de procedimientos: cómo se cierra la caja, cómo se responde un reclamo, cómo se arma el informe del mes. Nadie lo lee entero cada mañana; se abre el capítulo que corresponde cuando aparece el caso. Una **skill** (*skill*, «habilidad») es ese manual para Claude: una carpeta de instrucciones, y a veces de scripts y recursos, que Claude carga cuando la tarea la pide (fuente: [qué son las skills](https://support.claude.com/en/articles/12512176-what-are-skills)).

> **Imagínalo así.** El manual con índice. Claude tiene a la vista solo el índice, es decir, el nombre y la descripción de cada skill. Cuando un pedido coincide con una descripción, abre ese capítulo y lo sigue. Si el capítulo menciona un anexo (una política, unos ejemplos), lo abre solo si el caso lo necesita.

La documentación lo llama **divulgación progresiva** (*progressive disclosure*): Claude revisa las skills disponibles, carga solo las pertinentes y solo la información que la tarea necesita, para no llenar su memoria de trabajo con manuales que no vienen al caso. De esa memoria de trabajo, la **ventana de contexto** (*context window*), habla el capítulo 3.

*Diagrama: **Tres niveles de carga.** Un pedido («responde este reclamo por un cobro duplicado») baja a tres cajas. Nivel 1, siempre a la vista: el nombre y la descripción de cada skill, poco texto. Nivel 2, si el pedido coincide: las instrucciones del archivo SKILL.md. Nivel 3, solo si hace falta: los archivos de apoyo que SKILL.md menciona, como la política de compensaciones. Debajo, la consecuencia: la descripción es el aviso que le dice a Claude cuándo usar la skill.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-diagrama-1))

Para usar skills hace falta que esté activada la **ejecución de código y creación de archivos** (*code execution and file creation*, en Settings > Capabilities, o «Create and edit files» en el diseño nuevo). En Team y Enterprise, el **Owner** (propietario de la organización, quien la administra) la enciende en Organization settings > Plugins & skills, pestaña Policy; en Team viene activada de fábrica. Las skills están en todos los planes (Free, Pro, Max, Ultra, Team y Enterprise) y en Claude Code; para quienes desarrollan, en la interfaz de programación (*Application Programming Interface*, API) son estables desde el 19 de agosto de 2026 (el capítulo 26 las trata). Se administran en `claude.ai/customize/skills`.

## Las skills integradas, las de socios y las que creas tú

La ayuda oficial distingue cuatro orígenes:

- **Integradas** (*Anthropic skills*): las hace y mantiene Anthropic. Cubren los archivos de **Excel, Word, PowerPoint y PDF** y Claude las usa solas cuando el pedido las necesita; no hay que invocarlas.
- **De socios** (*partner skills*): hechas por empresas como Notion, Figma y Atlassian, pensadas para trabajar con los conectores de cada una (el capítulo 13 explica los conectores).
- **Propias** (*custom skills*): las creas tú o tu organización para un flujo concreto, por ejemplo aplicar las guías de marca o crear tareas en una herramienta de gestión.
- **De la organización** (*organization provisioned skills*): en Team y Enterprise, los Owners las ponen a disposición de todos; aparecen en la lista de cada miembro con un indicador de equipo y cada persona puede apagarlas.

*Diagrama: **Cuatro orígenes de una skill.** Cuatro tarjetas: las integradas (Anthropic; Excel, Word, PowerPoint y PDF; Claude las usa solas), las de socios (Notion, Figma, Atlassian; con sus conectores), las propias (las creas tú; solo las ves tú salvo que las compartas) y las de la organización (las provee un Owner; cada persona puede apagarlas en su lista). Al pie, una regla: una skill de terceros trae instrucciones y archivos, así que se instala solo de fuentes de confianza.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-diagrama-2))

Además de esos cuatro orígenes, un **conector** puede traer sus propias skills: un servidor del protocolo de contexto de modelos (*Model Context Protocol*, **MCP**, capítulo 13) entrega, junto con sus herramientas, las instrucciones para usarlas bien. Desde el 18 de diciembre de 2026 está disponible de forma general (*skills over MCP*). En Pro, Max y Ultra viene encendido y no hay ningún interruptor. En Team y Enterprise está apagado hasta que la organización lo active, y el 21 de enero de 2027 pasa a estar encendido por defecto para los miembros que cumplan las condiciones; quien administra puede dejarlo apagado cambiando antes dos ajustes. Como una skill puede indicar a Claude que ejecute código, agrega solo servidores en los que confíes (fuente: [skills de servidores MCP](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available) y [la página de MCP en Claude Code](https://code.claude.com/docs/en/mcp)).

En las aplicaciones de Microsoft 365 (Excel, Word, PowerPoint y Outlook), escribir `/` en la barra lateral muestra las skills disponibles; también se puede describir la tarea y dejar que Claude elija (el capítulo 15 muestra esos complementos). La ayuda de skills advierte algo que vale para todas: instala skills solo de fuentes de confianza, y revisa los archivos que traen, sus dependencias y cualquier instrucción que se conecte con redes externas antes de activarla (fuente: [usar skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude)).

## Crear una skill: instrucciones, ejemplos y archivos de apoyo

Una skill es una **carpeta**. Su corazón es un archivo `SKILL.md` (un texto en formato Markdown, que se escribe en cualquier editor), que empieza con dos campos obligatorios y sigue con las instrucciones en texto. Según la guía de creación:

- **name** (nombre): hasta 64 caracteres. El nombre de la carpeta debe coincidir con el de la skill.
- **description** (descripción): hasta 1.024 caracteres. Claude la usa para decidir cuándo invocar la skill, así que debe ser específica: es el campo más importante.
- El **cuerpo**: las instrucciones, que Claude lee solo si hacen falta después de ver la descripción.

Junto a `SKILL.md` pueden ir **archivos de apoyo**, como una política o una plantilla; se mencionan en `SKILL.md` para que Claude sepa cuándo abrirlos. Y, para casos avanzados, **scripts** (programas pequeños que Claude puede ejecutar). El formato sigue una especificación abierta, la de [Agent Skills](https://agentskills.io), para que una skill funcione en distintas herramientas (fuente: [cómo crear skills personalizadas](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)).

*Diagrama: **La carpeta de la skill de Celia.** Una carpeta llamada respuesta-a-reclamos con tres archivos. SKILL.md, a la izquierda, con el nombre y la descripción y las instrucciones (verificar los datos, tono empático, cierre con siguiente paso y plazo) y la mención de los archivos de apoyo. A la derecha, politicas.md (cuánto se compensa y en qué casos) y ejemplos.md (respuestas bien escritas de cada tipo de reclamo).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-diagrama-3))

¿Cómo se crea? La ayuda describe varias vías: escribir la carpeta a mano, **grabar** una skill en Cowork en Claude para Mac (Pro, Max, Ultra y Team: Claude propone una skill a partir de tu pantalla y tu narración) y usar «Edit with Claude» sobre los archivos de la skill abiertos junto a una conversación. Como Claude también escribe texto, una forma cómoda es pedirle un borrador del `SKILL.md` en el chat y ajustarlo; después se empaqueta la carpeta en un archivo `.zip` (la carpeta debe quedar en la raíz del zip) y se sube desde la página de plugins (Add > Upload plugin). Los nombres de los menús cambian según el diseño de tu cuenta y la ayuda los muestra en versiones distintas: sigue la que ves en pantalla. Lo que no cambia son las buenas prácticas: una skill por flujo de trabajo, descripciones específicas, ejemplos de entradas y salidas, y probarla con pedidos que deberían activarla antes de compartirla. Nada de claves ni contraseñas dentro de una skill.

### Prompt para la IA: Pedir el borrador de una skill

```
Quiero crear una skill para Claude llamada respuesta-a-reclamos. Redacta el archivo SKILL.md completo con dos campos al principio: name (máximo 64 caracteres) y description (máximo 1.024 caracteres, que diga con claridad cuándo usarla). Después, las instrucciones: verificar los datos del cliente antes de responder, usar un tono empático y claro sin culpar al cliente, aplicar la política de compensaciones del archivo politicas.md, y cerrar con el siguiente paso y un plazo. La skill es para tres tipos de reclamo de una empresa ficticia: un cobro duplicado, una visita técnica no realizada y un cambio de plan sin aviso del nuevo precio. Escribe también el contenido de ejemplo de politicas.md. No uses datos de ninguna empresa real.
```

### Práctica (en el navegador): Escribe a mano el SKILL.md de la skill de Celia

No necesitas cuenta de Claude: es un ejercicio de lectura y escritura. Abre en una pestaña la guía [Cómo crear skills personalizadas](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills) y, en un editor de texto o en una hoja de cálculo en línea, escribe este archivo con tus propias palabras:

```
---
name: respuesta-a-reclamos
description: Redacta la respuesta a un reclamo de un cliente (cobro duplicado, visita técnica no realizada, cambio de plan sin aviso). Úsala cuando el pedido sea responder, resumir o clasificar un reclamo.
---
# Cómo responder un reclamo
1. Verifica en el sistema qué pasó realmente antes de responder.
2. Abre politicas.md y aplica la compensación que corresponda.
3. Escribe con tono empático y claro, sin culpar al cliente.
4. Cierra con el siguiente paso y un plazo.
```

1. En la hoja de cálculo, escribe en una celda el texto de `name` y en otra el de `description`, y mide cada uno con la función de largo de texto (`=LARGO(A1)` en español, `=LEN(A1)` en inglés).
2. Compara el resultado con los límites de la guía: 64 y 1.024 caracteres.
3. Escribe una segunda descripción, más vaga («Ayuda con clientes»), y piensa para qué pedidos se activaría y para cuáles no.

**Qué observar:** que la descripción buena nombra tipos de reclamo y verbos (responder, resumir, clasificar), y que la vaga se activaría en pedidos que no tienen que ver. La descripción es el aviso que usa Claude para decidir.

Un laboratorio para ver el efecto. Armas la skill marcando sus partes y ves, para cada reclamo, qué niveles carga Claude y cómo cambia la respuesta.

> **Laboratorio interactivo: Escribe la skill de respuesta a reclamos**
>
> Marca las partes de la skill «respuesta-a-reclamos» (descripción, paso de verificar, tono, archivo politicas.md y cierre con plazo) y elige un pedido: R1 (cobro duplicado), R2 (visita no realizada), R3 (cambio de plan sin aviso) o uno sin relación. Mira los tres niveles de carga de Claude y la respuesta. Apaga la descripción y comprueba que Claude no sabe cuándo usar la skill; apaga el archivo de apoyo y mira qué compensación se pierde.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-lab-1

## Las skills de la organización: subirlas, publicarlas, revisarlas y el escaneo de seguridad

Cuando una skill sirve para todo el equipo, se comparte. Hay dos caminos, ambos en Team y Enterprise (fuente: [usar skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude) y [administrar las skills de la organización](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization)):

- **Compartir con personas concretas**: desde tu lista de skills, menú de tres puntos, **Share**. Quien la recibe la ve en «Shared with you», apagada hasta que la active, en solo lectura y con las actualizaciones automáticas. En Enterprise también se puede compartir con un grupo.
- **Publicar en la organización**: **Publish to org**. Lo que pasa después depende de la política de publicación, que un Owner (en la empresa de la historia, Irene, no Celia) fija en la pestaña Policy: **Requires review** (un Owner aprueba cada solicitud y puede cambiar cómo se ofrece), **Open** (se publica enseguida) u **Off** (el botón no aparece).

Al aprobar, se elige la **disponibilidad**: **Available to install** (aparece en la lista y cada quien decide), **Installed by default** (ya está instalada y se puede apagar) o **Required** (instalada y siempre activa). En Enterprise se puede además asignar una skill a un grupo concreto, empaquetándola en un plugin.

*Diagrama: **De una persona a toda la organización.** Una persona crea una skill o un plugin y elige Publish to org. La política de publicación decide el camino: Requires review (un Owner aprueba o rechaza), Open (se publica sin revisión) u Off (el botón no aparece). En Enterprise, si el escaneo de seguridad (beta) está activo, el elemento debe pasarlo. Al final, la biblioteca de la organización lo ofrece con una de tres disponibilidades: Available to install, Installed by default o Required.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-diagrama-4))

Desde el 18 de diciembre de 2026, además, una actualización de un plugin de la organización que llega sincronizada desde Git puede esperar a que termine su escaneo de contenido mientras los miembros siguen con la versión que ya tenían. El cambio llega poco a poco a las organizaciones.

El **escaneo de seguridad de skills y plugins** (*skill and plugin security scanning*, Enterprise, **beta** desde el 6 de agosto de 2026) revisa lo que viene de terceros: lo que pasa se instala con normalidad, lo riesgoso muestra un aviso y lo malicioso se bloquea hasta que se corrija y se vuelva a subir. No está disponible para organizaciones con claves de cifrado administradas por el cliente (*customer-managed encryption keys*, CMEK), retención cero de datos (*ZDR*, *zero data retention*: el proveedor no guarda lo que envías) ni HIPAA (*Health Insurance Portability and Accountability Act*, la ley de EE. UU. sobre datos de salud; el capítulo 30 explica estos términos). En las organizaciones HIPAA, las skills vienen apagadas hasta que un Owner las active.

Una consecuencia que conviene saber: las skills que provee la organización también se cargan en Claude Code, la herramienta para programar (el capítulo 20 la presenta). Quien administra puede cortar esa sincronización con la configuración administrada (`syncClaudeAiSkills`); la configuración administrada se explica en los capítulos 21 y 29.

### Práctica (en el navegador): Encuentra las tres políticas de publicación

No necesitas cuenta. Abre la guía [Aprovisionar y administrar skills para tu organización](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization).

1. Busca la sección de modos de publicación y anota los tres valores y qué hace cada uno.
2. Anota cuál es el valor de partida en Team y cuál en Enterprise, y quién lo cambia.
3. Busca qué dice sobre el escaneo de seguridad y en qué plan está.

**Qué observar:** que el valor de partida depende del plan y de si el escaneo está activo (con el escaneo activo, valor de partida en Enterprise, Publishing parte en Open; si no, en Requires review), y que «Requires review» pone a una persona como segunda mirada antes de que una skill llegue a todos. Es la misma idea de «quien pide no aprueba» que usa el curso «Artefactos interactivos en Claude» para los registros de cambios.

## Plugins: skills y conectores en un solo paquete

Un **plugin** (*plugin*) empaqueta en una sola unidad skills, conectores del protocolo MCP (*Model Context Protocol*), comandos y agentes. Se agrega una vez desde **Customize > Plugins** y queda guardado en tu cuenta, de modo que también está en Cowork y en Claude Code sin instalarlo de nuevo (fuente: [plugins](https://claude.com/docs/plugins/overview)). La página de plugins ofrece tres entradas: uno de la lista (directorio de Anthropic y de tu organización), **Add > Add marketplace** (un *marketplace*, «mercado»: un catálogo de plugins en un repositorio de Git) o **Add > Upload plugin** (un `.zip` o `.plugin`). También se puede **Create with Claude**: una conversación donde Claude arma el plugin contigo.

Algunos plugins permiten crear la cuenta o entrar con tu cuenta de Claude, sin un usuario aparte (*Sign in with Claude*, iniciar sesión con Claude, en **beta** en Free, Pro, Max, Ultra y Team desde el 16 de diciembre de 2026). Sirve solo para eso: crear la cuenta e iniciar sesión. Entre los primeros que lo admiten están Airtable, monday.com, Netlify, Sentry, Supabase, Vercel, WordPress.com y Zapier, con HubSpot y Plaud anunciados (fuente: [iniciar sesión en plugins con tu cuenta de Claude](https://claude.com/changelog/sign-in-with-claude-is-now-available)).

No todos los componentes funcionan en todas partes. Los conectores de un plugin deben conectarse con tu cuenta (o con la que el Owner agregó), y las skills cargan aunque no conectes nada.

*Diagrama: **Qué lleva un plugin y dónde funciona.** Una matriz de cuatro filas (skills, comandos, conectores MCP y agentes) y tres columnas (chat, Cowork y Claude Code). Skills, comandos y conectores funcionan en las tres. Los agentes funcionan en Cowork y en Claude Code; el chat los omite, salvo en una conversación de la experiencia unificada, que combina chat y Cowork.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-diagrama-5))

Lo que aquí importa es la seguridad. Parte de un plugin ejecuta código: los agentes y los ganchos (*hooks*) pueden correr comandos en tu computadora cuando se usan en Claude Code o en Cowork en tu equipo, y un conector local ejecuta un programa. Anthropic valida cada versión de los plugins del directorio y les hace un escaneo de seguridad, pero esos controles **no cubren** un plugin que agregas desde una dirección de internet o que subes tú: esos, solo de fuentes de confianza.

En Team y Enterprise, el Owner decide en **Organization settings > Plugins & skills** qué plugins hay y con qué disponibilidad (las mismas tres de arriba, más **Not available**), y puede agregar los suyos desde un repositorio de GitHub o GitLab o desde un `.zip` (fuente: [administrar plugins de la organización](https://claude.com/docs/plugins/admin)). La disponibilidad **no** agrega los conectores del plugin: el Owner los agrega aparte en Organization settings > Connectors y cada persona los conecta con su cuenta. La página de cada plugin muestra su adopción (personas que lo usaron en 30 días) y su actividad.

> **En la práctica.** La organización de Celia no empieza con un plugin: empieza con **una skill**. Irene, que es Owner, fija la política en «Requires review»; así, cuando Celia publica la skill, Irene u otro Owner la lee y la aprueba antes de que llegue al equipo de Atención. Cuando funcione, sumará una segunda skill (escalar un reclamo) y el conector de tickets; recién entonces empaqueta las tres piezas en un plugin «Atención» con disponibilidad «Installed by default» para el grupo de Atención. Primero lo simple, probado; después el paquete.

## Comparación: instrucciones personales, proyecto, skill y plugin

|  | Instrucciones personales | Proyecto | Skill | Plugin |
|---|---|---|---|---|
| **Qué guarda** | Tus preferencias generales | Archivos e instrucciones de un tema | Un procedimiento y sus archivos de apoyo | Skills, conectores, comandos y agentes juntos |
| **Quién lo ve** | Solo tú | Tú, o el equipo si lo compartes (Team y Enterprise) | Tú; las que se comparten o publican, otros | Tú; los que comparte o publica la organización |
| **Cuándo se usa** | En todas tus conversaciones | Cuando trabajas dentro del proyecto | Cuando el pedido coincide con su descripción | Sus piezas, cada una según su regla |
| **Mejor para** | «Respóndeme corto y en español» | Manuales y datos que Claude debe leer | «Así se responde un reclamo» | Un conjunto que se reparte a un grupo |
| **Capítulo** | [4](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html) | [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html) | este | este |

Una regla práctica de tres preguntas. ¿Es una **preferencia mía**? Instrucciones personales. ¿Es **conocimiento que Claude debe leer**, y que cambia? Proyecto. ¿Es un **procedimiento** que debe seguirse igual cada vez? Skill. ¿Son **varias piezas** que se reparten juntas? Plugin.

> **Laboratorio interactivo: ¿Instrucción, proyecto, skill o plugin?**
>
> Ocho situaciones de trabajo de la empresa ficticia. Para cada una, elige dónde va: instrucciones personales, proyecto, skill o plugin. Después de cada elección verás la recomendación y el porqué, y al final cuántas coinciden.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html#14-lab-2

## Documentación oficial: skills y plugins

- [Qué son las skills](https://support.claude.com/en/articles/12512176-what-are-skills): tipos de skills, cómo las carga Claude y dónde se administran.
- [Usar skills en Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude): activarlas, subirlas, compartirlas y publicarlas en la organización.
- [Cómo crear skills personalizadas](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills): estructura del archivo, límites y buenas prácticas.
- [Visión general de las skills](https://claude.com/docs/skills/overview): la entrada de la documentación de claude.com.
- [Plugins](https://claude.com/docs/plugins/overview): qué trae un plugin, cómo se agrega y dónde funciona.
- [Administrar plugins de la organización](https://claude.com/docs/plugins/admin): disponibilidad, mercados y revisión.
- [Compartir y publicar plugins](https://claude.com/docs/plugins/share) y [escaneo de seguridad](https://claude.com/docs/plugins/scanning): quién los ve y cómo se revisan.

La idea clave: **Lo que tu equipo sabe hacer bien se escribe una vez como skill y lo usa todo el mundo.**

### Pruébate

- **¿Por qué Claude no carga todas las skills enteras desde el principio?**
  Respuesta: Por la divulgación progresiva: ve solo el nombre y la descripción, carga las instrucciones de la skill que coincide con el pedido y abre los archivos de apoyo solo si hacen falta. Así no llena su memoria de trabajo.
- **¿Qué campo de una skill decide si Claude la usa y qué límite tiene?**
  Respuesta: La descripción: dice cuándo usarla y puede tener hasta 1.024 caracteres. El nombre tiene hasta 64 y coincide con el nombre de la carpeta.
- **¿Qué diferencia hay entre «Installed by default» y «Required»?**
  Respuesta: En la primera la skill o el plugin ya está instalado y la persona puede apagarlo; en la segunda siempre está activo y no se puede apagar ni quitar.
- **¿Qué controla el escaneo de seguridad de skills y plugins, y en qué plan está?**
  Respuesta: Revisa lo que viene de terceros: lo seguro se instala, lo riesgoso lleva un aviso y lo malicioso se bloquea. Es de Enterprise, está en beta y no está disponible con CMEK, retención cero ni HIPAA.
- **¿Los controles de Anthropic cubren un plugin que subes tú desde un zip?**
  Respuesta: No: la validación y el escaneo son de los plugins del directorio. Uno que agregas por dirección o subes tú solo se instala de una fuente de confianza.
- **Los manuales del área, que cambian cada mes, ¿van en una skill o en un proyecto?**
  Respuesta: En un proyecto: son conocimiento que Claude lee y que se reemplaza. La skill guarda el procedimiento, no los datos que cambian.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un archivo **.zip** y por qué una carpeta comprimida debe tener la carpeta de la skill en la raíz?
   Pista: busca «cómo crear un archivo zip» y «estructura de carpetas dentro de un zip».
2. ¿Qué es **YAML** y por qué los dos campos del principio de SKILL.md van entre líneas de guiones?
   Pista: busca «YAML front matter explicación sencilla».
3. ¿Qué es **Markdown** y por qué se usa para escribir instrucciones?
   Pista: busca «guía básica de Markdown».
4. ¿Qué es un **repositorio de Git** y qué significa agregar un plugin desde uno?
   Pista: busca «qué es un repositorio Git para no programadores».

### Para saber más

- [Agent Skills: la especificación abierta (inglés)](https://agentskills.io) · especificación
- [«Cómo construir un arnés»: instrucciones, skills y herramientas de un agente](https://aaramirez.github.io/arneses/) · curso hermano
- [«Agentes personales»: construir un agente propio](https://aaramirez.github.io/agentes-personales/) · curso hermano
