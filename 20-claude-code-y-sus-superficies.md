---
titulo: "Claude Code: qué es y dónde corre"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 20 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude Code: qué es y dónde corre

*Adrián Cuéllar, desarrollador de backend de la empresa de servicios ficticia, tiene una prueba que falla en el portal de clientes: el cobro de quien paga el día 31 cae el 31 de febrero. Este capítulo explica qué es Claude Code, el bucle con el que lee, edita y verifica, y las superficies donde corre: terminal, editores, escritorio, web, móvil y control remoto. Harás dos laboratorios: seguir ese bucle turno por turno y decidir desde dónde abrir una sesión.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html.

**Adrián Cuéllar** es desarrollador de backend de la empresa de servicios ficticia (800 empleados, 150.000 clientes). Trabaja en `portal-clientes`, un proyecto de TypeScript sobre Node.js. Esta mañana falló una prueba: la función `proximaFechaDeCobro`, en `src/facturacion/fechas.ts`, devuelve el 31 de febrero para un cliente que paga el día 31. Hasta ahora usaba Claude como asistente de conversación; hoy quiere que *trabaje dentro del proyecto*. Para eso existe **Claude Code**.

**Actualizado al 26 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Lo que no lleva fuente es una explicación propia del curso. Los datos de Adrián, del portal y de la empresa son ejemplos sintéticos.

## Un programador que lee el proyecto, propone, ejecuta y corrige: el bucle del agente

Piensa en un compañero nuevo que se sienta junto a Adrián. No adivina el arreglo: abre el proyecto, lee el código y la prueba que falla, cambia algo, corre las pruebas y, si aún fallan, vuelve a mirar. Eso es Claude Code: un **agente** (*agent*) de programación, es decir, un Claude que no solo responde con texto sino que usa herramientas (leer archivos, buscar, escribir, ejecutar comandos) hasta terminar una tarea.

> **Imagínalo así.** El mecánico que revisa el auto. No cambia piezas a ciegas: mira, prueba un arreglo, vuelve a probar y entrega el auto cuando funciona. Y si el dueño pasa por el taller y dice «ese ruido viene de atrás», el mecánico lo tiene en cuenta en el acto.

La documentación oficial de Claude Code describe el trabajo como un **bucle del agente** (*agentic loop*) con tres fases que se mezclan según la tarea: **reunir contexto** (leer archivos, buscar, mirar el estado de git, el control de versiones del código), **actuar** (editar, crear archivos, ejecutar comandos) y **verificar** (correr pruebas, leer errores). Cada fase usa herramientas; las agrupa en cinco categorías: archivos, búsqueda, ejecución, web e inteligencia de código. La persona puede interrumpir en cualquier punto, corregir el rumbo o dar más contexto (fuente: [cómo funciona Claude Code](https://code.claude.com/docs/en/how-claude-code-works)).

*Diagrama: **El bucle del agente.** El pedido de Adrián entra a la fase 1, reunir contexto; sigue a la fase 2, actuar, y a la fase 3, verificar. Si la verificación falla o falta algo, una flecha curva vuelve a la fase 1: otra vuelta. Si está bien, sale la entrega con un resumen. Arriba, un recuadro punteado recuerda que la persona puede intervenir en cualquier punto. Abajo, las cinco categorías de herramientas: archivos, búsqueda, ejecución, web y código.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-diagrama-1))

Lo que distingue a un agente de una conversación es esa **vuelta**: el resultado de una herramienta (un error de la prueba, por ejemplo) vuelve a Claude y decide el paso siguiente. También por eso importa lo que dice el capítulo siguiente: un agente que puede editar y ejecutar necesita reglas de qué se puede hacer sin preguntar.

En el laboratorio, Adrián le pide a Claude Code que arregle la prueba. El camino está escrito de antemano (no se llama a ningún modelo): avanzas turno por turno y miras en qué fase está Claude, qué contexto va usando y qué cambia. El primer arreglo que propone tiene una falla que solo la verificación descubre. Hay una casilla para que Adrián intervenga y acorte el camino.

> **Laboratorio interactivo: El bucle del agente paso a paso**
>
> Sigue a Claude Code mientras arregla `proximaFechaDeCobro` en el portal de Adrián: lee el pedido y el CLAUDE.md (el manual con las reglas del proyecto), corre `npm test` (2 pruebas fallan), lee el código, prueba un arreglo, vuelve a probar y corrige. Con la casilla «Adrián interviene» ves cómo una frase a tiempo ahorra turnos. El medidor muestra el contexto usado (ilustrativo).
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-lab-1

