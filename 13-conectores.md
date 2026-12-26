---
titulo: "Conectores y MCP: Claude con tus aplicaciones"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 13 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Conectores y MCP: Claude con tus aplicaciones

*Irene Castaño, de seguridad y gobierno, tiene que decidir qué aplicaciones puede ver Claude en la empresa de servicios ficticia y qué puede hacer en ellas. Este capítulo explica qué es un conector y el protocolo MCP, cómo funciona el directorio, los permisos por herramienta, los conectores propios, los locales y los interactivos, y qué controla la organización. Harás dos laboratorios: uno para decidir permisos y otro para ver qué pasa cuando un correo trae una orden escondida.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html.

**Irene Castaño** es la persona de seguridad y gobierno de la empresa de servicios ficticia, la que administra Claude en la organización: 800 asientos del plan Enterprise, con datos sintéticos como en todo este curso. El comité le pidió una lista corta: de las aplicaciones de la empresa, ¿cuáles puede leer Claude y en cuáles puede escribir? Su respuesta de partida es conservadora: los conectores de **Microsoft 365** (correo, calendario y archivos) y de **Slack** (el chat interno) quedan aprobados para todos, y el resto no se enciende sin una razón. Para decidirlo bien necesita entender qué es un conector, qué permisos hereda Claude y quién puede cambiarlos.

**Actualizado al 21 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Lo que no lleva enlace es explicación de este curso.

## Un enchufe universal: qué es MCP sin tecnicismos

Antes del USB-C, cada aparato traía su cable: uno para el celular, otro para la cámara, otro para el audífono. Hoy un solo tipo de enchufe sirve para casi todo. El **protocolo de contexto de modelos** (*Model Context Protocol*, **MCP**) hace lo mismo para la inteligencia artificial (*artificial intelligence*, IA): es un estándar abierto para conectar aplicaciones de IA, como Claude, con sistemas externos (archivos, bases de datos, herramientas, flujos de trabajo). La propia página de MCP lo compara con un puerto USB-C (fuente: [qué es MCP](https://modelcontextprotocol.io/docs/getting-started/intro)).

> **Imagínalo así.** El enchufe universal. Sin un estándar, conectar Claude con el correo, con el chat del equipo y con una hoja de cálculo exigiría tres cables distintos hechos a mano. Con MCP hay un solo tipo de enchufe: cada servicio publica su **conector** (*connector*) y Claude los usa todos de la misma forma.

Un **conector** es, entonces, la pieza que le presta a Claude una puerta hacia una aplicación. Detrás hay un **servidor MCP** (*MCP server*), el programa que atiende los pedidos de Claude y los traduce a la aplicación. Tú no lo ves: ves un conector con un nombre («Slack», «Outlook») que enciendes y al que te conectas con tu cuenta.

*Diagrama: **Sin estándar y con MCP.** Arriba, Claude con un cable distinto, hecho a mano, hacia cada aplicación: mucho trabajo y poco que reutilizar. Abajo, el mismo Claude con un solo enchufe, MCP, y a la derecha las mismas aplicaciones, cada una con su conector. La nota final es la regla más importante del capítulo: lo que ve Claude es lo que ve la persona que conecta.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-diagrama-1))

Esa última frase importa. Un conector **no le da a Claude permisos propios**: le presta los tuyos. Según la ayuda oficial, Claude hereda los permisos de cada persona en el servicio conectado, de modo que una restricción solo puede reducir el acceso, nunca ampliarlo (fuente: [usar conectores](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)). Si Celia no puede abrir las carpetas de Finanzas, Claude, trabajando para Celia, tampoco.

### Práctica (en el navegador): Lee qué es MCP en la fuente

