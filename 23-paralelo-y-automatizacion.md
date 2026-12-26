---
titulo: "Trabajo en paralelo y automatización"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 23 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Trabajo en paralelo y automatización

*Adrián Cuéllar tiene que migrar 30 módulos del portal de un cliente HTTP viejo a fetch. Hacerlos uno por uno son horas; repartirlos entre varios agentes ahorra tiempo pero gasta más uso y deja errores sin ver. Este capítulo explica las formas de repartir el trabajo en Claude Code, los mensajes entre sesiones, las tareas programadas, el modo sin interfaz y la integración con GitHub, GitLab y Slack. Harás un laboratorio: repartir la migración y mirar tiempo, consumo y errores.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html.

**Adrián Cuéllar**, desarrollador de la empresa de servicios ficticia, debe migrar 30 módulos de `portal-clientes` que usan `clienteHttpViejo` para que usen `fetch`, la función estándar del lenguaje. Cada módulo es un cambio pequeño y parecido. Hacerlo en una sola sesión tarda; repartirlo en varias parece obvio. Este capítulo muestra qué opciones hay, qué cuestan y cómo no perder el control.

**Actualizado al 21 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Varias funciones de este capítulo están en vista previa o son experimentales: se dice en cada una. Los datos del proyecto son ejemplos sintéticos.

## De un programador a un equipo: cuándo conviene repartir el trabajo

Un cocinero solo prepara un plato a la vez; con tres cocineros salen tres platos, pero hace falta quien reparta los pedidos, que no choquen en la misma plancha y que alguien pruebe cada plato antes de servirlo. Con Claude Code pasa igual: repartir ahorra tiempo de reloj, pero **gasta más uso** (cada agente es una conversación más) y **añade coordinación**.

> **Imagínalo así.** La cocina con varios cocineros. El tiempo baja, pero hace falta repartir bien los pedidos, evitar que dos usen la misma plancha y probar cada plato antes de servirlo. Si los platos dependen unos de otros, no se pueden preparar a la vez.

Conviene repartir cuando las tareas son **independientes** (cada módulo se migra sin tocar a los otros), cuando son **muchas** y parecidas, o cuando una tarea lateral llenaría de resultados la conversación principal. No conviene cuando cada paso depende del anterior ni cuando las tareas tocan los mismos archivos: ahí el paralelismo produce conflictos.