Dos cosas para notar. La primera: Claude no «sabía» el arreglo; lo encontró probando, y se equivocó una vez. La segunda: la verificación es lo que convierte un buen intento en un resultado confiable. Por eso las pruebas automáticas del proyecto valen tanto con un agente como con una persona.

## La terminal, las extensiones de VS Code y JetBrains, y la pestaña Code del escritorio

Claude Code es **el mismo agente** en todas partes; lo que cambia es la ventana desde la que lo diriges. Las cuatro primeras son locales: el trabajo corre en tu computadora y ve tus archivos.

- **Terminal** (*Command Line Interface*, CLI): la superficie más completa. Se escribe `claude` dentro de la carpeta del proyecto. Todo lo que verás en estos capítulos (comandos con `/`, modos de permiso, configuración) está ahí primero. Si la terminal es nueva para ti, el curso [Línea de comandos](https://aaramirez.github.io/linea-de-comandos/) la explica desde cero.
- **Extensión de VS Code** (también Cursor): muestra los cambios como diferencias dentro del editor, y acepta o rechaza cada una.
- **Extensión de JetBrains** (IntelliJ, PyCharm, WebStorm y similares): según la documentación, el plugin ejecuta la CLI y la integra con el editor.
- **App de escritorio, pestaña Code**: una ventana gráfica con sesiones en paralelo, revisión de diferencias, vistas previas y, según la documentación, sesiones por **SSH** (*Secure Shell*, acceso a otra máquina) y dentro de **WSL** (*Windows Subsystem for Linux*, un Linux dentro de Windows). En Linux está en beta (versión de prueba abierta).

Elegir entre ellas es cuestión de hábito, no de capacidad: las tres primeras leen el mismo `CLAUDE.md` y la misma configuración. El curso recomienda empezar por la terminal porque todo lo demás se aprende ahí, y pasar a un editor cuando quieras revisar diferencias con comodidad.

## Claude Code en la web y las sesiones en la nube, los entornos en la nube y los autoalojados

Hay otra forma de trabajar: que la sesión **no corra en tu computadora**. En **Claude Code en la web** (claude.ai/code), la sesión corre en una máquina virtual de Anthropic: clona tu repositorio de GitHub, hace el trabajo y deja los cambios en una rama. Puedes cerrar la computadora y seguirla desde cualquier navegador. Una **sesión en la nube** (*cloud session*) cuenta contra los límites de tu plan.

Hay dos tipos de **entorno en la nube** (*cloud environment*): el administrado por Anthropic y el **autoalojado** (*self-hosted*), que corre dentro de la infraestructura de tu organización y está pensado para Team y Enterprise, cuando el código no puede salir de la red de la empresa. En los dos, la cuenta debe ser de claude.ai: una clave de API (*Application Programming Interface*, la puerta para que un programa use a Claude) o una nube como Bedrock o Vertex no sirve para las sesiones en la nube (fuente: [Claude Code en la web](https://code.claude.com/docs/en/claude-code-on-the-web) y [entornos autoalojados](https://code.claude.com/docs/en/self-hosted-environments)).

Para los entornos autoalojados hay dos novedades de diciembre. La primera es el **Agent Proxy autoalojado** (*self-hosted Agent Proxy*, un intermediario), en **beta** desde el 18 de diciembre de 2026: un programa de Linux que corre en tu red, entre las sesiones de tus **runners** (las máquinas que ejecutan las sesiones autoalojadas) y los servicios que ellas llaman; consulta cada pedido con los servidores de Anthropic y, a los permitidos, les agrega la credencial, de modo que la sesión usa tus herramientas internas sin recibir sus claves. Es para organizaciones Team y Enterprise que cumplan las condiciones y necesita Claude Tag (capítulo [16](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html)) configurado. Dos cuidados: parte de los datos de la sesión, que pueden incluir *cookies* o claves de API, llega a Anthropic, y sin reglas de red que obliguen a pasar por el intermediario, una sesión puede conectarse directo a otros equipos (fuente: [Agent Proxy autoalojado](https://code.claude.com/docs/en/self-hosted-agent-proxy)). La segunda: desde el 19 de diciembre, en Team y Enterprise, el propietario puede apagar los entornos personales en la nube, para que las sesiones nuevas solo arranquen en entornos compartidos con la organización (fuente: [novedades de la semana](https://claude.com/changelog/also-shipped-december-14-2026)).

Un detalle del ejemplo: en la empresa de servicios, Claude Code solo está habilitado para dos grupos, «Desarrollo» (25 personas, entre ellas Adrián) y «Seguridad y TI» (TI es tecnología de la información; 8 personas, entre ellas Irene). Quien no esté en esos grupos no verá la pestaña Code. Esa decisión la toma la organización (capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html)).

## El móvil, el control remoto, compartir sesiones y los enlaces que abren una sesión lista

**El móvil.** La app de Claude para iOS y Android tiene una pestaña Code: sirve para lanzar y seguir sesiones en la nube, y también para ver las que corren en tu computadora. Los comandos `/mobile`, `/ios` y `/android` muestran un código para instalar la app.

**Control remoto** (*Remote Control*). Es una idea distinta de la nube: la sesión sigue corriendo **en tu computadora**, con tus archivos y herramientas, y la manejas también desde claude.ai/code o el móvil. Se inicia con `claude remote-control` o, dentro de una sesión, con `/remote-control` (o `/rc`). La computadora debe quedar encendida con la sesión abierta. Según la documentación está disponible con una cuenta de suscripción (Pro, Max, Ultra, Team y Enterprise), y en Team y Enterprise lo activa antes un Owner (*owner*, el propietario de la organización); no funciona con clave de API ni con una nube de terceros (fuente: [Remote Control](https://code.claude.com/docs/en/remote-control)).

*Diagrama: **Control remoto frente a sesión en la nube.** Dos columnas con cinco filas. Dónde corre: en tu computadora, o en una máquina virtual de Anthropic o de tu organización. Qué archivos ve: los tuyos tal cual están, o un clon nuevo del repositorio. Tu computadora: debe estar encendida con `claude` corriendo, o puede estar apagada. Desde dónde la sigues: la web o el móvil, o la web, el móvil, el escritorio o la terminal. Qué necesita: cuenta de claude.ai (y que el Owner lo active), o cuenta de claude.ai y GitHub.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-diagrama-4))

**Compartir sesiones.** Una sesión se puede compartir con un enlace. Cuidado: ese enlace expone la **conversación entera**, incluido cualquier secreto que haya aparecido en ella (una clave pegada, una ruta interna). Antes de compartir, revisa qué contiene.

**Enlaces que abren una sesión lista.** La documentación describe enlaces profundos (*deep links*) que abren Claude Code, o la app de escritorio, con un pedido ya escrito, listos para revisar y enviar. Sirven, por ejemplo, para poner en una guía interna un botón «Abrir en Claude Code» con el pedido de la tarea.

## Projects (beta), Claude en Chrome y el uso de la computadora

Tres piezas más, menos usadas al empezar:

- **Projects en Claude Code** (beta pública): una conversación que lanza muchas tareas en paralelo como sesiones en la nube, con los mismos repositorios e instrucciones. No es el «Proyecto» de claude.ai del capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html): es una función de Claude Code para repartir trabajo durante días. Para los Team y Enterprise, un Owner debe habilitarla.
- **Claude en Chrome** (`/chrome`): conecta Claude Code con la extensión de Chrome para abrir tu aplicación en el navegador, probarla, leer la consola y ver errores. No funciona dentro de WSL. El capítulo [18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) lo explica con más detalle.
- **Uso de la computadora** (*computer use*) en la CLI: Claude puede abrir apps y mirar la pantalla para probar lo que no se prueba desde la terminal. La documentación lo marca como disponible en macOS, para suscripciones Pro, Max y Ultra, y como beta pública para Team y Enterprise, con un Owner que lo habilite. En la empresa del ejemplo está apagado para todos salvo el grupo de Desarrollo.

## Instalación, primer uso, voz y accesibilidad en la terminal

La instalación recomendada es el instalador nativo del sitio oficial (fuente: [instalación](https://code.claude.com/docs/en/setup)). Los comandos de cada sistema son:

```
# macOS, Linux y WSL
curl -fsSL https://claude.ai/install.sh | bash
```

```
# Windows (PowerShell)
irm https://claude.ai/install.ps1 | iex
```

Una advertencia de sentido común: `curl ... | bash` ejecuta lo que descarga. Aquí la dirección es la del sitio oficial; con cualquier otra, lee antes el script. También existen `brew install --cask claude-code` en macOS y `winget install Anthropic.ClaudeCode` en Windows. Con `claude --version` compruebas que quedó instalado, y `claude doctor` hace un diagnóstico de solo lectura.

*Diagrama: **Primer uso en seis pasos.** De izquierda a derecha y en dos filas: instalar con el instalador del sitio oficial; comprobar con `claude --version`; ir a la carpeta del proyecto con `cd portal-clientes`; abrir con `claude` (pide iniciar sesión); crear el manual con `/init`, que genera un `CLAUDE.md`; y pedir algo de solo lectura, como «¿qué hace src/facturacion?».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-diagrama-5))

Para empezar, abre una terminal dentro de la carpeta del proyecto y escribe `claude`; la primera vez pide iniciar sesión con tu cuenta. Luego `/init` revisa el proyecto y crea el `CLAUDE.md` (el manual del capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html)). Un primer pedido seguro es de lectura: «explícame qué hace `src/facturacion` y qué pruebas tiene».

**Voz y accesibilidad.** El comando `/voice` activa el dictado: hablas y el texto aparece en la línea de pedido. Requiere una cuenta de claude.ai y, según la documentación oficial, está disponible de forma general (*general availability*, GA; sin etiqueta de beta). Para la accesibilidad, la terminal tiene la ventaja de ser texto puro, que lee un lector de pantalla; y puedes ajustar los atajos de teclado en `~/.claude/keybindings.json`.

### Práctica (en la terminal): Mira Claude Code por fuera, sin gastar nada

No hace falta una cuenta ni llamar a ningún modelo: solo lees lo que tu máquina ya sabe. Si no tienes Claude Code instalado, usa los comandos de instalación de esta sección y vuelve.

```
claude --version
claude --help
claude agents --help
```

Son los mismos comandos en Windows (PowerShell), macOS y Linux.

1. Anota la versión que muestra el primer comando.
2. En la ayuda, busca las opciones `--continue`, `--resume`, `--worktree` y `--permission-mode`.
3. Cuenta cuántos subcomandos aparecen (por ejemplo `mcp`, `plugin`, `agents`).

**Qué observar:** que la CLI es una herramienta de comandos como cualquier otra, y que casi todo lo que verás en los capítulos 21 a 23 aparece ya como una opción de la lista. Observa también que cada versión puede agregar opciones nuevas: compara con la ayuda vigente.

## Comparación: terminal, IDE, escritorio, web y móvil

| Superficie | Dónde corre | Cuándo conviene | Ojo |
|---|---|---|---|
| **Terminal** (CLI) | Tu computadora, SSH o WSL | Todo: scripts, comandos, automatización | Más curva de aprendizaje al principio |
| **VS Code / JetBrains** | Tu computadora | Revisar diferencias dentro del editor | Pide tener el editor abierto |
| **Escritorio** (pestaña Code) | Tu computadora, SSH o WSL | Varias sesiones a la vez, vista gráfica | En Linux está en beta |
| **Web** (claude.ai/code) | Nube (Anthropic o autoalojada) | El trabajo debe seguir sin tu computadora | Clona de GitHub; cuenta contra el plan |
| **Móvil** | Nube, o tu computadora con Remote Control | Lanzar o seguir sesiones de viaje | No instala ni ejecuta nada por sí mismo |
| **Remote Control** | Tu computadora | Dirigir una sesión local desde otro aparato | Computadora encendida con la sesión abierta |

*Diagrama: **Todas las superficies, un mismo agente.** Arriba, cinco superficies con las que diriges: terminal, editor (VS Code, Cursor, JetBrains), escritorio (pestaña Code), web (claude.ai/code) y móvil. En el centro, un recuadro único: Claude Code, el mismo bucle, las mismas herramientas, el mismo CLAUDE.md y los mismos permisos. Abajo, tres lugares donde corre: local (tu computadora, también por SSH o WSL), nube (máquinas de Anthropic o de tu organización) y Remote Control (en tu computadora, dirigida desde la web o el móvil).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-diagrama-2))