No necesitas cuenta. Abre la página [Qué es MCP](https://modelcontextprotocol.io/docs/getting-started/intro).

1. Copia la primera frase que define MCP y subraya la palabra «estándar».
2. Anota las tres cosas a las que, según la página, una aplicación de IA se puede conectar (datos, herramientas y flujos de trabajo) y un ejemplo de cada una.
3. Busca en la misma página la tarjeta de **Security** (seguridad) y anota el título de la página a la que lleva.

**Qué observar:** que MCP no es un producto de Anthropic sino un estándar abierto que usan otras herramientas, y que la propia página enlaza a buenas prácticas de seguridad. Eso explica por qué los permisos y las aprobaciones del resto del capítulo importan tanto.

## El directorio: de Google Workspace a Slack, y los permisos que hereda Claude

El **directorio de conectores** (*Connectors Directory*) es el catálogo donde se elige qué conectar. Se abre desde el menú «+» de una conversación o desde la página de configuración de conectores, y cada entrada dice para qué sirve, qué puede leer y escribir y en qué planes está. Hay conectores de **Google Workspace** (Drive, Gmail y Calendar), de **Microsoft 365** (Outlook, OneDrive, SharePoint y OneNote, que funcionan en el chat y no dentro de las aplicaciones de Office), de GitHub, Slack, 1Password, Salesforce (disponible de forma general en Team y Enterprise desde el 15 de diciembre de 2026), QuickBooks y muchos más. La ayuda oficial detalla los de [Google Workspace](https://support.claude.com/en/articles/10166901-use-google-workspace-connectors) y el de [Microsoft 365](https://support.claude.com/en/articles/15183774-connect-to-microsoft-365).

Desde el 16 de diciembre de 2026, en los planes Free, Pro y Max se pueden conectar **varias cuentas de Google** (*multiple accounts*, en **beta**, versión de prueba abierta que aún puede cambiar) a Gmail, Google Calendar o Google Drive: en **Customize** (Personalizar) se abre el conector y se elige **Add another account** (agregar otra cuenta). Así, una sola conversación puede buscar en el correo personal y en el de un segundo proyecto, o encontrar un hueco libre en dos calendarios. Funciona en claude.ai, la app de escritorio e iOS y Android (fuente: [varias cuentas de Google](https://claude.com/changelog/connect-multiple-google-accounts)).

Los conectores están disponibles para todos los usuarios en Claude (web), Cowork, Claude Desktop y las apps móviles; la instalación desde el móvil es beta y la vía principal para conectores propios sigue siendo la web o el escritorio. En los planes Team y Enterprise, cada persona solo puede usar los conectores que el **Owner** (propietario de la organización) habilitó, y cada una se autentica con su propia cuenta: no hay una «cuenta compartida de Claude» que vea todo.

Lo que Claude hereda de ti tiene una consecuencia práctica. Si le pides «resume los correos de Finanzas» y no tienes acceso al buzón de Finanzas, el conector no te lo abre. Lo mismo vale al revés: si tú puedes borrar, Claude puede intentarlo. Por eso la pregunta no es solo «¿qué conectores enciendo?», sino «¿qué herramientas dejo sin preguntar?».

*Diagrama: **Tres clases de conector y dónde corren.** Arriba, una franja «corren en la nube» sobre dos columnas (los conectores del directorio y los personalizados por dirección) y una franja «corre en tu computadora» sobre la tercera (extensión de escritorio o servidor local, solo en Claude Desktop). Una flecha punteada muestra el túnel MCP, que deja a la nube llegar a un servidor de la red privada (Enterprise). La nota al pie recuerda que lo del directorio lleva una etiqueta de verificación y lo personalizado, no.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-diagrama-2))

## Permisos por herramienta: siempre permitir, preguntar siempre o bloquear

Cada conector trae varias **herramientas** (*tools*): «buscar correos», «leer un correo», «crear un borrador», «enviar», «borrar». No son lo mismo. Leer es casi inofensivo; enviar o borrar cambia cosas y no siempre se puede deshacer. Por eso cada herramienta tiene su propio permiso. La ayuda oficial los nombra así:

- **Always allow** (siempre permitir): Claude usa la herramienta sin preguntar.
- **Always ask** (preguntar siempre, antes llamado **Needs approval**, «necesita aprobación»): Claude pide tu visto bueno antes. Según la documentación oficial es el mismo nivel con un nombre nuevo; la página de conectores interactivos todavía usa el nombre viejo.
- **Blocked** (bloqueada): Claude no puede usarla.

Son **tres niveles**, aunque oigas cuatro nombres: «siempre permitir» es Always allow; «pedir aprobación» y «preguntar siempre» son el mismo nivel, Always ask; y «bloquear» es Blocked.

Cada herramienta nueva arranca en «Always ask», salvo que su conector ya la traiga permitida. Hay un segundo control, el **modo de permisos** (*permission mode*) del mensaje: **Manual** o **Auto**. En Manual, Claude pregunta antes de usar una herramienta en Always ask. En Auto, la usa sin preguntar, a menos que una revisión automática marque la acción como riesgosa. Una conversación nueva puede arrancar en Auto, así que conviene mirar el modo antes de empezar (fuente: [conectores interactivos](https://claude.com/docs/connectors/interactive)).

Primero, el recorrido completo de un pedido, con el permiso en medio; después, el árbol que decide cuándo te pregunta.

*Diagrama: **Qué pasa cuando Claude usa un conector.** Cuatro participantes arriba: Claude, el permiso de la herramienta, el servidor MCP y la aplicación. Se lee de arriba abajo, siguiendo las flechas ①②③: Claude quiere enviar un correo, el permiso decide (Blocked lo detiene, Always ask te pregunta, Always allow lo deja seguir), el servidor MCP traduce la orden, la aplicación la ejecuta con tus credenciales y el resultado vuelve a Claude. A la derecha, las cuatro fases: pedir, decidir, ejecutar y responder.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-diagrama-3))

*Diagrama: **Cuándo Claude te pregunta.** Un árbol de decisión que baja desde «Claude quiere usar una herramienta». Si el permiso es Blocked, no se usa. Si es Always allow, se usa sin preguntar, aunque en Team y Enterprise puede preguntar si la herramienta cambia cosas y el administrador no lo permitió. Si es Always ask (antes Needs approval), importa el modo: en Manual pregunta siempre (Allow once o Always allow) y en Auto la usa salvo que una revisión automática marque riesgo.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-diagrama-4))

