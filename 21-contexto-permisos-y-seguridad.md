---
titulo: "Contexto, permisos y seguridad en Claude Code"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 21 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Contexto, permisos y seguridad en Claude Code

*Adrián Cuéllar ya sabe que Claude Code puede leer, editar y ejecutar. Ahora tiene que decidir qué sabe Claude del proyecto y qué puede hacer sin preguntarle. Este capítulo explica el CLAUDE.md y la memoria, la configuración por niveles, las sesiones y los puntos de control, los modelos y el esfuerzo, los modos de permiso y el sandbox. Harás dos laboratorios: elegir el modo de permiso para diez acciones y ver qué nivel de configuración gana.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html.

**Adrián Cuéllar**, desarrollador de la empresa de servicios ficticia, ya vio en el capítulo [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) que Claude Code lee, edita y ejecuta. Hoy quiere dejar el proyecto `portal-clientes` listo para trabajar con él con tranquilidad: que Claude sepa cómo se prueba el proyecto, que no toque `src/legado/` y que no ejecute nada peligroso sin preguntar.

**Actualizado al 21 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Los datos del proyecto y de la empresa son ejemplos sintéticos, y las cifras de gasto son ilustrativas.

## El manual del proyecto: CLAUDE.md, las reglas por carpeta y la memoria automática

Cada sesión de Claude Code (la herramienta de programación de Anthropic) empieza sin recordar la anterior. Lo que le da continuidad es un archivo de texto: el **`CLAUDE.md`**, el manual del proyecto que Claude lee al abrir la sesión. Es como la hoja de instrucciones que se le deja a la persona que cubre tu turno.

> **Imagínalo así.** La hoja de instrucciones para quien cubre tu turno. No explica todo el oficio; dice lo que en este lugar es distinto: dónde están las llaves, qué no se toca y cómo se cierra el día.

El del portal de Adrián tiene tres líneas útiles: las pruebas se corren con `npm test`, no se toca `src/legado/` y los mensajes de commit van en español. La documentación (fuente: [memoria](https://code.claude.com/docs/en/memory)) lo ubica en cuatro lugares, del más general al más personal: uno **administrado** por la organización, el de **usuario** (`~/.claude/CLAUDE.md`), el del **proyecto** (`./CLAUDE.md` o `./.claude/CLAUDE.md`, que se comparte por git) y el **local** (`./CLAUDE.local.md`, solo tuyo). Además, las **reglas por carpeta** (`.claude/rules/*.md`) pueden llevar un campo `paths` y entonces solo se cargan cuando Claude toca archivos que coinciden, por ejemplo las convenciones de `src/api/`.

La **memoria automática** (*auto memory*) es otra cosa: notas que Claude escribe por su cuenta sobre lo que aprende (comandos, preferencias), guardadas en `~/.claude/projects/<proyecto>/memory/`. Al abrir la sesión se carga el inicio del `MEMORY.md` (las primeras 200 líneas o 25 KB). Se activa o desactiva con `/memory`. El `/init` crea un primer `CLAUDE.md` a partir del proyecto, y `/memory` los abre para editarlos. (La memoria de claude.ai, que es otra, está en el capítulo [6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html).)

*Diagrama: **Qué entra a la ventana de contexto.** A la izquierda, seis fuentes de instrucciones: la organización (CLAUDE.md gestionado por tecnología de la información), el usuario (`~/.claude/CLAUDE.md`), el proyecto (`./CLAUDE.md`, se comparte con git), local (`./CLAUDE.local.md`, solo tú), reglas (`.claude/rules/*.md` con `paths`) y memoria automática (`MEMORY.md`, 200 líneas o 25 KB). Todas apuntan a una ventana de contexto con cuatro capas: instrucciones y memoria, la conversación, los archivos leídos y las salidas de comandos. Cuando se llena, Claude compacta solo. Abajo, un aviso: es contexto, no obligación; lo que debe cumplirse siempre va en un hook (un comando que se ejecuta solo en un momento fijo; capítulo 22).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-diagrama-1))

