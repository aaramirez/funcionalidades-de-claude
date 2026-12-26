---
titulo: "¿Qué uso para qué? La gran comparación"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 32 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# ¿Qué uso para qué? La gran comparación

*Después de treinta y un capítulos, este es el mapa de todo lo que Claude ofrece, puesto lado a lado: qué sirve para guardar contexto, qué para crear, qué para conectar, qué para delegar y qué para construir, con el plan y el estado de cada cosa. Termina con diez casos de la empresa ficticia resueltos de punta a punta, de un área a otra. Harás dos laboratorios, un árbol de decisión y una tabla que se filtra, y dos prácticas de lectura de la documentación oficial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html.

Quien llega al final de este curso tiene un problema agradable: hay más de sesenta funcionalidades y casi todas parecen servir para casi todo. Este capítulo no explica nada nuevo; las ordena. Cada funcionalidad ya tuvo su capítulo, y aquí se compara con las demás por lo que más importa al elegir: qué hace, en qué plan está, en qué estado está y dónde se lee su documentación. Los datos salen de la documentación oficial de Anthropic y reflejan el estado al 21 de diciembre de 2026.

**Actualizado al 21 de diciembre de 2026.** Una advertencia, una sola vez: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026, Claude cambia cada semana y la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Las reglas del árbol de decisión y los casos son una explicación del curso, no una recomendación oficial de Anthropic.

## El mapa completo: cada funcionalidad del curso en una sola tabla con su plan, su estado y su documentación

El orden de la tabla sigue cinco verbos, más una fila de base y otra de gobierno: **guardar** contexto, **crear**, **conectar**, **delegar** y **construir**. «Estado» usa las etiquetas que Anthropic pone: *estable* (disponible en general, sin etiqueta de beta en su documentación; «estable, con cautela» quiere decir que las páginas oficiales no coinciden entre sí), *beta* (funciona pero puede cambiar), *vista previa* (*research preview*, más experimental) y *retirado*. La columna «Planes» resume lo que dicen las páginas oficiales; el detalle de cada plan está en el [capítulo 2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html). Siglas que aparecen en la tabla: **API** (*application programming interface*, la puerta para que un programa use a Claude), **SDK** (*software development kit*, un kit para programar con ella), **MCP** (*Model Context Protocol*, el protocolo de los conectores), **IDE** (*integrated development environment*, el editor donde se programa), **PR** (*pull request*, una propuesta de cambio de código) y **TI** (tecnologías de la información). Y los nombres de funciones que quizá no conozcas todavía: **Whiteboards** (pizarras compartidas donde Claude arma esquemas con formas y flechas), **Meetings** (Claude entra a una reunión de Google Meet y toma notas), **Remote Control** (*control remoto*: dirigir desde otro aparato una sesión de Claude Code que corre en tu computadora), **Code Review** (revisión automática de cada propuesta de cambio de código), **3D Builds** (*construcciones en 3D*: Claude diseña un objeto físico como un modelo que puedes probar y exportar para imprimirlo), **Claude apps gateway** (*puerta de enlace*: un servicio que tu organización aloja entre Claude Code y su nube), **PR Steward** (*mayordomo de propuestas*: empuja arreglos cuando una propuesta falla sus pruebas o tiene conflictos), **GitHub Actions** (el sistema de automatización de GitHub, que lanza a Claude Code cuando ocurre algo en el repositorio), **CLAUDE.md** (el archivo de instrucciones que Claude Code lee al empezar), **caché de prompts** (*prompt caching*: pagar menos por la parte repetida de un pedido) y **Agent Skills** (las skills del capítulo 14, usadas desde la API). Que una función esté «estable» en la documentación no significa que tu organización la haya activado: en Team y Enterprise, el propietario decide.

