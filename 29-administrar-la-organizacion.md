---
titulo: "Administrar Claude en una organización"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 29 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Administrar Claude en una organización

*Irene Castaño, de seguridad y gobierno, es quien decide qué se enciende y qué no cuando 800 personas reciben Claude. Este capítulo recorre su consola de administración: los roles, el inicio de sesión único y los grupos, las políticas que activan o apagan cada funcionalidad, el despliegue de las aplicaciones, Claude Code administrado y las analíticas de gasto. Harás dos laboratorios, uno en el que enciendes y apagas funcionalidades por grupo y otro en el que ves qué tope de gasto se aplica, y dos prácticas de lectura en la documentación oficial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html.

**Irene Castaño** trabaja en seguridad y gobierno de la empresa de servicios ficticia. El 1 de diciembre de 2026 la empresa pasó de un piloto de tres meses con el plan **Team** (40 personas, con asientos Standard y cinco Premium para el equipo de desarrollo) al plan **Enterprise** con **800 asientos**, contratado con ventas, a US$20 por asiento al mes con contrato anual más el uso a tarifas de la **API** (*Application Programming Interface*, la puerta por la que los programas usan Claude). Ahora Irene tiene una consola con decenas de interruptores y una pregunta de la directora de operaciones: «¿qué le damos a quién?». Este capítulo es el recorrido por esa consola. Está escrito para quien administra, pero también para quien quiere entender por qué en su organización «eso no está activado»: casi siempre fue una decisión, no un error.

**Actualizado al 26 de diciembre de 2026.** Una advertencia que vale para todo el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, y la consola de administración más que nada (cada mes aparecen interruptores nuevos). Manda la documentación vigente sobre este texto, y el [registro de cambios](https://claude.com/changelog) etiqueta las novedades de administración como «Admin controls». Los datos del ejemplo (800 personas, grupos y límites de gasto) son sintéticos.

## El tablero de interruptores de un edificio: la consola de administración

En un edificio grande, el tablero de la portería tiene un interruptor por piso y por servicio: las luces del sótano, el ascensor de carga, la puerta del techo. El portero no usa todo, pero decide qué se enciende para quién y deja anotado por qué. La **consola de administración** (*admin console*) de Claude es ese tablero, y existe en los planes de organización, Team y Enterprise.

> **Imagínalo así.** El tablero del edificio. Cada funcionalidad de Claude es un interruptor. Algunos son del edificio entero (la búsqueda web), otros son por piso (Cowork solo para ciertos grupos) y otros son de una sola puerta (un conector concreto). Quien administra no decide lo que la gente hace con Claude, decide qué puertas existen.

La consola vive en los **ajustes de la organización** (*Organization settings*). Según la guía oficial para orientarse en ellos, el menú tiene cinco secciones: **Organization** (con *Organization and access*, *Data and privacy*, *Capabilities*, *API* y *Git providers*), **Spend** (gasto: facturación, uso e historial), **People** (personas), **Products** (productos) y **Library** (biblioteca de plugins o de skills). Hay una búsqueda con Ctrl o Cmd más K y, si existe, una página de inicio (*Home*) con notificaciones y solicitudes.

*Diagrama: **El menú de Organization settings.** Cinco columnas: Organization (acceso de la organización, datos y privacidad, capacidades, API, proveedores de Git), Spend (facturación, uso, historial de facturación), People (miembros, grupos, roles), Products (ajustes de cada producto, como Cowork o Claude Code) y Library (plugins o skills de la organización). Una marca destaca «Capabilities» como el lugar donde están casi todos los interruptores de funcionalidades.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-diagrama-1))

Hay un segundo nivel, solo para empresas grandes: la **organización padre** (*Centralized Management*, en `admin.claude.com`), que agrupa varias organizaciones «hijas» de la misma empresa con un único inicio de sesión, los dominios y los grupos. No hace falta para el ejemplo de este capítulo, pero explica por qué algunas opciones aparecen «bloqueadas por la organización padre».

### Práctica (en el navegador): Ubica cada interruptor en el menú de la consola