Dos reglas de buen manual. **Corto y concreto**: la documentación recomienda mantenerlo bajo unas 200 líneas, porque lo que ocupa contexto en cada sesión compite con tu trabajo. **Contexto, no cumplimiento**: Claude lee el `CLAUDE.md` y suele seguirlo, pero no hay garantía. Si algo no debe ocurrir nunca (editar `src/legado/`), una regla de denegar o un hook lo hace cumplir; el capítulo [22](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html) lo muestra. Y `/doctor prompt-audit` ayuda a ver qué pesa en el contexto.

## La configuración por niveles y la precedencia

Las preferencias (permisos, modelo, variables de entorno, hooks) viven en archivos **`settings.json`** en cinco lugares. En orden de mayor a menor precedencia, según la página de configuración (fuente: [configuración](https://code.claude.com/docs/en/settings)):

1. **Administrada**: la pone la organización y prevalece sobre las demás, con matices: la documentación («Exceptions to managed settings precedence») dice que un valor más estricto de otro nivel puede prevalecer, y `allowManagedPermissionRulesOnly` hace que solo cuenten las reglas administradas.
2. **Línea de comandos**: banderas como `--settings`, solo para esa sesión.
3. **Local del proyecto**: `.claude/settings.local.json`, personal, fuera de git.
4. **Compartida del proyecto**: `.claude/settings.json`, la que va a git.
5. **Usuario**: `~/.claude/settings.json`, para todos tus proyectos.

La regla es sencilla para un **valor suelto** (por ejemplo `model`): gana el nivel más alto que lo define. Para las **listas** (por ejemplo `permissions.allow`) no hay ganador: se **combinan** las de todos los niveles. Y cuando dos reglas chocan, el orden es **denegar, preguntar, permitir**, y la primera que coincide manda; una regla de permitir no puede abrir una excepción dentro de una de denegar. Con `/status` ves qué archivos se cargaron.

*Diagrama: **La escalera de precedencia.** Cinco peldaños de arriba abajo: 1, administrada (la pone la organización; casi nada la pisa, con excepciones documentadas); 2, línea de comandos (`--settings`, solo esa sesión); 3, local del proyecto (`.claude/settings.local.json`); 4, compartida del proyecto (`.claude/settings.json`); 5, usuario (`~/.claude/settings.json`). Una flecha vertical dice «gana» arriba y «pierde» abajo. Debajo, dos recuadros: un valor suelto se queda con el valor del nivel más alto; una lista combina los niveles.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-diagrama-2))

El laboratorio lo muestra con el caso de Adrián: cambia una regla en cada nivel y mira cuál gana.

> **Laboratorio interactivo: La precedencia de la configuración**
>
> Pon un valor en cada uno de los cinco niveles. Con la clave `model` (un valor suelto) ves que gana el nivel más alto que la define. Con las reglas de permisos (una lista) ves que se combinan y que denegar se evalúa primero: un nivel que permite `git push` no vence a otro que lo deniega.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-lab-2

## Sesiones, compactación del contexto, puntos de control y worktrees

Una **sesión** (*session*) es una conversación con Claude Code sobre un proyecto. Se puede continuar la última con `claude --continue`, elegir otra con `claude --resume` y ramificar una con `/branch`. Cada sesión tiene una **ventana de contexto** (*context window*, la cantidad de texto que Claude puede tener presente a la vez: capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html)). Con `/context` ves qué la ocupa y con `/compact` resumes la conversación para liberar espacio; Claude también compacta solo cuando se llena. Una sección «Compact Instructions» en el `CLAUDE.md` dice qué conservar al resumir.