La documentación oficial de agentes (fuente: [agentes en paralelo](https://code.claude.com/docs/en/agents)) enumera cinco formas, que son las secciones siguientes.

*Diagrama: **Cinco formas de repartir el trabajo.** Una tabla con cinco filas y cuatro columnas (forma, quién coordina, dónde corre, estado). Subagentes: Claude, turno a turno, vuelve con un resumen; tu sesión; estable. Vista de agentes: tú despachas y miras (`claude agents`); tu computadora, en segundo plano; vista previa de investigación. Equipos de agentes: un líder Claude con una lista de tareas compartida; tu computadora; experimental, apagado por defecto. Workflows dinámicos: un guion que Claude escribe y un motor ejecuta; tu sesión, en segundo plano; sin etiqueta de beta. Projects: una conversación que lanza hilos; la nube (o tu equipo con Remote Control); beta pública.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html#23-diagrama-1))

## Tareas en segundo plano, la vista de agentes y los equipos de agentes

Los **subagentes** (capítulo [22](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html)) ya son paralelismo básico: Claude lanza varios a la vez, cada uno en su contexto, y recibe un resumen de cada uno. Hay un límite de 64 subagentes concurrentes según el registro de cambios de la versión 2.1.349. Las **tareas en segundo plano** permiten que un comando largo o una sesión siga mientras tú haces otra cosa; `claude --bg` inicia una sesión así, y `claude attach`, `claude logs` y `claude stop` la siguen y la paran.

La **vista de agentes** (*agent view*, vista previa de investigación) es un panel con `claude agents` donde ves, en una sola lista, las sesiones que lanzaste y su estado, y las despachas tú. Los **equipos de agentes** (*agent teams*, experimental, se activan con la variable `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`) son otro modelo: un líder reparte una lista de tareas compartida a varios compañeros, que además se pueden escribir entre sí. Consumen bastante más uso.

*Diagrama: **Subagentes frente a equipos.** A la izquierda, un agente principal con tres subagentes, cada uno con su propio contexto: flechas continuas del principal hacia ellos («pide el trabajo») y punteadas de regreso («vuelve un resumen»); Claude decide, turno a turno, qué lanzar. A la derecha, un líder con tres compañeros y debajo una lista de tareas compartida; los compañeros se escriben entre sí y consumen mucho más uso. Pie: los dos gastan uso de tu plan.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html#23-diagrama-2))

## Los workflows dinámicos, `/deep-research` y ultracode

Un **workflow dinámico** (*dynamic workflow*) es un guion en JavaScript que Claude escribe y que el entorno de ejecución de Claude Code corre, lanzando desde decenas hasta cientos de agentes y coordinando sus resultados, incluso verificándolos entre sí. Disponible en todos los planes de pago, la API y las nubes; en Pro se activa en `/config`. Se ven con `/workflows`. La skill incluida `/deep-research` usa un workflow para investigar un tema con muchos agentes. **Ultracode** (`/effort ultracode`) es un ajuste de Claude Code, no un nivel de esfuerzo: hace que Claude organice sus propios flujos de trabajo. Los tres sirven para tareas grandes y bien definidas, no para arreglar una prueba.

## Mensajes entre sesiones, `/batch` para cambios masivos y `/goal` para trabajar hasta cumplir una condición

Con la **mensajería entre sesiones** (*cross-session messaging*, desde la versión 2.1.224), varias sesiones abiertas se ven y se escriben: `/list-agents` o `/peers` las listan, y Claude usa las herramientas `ListAgents` y `SendMessage`. Sirve para que una sesión avise a otra que terminó o que necesita una respuesta.

`/batch` es el comando que usa Adrián. Le dices el cambio masivo («migra los módulos de `clienteHttpViejo` a `fetch`»); Claude investiga y divide el trabajo en entre 5 y 30 unidades, te muestra el plan y, **si lo apruebas**, lanza un subagente por unidad en su propia worktree. Cada uno edita, corre `npm test` y abre un pull request (*pull request*, PR: la solicitud de fusionar sus cambios en la rama principal para que otra persona los revise). Necesita un repositorio git (o un hook `WorktreeCreate` que haga las copias).

*Diagrama: **El flujo de `/batch`.** Seis pasos: tu pedido («/batch migra los módulos de clienteHttpViejo a fetch»); 1, Claude investiga y divide en 5 a 30 unidades independientes; 2, el plan, que tú apruebas antes de que arranque nada; 3, una worktree por unidad, cada subagente con su copia de los archivos; 4, cada unidad edita, corre `npm test` y abre un pull request; 5, tú revisas, y nada se fusiona solo. Abajo, un aviso: necesita un repositorio git o un hook WorktreeCreate; un PR por unidad es más fácil de revisar y de deshacer.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html#23-diagrama-3))

Otra pieza distinta es `/goal`: se le da una **condición de fin** («hasta que `npm test` pase y no queden advertencias del linter, el revisor automático de estilo y errores») y después de cada turno un evaluador comprueba si se cumplió; si no, Claude sigue. `/goal` no exige un modo de permiso en particular, pero para que trabaje sin que lo vigiles conviene el modo automático del capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html): en ese modo corre sin detenerse a pedir permiso, mientras que en otro se detendría en cada acción que lo requiera.

> **Laboratorio interactivo: Reparte la migración**
>
> Los 30 módulos de Adrián y seis formas de repartir (una sola sesión, subagentes, vista de agentes, equipos, workflow y `/batch`). Elige la forma, cuántos módulos comparten un archivo común y si tú revisas cada resultado. El laboratorio calcula tiempo, uso relativo, choques por archivos y errores que se escapan, con supuestos ilustrativos que se muestran en pantalla (no son medidas de Claude Code).
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html#23-lab-1

Lo que muestra el laboratorio es una regla práctica, no una medida: los métodos con verificación incorporada (pruebas por unidad en `/batch`, verificación cruzada en un workflow) dejan escapar menos errores, y los que comparten carpeta sin aislamiento chocan cuando varios módulos tocan el mismo archivo. Revisar tú cada resultado baja los errores más que cualquier método.

## `/loop`, `/schedule` y las tareas programadas del escritorio

No todo es repartir: a veces hay que **repetir** o **programar**. Son tres opciones, con requisitos distintos (fuente: [tareas programadas](https://code.claude.com/docs/en/scheduled-tasks)):

- **`/loop`**: repite un pedido o un comando cada cierto intervalo (o a ritmo propio de Claude) mientras la sesión sigue abierta. Mínimo, un minuto.
- **Tareas programadas del escritorio**: corren en tu computadora aunque no tengas una sesión abierta, con tus archivos locales; la computadora debe estar encendida. Mínimo, un minuto si se lo pides a Claude y una hora en los formularios.
- **Tareas programadas en la nube** (antes «rutinas», vista previa de investigación en Claude Code): corren en la nube con un clon nuevo del repositorio, sin que tu computadora ni una sesión estén abiertas. Mínimo, una hora. Se disparan por horario, por llamada de API o por un evento de GitHub; `/schedule` las crea. La organización las habilita en la configuración de capacidades.

*Diagrama: **Tres formas de programar.** Una tabla con tres columnas (en la nube, en el escritorio, `/loop`) y cinco filas. Dónde corre: la nube, tu computadora, tu computadora. Computadora encendida: no hace falta, sí, sí. Sesión abierta: no hace falta, no hace falta, sí (dentro de ella). Archivos locales: no (un clon nuevo), sí, sí. Intervalo mínimo: 1 hora; 1 minuto si lo pide Claude y 1 hora en el formulario; 1 minuto. Pie: la nube es vista previa de investigación en Claude Code.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html#23-diagrama-4))

## El modo sin interfaz, GitHub Actions, GitLab CI/CD y Claude Tag

El **modo sin interfaz** (*headless*) usa Claude Code como un comando más: `claude -p "pedido"` imprime la respuesta y termina, sin conversación. Es lo que se mete en scripts y en integración continua (fuente: [modo sin interfaz](https://code.claude.com/docs/en/headless)). Banderas útiles: `--allowedTools` (qué herramientas se permiten), `--output-format` (por ejemplo JSON) y `--permission-mode dontAsk` (lo que no esté permitido se niega, ideal para CI). En `-p`, en el modo normal, las llamadas que necesitarían aprobación se deniegan. `--bare` arranca sin cargar nada extra, y requiere una clave de API (`ANTHROPIC_API_KEY`) o un `apiKeyHelper` (un script que entrega la clave). Si tus scripts usan el modo automático, actualiza Claude Code antes del 16 de febrero de 2027 o podrían fallar, a veces sin un error claro (el capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) lo detalla; en GitHub Actions, `@v1` o `v1.0.298` o posterior).

- **GitHub Actions**: con `/install-github-app` se instala la aplicación; luego `@claude` en un pull request o una incidencia dispara una acción (`anthropics/claude-code-action`) que corre en los servidores de GitHub.
- **GitLab CI/CD** (beta): una integración parecida para GitLab.
- **Claude Tag**: Claude dentro de Slack. Alguien escribe `@Claude` en un canal y Claude trabaja en una caja aislada y responde en el hilo. Es para Team y Enterprise y solo con servicios propios de Anthropic; se paga por uso, con un límite de gasto que fija el propietario, y quien lo usa en un canal no necesita asiento (fuente: [Claude Tag](https://claude.com/docs/claude-tag)).

En la empresa del ejemplo, Claude Tag está activo en los canales de Atención y de Desarrollo de Slack, con un límite de gasto de la organización de US$500 al mes. Los límites los administra la organización (capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html)), y quien programa tareas con la API verá el detalle en el capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html).

*Diagrama: **Qué dispara a Claude y qué deja.** Cuatro filas en tres columnas (lo que lo dispara, dónde corre Claude, qué deja). Un comentario `@claude` en un pull request: corre en GitHub Actions (`claude-code-action`) y deja un comentario o commits. Tu script o tu CI con `claude -p "…"`: corre en tu servidor con las herramientas que permitas y deja texto, JSON o código. Un horario, una llamada de API o un evento: tarea programada en la nube (vista previa), y deja una sesión con un resultado para revisar. `@Claude` en un canal de Slack: Claude Tag, en una caja aislada, y deja la respuesta y su lista en el hilo. Pie: GitLab CI/CD tiene su propia integración (beta); Tag es de Team y Enterprise.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html#23-diagrama-5))

Si automatizas sin persona delante, tres precauciones: permisos mínimos (`--allowedTools`), un límite de gasto y que un humano revise lo que sale antes de que llegue a producción. Más sobre pipelines de entrega en el curso [DevOps](https://aaramirez.github.io/devops/).

### Práctica (en la terminal): Mira las opciones de paralelo y de modo sin interfaz

No llamas a ningún modelo ni inicias sesión de trabajo: solo lees la ayuda de tu instalación.

```
# Windows (PowerShell)
claude agents --help
claude --help | Select-String "print|output-format|allowedTools"
```

```
# macOS y Linux
claude agents --help
claude --help | grep -E "print|output-format|allowedTools"
```

Después abre la página [Agentes en paralelo](https://code.claude.com/docs/en/agents) y busca la tabla de las cinco formas.

1. Anota las opciones de `claude agents`.
2. Anota qué bandera activa el modo sin interfaz y qué formatos de salida acepta.
3. En la página, busca qué formas son estables y cuáles no, y anota la etiqueta de cada una.

**Qué observar:** que la misma herramienta sirve para conversar (`claude`) y para automatizar (`claude -p`), y que varias formas de repartir están marcadas como vista previa o experimentales; confirma siempre el estado en la página, porque cambia.

## Comparación: subagentes, vista de agentes, equipos, workflows y proyectos, según la página oficial

| Forma | Quién coordina | Dónde corre | Cuándo conviene | Estado |
|---|---|---|---|---|
| **Subagentes** | Claude, dentro de tu sesión | Tu sesión | Tareas laterales ruidosas | Estable |
| **Vista de agentes** | Tú | Tu computadora, en segundo plano | Seguir varias sesiones que despachaste | Vista previa de investigación |
| **Equipos de agentes** | Un líder Claude | Tu computadora | Tareas que necesitan hablarse entre sí | Experimental |
| **Workflows dinámicos** | Un guion que ejecuta el motor | Tu sesión, en segundo plano | Muchos agentes con verificación cruzada | Sin etiqueta de beta |
| **Projects** | Una conversación | Nube | Mucho trabajo durante días | Beta pública |

> **Un caso real.** Un operador de fibra hasta el hogar (*Fiber To The Home*, FTTH) de la región tenía que cambiar la forma de registrar errores en decenas de servicios internos. Un desarrollador usó `/batch` y recibió un plan de unas veinte unidades; aprobó el plan después de quitar dos que tocaban el mismo archivo de configuración. Cada unidad abrió su propio pull request. Dos fallaron las pruebas y se corrigieron; los demás se revisaron uno por uno. Lo que ahorró fue tiempo de reloj; el uso del plan subió, y por eso lo programó fuera del horario más cargado.

## Documentación oficial: agentes en paralelo, workflows, tareas programadas, modo sin interfaz y CI

- [Agentes en paralelo](https://code.claude.com/docs/en/agents): las cinco formas y su estado.
- [Vista de agentes](https://code.claude.com/docs/en/agent-view) y [equipos de agentes](https://code.claude.com/docs/en/agent-teams): despachar y coordinar sesiones.
- [Workflows](https://code.claude.com/docs/en/workflows): agentes dinámicos y `/deep-research`.
- [Mensajes entre sesiones](https://code.claude.com/docs/en/cross-session-messaging) y [worktrees](https://code.claude.com/docs/en/worktrees): comunicarlas y aislarlas.
- [Objetivos con `/goal`](https://code.claude.com/docs/en/goal): trabajar hasta una condición.
- [Tareas programadas](https://code.claude.com/docs/en/scheduled-tasks), [en la nube](https://code.claude.com/docs/en/routines) y [en el escritorio](https://code.claude.com/docs/en/desktop-scheduled-tasks).
- [Modo sin interfaz](https://code.claude.com/docs/en/headless), [GitHub Actions](https://code.claude.com/docs/en/github-actions) y [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd).
- [Claude Tag](https://claude.com/docs/claude-tag): Claude en Slack.

La idea clave: **El paralelismo ahorra tiempo pero gasta uso: se reparte lo independiente y se verifica cada resultado.**

### Pruébate

- **¿Qué condición debe cumplir un trabajo para repartirlo bien?**
  Respuesta: Que sus partes sean independientes (no dependan unas de otras ni toquen los mismos archivos) y que haya forma de verificar cada una.
- **¿Qué hace `/batch` antes de lanzar nada y por qué importa?**
  Respuesta: Divide el trabajo en 5 a 30 unidades y te muestra el plan: tú lo apruebas antes de que arranque, así detectas unidades que chocan.
- **¿Por qué cada unidad de `/batch` va en su propia worktree?**
  Respuesta: Para que cada agente edite su copia de los archivos y no se pisen entre sí; cada una termina en un pull request separado.
- **¿Qué diferencia hay entre una tarea programada en la nube y `/loop`?**
  Respuesta: La de la nube corre sin tu computadora ni una sesión abierta (mínimo una hora, con un clon nuevo); `/loop` necesita la sesión abierta y llega hasta un minuto.
- **¿Para qué sirve `claude -p` y qué permiso conviene en CI?**
  Respuesta: Para ejecutar Claude como un comando sin conversación, en scripts y CI; el modo `dontAsk` niega lo que no esté permitido, así no queda esperando una aprobación.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **conflicto de fusión** (*merge conflict*) y por qué aparece cuando dos ramas cambian la misma línea?
   Pista: busca «git merge conflict explicado».
2. ¿Qué es la **ley de Amdahl** y qué dice sobre el límite de repartir un trabajo entre más trabajadores?
   Pista: busca «ley de Amdahl en palabras simples».
3. ¿Qué es una **expresión cron** y cómo se lee `0 9 * * 1-5`?
   Pista: busca «cron expression explicada».
4. ¿En qué se diferencian fusionar con *merge*, *squash* y *rebase*, y cuál facilita más deshacer una unidad de `/batch`?
   Pista: busca «git merge squash rebase diferencias».