No necesitas ser administrador: la guía oficial es pública. Abre la página [Find your way around organization settings](https://support.claude.com/en/articles/18926031-find-your-way-around-organization-settings) (en inglés).

1. Anota las cinco secciones del menú y, bajo cada una, los nombres de las páginas.
2. Elige tres funcionalidades de este curso (por ejemplo, la búsqueda web, el gasto por grupo y los plugins) y escribe en qué sección del menú crees que están.
3. Comprueba tu respuesta en la guía y anota cuáles acertaste.

**Qué observar:** que los interruptores de funcionalidades están en «Capabilities», mientras que los límites de dinero están en «Spend» y las personas y los grupos en «People». Observa también la fecha de la página: los menús de la consola cambian, y la página vigente manda sobre este capítulo.

## Miembros, roles y grupos; inicio de sesión único, aprovisionamiento y dominios

Antes de decidir qué se activa hay que saber quién entra. La consola reparte el trabajo en cuatro **roles** (*roles*): el **propietario principal** (*Primary Owner*, uno por organización, el único que puede pedir la exportación de los datos de la organización), los **propietarios** (*Owners*), los **administradores** (*Admins*) y los **usuarios** (*Users*). En Enterprise se agregan **roles personalizados** (*custom roles*): se elige qué puede hacer cada rol (usar Cowork, Claude Code, la búsqueda web, la memoria, los proyectos), qué puede administrar (acceso e identidad, facturación, analíticas, privacidad, personas, bibliotecas, directorio, cada uno en «sin acceso», «ver» o «gestionar»), qué permiso tiene sobre cada conector y a qué modelos accede.

Las personas llegan por **inicio de sesión único** (*SSO*, *Single Sign-On*): entran con la cuenta de la empresa en lugar de crear otra contraseña. La documentación oficial describe SSO con los estándares **SAML** (*Security Assertion Markup Language*) y **OpenID Connect** (*OIDC*) y trae guías para los directorios más usados (Okta, Microsoft Entra ID, Google, OneLogin, JumpCloud y Duo). Antes hay que **verificar el dominio** (*domain verification*): se agrega un registro de texto en el **DNS** (*Domain Name System*, el directorio de nombres de Internet) de la empresa (un registro de texto o `TXT` cuyo nombre empieza por `anthropic-domain-verification`), que puede tardar hasta 48 horas en propagarse. Verificar el dominio no afecta a nadie; **obligar** a usar SSO sí, y por eso se avisa antes.

Después viene el aprovisionamiento: **JIT** (*Just-In-Time*, la cuenta se crea la primera vez que alguien entra, disponible también en Team) y **SCIM** (*System for Cross-domain Identity Management*, un estándar para que el directorio de la empresa cree, cambie y borre las cuentas solo; solo en Enterprise). Con SCIM, dar de baja a alguien en el directorio lo da de baja en Claude, que es lo que a Irene le importa. Los **grupos** (*groups*) pueden crearse a mano, sincronizarse desde el directorio por SCIM o ambas cosas, y es en los grupos donde se asignan roles y límites de gasto.

*Diagrama: **De la identidad de la empresa a la política de cada persona.** De izquierda a derecha: el directorio de la empresa (el proveedor de identidad), la verificación del dominio con un registro TXT, el inicio de sesión único (SSO), el aprovisionamiento (JIT o SCIM) que crea las cuentas, los grupos, los roles que se asignan a los grupos y, al final, las políticas y límites que recibe cada persona. Debajo de SCIM, una nota: dar de baja en el directorio da de baja en Claude.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-diagrama-2))

En la empresa del ejemplo, Irene arma **seis grupos** que suman las 800 personas: «Atención» (95: 90 agentes, Celia Bastidas y cuatro supervisores más), «Técnicos» (130: 120 técnicos y 10 jefes, entre ellos Germán Toledo), «Finanzas» (12, entre ellos Óscar Lizarazo), «Desarrollo» (25, entre ellos Adrián Cuéllar), «Seguridad y TI» (8, con ella) y «Resto del personal» (530).

## Las políticas por funcionalidad: qué se activa para quién

Aquí está el centro de la consola. Casi toda funcionalidad que el curso explicó tiene un interruptor de organización, y algunos se pueden afinar por rol o por grupo. Estos son los más importantes, con lo que dice la documentación oficial:

- **Búsqueda web** y **memoria**: interruptores en «Capabilities». El propietario puede apagarlos.
- **Experiencia unificada** (*Chat and Cowork unified*, el chat y Cowork en una sola conversación): interruptor en «Capabilities» y por rol. En Enterprise venía activa por defecto en las organizaciones nuevas, y las existentes se activaron el 16 de noviembre de 2026; las que usan claves propias de cifrado (*CMEK*, *Customer-Managed Encryption Keys*) tienen otra fecha, y no está disponible con retención cero de datos.
- **Cowork**: «Enable for your organization» (activar para la organización); «Run Cowork in the cloud» (ejecutar en la nube: activo en Team, apagado por defecto en Enterprise); aprobación automática o manual; dónde se ubican los plugins (instalados por defecto, disponibles, obligatorios o no disponibles); acceso de red de la ejecución de código.
- **Conectores**: el directorio, las herramientas permitidas por rol, la autoconexión de las aplicaciones de la organización y, en Enterprise, los **túneles MCP** (conexión a servidores internos sin exponerlos) disponibles según el registro de cambios desde el 16 de diciembre de 2026.
- **Skills y plugins**: subir y publicar skills de la organización, exigir revisión antes de publicar, decidir si cada persona puede crear las suyas y, en Enterprise, el escaneo de seguridad y la asignación por grupos.
- **Artefactos y Explore**: activar o apagar los artefactos, el compartir dentro de la organización, el enlace público (*External sharing*) y las invitaciones por correo a personas de fuera. Explore (beta) viene activo en Team y apagado en Enterprise.
- **Claude Tag**: quién puede usarlo (en Team, los miembros de la organización; en Enterprise, los roles con acceso), el permiso «Claude Tag Admin», el límite de gasto de la organización y por canal, con alertas al 75 % y al 90 %.
- **Claude Meetings** (beta): se apaga solo si la organización usa retención cero de datos, HIPAA (la ley estadounidense de privacidad de datos de salud) o claves propias de cifrado.
- **Claude en Chrome**, el **navegador integrado** de Cowork y el **uso de la computadora** (beta): cada uno con su propia configuración para Team y Enterprise.
- **Modelos**: en Enterprise se puede activar o apagar cada modelo y el tope de esfuerzo, por organización y por rol, y elegir el modelo por defecto. Haiku siempre está disponible. Un ejemplo reciente: **Opus 5.6 y Sonnet 5.6**, lanzados el 21 de diciembre de 2026, llegaron apagados a Enterprise, y un propietario los enciende en «Organization settings > Models». El 5 de enero de 2027 el acceso y los valores por defecto se actualizan según la configuración de cada organización, salvo que un propietario lo rechace antes ([anuncio](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)).
- **Novedades de la semana del 16 al 21 de diciembre de 2026** que piden una decisión de Irene: la [transferencia de archivos con conectores](https://claude.com/changelog/files-now-work-with-connectors) (estable) está apagada en Team y Enterprise hasta que un propietario la encienda; las [skills que entregan los servidores MCP](https://claude.com/changelog/skills-from-mcp-servers-are-generally-available) (estables) también están apagadas, pero se encenderán por defecto el 21 de enero de 2027 en las organizaciones elegibles; y Claude Sheets, Whiteboards y Motion se encienden por defecto el 6 de enero de 2027 en las organizaciones Enterprise elegibles que no hayan elegido otra cosa. No decidir también es decidir.

Dos advertencias de honestidad sobre lo que la documentación oficial **no** confirma. **Duet** tiene controles documentados solo para Team: un propietario lo enciende o apaga en «Organization settings > Products > Claude Duet» y decide a qué puede acceder ([ayuda oficial](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet)). En Enterprise existe solo como beta privada, por solicitud a ventas, y la documentación pública no describe sus controles. Y el «**acceso completo**» de las aplicaciones de escritorio instaladas desde artefactos (uno de los cinco permisos del capítulo 9) no figura con ese nombre exacto en las páginas de administración que se leyeron: en tu consola puede llamarse distinto, estar dentro de la política de artefactos o no estar. En el ejemplo, Irene lo deja bloqueado, y tú lo confirmas en tu propia consola.

Estas son las decisiones de Irene, con las que trabaja el laboratorio:

| Funcionalidad | A quién se la da |
|---|---|
| Búsqueda web, memoria, artefactos (sin enlace público fuera de la organización), Docs, Sheets, Slides | Todos |
| Conectores aprobados de Microsoft 365 y Slack; Claude para Excel, Word, PowerPoint y Outlook | Todos |
| Cowork, Research y Claude en Chrome | Atención (solo los supervisores), Finanzas, Desarrollo y Seguridad y TI |
| Claude Code | Desarrollo y Seguridad y TI |
| Uso de la computadora | Solo Desarrollo |
| Claude Tag en Slack (límite de gasto de la organización de US$500 al mes) | Los canales de Atención y de Desarrollo |
| Claude Meetings | Finanzas y Seguridad y TI |
| Duet (beta privada para Enterprise) | Un piloto de 10 personas, entre ellas Germán |
| Claude Data (con consultas certificadas por el equipo de datos) | Solo Finanzas |
| Acceso completo de las apps de escritorio instaladas desde artefactos | Bloqueado para todos |

Cada fila tiene una razón. Los supervisores de Atención reciben Cowork porque hacen los informes semanales de su equipo (capítulo [17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html)); los 90 agentes, no, porque trabajan sobre clientes reales en tiempo real y la decisión se revisa en tres meses. El uso de la computadora solo para Desarrollo porque es la capacidad que más riesgo tiene (capítulo [18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html)). Y el enlace público de los artefactos apagado porque un tablero con cifras de la empresa en un enlace abierto es una fuga que no se deshace.

> **Laboratorio interactivo: La consola de Irene**
>
> Elige a una persona de la empresa ficticia (Celia, una agente de Atención, un técnico, Germán, Óscar, Adrián, Irene o alguien del resto del personal) y mira qué funcionalidades tiene encendidas según la política de Irene. Cambia cualquier interruptor y mira cómo cambia lo que esa persona puede usar, qué le aparece cuando intenta una función apagada y cuánto puede gastar su grupo al mes. El mensaje de error es ilustrativo: el texto real de Claude cambia. Los datos del ejemplo son sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-lab-1

## Desplegar la app de escritorio, Claude para Intune, restringir los móviles y el centro de seguridad

Activar una funcionalidad no sirve si la gente no tiene la aplicación. Para eso la ayuda oficial trae guías de despliegue de **Claude Desktop** para Windows y para macOS, y una guía de **configuración empresarial** (*enterprise configuration*) con la que se fijan opciones de forma central. Existe también una variante en la que la aplicación de escritorio se conecta a un proveedor de nube, que se gestiona desde la consola de Enterprise y que el capítulo [28](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html) deja nombrada.

Para los teléfonos hay tres herramientas. **Claude para Intune** (*Claude for Intune*) permite que la aplicación de iOS corra como aplicación gestionada con las políticas de Microsoft Intune, para organizaciones Enterprise con inicio de sesión único. Hay una política para **restringir el acceso desde las aplicaciones móviles**. Y el reloj Apple Watch, que según su [página oficial](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch) viene apagado por defecto en Enterprise y lo puede encender un propietario; en la empresa del ejemplo está apagado. Y los complementos de Microsoft 365 (Excel, Word, PowerPoint y Outlook) tienen una gestión desde la consola de Enterprise que, a diciembre de 2026, el registro de cambios marca como beta.

El **centro de seguridad** (*security center*) es la página más útil para quien empieza: compara la configuración de tu organización con la que Anthropic recomienda y marca cada elemento como «Passed» (cumple), «Failed» (no cumple) o «Not attested» (sin atestiguar). Es de solo lectura, no es una certificación y está documentada para Enterprise (el plan Team no está confirmado). Desde el 16 de diciembre de 2026 cubre también Claude para Microsoft 365.

## Claude Code en la organización: configuración administrada, MCP y plugins permitidos, pasarelas y nubes

**Claude Code** (capítulos 20 a 24) viene incluido en cada asiento de Team y en el asiento único de Enterprise, pero la organización decide quién lo usa (en el ejemplo, Desarrollo y Seguridad y TI) y bajo qué reglas. Según la documentación de Claude Code, la administración tiene estas piezas:

- **Configuración administrada** (*managed settings*): un archivo de políticas (`managed-settings.json`) que el equipo de TI coloca en cada computadora, o **configuración administrada desde el servidor** (*server-managed settings*), que se define en la consola y llega sola (para Team y Enterprise). Fija, por ejemplo, el modo de permisos permitido y cuáles comandos se bloquean; el capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) explica cómo gana la configuración administrada sobre las de usuario y proyecto.
- **Listas de permitidos y de denegados** para los servidores MCP, los plugins y los **mods** (plugins con código que cambian la interfaz de Claude Code, capítulo 22), y un **sandbox** obligatorio (la caja aislada donde corren los comandos).
- **Pasarelas** (*gateways*): para que todas las llamadas al modelo pasen por un punto de control de la empresa (por ejemplo, un servidor LiteLLM). Anthropic tiene la suya, **Claude apps gateway**, que se explica en la sección siguiente.
- **Proveedores de nube**: Claude Code puede usar los modelos por Amazon Bedrock, Claude Platform on AWS, Google Cloud o Microsoft Foundry (capítulo 28), con asistentes de configuración.
- **Analíticas y costos**: un panel (Team y Enterprise) y una API de analíticas (Enterprise), el comando `/usage`, los límites de gasto y la telemetría **OpenTelemetry** (un estándar abierto con el que los programas envían registros y métricas a las herramientas de monitoreo de la empresa).