Los **puntos de control** (*checkpoints*) son el botón de deshacer. Cada pedido que inicia un turno crea uno (se guardan los últimos 100), y con `/rewind` o pulsando Esc dos veces eliges a cuál volver. Puedes restaurar **código y conversación**, solo la **conversación**, solo el **código**, o **resumir** desde o hasta ese punto para liberar contexto sin tocar archivos. Con una limitación que conviene aprender de memoria: los cambios hechos solo por comandos de la terminal (por ejemplo `sed`) sobre archivos que Claude no editó **no se rastrean**; para eso está Git. Los puntos viven con la sesión y se limpian pasado un tiempo (por defecto, unos 30 días) (fuente: [puntos de control](https://code.claude.com/docs/en/checkpointing)).

*Diagrama: **Los puntos de control.** Una línea con cinco puntos, uno por pedido; el tercero está marcado («cambia el redondeo»). Desde él, la acción `/rewind` (o Esc Esc) abre cuatro opciones: restaurar código y conversación, restaurar la conversación (el código queda como está), restaurar el código (la conversación se queda) y resumir desde aquí o hasta aquí (libera contexto, no toca archivos). Abajo, una advertencia: lo hecho solo por comandos en archivos que Claude no editó no se rastrea; ahí se usa Git.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-diagrama-5))

Las **worktrees** (*git worktrees*) son copias de trabajo del mismo repositorio en carpetas distintas, cada una con su rama: permiten que dos tareas no se pisen. `claude --worktree arreglo-fechas` (o `-w`) crea una en `.claude/worktrees/arreglo-fechas/`, en la rama `worktree-arreglo-fechas`. El capítulo [23](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html) las usa para trabajar en paralelo.

## Modelos, esfuerzo, modo rápido, asesor y Code Mode