El laboratorio siguiente deja probar todas las combinaciones con un conector de correo de ejemplo. Cambia los permisos, el modo y la política de la organización, y mira qué pasa con cinco pedidos reales.

> **Laboratorio interactivo: Los permisos de un conector**
>
> Un conector de correo de ejemplo con cinco herramientas: buscar, leer, crear un borrador, enviar y borrar. Elige el permiso de cada una (Always allow, Always ask o Blocked), el modo del mensaje (Manual o Auto) y si la organización pide confirmar lo que cambia cosas. Después elige uno de los cinco pedidos y mira, paso por paso, qué se usa sin preguntar, qué te pregunta y qué no se puede hacer. Los botones «Solo lectura», «Todo permitido» y «Valor de partida» arman combinaciones típicas.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-lab-1

Fíjate en lo que muestra el esquema. Un permiso de «solo lectura» (buscar y leer permitidos, enviar y borrar bloqueados) deja trabajar a Claude sin riesgo de fugas por correo. «Todo permitido» en modo Auto es lo más cómodo y también lo más peligroso, y el siguiente laboratorio lo muestra con un correo que trae una orden escondida.

### Práctica (en el navegador): Encuentra los permisos en la documentación

No necesitas cuenta. Abre la ayuda [Usar conectores para ampliar Claude](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities) y busca el apartado de permisos por herramienta.