| Tipo | Funcionalidad | Planes | Estado | Documentación |
|---|---|---|---|---|
| Base | [Selector de modelos y esfuerzo](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings) |
| Guardar contexto | [Instrucciones para Claude](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/10185728-use-claude-s-personalization-features) |
| Guardar contexto | [Memoria](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) |
| Guardar contexto | [Búsqueda en chats anteriores](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) | Pro/Max/Ultra, Team, Enterprise | estable | [oficial](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context) |
| Guardar contexto | [Chats incógnito](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/12260368-use-incognito-chats) |
| Guardar contexto | [Proyectos clásicos](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/9517075-what-are-projects) |
| Guardar contexto | [Proyectos (nueva versión con coordinador)](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html) | Pro/Max/Ultra, Team, Enterprise | beta | [oficial](https://support.claude.com/en/articles/18672918) |
| Guardar contexto | [Skills](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/12512176-what-are-skills) |
| Guardar contexto | [Plugins](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) | Todos | estable | [oficial](https://claude.com/docs/plugins/overview) |
| Guardar contexto | [CLAUDE.md y memoria de Claude Code](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) | Pro/Max/Ultra, Team, Enterprise, API | estable | [oficial](https://code.claude.com/docs/en/memory) |
| Crear | [Subir archivos e imágenes](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/8241126-upload-files-to-claude) |
| Crear | [Crear y editar archivos (Excel, Word, PowerPoint, PDF)](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude) |
| Crear | [Búsqueda web](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/10684626-enable-and-use-web-search) |
| Crear | [Research (investigación profunda)](https://aaramirez.github.io/funcionalidades-de-claude/05-buscar-e-investigar.html) | Pro/Max/Ultra, Team, Enterprise | estable | [oficial](https://support.claude.com/en/articles/11088861-use-research-on-claude) |
| Crear | [Modo voz](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/11101966-use-voice-mode) |
| Crear | [Artefactos](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) |
| Crear | [Claude Docs](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) | Todos | estable (con cautela) | [oficial](https://support.claude.com/en/articles/16923645-get-started-with-claude-docs) |
| Crear | [Claude Sheets](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) | Todos, incluido Free (en la mayoría de las Enterprise, activada por defecto desde el 6-ene-2027) | estable | [oficial](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets) |
| Crear | [Claude Slides](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) | Todos | estable (con cautela) | [oficial](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them) |
| Crear | [Claude Whiteboards](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) | Todos (en Free no se comparten; en la mayoría de las Enterprise, activada por defecto desde el 6-ene-2027) | estable | [oficial](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards) |
| Crear | [Claude Design](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html) | Todos | estable (con cautela) | [oficial](https://support.claude.com/en/articles/14604416-get-started-with-claude-design) |
| Crear | [Claude Motion](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html) | Team, Enterprise | estable | [oficial](https://support.claude.com/en/articles/17454997) |
| Crear | [Claude Data](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html) | Pro/Max/Ultra, Team, Enterprise | estable | [oficial](https://support.claude.com/en/articles/17454700-get-started-with-claude-data) |
| Crear | [Claude 3D Builds](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html) | Pro, Max, Ultra | beta | [oficial](https://support.claude.com/en/articles/19151300-get-started-with-claude-3d-builds) |
| Conectar | [Conectores (directorio)](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) |
| Conectar | [Conectores personalizados (MCP remoto por URL)](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) | Todos | estable | [oficial](https://claude.com/docs/connectors/custom/add-unlisted) |
| Conectar | [Extensiones de escritorio y servidores MCP locales](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop) |
| Conectar | [Conectores de Google Workspace (Gmail, Calendar, Drive)](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) |
| Conectar | [Conector de Microsoft 365](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) | Todos | estable | [oficial](https://support.claude.com/en/articles/15183774-connect-to-microsoft-365) |
| Conectar | [Claude para Excel](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) | Pro, Max, Team, Enterprise (Ultra no confirmado) | estable | [oficial](https://claude.com/docs/office-agents/excel) |
| Conectar | [Claude para Word](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) | Pro, Max, Team, Enterprise (Ultra no confirmado) | estable | [oficial](https://claude.com/docs/office-agents/word) |
| Conectar | [Claude para PowerPoint](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) | Pro, Max, Team, Enterprise (Ultra no confirmado) | estable | [oficial](https://claude.com/docs/office-agents/powerpoint) |
| Conectar | [Claude para Outlook](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) | Pro, Max, Team, Enterprise (Ultra no confirmado) | estable | [oficial](https://claude.com/docs/office-agents/outlook) |
| Conectar | [Claude en Google Docs, Sheets y Slides](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) | Pro/Max/Ultra, Team, Enterprise | beta | [oficial](https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides) |
| Conectar | [Claude en Chrome](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) | Pro/Max/Ultra, Team, Enterprise | estable | [oficial](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) |
| Conectar | [Navegador integrado](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) | Pro/Max/Ultra, Team, Enterprise | estable | [oficial](https://claude.com/docs/cowork/built-in-browser) |
| Conectar | [Navegador en la nube](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) | Pro/Max/Ultra | beta | [oficial](https://support.claude.com/en/articles/18442783-use-the-cloud-browser-in-claude) |
| Conectar | [Uso de la computadora (computer use)](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) | Pro/Max/Ultra (estable); Team y Enterprise (beta, lo activa un propietario) | estable en Pro/Max/Ultra; beta en Team y Enterprise | [oficial](https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork) |
| Delegar | [Cowork (tareas de varios pasos)](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html) | Pro/Max/Ultra; Team y Enterprise solo con el Claude unificado activado | estable | [oficial](https://claude.com/docs/cowork/overview) |
| Delegar | [Tareas programadas de Cowork](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html) | Pro/Max/Ultra, Team, Enterprise | estable | [oficial](https://claude.com/docs/cowork/scheduled-tasks) |
| Delegar | [Claude Duet](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html) | Pro/Max/Ultra y Team (estable); Enterprise: beta privada | estable; beta privada en Enterprise | [oficial](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) |
| Delegar | [Dispatch](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html) | Ninguno | retirado | [oficial](https://support.claude.com/en/articles/13947068-what-happened-to-dispatch-in-claude-cowork) |
| Delegar | [Claude Tag (Claude en Slack)](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html) | Team, Enterprise | estable | [oficial](https://claude.com/docs/claude-tag/overview) |
| Delegar | [Claude Meetings](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html) | Team, Enterprise | beta | [oficial](https://support.claude.com/en/articles/18325154-use-claude-meetings) |
| Delegar | [Claude Code (terminal, IDE, escritorio, web)](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) | Pro/Max/Ultra, Team, Enterprise, API | estable | [oficial](https://code.claude.com/docs/en/overview) |
| Delegar | [Claude Code en la web (sesiones en la nube)](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) | Pro/Max/Ultra, Team; Enterprise con un asiento que incluya Claude Code | estable | [oficial](https://code.claude.com/docs/en/claude-code-on-the-web) |
| Delegar | [Remote Control (de Claude Code)](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) | Pro/Max/Ultra; Team y Enterprise si el propietario lo habilita | estable | [oficial](https://code.claude.com/docs/en/remote-control) |
| Delegar | [Tareas programadas de Claude Code (/schedule)](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html) | Pro/Max/Ultra, Team, Enterprise | vista previa | [oficial](https://code.claude.com/docs/en/scheduled-tasks) |
| Delegar | [Vista de agentes (agent view)](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html) | Pro/Max/Ultra, Team, Enterprise | vista previa | [oficial](https://code.claude.com/docs/en/agent-view) |
| Delegar | [Claude Code en GitHub Actions](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html) | Pro/Max/Ultra, Team, Enterprise, API | estable | [oficial](https://code.claude.com/docs/en/github-actions) |
| Delegar | [Code Review (servicio gestionado)](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html) | Team, Enterprise | estable | [oficial](https://code.claude.com/docs/en/code-review) |
| Delegar | [PR Steward](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html) | Team, Enterprise | beta | [oficial](https://code.claude.com/docs/en/pr-steward) |
| Delegar | [Permisos y modos de Claude Code](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) | Pro/Max/Ultra, Team, Enterprise, API | estable | [oficial](https://code.claude.com/docs/en/permissions) |
| Construir | [Claude API (Messages)](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) | API | estable | [oficial](https://platform.claude.com/docs/en/api/overview) |
| Construir | [Modelos y precios de la API](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) | API | estable | [oficial](https://platform.claude.com/docs/en/about-claude/pricing) |
| Construir | [API de lotes (Batch) y caché de prompts](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) | API | estable | [oficial](https://platform.claude.com/docs/en/build-with-claude/batch-processing) |
| Construir | [Uso de herramientas (tool use)](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html) | API | estable | [oficial](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) |
| Construir | [Conector MCP de la API](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html) | API | beta | [oficial](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) |
| Construir | [Agent Skills en la API](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html) | API | estable | [oficial](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) |
| Construir | [Claude Agent SDK](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html) | API | estable | [oficial](https://code.claude.com/docs/en/agent-sdk/overview) |
| Construir | [Claude Managed Agents](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html) | API | beta | [oficial](https://platform.claude.com/docs/en/managed-agents/overview) |
| Construir | [Claude en Bedrock, Google Cloud y Microsoft Foundry](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html) | API | estable | [oficial](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock) |
| Construir | [Protocolo MCP](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html) | API | estable | [oficial](https://modelcontextprotocol.io/docs/getting-started/intro) |
| Gobernar | [Consola de administración (Team y Enterprise)](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) | Team, Enterprise | estable | [oficial](https://support.claude.com/en/articles/18926031-find-your-way-around-organization-settings) |
| Gobernar | [Grupos y límites de gasto (Enterprise)](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) | Enterprise | estable | [oficial](https://support.claude.com/en/articles/13799932-manage-groups-and-group-spend-limits-on-enterprise-plans) |
| Gobernar | [Retención de datos y exportación de la organización](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) | Enterprise (retención personalizada); exportación en Team y Enterprise | estable | [oficial](https://support.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans) |
| Gobernar | [Claude apps gateway](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) | Organizaciones que usan Claude Code por una nube | estable | [oficial](https://code.claude.com/docs/en/claude-apps-gateway) |

**Sobre «estable (con cautela)».** Docs, Slides y Design aparecen así porque las páginas oficiales no coinciden: el artículo de Docs todavía dice «beta», y Slides y Design figuran como beta en una nota de noviembre y como disponibles en general en una de diciembre. El curso las trata como estables y en todos los planes, pero conviene mirar la etiqueta vigente antes de depender de ellas. Claude Data, en cambio, es de Pro hacia arriba. **Uso de la computadora** y **Duet** cambian de estado según el plan: por eso su fila tiene dos etiquetas.

*Diagrama: **El mapa por verbos.** Cinco columnas con un verbo cada una. Guardar: instrucciones, memoria, proyectos, skills y plugins. Crear: archivos, artefactos, Docs, Sheets, Slides, Design. Conectar: conectores, complementos de Office y Google, Chrome, navegador y computadora. Delegar: Cowork, tareas programadas, Duet, Tag, Meetings y Claude Code. Construir: la API, el SDK, Managed Agents y las nubes. Una banda debajo dice que el modelo es el mismo en todas.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-diagrama-1))

### Práctica (en el navegador): Compara la etiqueta oficial con la de la tabla

No necesitas cuenta de Claude. Abre la página oficial [Funciones en beta y vista previa disponibles](https://support.claude.com/en/articles/14503520-available-beta-and-research-preview-features) y la tabla de este capítulo.

1. Elige cinco funcionalidades de la tabla que estén en «beta» y busca cada una en la página oficial.
2. Anota las que aparecen en la lista oficial y las que no.
3. Escribe qué riesgo concreto tendría para la empresa ficticia usar cada una en un trabajo que se repite todos los meses.

**Qué observar:** que la etiqueta puede cambiar de una semana a otra, y que «beta» no significa «no sirve», sino «puede cambiar». Anota la fecha de la página oficial: manda sobre la tabla.

## Guardar contexto: instrucciones, memoria, proyecto, skill y plugin

Guardar contexto es no repetir lo que ya dijiste. Las cinco formas se distinguen por **quién escribe, quién lo ve y qué tan grande es**.

|  | Qué guarda | Quién lo escribe | Quién lo usa | Cuándo conviene |
|---|---|---|---|---|
| Instrucciones | Cómo quieres que te responda siempre | Tú | Tú | Preferencias que no cambian: tono, idioma, formato |
| Memoria | Hechos que Claude aprende de tus chats | Claude, con tu control | Tú | Cosas que dijiste una vez y deben recordarse |
| Proyecto | Archivos, instrucciones y chats de un tema | Tú o el equipo | El equipo, si se comparte | Un trabajo con material propio, como los reclamos de Celia |
| Skill | Un método que se carga cuando hace falta | Tú o la organización | Quien tenga acceso | Una receta repetible: `respuesta-a-reclamos` |
| Plugin | Skills y conectores empaquetados | Quien lo arma | Quien lo instale | Entregar un paquete a todo un equipo |

Una regla práctica del curso: lo que **cambia** va en la memoria; lo que **no cambia** va en las instrucciones; lo que es **material de un tema** va en un proyecto; lo que es **un método** va en una skill; y lo que hay que **repartir a muchos** va en un plugin. Los capítulos [4](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html), [6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html), [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html) y [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) los desarrollan.

## Crear: respuesta, archivo, artefacto, Docs, Sheets, Slides, Whiteboards, Design, Motion y Data

Crear se distingue por **qué le queda en las manos a quien lo pidió**.

|  | Qué obtienes | Quién puede editarlo | Estado | Ejemplo en la empresa ficticia |
|---|---|---|---|---|
| Respuesta | Texto en la conversación | Nadie: se copia | Estable | Una duda rápida |
| Archivo (Excel, Word, PowerPoint, PDF) | Un archivo que descargas | Tú, en tu programa | Estable | El informe semanal de Celia |
| Artefacto | Una mini-aplicación o documento junto al chat | Tú y quien lo comparta | Estable | Un tablero de reclamos |
| Claude Docs | Un documento vivo con pestañas | El equipo, con Claude | Estable (con cautela) | Un procedimiento compartido |
| Claude Sheets | Una hoja de cálculo nativa | El equipo | Estable | Cuentas simples en equipo |
| Claude Slides | Una presentación editable | Tú | Estable (con cautela) | La reunión de cierre |
| Claude Whiteboards | Una pizarra compartida | El equipo | Estable | Un flujo dibujado en equipo |
| Claude Design | Prototipos y una página | Tú | Estable (con cautela) | Un prototipo de pantalla |
| Claude Motion | Una animación corta exportable | El equipo | Estable | Un explicador de dos minutos |
| Claude Data | Tableros y preguntas sobre datos | El equipo de datos | Estable | Las cifras de Finanzas |
| Claude 3D Builds | Un modelo 3D de un objeto, con piezas y pasos | Tú | Beta | Un soporte a medida para un equipo |

Para elegir: si solo necesitas **una respuesta**, queda en el chat; si necesitas **un archivo** para mandarlo o imprimirlo, pide un archivo; si necesitas **algo que se use** (que se pueda tocar, filtrar o compartir), un artefacto; y si necesitas **que el equipo lo escriba junto**, Docs, Sheets o Whiteboards. Los capítulos [8](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html), [9](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html), [10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) (Docs, Sheets, Slides y Whiteboards) y [11](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html) (Design, Motion, Data y 3D Builds) lo explican.

## Conectar: conector, extensión, complemento de Office, Google, Chrome, navegador y uso de la computadora

Conectar se distingue por **por dónde llega Claude a tus datos**. La regla del [capítulo 18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) vale para todo: del más preciso al menos preciso.

|  | Por dónde llega | Qué necesita | Riesgo principal |
|---|---|---|---|
| Conector | El canal oficial con la aplicación | Que la aplicación esté en el directorio o la agregues | Permisos de más |
| Extensión de escritorio y MCP local | Tu computadora | Claude Desktop abierto | Código local que instalas |
| Complemento de Office | Dentro de Excel, Word, PowerPoint u Outlook | Que el administrador lo habilite | Ediciones sobre el archivo real |
| Google Docs, Sheets y Slides | Una barra lateral (beta) | El complemento instalado | Ediciones en el lugar |
| Claude en Chrome | Tu Chrome, con tus sesiones | La extensión | Ver páginas tras tu inicio de sesión |
| Navegador integrado | Un panel de Claude Desktop | La app abierta | Sesiones guardadas e instrucciones escondidas |
| Uso de la computadora | Tu pantalla | Mac o Windows, con permiso por aplicación | Sin aislamiento, capturas a la vista |

Los capítulos [13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) y [15](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) desarrollan los primeros cuatro.

## Delegar: chat, Cowork, tarea programada, Duet, Tag, Meetings y Claude Code

Delegar se distingue por **quién da el primer paso y cuánto tiempo trabaja solo**. Es una escalera de autonomía: cuanto más sube, más cosas hace Claude sin ti y más importa decirle los límites.

|  | Quién da el primer paso | Qué entrega | Dónde corre | Límites que pones |
|---|---|---|---|---|
| Chat | Tú, con una pregunta | Una respuesta | La conversación | El propio pedido |
| Cowork | Tú, con una meta | Un archivo terminado | Nube, o tu computadora con la app abierta | Modo de permiso, carpetas |
| Tarea programada | El reloj | Un resultado por corrida | Nube, o tu computadora | Instrucciones y modo |
| Duet | El agente | Resumen, borradores, trabajos | Su propia computadora en la nube | Reglas y aprobaciones |
| Claude Tag | Alguien que lo menciona en Slack | Una respuesta o un trabajo | Una caja aislada | Canales y tope de gasto |
| Meetings | La invitación a una reunión | Notas, acciones, documentos | Google Meet | El administrador |
| Claude Code | Tú, en el repositorio | Cambios de código, pruebas | Tu máquina o la nube | Permisos y modos |

*Diagrama: **La escalera de autonomía.** Siete peldaños de abajo arriba: una pregunta en el chat, un archivo pedido, una tarea de varios pasos con Cowork, una tarea programada, un agente proactivo (Duet), Claude Code sobre un repositorio y un agente propio hecho con la API. A la derecha, una flecha «más autonomía, más límites que decir». A la izquierda, quién da el primer paso: tú, tú, tú, el reloj, el agente, tú, tu código.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-diagrama-3))

Los capítulos [17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html), [19](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html), [16](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html) y [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) los desarrollan. Dos puntos de cuidado: **Dispatch fue retirado el 11 de diciembre de 2026**; sus reemplazos oficiales son los proyectos nuevos y Cowork en la nube. Y **Remote Control es de Claude Code**, no de Cowork.

## Construir: Claude Code, la API, el Agent SDK, Managed Agents y las nubes

Construir se distingue por **qué estás armando**: tu propio trabajo, un producto o un agente.

|  | Qué construyes | Quién paga | Dónde corre | Estado |
|---|---|---|---|---|
| Claude Code | Código propio, con ayuda | Suscripción o API | Tu máquina o la nube | Estable |
| La API (Messages) | Un producto que usa Claude | Por uso | Tu aplicación | Estable |
| Uso de herramientas y MCP | Que el producto actúe | Por uso | Tu aplicación | Estable |
| Agent SDK | Un agente propio con el motor de Claude Code | Por uso | Tu proceso | Estable |
| Managed Agents | Un agente alojado por Anthropic | Por uso | Anthropic | Beta |
| Nubes (Bedrock, Google Cloud, Foundry) | La API dentro de tu nube | Tu proveedor | Esa nube | Estable |

La decisión de fondo es si necesitas **una persona usando Claude** (las apps y Claude Code) o **un programa que usa Claude** (la API). Los capítulos [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) a [28](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html) lo desarrollan. Cómo elegir, además, entre muchas funciones para una misma tarea es lo que el árbol siguiente automatiza.

*Diagrama: **El árbol de decisión.** Cuatro preguntas en cadena: qué quieres lograr, dónde están los datos, para quién es y qué plan tienes. De la primera salen diez verbos (recordar, entender, crear un documento, armar una herramienta, usar mis aplicaciones, delegar, repetir, adelantarse, código, producto). Un cuadro dice «la primera regla que coincide gana». Al final, un resultado con la funcionalidad recomendada, una alternativa y el enlace a su documentación; si el plan no la tiene, se pasa a la alternativa.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-diagrama-2))

> **Laboratorio interactivo: El árbol de decisión**
>
> Responde cuatro preguntas: qué quieres lograr, dónde están los datos (incluida la opción «en Slack»), para quién es y qué plan tienes. Con «que se adelante y me avise» sale Duet, y Claude Tag solo si la pregunta viene de un canal de Slack. El laboratorio busca la primera regla que coincide y muestra la funcionalidad recomendada, la alternativa, el estado de cada una, el enlace al capítulo y a la documentación oficial. Si la recomendada no está en tu plan, el resultado pasa a la alternativa y te avisa. Las reglas son una explicación del curso y los planes y estados son del 21-12-2026.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-lab-1

> **Laboratorio interactivo: La tabla completa filtrable**
>
> Filtra las funcionalidades por plan, superficie, estado, tipo o grupo de la empresa ficticia, y mira cuántas quedan. Con el filtro de grupo solo aparece lo que Irene decidió: lo que no se menciona en el ejemplo figura como «no definido», no como prohibido. Prueba, por ejemplo, el grupo «Técnicos» y compara con «Desarrollo»: la lectura te recuerda que Germán está en el piloto de Duet y en Técnicos, y que por eso tiene Duet aunque Técnicos no tenga Cowork. Los datos son del 21-12-2026.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-lab-2

*Diagrama: **Las cuatro etiquetas.** Cuatro columnas: estable (disponible en general, por ejemplo la memoria, los artefactos o Sheets), beta (puede cambiar, por ejemplo 3D Builds, Meetings y el navegador en la nube), vista previa (más experimental, por ejemplo la vista de agentes de Claude Code) y retirado (por ejemplo Dispatch, desde el 11 de diciembre de 2026). Debajo de cada una, qué conviene hacer: usarla, probarla sin depender de ella, mirarla de lejos y migrar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-diagrama-4))

## Diez casos de la empresa ficticia resueltos de punta a punta, de un área a otra

Los diez casos usan a las cinco personas del curso. Cada uno dice qué se eligió, por qué, y qué quedó fuera. Todos los datos son inventados, y la empresa es una empresa de servicios ficticia con 800 empleados, 150.000 clientes activos, 90 agentes de atención y 120 técnicos.

**Caso 1. Celia redacta respuestas a reclamos.** Celia Bastidas, supervisora de atención, recibe tres reclamos: R1, un cobro doble de US$30; R2, una visita perdida el 9 de diciembre; R3, un cambio de precio de US$30 a US$36. Eligió un **proyecto** llamado «Atención: reclamos», con la política y las respuestas modelo, y una **skill** `respuesta-a-reclamos` que fija el método. No usó memoria: el material es de un tema, no de ella. Quedó fuera la API, que sería para automatizar las respuestas hacia los clientes sin pasar por una persona.

**Caso 2. Celia arma el informe semanal.** Los contactos de la semana del 7 al 13 de diciembre suman 9.300: teléfono 4.650 (50 %), chat 3.255 (35 %) y correo 1.395 (15 %). Eligió **Cowork**, con el conector de Microsoft 365 (OneDrive) para leer los contactos y guardar el informe, y una **tarea programada** cada lunes a las 9:00. Cowork porque es una meta con un archivo de salida; programada porque se repite; y OneDrive en lugar de una carpeta de su disco porque así la tarea corre el lunes a las 9:00 aunque su computadora esté apagada. Quedó fuera Duet: Celia no está en el piloto.

**Caso 3. Óscar revisa los cobros de noviembre.** La empresa facturó US$4,50 M y cobró US$4,23 M (94 %); hay 9.000 clientes en mora (6 %), unos US$270.000. Óscar Lizarazo, analista de finanzas, usa **Claude para Excel** con el conector de Microsoft 365 para trabajar sobre el libro de cobros. Quedó fuera Claude Data, porque el libro es suyo y no un número que otros vayan a citar.

**Caso 4. Óscar necesita una cifra que otros van a citar.** Los ingresos mensuales recurrentes certificados son US$4,50 M, y los no certificados US$4,62 M; la diferencia, US$120.000, son 4.000 facturas reemitidas a US$30. Eligió **Claude Data** con una **consulta certificada**, la única que el equipo de datos aprobó, y es de Finanzas. Si usara un archivo cualquiera, nadie sabría cuál de las dos cifras es la oficial.

**Caso 5. Óscar prepara el presupuesto de 2027.** Quiere ver cómo cambia el presupuesto si cambia el supuesto de cancelaciones. Eligió **Claude para Excel**, porque ajusta supuestos conservando las fórmulas, y **Research** solo para contrastar el supuesto con fuentes públicas. Los resultados los revisa él: Claude no decide el presupuesto.

**Caso 6. Germán revisa su día desde la calle.** Germán Toledo coordina 120 técnicos que hacen unas 9.000 visitas al mes. Desde el móvil usa **Duet** (el piloto de 10 personas) por su resumen matinal, y el **modo de voz** de la app de Claude cuando tiene las manos ocupadas. Quedó fuera Cowork: su grupo, Técnicos, no lo tiene activado.

**Caso 7. Germán quiere consultar el portal de un proveedor.** El portal no tiene conector. La escalera del capítulo 18 diría «navegador integrado», pero ese camino no está activado para Técnicos. La decisión de hoy es que lo siga haciendo él, o que Irene evalúe una excepción. Es un buen ejemplo de que la mejor funcionalidad técnica no siempre es la disponible.

**Caso 8. Adrián corrige un error y revisa un PR.** Adrián Cuéllar, desarrollador backend, tiene un error en `proximaFechaDeCobro`, en `src/facturacion/fechas.ts` del repositorio `portal-clientes`. Usa **Claude Code**, que lee el repositorio, reproduce el error y propone la corrección con pruebas. La revisión del PR #128, «Descuento por pago anticipado», que tiene 3 errores, se pide con `/code-review`. La migración de 30 módulos de `clienteHttpViejo` a `fetch` se reparte en paralelo. Ninguna de las apps de chat sirve para esto.

**Caso 9. Adrián calcula el costo de una API.** Para resumir los 40.000 contactos al mes, con unos 2.500 **tokens** de entrada y 500 de salida cada uno (un *token* es un trozo de texto, más o menos una palabra corta, en que el modelo cuenta lo que lee y escribe), hacen 100 M de entrada y 20 M de salida. El costo mensual sería de US$20 con Haiku 5.5, US$400 con Sonnet 5.6, US$800 con Opus 5.6 y US$1.600 con Fable 5.2; con la **API de lotes** (*Batch*), la mitad. Eligió la **API**, porque es un programa que usa Claude, no una persona.

**Caso 10. Irene decide qué activar.** Irene Castaño, de seguridad y gobierno, tiene 800 asientos Enterprise a US$20 por asiento al mes, más el uso a tarifa de API. Activó para todos la búsqueda web, la memoria, los artefactos, Docs, Sheets, Slides, los conectores de Microsoft 365 y Slack y los complementos de Office. Cowork, Research y Claude en Chrome, solo para Finanzas, Desarrollo, Seguridad y TI y los supervisores de Atención. Claude Code, solo para Desarrollo y Seguridad y TI; el uso de la computadora, solo para Desarrollo; Tag, en canales de Atención y Desarrollo, con un tope de US$500 al mes; y Meetings, para Finanzas y Seguridad y TI. Duet, en un piloto de 10 personas. Los límites mensuales por persona van de US$15 (Técnicos) a US$200 (Desarrollo), con avisos al 75 % y al 90 %.

La decisión de Irene es el mejor resumen del capítulo: **cada funcionalidad se activa para quien la necesita**, no para todos. Que algo exista en el mapa no quiere decir que deba estar encendido.

*Diagrama: **Quién tiene qué en la empresa ficticia.** Una matriz con los seis grupos en filas (Atención, Técnicos, Finanzas, Desarrollo, Seguridad y TI, Resto) y seis capacidades en columnas (Cowork, Research y Chrome; Claude Code; uso de la computadora; Tag; Meetings; Claude Data). Atención (supervisores) y Finanzas tienen Cowork; Desarrollo y Seguridad y TI tienen Claude Code; solo Desarrollo tiene el uso de la computadora; Atención y Desarrollo tienen Tag; Finanzas y Seguridad y TI tienen Meetings; solo Finanzas tiene Claude Data. Técnicos y Resto solo tienen lo que es para todos.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html#32-diagrama-5))

### Práctica (en el navegador): Elige para un caso de tu propio trabajo, sin datos de la empresa

Abre el laboratorio «El árbol de decisión» de este capítulo y piensa en una tarea de tu trabajo; descríbela con palabras genéricas, sin datos de clientes ni cifras internas. Después abre la documentación oficial de la funcionalidad que te recomiende.

1. Elige las cuatro respuestas del árbol que más se parecen a tu tarea.
2. Abre el enlace de documentación oficial del resultado y responde: ¿en qué plan está, y en qué estado?
3. Mira la alternativa y escribe una frase sobre cuándo la preferirías.

**Qué observar:** si la funcionalidad recomendada está en tu plan y si la página oficial dice lo mismo que el laboratorio. Si no coinciden, manda la página oficial con fecha.

La idea clave: **Para cada tarea hay una funcionalidad que encaja mejor; conocerlas todas es saber elegir.**

### Pruébate

- **¿Qué distingue a una instrucción de la memoria?**
  Respuesta: Las instrucciones las escribes tú y valen siempre; la memoria la va armando Claude con lo que aprende de tus chats, con tu control.
- **¿Cuándo conviene un artefacto y no un archivo?**
  Respuesta: Cuando lo que necesitas se usa y no solo se lee: algo que se toca, se filtra o se comparte. El archivo es para descargar y mandar.
- **¿Por qué se prefiere el conector al navegador y a la pantalla?**
  Respuesta: Porque es el canal oficial con la aplicación: es más rápido y preciso, y deja menos cosas al alcance de Claude.
- **¿Qué cambia entre Cowork y una tarea programada?**
  Respuesta: En Cowork tú das la meta; en la tarea programada el reloj da el primer paso y se repite a la hora fijada.
- **¿Cuándo hace falta la API y no una app de Claude?**
  Respuesta: Cuando quieres que un programa use Claude, y no una persona, por ejemplo resumir 40.000 contactos al mes.
- **¿Por qué Irene no activó todo para todos?**
  Respuesta: Porque cada funcionalidad se activa para quien la necesita; cuanto más autónoma o más amplia, más límites hay que poner.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **árbol de decisión** y por qué se usa en la gestión de una empresa?
   Pista: busca «árbol de decisión qué es ejemplo sencillo».
2. ¿Qué es una **matriz de responsabilidades** (*RACI*, por «responsable, aprobador, consultado e informado») y cómo ayudaría a decidir quién activa cada funcionalidad en una empresa?
   Pista: busca «matriz RACI qué es ejemplo».
3. ¿Qué es el **costo total de propiedad** (*total cost of ownership*) de una herramienta de software?
   Pista: busca «costo total de propiedad software ejemplo».
4. ¿Qué es el **principio de mínimo privilegio** y por qué «activar cada funcionalidad solo para quien la necesita» es una forma de aplicarlo?
   Pista: busca «principio de mínimo privilegio explicación sencilla».

### Para saber más

- [«Adopción de IA»: cómo elegir y desplegar herramientas de IA en una organización](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [«Artefactos interactivos en Claude»: crear y compartir artefactos](https://aaramirez.github.io/artefactos-en-claude/) · curso hermano
- [«Arneses»: qué rodea al modelo cuando trabaja como agente](https://aaramirez.github.io/arneses/) · curso hermano