*Diagrama: **Quién controla Claude Code.** Arriba, la consola de administración con su configuración administrada desde el servidor, las listas de permitidos y denegados (MCP, plugins, mods) y el sandbox obligatorio. En el medio, el Claude Code de cada desarrollador, donde la configuración administrada tiene más peso que la de usuario, de proyecto y local. Abajo, el camino hacia el modelo: directo con la cuenta de la empresa, a través de una pasarela con límites de gasto, o por una nube (Bedrock, Platform on AWS, Google Cloud o Foundry).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-diagrama-3))

## Claude apps gateway: la pasarela propia de Anthropic para Claude Code

El nombre confunde: *Claude apps* suele querer decir «las apps de Claude» (web, escritorio y móvil), pero **Claude apps gateway** (pasarela de aplicaciones de Claude) no es una app ni sirve para crear apps. Es un **servicio que la empresa instala en su propia red**, entre el Claude Code de cada desarrollador y el proveedor del modelo.

> **Imagínalo así.** La recepción de un edificio de oficinas. Los visitantes no tienen llave: muestran su identificación, reciben un pase que vence pronto y suben solo a los pisos permitidos. La llave maestra nunca sale de la recepción, y en el libro queda anotado quién subió y cuánto tiempo estuvo.

**¿Para quién es?** Para organizaciones que deben o prefieren usar los modelos a través de su propio proveedor de nube (Amazon Bedrock, Claude Platform on AWS, Google Cloud o Microsoft Foundry), por ejemplo por exigencias sobre dónde residen los datos. Si no es tu caso, la propia documentación dice que **Claude Enterprise** puede convenir más. La pasarela resuelve cuatro cosas:

- **Credenciales**: la clave de la nube vive solo en la pasarela. Cada desarrollador entra con la cuenta de la empresa por OpenID Connect (SAML y LDAP, otros dos sistemas de inicio de sesión, no sirven aquí) y recibe un pase temporal.
- **Modelos y reglas por grupo**: los grupos del directorio deciden qué modelos se pueden usar y qué configuración administrada recibe cada equipo.
- **Límites de gasto**: topes por día, semana o mes para una persona, un grupo o toda la organización. Quien pasa su tope recibe un error (el código 429) hasta que el período se reinicia o alguien lo sube.
- **Medición y rutas**: envía el consumo a las herramientas de monitoreo de la empresa con OpenTelemetry y, si un proveedor falla, puede pasar a otro sin que nadie cambie nada en su computadora.

*Diagrama: **El camino de un pedido por Claude apps gateway.** De arriba hacia abajo: ① Adrián, que ya entró con la cuenta de la empresa, hace un pedido desde Claude Code; ② la pasarela, dentro de la red de la empresa, revisa su pase temporal, que dice quién es y a qué grupo pertenece (esos datos se leen del directorio al iniciar sesión y cada vez que el pase se renueva); ③ revisa si el modelo está permitido y si queda presupuesto; ④ reenvía el pedido a la nube con la clave que solo ella guarda; ⑤ anota el consumo en el monitoreo de la empresa.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-diagrama-6))