Claude Code usa el modelo y el nivel de esfuerzo que elijas, y ambos se cambian con `/model` y `/effort`. Los alias son atajos: `opus`, `sonnet`, `haiku`, `fable`, y también `default`, `best`, `sonnet[1m]` y `opus[1m]` (ventana de 1 millón de tokens) y `opusplan` (Opus para planear y Sonnet para ejecutar). En la API de Anthropic, desde el 21 de diciembre de 2026 `opus` es Opus 5.6, `sonnet` es Sonnet 5.6, `haiku` es Haiku 5.5 y `fable` es Fable 5.2. `default` es Opus 5.6 en Pro, Max, Ultra, Team y la API; en Enterprise sigue en Opus 5.5 y Opus 5.6 se elige cuando la organización lo permite. Para usar los dos modelos 5.6 hace falta Claude Code **2.1.354** o posterior (`claude update`), y Opus 5.5 y Sonnet 5.5 siguen disponibles con su nombre completo (fuente: [configuración de modelos](https://code.claude.com/docs/en/model-config)). Los modelos en sí se explican en el capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html).

El **esfuerzo** (*effort*) tiene cinco niveles, de `low` a `max`, más `auto`; en esos modelos el nivel de partida es `medium`, y `max` solo vale para la sesión actual. **Ultracode** no es un nivel de esfuerzo sino un ajuste propio de Claude Code que organiza flujos de trabajo (`/effort ultracode`), y se ve en el capítulo 23. El **modo rápido** (*fast mode*, `/fast`) hace que algunos modelos respondan hasta 2,5 veces más rápido a un precio más alto: US$16 y US$80 por millón de tokens (entrada y salida) en Fable 5.2, y US$8 y US$40 en Opus 5.5; con suscripción se paga solo con créditos de uso. El modo rápido de Opus 5.6 existe solo en Claude en Google Cloud (*Claude Models on Google Cloud*): con la API de Anthropic y con las suscripciones, al usar `/fast` Claude Code trabaja con Opus 5.5 (fuente: [modo rápido](https://code.claude.com/docs/en/fast-mode)).

Dos funciones **experimentales** no deben formar parte de un flujo del que dependa la entrega. **Code Mode**, apagado por defecto, sigue así. El **asesor** (*advisor*), que consulta a un segundo modelo en momentos clave, además se retira: desde el **5 de enero de 2027** se apaga por defecto en la terminal, Claude Desktop y VS Code cuando usas Claude Code con la API y las aplicaciones de Anthropic (para Enterprise facturado por AWS Marketplace, el 20 de enero). Por ahora se puede volver a encender con la variable de entorno `CLAUDE_CODE_ENABLE_DEPRECATED_ADVISOR=1` (desde la versión 2.1.353) y sus consultas cuentan en tu uso o se cobran; la documentación recomienda elegir un solo modelo fuerte con `/model` (fuente: [asesor](https://code.claude.com/docs/en/advisor) y [anuncio](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)).

## Los modos de permiso: manual, aceptar ediciones, modo plan, modo automático y omitir permisos

Claude Code pide permiso antes de hacer algo que cambia cosas. Cuánto pide depende del **modo de permiso** (*permission mode*) (fuente: [modos de permiso](https://code.claude.com/docs/en/permission-modes)). Con Shift+Tab en la terminal recorres los modos:

- **Manual** (`default`): pregunta por cada edición y cada comando. Lo más seguro y lo más lento. - **Aceptar ediciones** (`acceptEdits`): las ediciones y comandos comunes de archivos (`mkdir`, `mv`, `cp`, `rm`, `sed`) dentro de la carpeta del proyecto pasan solos; lo demás pregunta. - **Plan** (`plan`): Claude solo lee y propone un plan; hasta que lo apruebas no edita. Se entra con Shift+Tab o `/plan`. - **Automático** (`auto`): un **clasificador** revisa cada acción y bloquea las riesgosas (descargar y ejecutar con `curl | bash`, empujar con fuerza, desplegar a producción, borrar masivamente en la nube). Está en todos los planes con modelos recientes, es el modo de partida en la terminal y en VS Code desde la versión 2.1.283, y una organización puede deshabilitarlo con `permissions.disableAutoMode`. Si el clasificador bloquea tres veces seguidas, o veinte en total, el modo se pausa y vuelve a preguntar a una persona. Desde el **16 de febrero de 2027**, el modo automático exigirá que las revisiones de seguridad se hagan en los servidores de Anthropic y las revisiones en tu equipo dejarán de funcionar. Para conservarlo: Claude Code **2.1.345** y Claude Desktop **19.9903.1** o posteriores; si usas una puerta de enlace o un intermediario hacia el modelo (*gateway* o *proxy*), que deje pasar pedidos y respuestas sin cambios y los dirija a un modelo Claude; en scripts y en integración continua, actualizar Claude Code y el SDK (*software development kit*, kit para programar), y en los *runners* autoalojados quitar la variable `CLAUDE_CODE_AUTO_MODE_SERVER=0` (fuente: [cambios del modo automático](https://claude.com/changelog/auto-mode-changes-february-16)). - **No preguntar** (`dontAsk`): todo lo que preguntaría se niega; es para integración continua (*continuous integration*, CI) y no entra en el ciclo de Shift+Tab. - **Omitir permisos** (`bypassPermissions`, bandera `--dangerously-skip-permissions`): casi nada se revisa. Solo para contenedores o máquinas virtuales aisladas; rechaza ejecutarse como administrador (*root*) y la organización puede bloquearlo con `permissions.disableBypassPermissionsMode`.

*Diagrama: **Los seis modos, del que más pregunta al que menos.** Seis tarjetas en dos filas. Manual: tú respondes en cada edición y comando, para trabajo delicado o código ajeno. Aceptar ediciones: tú respondes en los comandos que no son de archivos del proyecto. Plan: tú respondes al aprobar el plan; antes, Claude solo lee y propone. Auto: un clasificador revisa y bloquea lo riesgoso; para tareas largas. No preguntar: nadie, lo que preguntaría se niega solo (CI cerrado). Omitir permisos: nadie, casi todo corre; solo en contenedores o máquinas virtuales. Pie: en la CLI, Shift+Tab recorre los modos.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-diagrama-3))

*Diagrama: **El camino de una acción.** Claude pide editar un archivo o correr un comando. 1, las reglas: denegar, luego preguntar, luego permitir; la primera que coincide manda. 2, el modo: si ninguna regla decide, el modo define qué se pregunta. 3, la aprobación: tú respondes o, en modo auto, lo decide el clasificador. Si hay una regla de denegar o un bloqueo, la acción se rechaza y Claude recibe el motivo. 4, el sandbox (si está activo, solo para Bash) limita qué archivos y red toca el comando. 5, se ejecuta y el resultado vuelve a Claude.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-diagrama-4))

Una idea importante: **las reglas mandan sobre el modo**. Una regla de denegar como `Edit(src/legado/**)` en `.claude/settings.json` bloquea esa edición en cualquier modo, incluso en omitir permisos. Por eso, con reglas de denegar bien escritas, es posible usar un modo más permisivo sin perder los límites del proyecto. El laboratorio pone a prueba diez acciones del portal contra los seis modos.

> **Laboratorio interactivo: Elige el modo de permiso**
>
> Diez acciones de Claude en el portal de Adrián (leer un archivo, editar `fechas.ts`, correr `npm test`, `curl | bash`, `git push --force`, `rm -rf ~`, editar una ruta protegida…) frente a los seis modos de permiso. Para cada combinación ves si pasa solo, si pregunta, si decide el clasificador o si se bloquea. Activa la regla de denegar `src/legado/` y mira que gana sobre todos los modos.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html#21-lab-1

## El sandbox de Bash, los contenedores de desarrollo y la seguridad de los datos

Un permiso responde «¿puede Claude intentar esto?». El **sandbox** (*sandbox*, caja de arena) responde otra pregunta: «mientras corre, ¿hasta dónde llega el comando?». Con `/sandbox` se activa para la herramienta de Bash en macOS, Linux y WSL2 (la segunda versión del Linux dentro de Windows): limita qué archivos y qué red puede tocar el comando. La propia documentación aclara que no es una frontera de seguridad absoluta, y que los hooks y los servidores MCP (*Model Context Protocol*, conectores a herramientas externas; capítulo 22) locales corren fuera de él (fuente: [sandbox](https://code.claude.com/docs/en/sandboxing)). Los permisos deciden primero; el sandbox limita durante la ejecución.

Para el modo de omitir permisos, la documentación recomienda un **contenedor de desarrollo** (*dev container*): un entorno aislado y reproducible, definido en el repositorio, donde un error no alcanza tu computadora (fuente: [contenedores de desarrollo](https://code.claude.com/docs/en/devcontainer)). La página de seguridad añade las prácticas de siempre: revisar lo que Claude propone antes de aprobar, no pegar secretos en la conversación (recuerda que compartir una sesión comparte lo que haya en ella) y cuidar lo que traen los servidores MCP y los plugins. Qué hace Anthropic con los datos de tu uso y cuánto se retiene es tema del capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html); y el curso [Seguridad informática](https://aaramirez.github.io/seguridad-informatica/) da el contexto general.

> **En la práctica.** En la empresa del ejemplo, el equipo de Adrián parte del modo «aceptar ediciones» en su máquina, con reglas de denegar para `src/legado/` y para los archivos con claves. Irene, de «Seguridad y TI», revisa que el modo de omitir permisos solo se use dentro del contenedor de desarrollo del repositorio. El tope de gasto por persona del grupo de Desarrollo (US$200 al mes, un valor ilustrativo) vive en la configuración de la organización, no en la de cada proyecto.

### Práctica (en la terminal): Lee en tu máquina los modos de permiso

No cambias nada ni llamas a ningún modelo. Pide la ayuda y busca la opción de los modos.

```
# Windows (PowerShell)
claude --help | Select-String "permission"
```

```
# macOS y Linux
claude --help | grep -i permission
```

Después abre en el navegador la página [Modos de permiso](https://code.claude.com/docs/en/permission-modes) y busca la tabla que dice qué pasa con cada tipo de acción en cada modo.

1. Anota los valores que acepta `--permission-mode`.
2. En la tabla de la página, busca qué ocurre con `rm -rf ~` en el modo automático y en el modo de no preguntar.
3. Busca qué dice sobre cómo puede una organización deshabilitar el modo automático.

**Qué observar:** que los nombres de los modos de la bandera (por ejemplo `acceptEdits`) son los mismos que usan los archivos de configuración, y que una acción de ruta crítica pregunta incluso donde casi todo está permitido.

## Comparación: los modos de permiso según el riesgo de la tarea

| Tarea | Modo recomendado | Por qué |
|---|---|---|
| Entender un proyecto ajeno | **Plan** | Solo lee y propone; no cambia nada |
| Arreglar un error pequeño con pruebas | **Aceptar ediciones** | Las ediciones fluyen; los comandos fuera de archivos preguntan |
| Código delicado (facturación, cobros) | **Manual** | Revisas cada cambio |
| Tarea larga y bien delimitada | **Auto** | Un clasificador vigila; paras si bloquea |
| Integración continua sin persona | **No preguntar** | Lo que no está permitido por reglas se niega |
| Experimento en un contenedor aislado | **Omitir permisos** | Si algo sale mal, se tira el contenedor |

## Documentación oficial: memoria, configuración, sesiones, puntos de control, modelos y permisos

- [Memoria (CLAUDE.md y memoria automática)](https://code.claude.com/docs/en/memory): dónde va cada archivo y cuánto se carga.
- [Configuración](https://code.claude.com/docs/en/settings): niveles, precedencia y claves principales.
- [Sesiones](https://code.claude.com/docs/en/sessions) y [ventana de contexto](https://code.claude.com/docs/en/context-window): continuar, ramificar y compactar.
- [Puntos de control](https://code.claude.com/docs/en/checkpointing): qué se rastrea y qué no.
- [Configuración de modelos](https://code.claude.com/docs/en/model-config) y [modo rápido](https://code.claude.com/docs/en/fast-mode): alias, esfuerzo y precios.
- [Modos de permiso](https://code.claude.com/docs/en/permission-modes) y [permisos](https://code.claude.com/docs/en/permissions): reglas, orden y modo automático.
- [Sandbox](https://code.claude.com/docs/en/sandboxing), [contenedores de desarrollo](https://code.claude.com/docs/en/devcontainer) y [seguridad](https://code.claude.com/docs/en/security).

La idea clave: **El contexto dice qué saber; los permisos dicen qué se puede hacer sin preguntar.**

### Pruébate

- **¿Por qué el `CLAUDE.md` no basta para impedir que Claude edite `src/legado/`?**
  Respuesta: Porque es contexto: Claude lo lee y suele seguirlo, pero no hay garantía. Lo que no debe ocurrir nunca va en una regla de denegar o en un hook.
- **Un nivel permite `Bash(git push *)` y otro lo deniega. ¿Qué pasa?**
  Respuesta: Se combinan las listas de todos los niveles; al chocar, se evalúa denegar primero, así que gana denegar.
- **¿Qué no puede deshacer `/rewind`?**
  Respuesta: Los cambios hechos solo por comandos de la terminal en archivos que Claude no editó. Para eso se usa Git.
- **¿En qué se diferencian el modo automático y el modo de omitir permisos?**
  Respuesta: En el automático un clasificador revisa cada acción y bloquea las riesgosas; en omitir permisos casi nada se revisa, por eso solo se usa en contenedores o máquinas virtuales aisladas.
- **¿Para qué sirve el sandbox si ya hay permisos?**
  Respuesta: Los permisos deciden si se intenta una acción; el sandbox limita hasta dónde llega el comando mientras corre. Y no es una frontera de seguridad absoluta.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el **principio de mínimo privilegio** (*least privilege*) y cómo se aplica a un agente que ejecuta comandos?
   Pista: busca «principio de mínimo privilegio seguridad informática».
2. ¿Qué es una **rama** (*branch*) de Git y por qué cada worktree tiene la suya?
   Pista: busca «git worktree explicado».
3. ¿Qué es la **inyección de instrucciones** (*prompt injection*) y por qué importa para un agente que lee archivos y páginas web?
   Pista: busca «prompt injection explicado».
4. ¿Cómo funcionan los permisos de archivos de Linux (leer, escribir, ejecutar) y en qué se parecen a las reglas de permitir y denegar?
   Pista: busca «permisos de archivos Linux chmod explicado».