Para elegir sin darle vueltas, el segundo laboratorio hace las preguntas en orden: dónde está el código, cuánto dura la tarea, si debe seguir con la computadora apagada y desde dónde la sigues.

*Diagrama: **Árbol para elegir dónde abrir la sesión.** Primera pregunta: ¿el código está en tu equipo y debe terminar aunque cierres la computadora? Si es que no, o debe seguir sin ti, el camino va a una sesión en la nube (claude.ai/code, la app móvil o la pestaña Code), con Projects (beta) si son muchas tareas durante días y el entorno autoalojado si el código no puede salir de tu red. Si es que sí, segunda pregunta: ¿la quieres dirigir desde otro aparato? Si sí, Remote Control. Si no, tercera pregunta: ¿cómo prefieres leer los cambios? Terminal, editor o escritorio. Una nota: las sesiones en la nube y Remote Control piden una cuenta de claude.ai, no una clave de API.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-diagrama-3))

> **Laboratorio interactivo: ¿Dónde abro la sesión?**
>
> Responde seis preguntas: dónde está el código, cuánto dura la tarea, si debe seguir con la computadora apagada, desde dónde la sigues, cómo prefieres leer los cambios y con qué cuenta entras. El laboratorio te recomienda una superficie, dónde corre, desde dónde la diriges y su estado. Cambia una respuesta (por ejemplo la cuenta) y mira cómo cambia.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html#20-lab-2