También tiene costos. Alguien debe instalarla y mantenerla: corre en un servidor **Linux**, necesita una base de datos **PostgreSQL** y una dirección privada con HTTPS. Viene dentro del mismo programa `claude`, y se arranca con `claude gateway --config gateway.yaml`. Además, en las sesiones que pasan por ella no funcionan la búsqueda web de Claude Code ni el control remoto, y no llega la configuración que se define en la consola de claude.ai: esa se entrega desde la pasarela. Los [requisitos y las limitaciones](https://code.claude.com/docs/en/claude-apps-gateway) están en la página oficial.

| Pregunta | Claude Enterprise | Claude apps gateway | Otra pasarela (por ejemplo, LiteLLM) |
|---|---|---|---|
| ¿Quién la opera? | Anthropic | Tu empresa | Tu empresa |
| ¿Por dónde va el modelo? | La cuenta de Claude | Tu nube, o la API de Anthropic | Lo que la pasarela soporte |
| ¿Qué cubre? | Las apps de Claude y Claude Code | Claude Code y, si se habilita, Claude Desktop | Lo que se conecte a ella |
| ¿Cuándo conviene? | Quieres todo Claude con poca infraestructura | Debes pasar por tu nube y quieres control por grupo | Ya tienes una y cumple |

La empresa de Irene tiene Enterprise y no la necesita. En el laboratorio, Irene hace un ejercicio: ¿qué tope tendría Adrián si Desarrollo pasara por la pasarela?

> **Laboratorio interactivo: ¿Qué tope de gasto se aplica?**
>
> Antes de mover nada, apuesta: si Adrián está en dos grupos con topes distintos, ¿vale el más alto o el más bajo? Después cambia los topes de la persona, de sus grupos y de la organización, y mueve lo que ya gastó. Mira cuál tope manda y si el siguiente pedido pasa. Los montos son sintéticos.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-lab-2

## Analíticas, límites de gasto, centros de costo y OpenTelemetry

Administrar también es mirar. Las **analíticas de uso** (*usage analytics*) de Team y Enterprise muestran la adopción, el costo por modelo y vistas separadas de Chat, Claude Code, Design, Cowork y encuestas. Se exportan a CSV (*Comma-Separated Values*, un archivo de texto que abre Excel) por usuario y modelo, con un día de retraso. En Team solo las ven los propietarios; en Enterprise, los propietarios y los administradores (sin la parte de gasto). Los datos también salen por una **API de analíticas** (solo Enterprise) con claves de lectura que crea únicamente el propietario principal. El **OpenTelemetry** de Cowork envía los eventos de actividad a las herramientas de seguridad y observabilidad de la empresa.

Para repartir el gasto y entender el uso hay tres piezas más, todas de Enterprise y para organizaciones elegibles. Las **etiquetas de proyecto** (*project tags*), estables desde el 18 de diciembre de 2026, marcan proyectos, chats y sesiones con un código que la empresa ya usa, como un centro de costo, y muestran la mayor parte del gasto por etiqueta ([guía](https://support.claude.com/en/articles/18251257-track-spend-by-cost-code-with-project-tags)). **Smart Reports MCP** (informes inteligentes, beta y apagado por defecto) deja que quien administra le pregunte a Claude, en un chat, cómo usa Claude la organización ([anuncio](https://claude.com/changelog/smart-reports-mcp)). Y la **API de administración** (*Admin API*) entrega desde el 21 de diciembre las inscripciones y los cursos terminados de Claude Academy ([documentación](https://platform.claude.com/docs/en/manage-claude/academy-enrollments)).

**Si guardas los informes de costo, vuelve a pedirlos.** Desde el 22 de diciembre de 2026, los informes de costo y uso de Enterprise muestran algunos costos durante el mes, y no solo cuando el mes cierra. No son cobros nuevos, pero los totales de noviembre y diciembre pueden salir más altos que en un informe guardado antes: Anthropic pide solicitar otra vez los dos meses y reemplazar lo guardado. Además, los campos de modelo, producto y ventana de contexto pueden venir vacíos, y el programa que los lee debe aceptarlo. Ese mismo día, la **API de Claude Tag** (beta, Enterprise) sumó la administración de las credenciales de servicio y de los dominios permitidos o bloqueados ([notas de versión](https://platform.claude.com/docs/en/release-notes/overview)).

Lo que sí está verificado es la **guía de consumo de Enterprise** (*consumption guide*): los límites de gasto se fijan por organización, por grupo y por persona, hay presupuestos agrupados por grupo, las **alertas** saltan al 75 % y al 90 %, el consumo **se reinicia el día 1 de cada mes a las 00:00 UTC** (hora universal coordinada, la misma en todo el mundo) y, si hay un límite individual, **prevalece sobre el del grupo**. Los límites del ejemplo (ilustrativos, del curso) son estos:

| Grupo | Personas | Límite por persona al mes | Techo del grupo |
|---|---|---|---|
| Atención | 95 | US$25 | US$2.375 |
| Técnicos | 130 | US$15 | US$1.950 |
| Finanzas | 12 | US$60 | US$720 |
| Desarrollo | 25 | US$200 | US$5.000 |
| Seguridad y TI | 8 | US$100 | US$800 |
| Resto del personal | 530 | US$20 | US$10.600 |
| **Total** | **800** |  | **US$21.445** |

Ese techo de US$21.445 al mes es lo máximo que podrían gastar entre todos en uso a tarifa de API **si cada persona llegara a su límite**, y se suma a los US$16.000 de los 800 asientos (800 por US$20). La mayoría no llega, y por eso las alertas al 75 % y al 90 % importan más que el techo. Claude Tag tiene su propio tope de organización: US$500 al mes.

*Diagrama: **La escalera de los límites de gasto.** Tres escalones de arriba hacia abajo: el límite de la organización, el del grupo (por ejemplo, Atención: US$25 por persona) y el de cada persona. Una nota indica que el límite individual prevalece sobre el del grupo. A la derecha, una línea de tiempo del mes: alerta al 75 %, alerta al 90 % y, el día 1 a las 00:00 UTC, el reinicio.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-diagrama-4))

### Práctica (en el navegador): Lee la guía de consumo y calcula el techo de tu grupo

Abre la [guía de consumo de Enterprise](https://support.claude.com/en/articles/14782391-claude-enterprise-consumption-guide) (en inglés), una página pública.

1. Anota los tres niveles en que se pueden poner límites y cuál prevalece.
2. Anota a qué porcentajes saltan las alertas y cuándo se reinicia el consumo.
3. Con la tabla de este capítulo, calcula el techo mensual de tu grupo si tu límite fuera el de Atención (US$25) y tu grupo tuviera 40 personas.

**Qué observar:** que el techo que calculaste es una cota máxima, no una predicción, y que el límite individual puede ser menor que el del grupo. Mira también si la guía menciona algo que este capítulo no dijo: manda la página vigente.

## Comparación: qué controla un administrador en Team y qué solo en Enterprise

| Control | Team (2 a 150 personas) | Enterprise |
|---|---|---|
| Asientos | Standard y Premium, se pueden mezclar | Un asiento a US$20 al mes con contrato anual, más el uso a tarifas de API |
| Roles | Propietario principal, propietario, administrador y usuario | Los mismos, más **roles personalizados** |
| Inicio de sesión único y dominios | Sí; JIT disponible | Sí, más **SCIM** |
| Límites de gasto | Créditos de uso de la organización | Por organización, grupo y persona; presupuestos agrupados |
| Registros de auditoría y API de cumplimiento | No | Sí |
| Retención personalizada, lista de IP (*Internet Protocol*, direcciones de red) permitidas, claves propias de cifrado, HIPAA | No | Sí |
| Analíticas | Los propietarios | Propietarios y administradores, más la API de analíticas |
| Escaneo de seguridad de skills, asignación por grupos | No | Sí |
| Cowork en la nube | Activo por defecto | Apagado por defecto |
| Duet | Incluido; un propietario lo enciende o apaga y decide a qué accede | Beta privada, por solicitud a ventas |

Los precios de Team difieren entre la página de precios y los artículos de ayuda, y cambian: la página de precios en `claude.com/pricing` manda, y el capítulo [2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) es el dueño de los planes y los límites.

*Diagrama: **Team frente a Enterprise.** Dos columnas lado a lado. En la de Team: de 2 a 150 personas, asientos Standard y Premium, inicio de sesión único y JIT, analíticas para propietarios. En la de Enterprise, además: roles personalizados, SCIM, límites de gasto por grupo y persona, registros de auditoría, API de cumplimiento, retención personalizada, lista de IP, claves propias y HIPAA. Una flecha de Team a Enterprise recuerda que existe un procedimiento oficial de migración, el que siguió la empresa del ejemplo.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html#29-diagrama-5))

> **En la práctica.** Irene no activa nada «para probar». Para cada interruptor se pregunta tres cosas: ¿qué grupo lo necesita y qué hará con él?, ¿qué puede salir mal si se usa mal (datos, gasto, acciones irreversibles)? y ¿quién revisa dentro de tres meses si sigue haciendo falta? Lo anota en una hoja con la fecha. Cuando alguien pide una función apagada, la respuesta no es «no», sino «cuéntame el caso y a qué grupo lo agregamos». Es el mismo criterio de «IA en la empresa», el curso hermano sobre cómo se adopta y se gobierna la IA en una organización.

## Documentación oficial: la colección de Team y Enterprise, la guía de despliegue y la administración de Claude Code

- [Colección de administración de Team y Enterprise](https://support.claude.com/en/collections/9811449-admin-management): los 39 artículos de la consola, el punto de partida de quien administra.
- [Roles y permisos](https://support.claude.com/en/articles/9267276-roles-and-permissions): propietario principal, propietario, administrador, usuario y roles personalizados.
- [Configurar el inicio de sesión único (SSO)](https://support.claude.com/en/articles/13132885-set-up-single-sign-on-sso): SAML, OpenID Connect y verificación de dominio.
- [Configurar JIT o SCIM](https://support.claude.com/en/articles/13133195-set-up-jit-or-scim-provisioning): aprovisionamiento de cuentas.
- [Cowork en Team y Enterprise](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans): los interruptores y modos de aprobación de Cowork.
- [Guía de administración de artefactos](https://support.claude.com/en/articles/16994751-artifacts-admin-guide-for-team-and-enterprise-plans): compartir, enlaces públicos e invitaciones.
- [Analíticas de uso](https://support.claude.com/en/articles/12883420-view-usage-analytics-for-team-and-enterprise-plans): paneles, exportación y API.
- [Centro de seguridad](https://support.claude.com/en/articles/18246629-review-your-organization-s-security-posture-with-the-security-center): cómo se compara tu configuración con la recomendada.
- [Claude para Intune](https://support.claude.com/en/articles/17203415-set-up-claude-for-intune): la app de iOS gestionada.
- [Claude Code con Team o Enterprise](https://support.claude.com/en/articles/11845131-use-claude-code-with-your-team-or-enterprise-plan): qué incluye cada plan y cómo se administra.
- [Claude apps gateway](https://code.claude.com/docs/en/claude-apps-gateway), su [configuración](https://code.claude.com/docs/en/claude-apps-gateway-config), sus [límites de gasto](https://code.claude.com/docs/en/claude-apps-gateway-spend-limits) y su [despliegue](https://code.claude.com/docs/en/claude-apps-gateway-deploy): la pasarela propia.
- [Guía del administrador de Enterprise (despliegue, configuración y adopción)](https://claude.com/resources/tutorials/claude-enterprise-administrator-guide): el manual oficial de despliegue.

La idea clave: **Se activa por grupos y con propósito: cada interruptor encendido es una capacidad y también un riesgo.**

### Pruébate

- **¿Claude apps gateway sirve para crear o instalar apps?**
  Respuesta: No. Es un servicio que la empresa instala en su red para que Claude Code llegue al modelo por su propia nube, con inicio de sesión de la empresa, modelos por grupo y límites de gasto.
- **¿Cuál es el único rol que puede pedir la exportación de los datos de la organización?**
  Respuesta: El propietario principal (*Primary Owner*): hay uno por organización.
- **Irene verifica el dominio de la empresa. ¿Esto obliga ya a todos a usar el inicio de sesión único?**
  Respuesta: No. Verificar el dominio no afecta a los usuarios; obligar a usar SSO sí, y es un paso aparte que conviene avisar.
- **Un límite de gasto individual de US$60 y uno de grupo de US$40. ¿Cuál se aplica?**
  Respuesta: El individual, porque la guía de consumo dice que prevalece sobre el del grupo.
- **¿Cuál es el techo mensual del grupo Desarrollo y qué significa?**
  Respuesta: US$5.000 (25 personas por US$200). Es lo máximo que podría gastar en uso a tarifa de API si todas llegaran a su límite, no lo que se espera que gasten.
- **¿Qué dos cosas no pudo confirmar el curso sobre la administración de Duet y del acceso completo de las apps de escritorio?**
  Respuesta: Qué controles tiene Duet en Enterprise, donde es beta privada (los de Team sí están documentados), y que no se encontró una política con el nombre exacto «acceso completo»; se confirma en la propia consola.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **SAML** y en qué se diferencia de **OpenID Connect**?
   Pista: busca «SAML vs OIDC diferencias».
2. ¿Qué es un **proveedor de identidad** (como Okta o Microsoft Entra ID) y cómo sabrías cuál usa tu empresa?
   Pista: busca «qué es un identity provider IdP».
3. ¿Qué es el **principio de mínimo privilegio** y cómo se ve en una consola de administración?
   Pista: busca «least privilege principle».
4. ¿Qué es un **SIEM** y qué eventos de actividad de Claude le interesarían a un equipo de seguridad?
   Pista: busca «SIEM explicación».
5. ¿Qué es un **EDR** (*Endpoint Detection and Response*) y por qué una empresa lo querría dentro de una máquina virtual de Cowork?
   Pista: busca «qué es un EDR».

### Para saber más

- [Curso «IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [Capítulo 30 de este curso: datos, retención y entrenamiento](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) · en este curso
- [Claude Academy: «Deploying Claude Enterprise with confidence» (2,5 horas, para administradores; inglés)](https://academy.claude.com/courses) · curso oficial
- [Guía de administración de Cowork (inglés)](https://claude.com/resources/tutorials/claude-cowork-enterprise-admin-guide) · guía oficial