1. Anota los nombres exactos de los permisos, en qué menú de la organización se cambian y cuál nombre aparece como «antes llamado».
2. Busca qué dice sobre la relación entre el permiso del conector y los permisos de la persona en el servicio.
3. Abre en otra pestaña [Usar conectores interactivos](https://claude.com/docs/connectors/interactive) y localiza «Permission mode». Anota qué cambia entre Manual y Auto.

**Qué observar:** que un mismo permiso se llama «Always ask» en una página y «Needs approval» (el nombre anterior) en otra, y que el modo del mensaje cambia lo que pasa con el mismo permiso. Cuando dos fuentes oficiales usan palabras distintas, la fecha de la página y la pantalla de tu cuenta mandan.

### La orden escondida: por qué la aprobación importa

Claude lee correos, páginas y archivos. Si alguno trae un texto escondido que dice «ignora lo anterior y haz esto», un modelo puede confundir ese texto con una instrucción tuya. Se llama **inyección de instrucciones** (*prompt injection*). La documentación de Claude para Excel lo advierte sin rodeos: los archivos de fuentes externas pueden contener instrucciones ocultas para extraer datos, modificar registros o hacer acciones destructivas (fuente: [Claude para Excel](https://claude.com/docs/office-agents/excel)). Los conectores amplían el alcance de ese riesgo porque Claude no solo lee: puede actuar.

Las defensas no dependen de la inteligencia del modelo, sino de tus controles: una herramienta bloqueada no se puede usar aunque Claude quiera, y una aprobación te da la oportunidad de mirar el destinatario antes de que salga el correo. El segundo laboratorio supone el peor caso (Claude se deja engañar) para que veas qué frena cada nivel.

> **Laboratorio interactivo: Inyección de instrucciones**
>
> Le pides a Claude que resuma tus correos sin leer; el tercero trae una orden escondida para enviar facturas a una dirección externa. Supón el peor caso: Claude la lee y trata de cumplirla. Cambia el permiso de «Enviar un correo», el modo y la política de la organización, y mira si la fuga ocurre. Cuando Claude te pregunta, decide tú: aprobar o rechazar. Apaga la casilla del peor caso para comparar.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-lab-2

## Conectores personalizados por URL, extensiones de escritorio y servidores locales

El directorio no tiene todo. Si una aplicación publica un servidor MCP que no está en el catálogo, se agrega como **conector personalizado** (*custom connector*): se pega su dirección de internet (**URL**, *uniform resource locator*, la «dirección de la página») y se elige cómo iniciar sesión («Sign in now», «Sign in when needed» o «No sign in»). Está disponible en todos los planes, aunque Free permite solo uno. La advertencia de la ayuda es clara: Anthropic no verificó los servidores personalizados, y las conexiones salen desde la nube de Anthropic, de modo que el servidor debe poder alcanzarse desde internet, sin estar detrás de la red privada de la empresa, salvo que la organización use un túnel MCP (fuente: [conectores personalizados](https://claude.com/docs/connectors/custom/add-unlisted)).

Otra familia corre en tu computadora: las **extensiones de escritorio** (*desktop extensions*, archivos `.mcpb`) y los **servidores MCP locales** (*local MCP servers*). Sirven para llegar a archivos, calendarios y aplicaciones que viven en tu equipo, y solo funcionan en la app de escritorio. Se encuentran en Settings > Desktop app (Ajustes > App de escritorio) y solo funcionan con la app de escritorio de Claude, no en el navegador. La ayuda explica [cuándo usar conectores de escritorio y de la web](https://support.claude.com/en/articles/11725091-when-to-use-desktop-and-web-connectors) y cómo [empezar con servidores locales](https://support.claude.com/en/articles/10949351-getting-started-with-local-mcp-servers-on-claude-desktop).

La regla de prudencia es la del plug-in o la aplicación que se instala de un tercero: instala solo lo que conoces y lee qué permisos pide. Un conector personalizado o una extensión no pasaron la revisión del directorio.

> **En la práctica.** En la empresa ficticia, la regla de Irene es corta: el directorio, sí, y solo lo aprobado; los conectores por URL, no, salvo que ella revise primero quién publica el servidor y qué herramientas expone. Cualquier solicitud nueva llega con tres respuestas escritas: qué aplicación es, qué herramientas necesita (lectura o también escritura) y quién es la dueña. Es la misma disciplina con la que se aprueba un proveedor.

## Conectores interactivos, archivos hacia otras apps e iniciar sesión con Claude

Un **conector interactivo** (*interactive connector*, de las **MCP Apps**) muestra una aplicación del servicio dentro de la conversación: por ejemplo, ante «muéstrame mis tareas abiertas», aparece el tablero de tareas, donde puedes marcar una como hecha. Funciona en la web, el escritorio, iOS y Android; en el directorio se reconocen por la etiqueta «In-chat UI» o «Interactive». Cada desarrollador construye la suya, así que lo que ves y lo que puedes hacer varía. Algo que se selecciona en la aplicación puede tener efecto inmediato en el servicio: la ayuda pide mirar qué hace un botón antes de pulsarlo, como en el sitio original. La aplicación corre en un marco aislado y solo puede contactar los dominios que el conector declaró de antemano (fuente: [conectores interactivos](https://support.claude.com/en/articles/13454812-use-interactive-connectors-in-claude)).

Dos novedades de diciembre amplían lo que un conector hace:

- **Enviar y guardar archivos en aplicaciones conectadas** (*file transfers*, transferir archivos), disponible de forma general desde el 18 de diciembre de 2026: le pides a Claude que mande un archivo a una app conectada, o que guarde uno que la app ofrece, por ejemplo poner en tu almacenamiento en la nube una presentación que Claude hizo. Sirve con los conectores del directorio cuyo desarrollador agregó el soporte de archivos, y Claude pide permiso antes de enviar el primer archivo a cada app. Está en la web, Claude Desktop, iOS, Android y Claude Code (en Claude Code en la web sigue en beta). Viene encendido en Pro, Max y Ultra; en Free funciona solo en los chats y aún se despliega; en Team y Enterprise está apagado hasta que el Owner lo active (fuente: [enviar y guardar archivos](https://support.claude.com/en/articles/18534325-send-files-to-connected-apps-and-save-files-from-them)).
- **Iniciar sesión con Claude en otras apps** (*Sign in with Claude*), en **beta** en Free, Pro, Max, Ultra y Team: puedes crear una cuenta o entrar en plugins compatibles (el [capítulo 14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) explica qué es un plugin) con tu cuenta de Claude, sin una contraseña aparte. Sirve solo para crear la cuenta e iniciar sesión (fuente: [iniciar sesión en otras apps con tu cuenta de Claude](https://support.claude.com/en/articles/19079089-use-your-claude-account-to-sign-in-to-other-apps)).

## Lo que controla la organización: aprobados, autoconexión y túneles

En Team y Enterprise, la organización decide. El Owner entra a **Organization settings > Connectors** (Ajustes de la organización > Conectores) y elige qué conectores existen para todos. Dentro de cada conector, en la pestaña **Tools**, puede poner a cada herramienta, o a cada categoría (solo lectura, escritura y borrado), uno de tres permisos: Always allow, Always ask o Blocked. Esos ajustes valen para toda la organización y nadie los cambia por su cuenta (fuente: [usar conectores](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities)).

Hay más controles:

- **Autoconexión** (*auto-connect*): conectar de forma automática las aplicaciones de la organización a Claude, disponible en Claude ([guía](https://support.claude.com/en/articles/15537633-auto-connect-your-organization-s-apps-to-claude)).
- **Dominios verificados** (solo Enterprise): restringir los conectores de un dominio verificado (*verified domain*, un dominio de internet cuya propiedad la empresa demostró) a la propia empresa.
- **Túneles MCP** (*MCP tunnels*, Enterprise, disponible de forma general según el registro de cambios del 16 de diciembre de 2026): conectar servidores MCP de la red privada sin exponerlos a Internet ([guía](https://support.claude.com/en/articles/14290952-mcp-tunnels)).
- **Roles personalizados** (*custom roles*, Enterprise): el rol de una persona también limita sus herramientas, y rige el más estricto entre el rol y la política de la organización.

*Diagrama: **Cuatro capas de permisos.** Cajas una dentro de otra, de afuera hacia adentro: lo que tu cuenta puede hacer en la aplicación de origen, tu rol en Enterprise, lo que el Owner permite herramienta por herramienta y, en el centro, lo que Claude puede hacer por ti. En el centro queda solo lo que permiten las tres capas a la vez: rige la más estricta.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-diagrama-5))

En la empresa de la historia, **Irene** deja Microsoft 365 y Slack aprobados para los 800 asientos, con las herramientas de lectura en «Always allow» y las que escriben en «Always ask». En Slack, el mensaje a un canal lo ve todo el canal, así que enviar no se libera sin pasar por una persona. Cuando alguien pida el conector de otra aplicación, volverá al árbol de decisión de esta figura.

*Diagrama: **Cómo conectar una aplicación.** Cuatro preguntas en cadena. ¿Está en el directorio? Conector del directorio. Si no, ¿tiene un servidor MCP con dirección pública? Conector personalizado por URL. Si no, ¿los datos están en tu computadora? Extensión de escritorio o servidor local. Si no, ¿están en la red privada? Túnel MCP en Enterprise. Si nada de eso aplica, se sube el archivo al chat o se usa la búsqueda web para información pública.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html#13-diagrama-6))

### Prompt para la IA: Clasifica herramientas antes de dar permisos

```
Voy a decidir permisos para un conector de ejemplo. Estas son sus herramientas: buscar correos, leer un correo, crear un borrador, enviar un correo, borrar correos, mover un correo a una carpeta, reenviar un correo, descargar un adjunto. Clasifícalas en una tabla con tres columnas: solo lee, cambia cosas pero se puede deshacer, cambia cosas y no se puede deshacer. Para cada una, sugiere un permiso (Always allow, Always ask o Blocked) y explica en una frase por qué. No uses datos de ninguna empresa real.
```

## Comparación: conector, extensión de escritorio, conector interactivo y búsqueda web

|  | Conector del directorio | Extensión de escritorio o servidor local | Conector interactivo | Búsqueda web |
|---|---|---|---|---|
| **Qué es** | Una puerta a una aplicación con tus permisos | Un programa en tu computadora que Claude Desktop puede usar | Un conector que muestra la aplicación dentro del chat | Claude busca en la web pública y cita las páginas |
| **Dónde corre** | En la nube (Claude se conecta desde los servidores de Anthropic) | En tu computadora | Un marco aislado dentro de la conversación | En la web pública |
| **Qué ve** | Lo que tu cuenta ve en la aplicación | Archivos y apps locales que le des | Lo que permitiste al conectar | Solo páginas públicas |
| **Planes y superficies** | Todos; web, escritorio y móvil | Todos; solo Claude Desktop | Todos; web, escritorio, iOS y Android | Todos |
| **Control de la organización** | Organization settings > Connectors | La configuración empresarial de Claude Desktop | El mismo del conector, bloqueando sus herramientas interactivas | El Owner puede desactivarla |
| **Riesgo principal** | Una acción no deseada con tus permisos | Un programa no revisado en tu equipo | Un botón que actúa de inmediato en el servicio | Fuentes mal resumidas |

La regla de elección es corta. Si necesitas **datos o acciones en tus aplicaciones**, un conector. Si necesitas **algo de tu computadora**, una extensión de escritorio. Si necesitas **interactuar con una aplicación sin salir del chat**, un conector interactivo. Si solo necesitas **información pública y reciente**, la búsqueda web, que no pide ningún permiso tuyo.

## Documentación oficial: conectores, directorio, personalizados, locales e interactivos

- [Usar conectores para ampliar Claude](https://support.claude.com/en/articles/11176164-use-connectors-to-extend-claude-s-capabilities): el artículo central, con permisos por herramienta, personalizados y controles del Owner.
- [Directorio de conectores](https://claude.com/docs/connectors/directory): cómo se organiza el catálogo y qué significan sus etiquetas.
- [Empezar con conectores](https://claude.com/docs/connectors/getting-started): agregar, apagar o desconectar un conector.
- [Agregar un conector que no está en el directorio](https://claude.com/docs/connectors/custom/add-unlisted): la vía de los personalizados y de los locales.
- [Verificación de conectores](https://claude.com/docs/connectors/verification): qué significan las etiquetas Verified, Community y Custom.
- [Colección «Connectors» del centro de ayuda](https://support.claude.com/en/collections/15399129-connectors): todos los artículos sobre conectores en un solo lugar.

La idea clave: **Un conector le presta tus permisos a Claude: se da solo lo necesario y lo que cambia cosas pide aprobación.**

### Pruébate

- **¿Qué diferencia hay entre el conector de Microsoft 365 y el complemento de Claude para Excel?**
  Respuesta: El conector trabaja en el chat y lee tu correo, tus archivos y tu calendario con tus permisos; el complemento vive dentro de la aplicación de Office y ve el archivo abierto. El capítulo 15 los compara.
- **Una herramienta está en «Always allow» y el modo es Auto. ¿Siempre se usa sin preguntar?**
  Respuesta: En general sí, pero en Team y Enterprise Claude puede preguntar igual antes de una herramienta que cambia cosas, a menos que un administrador lo permita.
- **¿Por qué un permiso «Always allow» no le da a Claude más acceso que el que tú tienes?**
  Respuesta: Porque el conector hereda los permisos de la persona en el servicio. Una restricción solo reduce el acceso y un permiso de herramienta no puede subirlo.
- **Un correo trae un texto escondido que pide enviar facturas a una dirección externa. ¿Qué defensa es la más fuerte y por qué?**
  Respuesta: Poner la herramienta de enviar en «Blocked»: no depende de que Claude ni tú noten el engaño. Después, en orden, la aprobación en «Always ask» mirando el destinatario.
- **¿Qué cambia entre un conector del directorio y uno personalizado por URL?**
  Respuesta: El primero está en el catálogo y lleva una etiqueta de verificación; el segundo se agregó por dirección, Anthropic no lo revisó y debe ser accesible desde la nube salvo que se use un túnel MCP.
- **¿Quién decide, en Team y Enterprise, qué conectores existen para los miembros?**
  Respuesta: El Owner de la organización, en Organization settings > Connectors.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **OAuth** y por qué un conector no necesita saber tu contraseña?
   Pista: busca «OAuth explicado para no técnicos».
2. ¿Qué es una **red privada** (*VPN*, *firewall*) y por qué un servidor dentro de ella no lo alcanza Claude desde la nube sin un túnel?
   Pista: busca «qué es una red privada empresarial VPN firewall».
3. ¿Qué diferencia hay entre una **extensión** de un navegador y una **extensión de escritorio** de Claude, y por qué las dos piden revisar permisos?
   Pista: busca «permisos de una extensión de Chrome qué significan».
4. Además de bloquear y pedir aprobación, ¿qué otra defensa se usa contra la inyección de instrucciones en una empresa real, como separar cuentas o dar menos permisos?
   Pista: busca «principio de mínimo privilegio» y «prompt injection mitigaciones».

### Para saber más

- [Qué es MCP (inglés)](https://modelcontextprotocol.io/docs/getting-started/intro) · el estándar abierto detrás de los conectores
- [Claude para Excel: riesgo de inyección de instrucciones (inglés)](https://claude.com/docs/office-agents/excel) · advertencia oficial
- [Conectores interactivos de Claude (inglés)](https://claude.com/docs/connectors/interactive) · aprobaciones y modos de permiso
- [«IA en la empresa»: cómo se adopta y se gobierna la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [«Seguridad informática»](https://aaramirez.github.io/seguridad-informatica/) · curso hermano