> **Un caso real.** Un operador de fibra hasta el hogar (*Fiber To The Home*, FTTH) de la región tiene un equipo de plataforma que mantiene un portal de clientes. Dos desarrolladores usan la terminal en su computadora; una tercera persona deja corriendo, antes de irse, una sesión en la nube que migra un paquete de pruebas, y revisa el resultado desde el móvil en el tren. El equipo de seguridad exige que un servicio sensible corra en un entorno autoalojado, dentro de su red. Nadie usa una superficie «mejor»: cada una responde a una pregunta distinta.

## Documentación oficial: code.claude.com/docs

- [Visión general](https://code.claude.com/docs/en/overview): qué es Claude Code y dónde se usa.
- [Plataformas y entornos](https://code.claude.com/docs/en/platforms): la lista oficial de superficies y lo que cada una permite.
- [Cómo funciona Claude Code](https://code.claude.com/docs/en/how-claude-code-works): el bucle del agente y las herramientas.
- [Guía rápida](https://code.claude.com/docs/en/quickstart) y [instalación](https://code.claude.com/docs/en/setup): primer uso paso a paso.
- [Claude Code en la web](https://code.claude.com/docs/en/claude-code-on-the-web) y [entornos autoalojados](https://code.claude.com/docs/en/self-hosted-environments): sesiones en la nube.
- [Remote Control](https://code.claude.com/docs/en/remote-control): dirigir una sesión local desde la web o el móvil.
- [Disponibilidad por plan](https://code.claude.com/docs/en/feature-availability): qué función está en qué plan y con qué estado.
- [Claude en Chrome](https://code.claude.com/docs/en/chrome) y [uso de la computadora](https://code.claude.com/docs/en/computer-use): probar aplicaciones.

La idea clave: **Claude Code es el mismo agente en todas partes; la superficie decide dónde corre y desde dónde lo diriges.**

### Pruébate

- **¿Cuáles son las tres fases del bucle del agente y qué hace cada una?**
  Respuesta: Reunir contexto (leer archivos, buscar, ver el estado de git), actuar (editar, crear, ejecutar comandos) y verificar (correr pruebas, leer errores). Si la verificación falla, vuelve a empezar.
- **En el laboratorio, el primer arreglo no pasa todas las pruebas. ¿Qué lo descubre?**
  Respuesta: La verificación: al correr `npm test` otra vez falla la prueba del año bisiesto. Sin ese paso, el arreglo incompleto habría llegado al repositorio.
- **¿Qué diferencia hay entre Remote Control y una sesión en la nube?**
  Respuesta: En Remote Control la sesión corre en tu computadora (que debe estar encendida) y la diriges desde otro aparato; en la nube corre en una máquina virtual y tu computadora puede estar apagada.
- **¿Puede Adrián abrir una sesión en la nube con una clave de API?**
  Respuesta: No: las sesiones en la nube y Remote Control piden una cuenta de claude.ai (y en Team y Enterprise, que la organización las habilite).
- **¿Qué riesgo tiene compartir el enlace de una sesión?**
  Respuesta: Expone la conversación completa, con cualquier secreto que haya aparecido en ella; hay que revisarla antes.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **máquina virtual** (*virtual machine*, VM) y en qué se diferencia de un contenedor?
   Pista: busca «máquina virtual frente a contenedor explicado».
2. ¿Por qué se prefieren las claves SSH a las contraseñas para entrar a otra máquina?
   Pista: busca «SSH clave pública privada explicado».
3. ¿En qué se diferencian WSL 1 y WSL 2, y cuál conviene para un proyecto con muchos archivos?
   Pista: busca «WSL 1 vs WSL 2».
4. ¿Qué es la **integración continua** (*continuous integration*, CI) y qué relación tiene con las pruebas de un proyecto?
   Pista: busca «qué es integración continua» o mira el curso [DevOps](https://aaramirez.github.io/devops/).
