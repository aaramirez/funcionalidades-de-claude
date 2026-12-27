---
titulo: "Agentes: el Agent SDK y Managed Agents"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 27 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Agentes: el Agent SDK y Managed Agents

*Adrián Cuéllar quiere que el resumen de contactos deje de ser un programa suyo que alguien debe vigilar y pase a ser un agente que trabaja solo, de noche, con memoria y con un tope de gasto. Este capítulo explica las cuatro formas oficiales de construir con Claude (el cliente de la API, el Agent SDK, Claude Code y Managed Agents), el Agent SDK en Python y TypeScript, y los agentes alojados por Anthropic con sus entornos, sesiones, eventos, memoria, bóvedas de credenciales, presupuestos y despliegues programados. Harás un laboratorio que recomienda una opción.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html.

**Adrián Cuéllar** tiene hoy un programa que, cada mes, llama a la API y resume 40.000 contactos ([capítulo 25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html)), y otro que consulta órdenes con herramientas ([capítulo 26](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html)). Ahora la directora de operaciones pide algo distinto: un **agente** que cada noche revise los contactos del día, detecte reclamos repetidos, los cruce con las órdenes, deje un informe y abra tickets, y que **si algo sale mal, se detenga solo**. Un agente es, en una frase, un modelo que trabaja en un bucle: decide, usa herramientas, mira el resultado y decide de nuevo, hasta terminar (el curso [«Arneses»](https://aaramirez.github.io/arneses/) explica el bucle y el entorno que lo rodea). La pregunta de este capítulo es **quién opera ese bucle**: Adrián, o Anthropic.

**Actualizado al 26 de diciembre de 2026.** Una advertencia, una sola vez. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, y la documentación vigente manda sobre este texto: consulta el [registro de cambios](https://claude.com/changelog). Marco en cada pieza si es estable, **beta** o **vista previa**.

## Armar el auto, comprar uno o alquilarlo con chofer: cliente de la API, Agent SDK, Claude Code y Managed Agents

Para llegar a un sitio hay cuatro maneras. **Armar el auto** pieza por pieza (tú escribes el motor y el volante): el cliente de la API. **Comprar un auto de línea** y ponerle tu equipaje y tu ruta: el Agent SDK, que te da el motor de Claude Code para usarlo dentro de tu programa. **Tomar prestado el auto que ya usas todos los días**: la propia herramienta Claude Code en tu terminal. O **alquilarlo con chofer**: Managed Agents, donde Anthropic pone el auto, el chofer y el garaje, y tú dices a dónde ir.

> **Imagínalo así.** Armar el auto, comprar uno o alquilarlo con chofer. Con el cliente de la API lo controlas todo y lo mantienes todo. Con el Agent SDK compras un auto hecho que corre en tu garaje (tu máquina o tu servidor). Con Claude Code lo manejas tú mismo en la terminal. Con Managed Agents, alquilas el auto con chofer: Anthropic lo opera, y tú decides destino y reglas. Cuanto más hace el proveedor, menos controlas y menos mantienes.

La documentación oficial resume las cuatro opciones en una tabla; esta es la versión de este capítulo (la tabla completa y sus enlaces están en la sección de comparación):

|  | Quién escribe el bucle | Dónde corre | Para qué |
|---|---|---|---|
| **Cliente de la API** (*Client SDK*; **SDK** es *Software Development Kit*, un kit de desarrollo) | Tú (o el ejecutor de herramientas, en beta) | Tu programa | Control total de cada llamada |
| **Agent SDK** | La biblioteca (el motor de Claude Code) | Tu proceso, en tu máquina o servidor | Un agente propio, con las herramientas y permisos de Claude Code |
| **Claude Code** (CLI, *command-line interface*, interfaz de línea de comandos) | La herramienta | Tu terminal | Trabajar tú mismo, de forma interactiva |
| **Managed Agents** | Anthropic | La nube de Anthropic (o tu sandbox) | Tareas largas y asíncronas, sin operar infraestructura |

*Diagrama: **Quién opera qué.** Cuatro columnas, de la izquierda (más control) a la derecha (menos mantenimiento). Cada columna es una pila de seis capas: el modelo, el bucle del agente, las herramientas, el entorno donde se ejecutan, la memoria y la sesión, y la vigilancia (permisos, límites, registros). En el cliente de la API solo el modelo es de Anthropic; en el Agent SDK, el bucle y las herramientas vienen en la biblioteca pero el entorno es tuyo; en Claude Code, la persona está sentada frente al agente; en Managed Agents, las seis capas las opera Anthropic, y a ti te quedan el destino y las reglas. Las capas de Anthropic están en el color de acento y las tuyas, en neutro.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html#27-diagrama-1))

## El Claude Agent SDK en Python y TypeScript: el mismo agente de Claude Code dentro de tu programa

El **Claude Agent SDK** es una biblioteca que **ejecuta el binario de Claude Code** dentro de tu proceso y te deja controlarlo con código. Todo lo que ya conoces de Claude Code (leer y editar archivos, correr comandos, buscar, los permisos del [capítulo 21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html), los *hooks* (ganchos: órdenes propias que se ejecutan en momentos fijos de la sesión, capítulo [22](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html)), los subagentes, MCP (el protocolo abierto para conectar herramientas, capítulo [26](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html)), las skills) está disponible en un programa tuyo. Hay dos paquetes: `claude-agent-sdk` para Python y `@anthropic-ai/claude-agent-sdk` para TypeScript (versiones vistas el 16-12-2026: 0.2.198 y 0.3.351; ambas son anteriores a la 1.0, así que su interfaz puede cambiar).

```
import anyio
from claude_agent_sdk import query, ClaudeAgentOptions

async def main():
    opciones = ClaudeAgentOptions(
        system_prompt="Eres un revisor de contactos del centro de atención.",
        allowed_tools=["Read", "Grep"],
        permission_mode="plan",
        max_turns=5,
        max_budget_usd=0.50,
    )
    async for mensaje in query(prompt="Resume contactos/hoy.txt", options=opciones):
        print(mensaje)

anyio.run(main)
```

Lo que vale la pena leer en ese fragmento: `query` es el punto de entrada y entrega un flujo de mensajes (lo que Claude piensa, las herramientas que usa y el resultado); `allowed_tools` lista lo que el agente puede usar sin preguntar; `permission_mode` es el mismo vocabulario de Claude Code (`default`, `acceptEdits`, `plan`, `dontAsk`, `bypassPermissions`, `auto`); `max_turns` y `max_budget_usd` ponen tope a las vueltas y al gasto en dólares. Un aviso sobre el modo `auto`: desde el 16 de febrero de 2027 exigirá comprobaciones de seguridad del lado del servidor, y para seguir usándolo hará falta el Agent SDK 0.3.345 o posterior en TypeScript y 0.2.192 o posterior en Python. Para conversaciones de varios turnos hay un cliente con estado (`ClaudeSDKClient`), y para dar herramientas propias a un agente, un decorador `@tool` y un servidor MCP dentro del propio proceso.

Tres precisiones que importan. Primera: el SDK corre **en tu infraestructura**, así que **tú operas el entorno**: el aislamiento, los secretos y la vigilancia son tuyos, como los de cualquier programa. Segunda: se autentica con una **clave de API** (o por una de las nubes de los capítulos siguientes): un tercero **no** puede pedir a sus usuarios que inicien sesión con su cuenta de claude.ai. Y tercera: lo gobiernan los **términos comerciales** de Anthropic, no los de un plan de consumo. Además, el paquete de Python incluye el binario de Claude Code, por eso pesa unos 300 MB.

Cuándo se elige: cuando quieres **la misma calidad de agente de código** que Claude Code, dentro de un programa tuyo, y puedes operar el servidor donde corre. Por ejemplo, un servicio que, cuando llega una solicitud en el sistema de tickets, abre un repositorio, analiza y propone un cambio.

### Práctica (en la terminal): Mira qué versión tiene el SDK de agentes

No necesitas cuenta ni clave, no cuesta nada y no ejecuta ningún agente: solo consulta el registro público de paquetes. Necesitas Node.js (que trae `npm`). Una línea a la vez.

```
npm view @anthropic-ai/claude-agent-sdk version
npm view @anthropic-ai/claude-agent-sdk description
npm view @anthropic-ai/claude-agent-sdk time.modified
```

1. Anota la versión, la descripción y la fecha de la última modificación.
2. Compara la versión con la que cita este capítulo (0.3.351 el 16 de diciembre de 2026).
3. Repite la primera línea con `@anthropic-ai/sdk` (el cliente de la API) y compara las dos versiones.

**Qué observar:** que el número de versión cambia con frecuencia (varias veces por semana) y que está por debajo de 1.0: es la señal de que la interfaz todavía se mueve, y de por qué conviene fijar la versión que usas y leer las notas de cambios antes de actualizar. Observa también que el cliente de la API y el Agent SDK son paquetes distintos, con versiones distintas.

## Managed Agents (beta): el agente, el entorno en la nube, las sesiones y los eventos

**Managed Agents** (*agentes gestionados*) es el servicio de Anthropic que **aloja el bucle del agente y su entorno**. Está en **beta** (se activa con una cabecera beta, `managed-agents-2026-04-01`, que los SDK envían solos) y no es elegible para retención cero de datos (*ZDR*, *Zero Data Retention*) ni para HIPAA (la ley estadounidense que protege los datos de salud), salvo la variante con sandbox autoalojado bajo un acuerdo de retención cero heredado. Está disponible en la Claude API, en Amazon Bedrock (la factura de AWS, *Amazon Web Services*), en Claude Platform on AWS y en Google Cloud (operado por Anthropic); no en Microsoft Foundry. Se usa desde los SDK, desde la herramienta de línea de comandos `ant` o con peticiones **REST** (*Representational State Transfer*, el estilo corriente de llamar a una API web con una dirección y un verbo como POST o GET). Para entenderlo, hay **cuatro conceptos**:

- **Agente** (*agent*): la definición de quién es: el modelo, las instrucciones de sistema, las herramientas y los servidores MCP y skills que tiene. Se crea una vez, se versiona y se reutiliza.
- **Entorno** (*environment*): la plantilla del contenedor en la nube donde trabaja: qué paquetes tiene instalados y qué acceso a la red.
- **Sesión** (*session*): una **ejecución** concreta de un agente en un entorno, con su tarea. Es la unidad que corre y que se cobra.
- **Eventos** (*events*): los mensajes que se intercambian en una sesión. Tú envías eventos de usuario (la tarea, una respuesta, una interrupción) y recibes eventos del agente (texto, uso de una herramienta, resultado, fin de la sesión), por un flujo en tiempo real (*streaming*) y con el historial guardado, de modo que se puede reanudar o revisar.

*Diagrama: **Los cuatro conceptos de Managed Agents.** Un recuadro «Agente» (modelo, instrucciones, herramientas, MCP, skills) y un recuadro «Entorno» (contenedor en la nube con sus paquetes y su red) que se combinan en un recuadro central «Sesión» (una ejecución con su tarea). Entre la aplicación de Adrián y la sesión viajan dos flujos de «Eventos»: eventos de usuario (la tarea, las respuestas, las interrupciones) de ida y eventos del agente (texto, herramientas, resultado) de vuelta. Una nota: el agente y el entorno se definen una vez y se reutilizan; cada sesión es una ejecución nueva.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html#27-diagrama-2))

*Diagrama: **Una sesión de Managed Agents, de abrirla a cerrarla.** El tiempo corre hacia abajo, entre tres participantes: tu aplicación, la sesión y el entorno (el contenedor). Se abre la sesión con el agente, el entorno y la tarea (pasos 1 y 2). Luego viajan eventos de ida y vuelta: tú envías la tarea, el agente usa herramientas en el entorno, y recibes sus eventos en tiempo real (3 a 6; los pasos 3 a 5 se repiten). Puedes intervenir con otro evento, una respuesta o una interrupción (7). Al terminar (8), el historial queda guardado: la sesión se puede reanudar o revisar. A la derecha, las cuatro fases.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html#27-diagrama-3))

El costo de una sesión tiene dos partes: los *tokens*, a la tarifa normal del modelo (la de la tabla del [capítulo 25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html)), **más US$0,08 por hora de sesión mientras está en estado `running`** (ejecutando; si espera una respuesta tuya, no corre el reloj). No hay descuento de lotes. Un ejemplo de la documentación: una hora con Opus 5.6, 50.000 *tokens* de entrada y 15.000 de salida suman 0,20 + 0,30 de tokens más 0,08 de hora de sesión, esto es US$0,58. Para el agente nocturno de Adrián, que corre una hora, la hora de sesión es una fracción: lo que pesa son los *tokens*, como siempre. Y para vigilarlo, el trazado con [OpenTelemetry](https://platform.claude.com/docs/en/manage-claude/opentelemetry) (un estándar abierto para enviar registros y métricas), estable desde el 16 de diciembre de 2026, cubre también las sesiones de Managed Agents.

### Práctica (en la terminal): Mapa de la API de Managed Agents en el SDK

Vas a ver, en el SDK de Python, los recursos de Managed Agents y relacionarlos con los conceptos del capítulo. No llama a la API ni necesita clave. Necesitas Python 3. Una línea a la vez, en una carpeta de pruebas.

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\python -m pip install anthropic
venv\Scripts\python -c "import anthropic; c = anthropic.Anthropic(api_key='no-es-una-clave'); print(*[n for n in dir(c.beta) if not n.startswith('_')], sep='\n')"

# macOS y Linux
python3 -m venv venv
venv/bin/python -m pip install anthropic
venv/bin/python -c "import anthropic; c = anthropic.Anthropic(api_key='no-es-una-clave'); print(*[n for n in dir(c.beta) if not n.startswith('_')], sep='\n')"
```

1. Busca en la lista los nombres `agents`, `environments`, `sessions`, `vaults`, `memory_stores`, `deployments`, `webhooks` y `dreams`.
2. Empareja cada uno con la sección del capítulo en que aparece (varios se explican más adelante: vuelve a esta lista al terminar).
3. Cuando termines, borra la carpeta `venv`.

**Qué observar:** cada concepto del capítulo (agente, entorno, sesión, bóveda, almacén de memoria, despliegue, *webhook*, *dream*) es un **recurso** de la API, con su propio nombre. Que estén en el espacio `beta` del SDK es coherente con el estado del servicio. Observa que no hay un recurso llamado «eventos» aparte: los eventos viajan dentro de las sesiones.

## Orquestación de varios agentes, flujos de trabajo y resultados con rúbrica

Un agente grande rinde mejor repartido que solo. En Managed Agents, el bloque `multiagent` (`multiagent_20261001`) permite tres usos:

- **Subagentes**: el agente principal delega partes de la tarea en otros, cada uno con su contexto limpio y sus propias herramientas, y recibe solo el resultado.
- **Flujos de trabajo dinámicos** (*dynamic workflows*): el agente escribe un pequeño programa que reparte el trabajo en muchas partes que corren a la vez y reúne los resultados.
- **Asesor** (*advisor*): un agente rápido consulta a uno más capaz en los puntos difíciles, el mismo patrón del [capítulo 26](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html).

Para trabajos donde «terminar» tiene un criterio claro, están los **resultados con rúbrica** (*outcomes*). Defines **qué es hacerlo bien** como una rúbrica (por ejemplo: «el informe lista todos los reclamos repetidos, cada uno con su número de orden, y ninguna cifra sin fuente»), y un **evaluador independiente**, otro modelo con su propio contexto, mide el resultado contra esa rúbrica. Si no cumple, el agente recibe la crítica y lo intenta de nuevo, hasta un número de vueltas. Es el equivalente, para un agente, a la revisión del [capítulo 24](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html): quien hizo el trabajo no es quien lo califica.

## Memoria, *dreams* (vista previa), credenciales en bóvedas, políticas de permisos y presupuestos

Un agente que trabaja solo necesita cinco cosas que lo hagan fiable.

**Memoria** (*memory stores*). Un agente alojado empieza cada sesión sin recuerdos. Un **almacén de memoria** es un conjunto de memorias **versionadas** que se montan en la sesión como un directorio de archivos: el agente las lee y las escribe con sus herramientas de archivo, y cada cambio queda registrado, así que se puede auditar y revertir. Es una función que usa una cabecera beta propia (`agent-memory-2026-07-22`), que no se combina con la de Managed Agents en las llamadas al almacén. Los *dreams* (**vista previa de investigación**, se pide acceso) hacen un paso más: un *dream* lee un almacén de memoria junto con las transcripciones de sesiones pasadas y produce un almacén nuevo y reordenado, con duplicados unidos y entradas viejas o contradichas reemplazadas.

**Credenciales en bóvedas** (*vaults*). Un agente que opera con el sistema de órdenes necesita una credencial, y esa credencial no debe quedar en las instrucciones, ni en el entorno, ni a la vista del modelo. Una **bóveda** guarda las credenciales **por usuario**, y la plataforma las inyecta al llamar a un servidor MCP, sin que el modelo las vea. Es la forma de que «el agente actúe como esta persona, con sus permisos», no como un superusuario.

**Políticas de permisos** (*permission policies*). Para cada herramienta se define qué pasa antes de usarla: `always_allow` (se usa sin preguntar), `always_ask` (se detiene y espera la aprobación de una persona) o `auto` (un clasificador decide según el riesgo). Por defecto, las herramientas del propio agente y las propias están en `always_allow`, y las de los servidores MCP, en `always_ask`: lo externo pide permiso. Es el mismo modelo de permisos del capítulo 21, pero para un agente sin persona al lado: la política es lo único que hay entre un error del modelo y la acción.

**Presupuestos de sesión** (*session budgets*). Un tope **duro en dólares**: al alcanzarse, la sesión se detiene. El pedido que ya estaba en vuelo termina, así que el gasto puede pasarse un poco. Es el seguro de un agente que se queda dando vueltas. Se combina con los límites de gasto de la organización y de cada espacio de trabajo ([capítulo 25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html)).

*Diagrama: **Las cinco barandillas de un agente que trabaja solo.** Una línea de tiempo de la sesión nocturna de Adrián, con cinco cajas conectadas a lo largo del camino. Al inicio: la memoria se monta como un directorio con lo aprendido en noches anteriores. Al llamar al sistema de órdenes: la bóveda inyecta la credencial de la persona que autoriza, sin que el modelo la vea. Antes de abrir un ticket: la política de permisos pide aprobación humana. Al terminar el informe: un evaluador independiente lo compara con la rúbrica. Todo el tiempo, sobre la línea: el presupuesto de sesión, un tope en dólares que detiene la ejecución. Al final, la memoria se actualiza con lo nuevo.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html#27-diagrama-4))

## Despliegues programados, *webhooks*, acceso a GitHub, sandboxes autoalojados y el servicio completo autoalojado

Hasta aquí, una persona o un programa inicia cada sesión. Para que el agente de Adrián trabaje **de noche, solo**, están los **despliegues programados** (*scheduled deployments*): una sesión que se lanza con una expresión *cron* (el formato clásico de horarios: «a las 2 de la mañana, de lunes a viernes»). Para saber cuándo terminó sin estar mirando, los **webhooks** (*webhooks*) hacen que Anthropic avise a una dirección de tu sistema cuando ocurre algo en la sesión; tu sistema responde, por ejemplo, publicando el informe en el tablero. Y para trabajar con código, un agente puede recibir **acceso a GitHub** (clonar un repositorio, abrir una rama y una solicitud de cambios o *pull request*), con las credenciales en una bóveda.

Donde corre el agente se puede ajustar en dos grados, ambos aún con un nivel de detalle que se concreta con el equipo de cuentas:

- **Sandbox autoalojado** (*self-hosted sandbox*): el bucle del agente y el modelo siguen siendo de Anthropic, pero **las herramientas se ejecutan en tu infraestructura**. Los archivos y los comandos nunca salen de tu red: es la opción para código o datos que no pueden salir.
- **Servicio completo autoalojado** (*self-hosted service*): toda la plataforma de agentes corre en tu infraestructura (o en la de un proveedor que elijas), con el modelo de Anthropic o del proveedor. Se contrata con el equipo de cuentas de Anthropic; es lo que más control da y lo que más operación exige.

Para las decisiones de datos, retención y cumplimiento de estas variantes, el capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) es la referencia, y quien aprueba una nueva ruta de datos es Irene Castaño, no el desarrollador.

## Comparación: la tabla oficial de las cuatro opciones

La documentación del Agent SDK compara las cuatro opciones oficiales. Esta es la tabla, en español y con lo esencial de cada una:

|  | Cliente de la API (*Client SDK*) | Agent SDK | Claude Code (CLI) | Managed Agents |
|---|---|---|---|---|
| **Qué es** | Acceso directo al modelo; tú escribes el bucle de herramientas (o usas el ejecutor beta) | Una biblioteca que ejecuta el motor de Claude Code en tu proceso | La herramienta interactiva de terminal | Un entorno de ejecución de agentes alojado y configurable, con un sandbox administrado por Anthropic o autoalojado |
| **Quién opera el entorno** | Tú | Tú | Tú (tu máquina) | Anthropic (o tú, con sandbox autoalojado) |
| **Cómo se usa** | Python, TypeScript y otros SDK | Python y TypeScript | Terminal, IDE (*Integrated Development Environment*, el editor de código) y web | SDK, CLI `ant` o REST |
| **Estado** | Estable (el ejecutor es beta) | Versiones 0.x | Estable | Beta |
| **Cómo se paga** | *Tokens* | *Tokens* (clave de API) | Suscripción o *tokens* | *Tokens* más US$0,08 por hora de sesión en ejecución |
| **Cuándo conviene** | Un pedido a la vez; control total | Un agente propio con las capacidades de Claude Code | Trabajo propio, a mano | Tareas largas y asíncronas sin operar infraestructura |

Una regla práctica que resume la tabla: se sube por la pila (de la izquierda a la derecha) cuando mantener el bucle y el entorno cuesta más que lo que pagas por que otro lo haga, y se baja cuando los datos, la latencia o el control exigen tenerlo todo en casa. Y un recordatorio del capítulo 25: Managed Agents **no admite** los lotes ni su descuento.

Para probar la regla con un caso concreto, el laboratorio puntúa las cuatro opciones según lo que responda quien lo usa.

> **Laboratorio interactivo: ¿Cliente, SDK, Claude Code o Managed Agents?**
>
> Responde seis preguntas sobre tu producto: quién lo usa, cuánto dura una tarea, dónde puede correr, qué tanto quieres mantener, si necesita memoria entre ejecuciones y si es para desarrollo de código. El laboratorio puntúa las cuatro opciones y muestra la recomendada, quién opera cada capa, qué mantienes tú y cómo se cobra (incluidos los US$0,08 por hora de sesión de Managed Agents). Es una guía de decisión escrita de antemano: no llama a ninguna API.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html#27-lab-1

El resultado es una orientación, no un veredicto: lo que cuenta de verdad son los requisitos de datos y la capacidad de operar de tu equipo. Para el agente nocturno de Adrián (tarea larga, sin persona delante, sin querer operar servidores, con memoria), la respuesta es Managed Agents, siempre que la política de datos de la empresa lo permita; si no, el Agent SDK en un servidor propio.

### Práctica (en el navegador): Lee la tabla oficial de las cuatro opciones

No necesitas cuenta. Abre la [visión general del Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) y busca la sección que compara las opciones; abre también la [visión general de Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview).

1. Localiza la tabla de las cuatro opciones y copia la fila «cuándo usarla» de cada una.
2. En la visión general de Managed Agents, localiza el estado (beta) y en qué nubes está disponible.
3. En el laboratorio de este capítulo, responde las seis preguntas para un producto propio (invéntalo) y compara la recomendación con la fila que copiaste.

**Qué observar:** que la documentación elige entre las opciones por **quién opera** y no por quién es «mejor», y que la tabla dice cuál es el estado de cada una (estable, 0.x, beta). Si algo de lo que leíste cambió desde el 16 de diciembre de 2026, manda la página.

## Documentación oficial

- [Visión general del Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview): qué es, cómo se instala y la tabla de las cuatro opciones.
- [Agent SDK para Python](https://code.claude.com/docs/en/agent-sdk/python) y [para TypeScript](https://code.claude.com/docs/en/agent-sdk/typescript): la referencia de cada lenguaje.
- [Visión general de Managed Agents](https://platform.claude.com/docs/en/managed-agents/overview): agente, entorno, sesión y eventos, estado y disponibilidad.
- [Memoria de Managed Agents](https://platform.claude.com/docs/en/managed-agents/memory) y [bóvedas de credenciales](https://platform.claude.com/docs/en/managed-agents/vaults): los almacenes de memoria versionados y las credenciales por usuario.
- [Precios](https://platform.claude.com/docs/en/about-claude/pricing): la tarifa por hora de sesión de Managed Agents junto con la de los *tokens*.
- [Cómo funciona el uso de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works): el bucle que todos estos agentes repiten.

La idea clave: **Cuanto más opera Anthropic por ti, menos controlas y menos mantienes: se elige según quién debe tener el control.**

### Pruébate

- **¿Cuáles son las cuatro formas oficiales de construir con Claude?**
  Respuesta: El cliente de la API (tú escribes el bucle), el Agent SDK (el motor de Claude Code dentro de tu programa), Claude Code (la herramienta interactiva) y Managed Agents (el agente y su entorno alojados por Anthropic).
- **¿Qué cuatro conceptos tiene Managed Agents?**
  Respuesta: Agente (modelo, instrucciones, herramientas), entorno (el contenedor en la nube), sesión (una ejecución concreta) y eventos (los mensajes entre tu aplicación y la sesión).
- **¿Cómo se cobra Managed Agents?**
  Respuesta: Los tokens a la tarifa normal del modelo, más US$0,08 por hora de sesión en estado `running`. No hay descuento de lotes.
- **¿Para qué sirve una bóveda (*vault*) y qué política de permisos tienen por defecto las herramientas MCP?**
  Respuesta: La bóveda guarda las credenciales de cada usuario y las inyecta al llamar a un servidor MCP sin que el modelo las vea. Por defecto, las herramientas MCP están en `always_ask`: piden aprobación antes de usarse.
- **¿Qué limita un presupuesto de sesión y qué no?**
  Respuesta: Pone un tope duro en dólares y detiene la sesión al alcanzarlo, pero el pedido que ya estaba en vuelo termina, así que el gasto puede pasarse un poco. No reemplaza los límites de gasto de la organización.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el huso horario y por qué un despliegue programado debe decir si «a las 2 de la mañana» es hora local o UTC?
   Pista: busca «UTC huso horario horario de verano programar tareas».
2. ¿Qué es un *webhook* y en qué se diferencia de consultar una API cada minuto (*polling*)?
   Pista: busca «webhook vs polling».
3. ¿Qué es un *sandbox* (entorno aislado) y por qué se usa para ejecutar código de un agente?
   Pista: busca «sandbox seguridad ejecución de código».
4. ¿Qué significan los tres números de una versión en el versionado semántico (SemVer) a partir de la 1.x, y qué promete cada uno?
   Pista: busca «semantic versioning MAJOR MINOR PATCH».
5. ¿Qué es el principio de mínimo privilegio y cómo se aplica a las credenciales de un agente?
   Pista: busca «principio de mínimo privilegio».

### Para saber más

- [«Arneses»: el bucle del agente y el entorno que lo rodea](https://aaramirez.github.io/arneses/) · curso hermano
- [«Agentes personales»: agentes que trabajan por una persona](https://aaramirez.github.io/agentes-personales/) · curso hermano
- [«Plataforma agéntica empresarial»: agentes en una organización](https://aaramirez.github.io/plataforma-agentica-empresarial/) · curso hermano
- [Capítulo 23: tareas en paralelo y automatización en Claude Code](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html) · en este curso
- [Capítulo 29: administrar Claude en una organización](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) · en este curso
