---
titulo: "Herramientas, MCP y Skills en la API"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 26 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Herramientas, MCP y Skills en la API

*El programa de Adrián Cuéllar ya sabe resumir contactos, pero la directora de operaciones quiere más: que Claude consulte el estado de una orden, busque en la web la norma vigente y genere una hoja de cálculo. Este capítulo explica el uso de herramientas en la API: cómo Claude pide una función y tu código la ejecuta, las herramientas propias y las del servidor, la búsqueda de herramientas, el uso de la computadora, el conector MCP y las Agent Skills. Harás un laboratorio con el ciclo de una herramienta, en serie y en paralelo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html.

**Adrián Cuéllar** pasó del resumen de contactos a una petición más ambiciosa: un asistente que, ante la pregunta de un cliente, **consulte el estado de su orden de servicio** en el sistema de la empresa ficticia. Un modelo de lenguaje solo produce texto: no sabe qué hay en la base de datos de órdenes. Para eso existe el **uso de herramientas** (*tool use*, también llamado *function calling*, llamada a funciones). Es la base de todo lo que viene después, los agentes del [capítulo 27](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html) y los conectores que en la app se ven como botones ([capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html)).

**Actualizado al 21 de diciembre de 2026.** Una advertencia, una sola vez. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, y la documentación vigente manda sobre este texto: consulta el [registro de cambios](https://claude.com/changelog). Marcaré en cada pieza si es estable (*GA*, *generally available*), beta o vista previa.

## Darle a Claude un teléfono con números guardados: el uso de herramientas

Imagina que a Claude le das un **teléfono con unos pocos números guardados**: «estado de una orden», «clima de una ciudad», «crear un ticket». Claude no puede marcar él mismo. Lo que hace es **pedirte** que marques: «llama al número del clima con Bogotá». Tú marcas, escuchas la respuesta y se la cuentas. Claude decide **a quién llamar y con qué datos**; tu código decide **qué pasa al marcar** y qué se cuenta de vuelta.

> **Imagínalo así.** El teléfono con números guardados. Tú defines la lista de contactos (las herramientas, con su nombre, para qué sirven y qué datos piden). Claude nunca llama solo: dice «marca este número con estos datos». Tu programa marca, escucha y devuelve lo que oyó. Si el número no existe en tu lista, Claude no lo puede pedir.

Técnicamente es un ciclo de cuatro pasos, y vale la pena aprenderlo bien porque todo el capítulo lo repite:

1. **Tu pedido** lleva, además de los mensajes, una lista `tools`: cada herramienta con `name`, `description` (la parte más importante: cuándo usarla) e `input_schema` (un esquema JSON (*JSON Schema*, una forma estándar de describir qué campos tiene un objeto y de qué tipo) que dice qué datos pide).
2. **Claude responde** con `stop_reason: "tool_use"` y un bloque `tool_use` que trae un `id`, el nombre de la herramienta y los datos (`input`).
3. **Tu código** ejecuta la función de verdad y envía el resultado en un bloque `tool_result`, dentro de un mensaje `user`, con el mismo `tool_use_id`.
4. **Claude responde de nuevo**, ya con el resultado en la mano, normalmente con `end_turn` y el texto final.

```
{ "name": "estado_orden",
  "description": "Devuelve el estado de una orden de servicio. Úsala cuando el cliente pregunte por el avance de una orden.",
  "input_schema": { "type": "object",
    "properties": { "numero": { "type": "string", "description": "Número de la orden, por ejemplo OS-1042" } },
    "required": ["numero"] } }
```

Para un programa, ese ciclo es un `while`: mientras la respuesta traiga `stop_reason == "tool_use"`, ejecuta las herramientas pedidas, devuelve los resultados y vuelve a llamar. Cuando el motivo de parada es otro, se acabó. Ese bucle (*loop*) es el corazón de cualquier agente.

*Diagrama: **El ciclo de una herramienta.** Cuatro pasos, de izquierda a derecha y de vuelta. Uno: el programa de Adrián envía el mensaje del cliente y la lista de herramientas. Dos: Claude responde con `stop_reason: tool_use` y un bloque con el nombre de la herramienta y sus datos. Tres: el programa ejecuta la función real (consulta el sistema de órdenes) y envía un `tool_result`. Cuatro: Claude redacta la respuesta final con `end_turn`. Una flecha de retorno marca que, si Claude pide otra herramienta, el ciclo vuelve al paso tres. Un recuadro aparte recuerda quién hace cada cosa: Claude decide, el código ejecuta.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html#26-diagrama-1))

Para verlo en movimiento, el laboratorio recorre el ciclo con una pregunta que necesita tres consultas. Puedes ejecutarlas **en serie** (una herramienta por turno) o **en paralelo** (las tres en una misma respuesta, que la sección siguiente explica).

> **Laboratorio interactivo: El ciclo de una herramienta**
>
> Claude recibe la pregunta «¿Cómo está el clima en Bogotá, Lima y Ciudad de México?» y tiene una herramienta `clima`. Elige si ejecutas las llamadas en serie (una por turno) o en paralelo (las tres en una respuesta) y avanza paso a paso: mira cada mensaje que viaja, el bloque `tool_use`, el `tool_result` y la respuesta final, y cuenta cuántas veces se llama a la API. Los datos del clima son inventados y las respuestas de Claude están escritas de antemano: el laboratorio no llama a ninguna API.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html#26-lab-1

Observa en el laboratorio qué crece y qué no: en serie son cuatro idas y vueltas a la API y el historial se reenvía completo en cada una; en paralelo son dos. El resultado para el usuario es el mismo; cambian la latencia y el costo.

Hay una **frontera de seguridad** que conviene tener presente desde ya. Claude no ejecuta nada de tu lista: solo la pide. Todo lo que la herramienta hace (leer una base, mandar un correo, borrar un archivo) lo hace tu código con tus permisos, y por eso **ahí** es donde se ponen las comprobaciones: si el usuario puede ver esa orden, si una acción grande necesita confirmación humana. Lo mismo vale para los resultados: el texto que vuelve de una herramienta (una página web, un correo) puede traer instrucciones escondidas, la inyección de instrucciones (*prompt injection*) de los capítulos [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) y [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html). Y la documentación distingue **tres cubetas** de herramientas según quién las ejecuta:

- **Herramientas del cliente definidas por ti**: tu función, tu esquema, tu código la ejecuta.
- **Herramientas del cliente con esquema de Anthropic**: Anthropic define el esquema (que Claude ya conoce bien) y tu código las ejecuta: bash, editor de texto, memoria, computadora y navegador.
- **Herramientas del servidor**: Anthropic las ejecuta en sus servidores y los resultados vuelven en la misma respuesta: búsqueda web, lectura de páginas, ejecución de código, búsqueda de herramientas.

*Diagrama: **Las tres cubetas de herramientas.** Tres columnas según quién ejecuta. Primera: herramientas del cliente definidas por ti, como `estado_orden`; tu código las ejecuta. Segunda: herramientas del cliente con esquema de Anthropic (bash, editor de texto, memoria, computadora, navegador); tu código las ejecuta. Tercera: herramientas del servidor (búsqueda web, lectura de páginas, ejecución de código); Anthropic las ejecuta y el resultado vuelve en la misma respuesta. Debajo, una nota: la frontera de seguridad cae donde tu código ejecuta.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html#26-diagrama-2))

El costo: las herramientas suman *tokens*. Cada pedido con `tools` agrega al *prompt* un texto de sistema fijo (285 *tokens* en Opus 5.6 y Sonnet 5.6 y 286 en Haiku 5.5 con `tool_choice` en `auto` o `none`, que se explica abajo; en Haiku 5.5, 406 con `any` o `tool`) más la definición de cada herramienta, y cada `tool_use` y `tool_result` cuentan como entrada y salida, a la tarifa del [capítulo 25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html).

## Herramientas propias, uso en paralelo, el ejecutor de herramientas, herramientas asíncronas y llamadas desde código

**Herramientas propias.** La calidad de una herramienta depende, sobre todo, de su descripción: dice **cuándo** usarla, **qué** devuelve y **qué no** hace. Una descripción de una línea («consulta órdenes») funciona peor que tres frases claras con un ejemplo, y `input_examples` permite agregar ejemplos de datos de entrada. Con `tool_choice` se controla si Claude puede elegir libremente (`auto`), debe usar alguna herramienta (`any`), una concreta (`tool`) o ninguna (`none`). Una excepción importante: en Fable y Mythos 5.1 y 5.2, y en Opus y Sonnet 5.5 y 5.6, `any` y `tool` devuelven error 400: a esos modelos la llamada se les pide en las instrucciones. Además, con `strict: true` una herramienta pide que los datos sigan su esquema, pero en Opus 5.6 y Sonnet 5.6 eso **ya no está garantizado**: antes de ejecutar la herramienta, el programa revisa si la respuesta terminó con `schema_enforcement_failed` (en Amazon Bedrock llega un error 400).

**Uso en paralelo.** Por defecto, Claude puede pedir **varias herramientas en una misma respuesta** cuando son independientes: el clima de tres ciudades, tres órdenes distintas. Tú decides cómo ejecutarlas (a la vez o una tras otra), pero debes devolver **un `tool_result` por cada `tool_use`, todos juntos en el siguiente mensaje de usuario**, con su `tool_use_id`, y antes que cualquier texto. Si pides las tres ciudades por separado, con una herramienta por turno, cada una cuesta una vuelta completa a la API; en paralelo, las tres caben en una. Es la diferencia que viste en el laboratorio.

**El ejecutor de herramientas** (*tool runner*) es una pieza de los **SDK** (*Software Development Kit*, las bibliotecas oficiales para programar con la API, que presenta el capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html); en **beta**) que escribe el bucle por ti: le das funciones decoradas, las ejecuta, devuelve los resultados y repite hasta que Claude termina. En Python:

```
from anthropic import Anthropic, beta_tool

client = Anthropic()

@beta_tool
def estado_orden(numero: str) -> str:
    """Devuelve el estado de una orden de servicio."""
    return "OS-1042: técnico asignado para mañana"

runner = client.beta.messages.tool_runner(
    model="claude-sonnet-5-6", max_tokens=1024,
    tools=[estado_orden],
    messages=[{"role": "user", "content": "¿Cómo va la orden OS-1042?"}],
)
```

El decorador `@beta_tool` lee los tipos y el texto de la función y arma el esquema solo. Para cuando necesitas control fino (ordenar las llamadas, agrupar, manejar errores a tu manera), escribes el bucle a mano.

**Herramientas asíncronas** (estables en la Messages API desde el 9 de diciembre de 2026). Algunas herramientas tardan minutos: una corrida de pruebas, una compilación. Con una herramienta normal, la conversación se detiene hasta que llega el resultado. Con una asíncrona, tu aplicación responde **de inmediato** con un `tool_result` marcado `status: "running"`, y Claude sigue trabajando, contesta al usuario o llama a otras herramientas; cuando el trabajo termina, envías el resultado final en un mensaje posterior. Si Claude no tiene nada más que hacer, llama a una herramienta de espera (`wait_20261101`) que declara tu aplicación. La API no mantiene una conexión abierta ni mide el tiempo: tu código lleva la cuenta de lo que está corriendo. Y si la herramienta hace algo con riesgo (un despliegue, un pago), hay que leer la guía de salidas asíncronas seguras: el resultado tardío vuelve a pasar por ti.

**Llamadas desde código** (*programmatic tool calling*, estable). En vez de que Claude pida una herramienta, reciba el resultado, piense y pida otra, Claude escribe un **programa corto** que llama a tus herramientas dentro del entorno de ejecución de código: hace bucles, filtra y suma, y solo el resultado final vuelve al contexto. Con 200 órdenes que revisar, evita 200 idas y vueltas y miles de *tokens* de resultados intermedios.

### Práctica (en el navegador): Lee las reglas del ciclo en la documentación oficial

No necesitas cuenta. Abre la [descripción del uso de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works) y la [referencia de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference).

1. En la primera página, localiza el ciclo del uso de herramientas y escribe con tus palabras qué hace tu código en cada paso.
2. En la referencia, ubica una herramienta del cliente (por ejemplo, la memoria) y una del servidor (por ejemplo, la búsqueda web) y anota su tipo, con su fecha.
3. Busca en la página de herramientas en paralelo la regla sobre cómo se devuelven los resultados de varias llamadas.
4. Repite en el laboratorio de este capítulo el caso de las tres ciudades, y compara el número de idas y vueltas con lo que dice la regla.

**Qué observar:** que el paso en que **se ejecuta** la herramienta siempre cae del lado de quien la declaró como suya, y que la regla de los resultados paralelos (todos juntos, en un solo mensaje, con su `tool_use_id`) es la que el laboratorio hace visible.

## La búsqueda de herramientas en catálogos grandes y la herramienta asesora (beta)

Un asistente de empresa puede llegar a tener cientos de herramientas (órdenes, facturas, inventario, tickets…). Cargar todas las definiciones en cada pedido tiene dos problemas: se come el contexto (un conjunto típico de varios servidores puede pesar unos 55.000 *tokens* antes de empezar) y Claude se equivoca más al elegir cuando hay más de 30 a 50 herramientas. La **búsqueda de herramientas** (*tool search*, estable) lo resuelve así: Claude recibe solo una herramienta de búsqueda y, cuando la necesita, **busca** en el catálogo por nombre y descripción y carga únicamente las 3 a 5 relevantes. La documentación habla de una reducción de más del 85 % en las definiciones cargadas. En el catálogo, cada herramienta se marca para carga diferida (`defer_loading`).

La **herramienta asesora** (*advisor tool*, `advisor_20260301`, **beta**) hace algo distinto: un modelo rápido y barato (el *ejecutor*) puede, a mitad de la tarea, **consultar a un modelo más capaz** (el *asesor*), que lee toda la conversación y le devuelve un plan o una corrección. El ejecutor sigue, ya orientado. Sirve para trabajos largos en que la mayoría de los pasos son mecánicos pero un buen plan importa: casi toda la generación se paga a la tarifa del ejecutor. Se declara en `tools` y corre del lado del servidor. No cualquier pareja vale: con Sonnet 5.6 de ejecutor, el asesor puede ser Sonnet 5.6, Opus 5 o posterior, Fable o Mythos, pero ya no Sonnet 5.5, y con Opus 5.6 el asesor debe ser Opus 5 o posterior, Fable o Mythos ([compatibilidad](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool#model-compatibility)).

*Diagrama: **Sin y con búsqueda de herramientas.** Dos columnas. A la izquierda: un pedido con 300 definiciones de herramientas cargadas de golpe (una barra enorme que ocupa casi todo el contexto) y Claude dudando entre muchas casi iguales. A la derecha: un pedido con solo la herramienta de búsqueda (una barra corta); Claude busca «estado de orden», el catálogo devuelve tres herramientas y solo esas tres entran al contexto. Debajo, la regla práctica: pocas herramientas, cárgalas todas; cientos, usa búsqueda.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html#26-diagrama-3))

## Las herramientas del servidor: búsqueda web, lectura de páginas, ejecución de código y memoria

Las **herramientas del servidor** son las que ejecuta Anthropic: tú las declaras en `tools` y los resultados vuelven dentro de la misma respuesta (bloques `server_tool_use` y su resultado). Los tipos llevan fecha en el nombre, para que un programa viejo no cambie de comportamiento sin avisar:

| Herramienta | Tipo (versión) | Qué hace | Costo extra |
|---|---|---|---|
| Búsqueda web | `web_search_20260318` | Busca en la web y cita las fuentes | US$10 por 1.000 búsquedas |
| Lectura de páginas | `web_fetch_20260318` | Lee una dirección concreta (página o PDF) | Sin cargo extra |
| Ejecución de código | `code_execution_20260521` | Corre código Python en un contenedor aislado | Gratis con búsqueda o lectura web de la versión 20260209 o posterior; si no, 1.550 horas gratis al mes y luego US$0,05 por hora de contenedor |

En todos los casos se suman, además, los *tokens* normales. La herramienta de **ejecución de código** (*code execution*) es la que hace posible calcular con precisión (en vez de que el modelo «adivine» una suma), trabajar con archivos, generar gráficos y correr las Agent Skills de más abajo. Para el prototipo de Adrián, la lectura de páginas permite que Claude consulte la norma vigente de facturación cuyo enlace da el cliente, y la ejecución de código, que verifique el total de una factura. Como toda página leída es texto de afuera, vale la regla de la sección anterior.

**La memoria** (*memory tool*, `memory_20250818`) merece una aclaración, porque aparece junto a las otras pero **no es del servidor**: la documentación la define como herramienta **del cliente**. Claude pide crear, leer, editar o borrar archivos en un directorio `/memories`, y **tu aplicación** los guarda donde quiera (un disco, una base de datos, un almacén de objetos). Así un agente anota lo aprendido, lo vuelve a leer en otra sesión, y el contexto no se llena. Es la versión de API de la memoria de proyecto que Claude Code guarda en sus archivos (capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html)). Lo que se guarda y quién puede leerlo lo decides tú: es parte de los datos del [capítulo 30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html).

### Práctica (en la terminal): Mira qué herramientas conoce el SDK

Vas a instalar el SDK de Python en un entorno aislado y listar los tipos de herramienta con esquema de Anthropic que trae. No llama a la API, no cuesta nada y no necesita cuenta ni clave. Necesitas Python 3. Una línea a la vez.

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\python -m pip install anthropic
venv\Scripts\python -c "import anthropic.types as t, re; print(*sorted(n for n in dir(t) if re.match(r'(WebSearchTool|WebFetchTool|CodeExecutionTool|MemoryTool|ToolBash|ToolTextEditor|ComputerToolset|BrowserToolset)\d+Param$', n)), sep='\n')"

# macOS y Linux
python3 -m venv venv
venv/bin/python -m pip install anthropic
venv/bin/python -c "import anthropic.types as t, re; print(*sorted(n for n in dir(t) if re.match(r'(WebSearchTool|WebFetchTool|CodeExecutionTool|MemoryTool|ToolBash|ToolTextEditor|ComputerToolset|BrowserToolset)\d+Param$', n)), sep='\n')"
```

1. Anota los nombres que aparecen para búsqueda web, lectura de páginas y ejecución de código, y la fecha que cada uno lleva al final.
2. Busca en la lista los de la memoria, la computadora y el navegador.
3. Cuando termines, borra la carpeta `venv`.

**Qué observar:** cada herramienta con esquema de Anthropic lleva una **fecha en su nombre** (por ejemplo `20260318`): es la versión del esquema. Observa que varias herramientas tienen más de una fecha, porque cuando el esquema cambia, aparece una versión nueva y la vieja se conserva para que los programas existentes sigan funcionando. Y que la memoria, el bash y el editor aparecen entre las herramientas **del cliente**: están en el SDK porque tu código las ejecuta.

## Uso de la computadora y del navegador, editor de texto y Bash

Cuatro herramientas con esquema de Anthropic permiten que Claude **actúe como una persona frente a una máquina**. Todas son **del cliente**: Claude pide la acción y tu código la ejecuta, normalmente en un contenedor o una máquina virtual aislados.

- **Bash** (`bash_20250124`): Claude pide comandos de terminal y tu programa los corre y devuelve la salida. Suma hasta 325 *tokens* al sistema.
- **Editor de texto** (`text_editor_20250728`): ver, crear y modificar archivos. Suma hasta 974 *tokens*.
- **Uso de la computadora** (*computer use*, `computer_toolset_20260801`): Claude pide una captura de pantalla y luego mueve el ratón, hace clic o escribe, según lo que ve. Es la forma de automatizar aplicaciones que no tienen API. El juego de herramientas pesa unos 4.500 *tokens*.
- **Uso del navegador** (*browser use*, `browser_toolset_20260801`): lo mismo, pero con un navegador (unos 6.600 *tokens*).

Con estas piezas se construye lo que Claude Code ya trae hecho (capítulo [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html)): un agente que lee y modifica archivos y corre comandos. La diferencia es de dónde corre: aquí, en **tu** entorno. Y por eso aquí también importa lo que los capítulos de seguridad repiten: un agente con acceso a una terminal o a un navegador con sesiones abiertas puede hacer daño si alguien le esconde instrucciones en una página. Se le da un entorno aislado, solo lo que necesita y confirmación humana para lo irreversible. El curso [«Arneses»](https://aaramirez.github.io/arneses/) explica cómo se construyen esos entornos.

## El conector MCP (beta), los túneles MCP y las Agent Skills con su API

**El conector MCP** (*MCP connector*, **beta**). El **Protocolo de Contexto de Modelo** (*Model Context Protocol*, MCP) es el estándar abierto con el que un programa expone herramientas a un modelo (el capítulo [28](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html) explica cómo se construye un servidor). Normalmente, para usar uno, tu programa necesita un **cliente MCP**: una pieza de código que se conecta al servidor, pide su lista de herramientas y reenvía las llamadas. El conector MCP de la Messages API **se salta ese paso**: le pasas la dirección del servidor remoto en `mcp_servers` y declaras un `mcp_toolset` en `tools`; Anthropic se conecta al servidor, expone sus herramientas a Claude y ejecuta las llamadas. Se puede permitir o prohibir herramientas individuales del servidor, y requiere una cabecera beta. Desde el 18 de diciembre de 2026, también en beta, Claude **ve las imágenes** que devuelve una herramienta del servidor (un gráfico, una captura) en vez de una línea de texto que solo avisaba: se activa con `mcp-client-2026-11-21` como única cabecera de MCP ([cómo se piden](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector#mcp-tool-images)). Como una imagen puede traer instrucciones escondidas, se conectan solo servidores de confianza. En Opus 5.6 y Sonnet 5.6, además, algunos nombres de servidor dan error 400 (por ejemplo, `localhost:8080`, por los dos puntos). Dos límites: el servidor debe ser **público en Internet** y alcanzable desde las direcciones de Anthropic, y no es elegible para retención cero de datos (*ZDR*, *Zero Data Retention*).

*Diagrama: **El conector MCP, paso a paso.** El tiempo corre hacia abajo, entre cuatro participantes: el programa de Adrián, Claude, el conector MCP (una pieza de Anthropic) y el servidor MCP remoto. El programa envía un solo pedido con la dirección del servidor (paso 1). Claude pide una herramienta (2) y el conector llama al servidor (3), que devuelve el resultado (4). El conector se lo pasa a Claude (5) y Claude entrega la respuesta final (6). El programa nunca habló con el servidor: por eso no necesita su propio cliente MCP. A la derecha, las fases.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html#26-diagrama-4))

**Los túneles MCP** (*MCP tunnels*) son **estables en Claude Enterprise** desde el 16 de diciembre de 2026 (el acceso se pide al equipo de cuentas y no está disponible para organizaciones preparadas para HIPAA, la ley estadounidense de datos de salud) y siguen en **vista previa de investigación** en Claude Platform ([documentación](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)). Resuelven el caso contrario: el servidor MCP es **privado**, dentro de la red de la empresa, sin entrada abierta en el **cortafuegos** (*firewall*, el filtro que decide qué conexiones entran y salen de una red). Un componente dentro de tu red abre conexiones **hacia afuera**, y por ese túnel Claude llega al servidor. Es una pieza de TI y de seguridad; la decisión de abrirlo la toma quien responde por la red, como Irene Castaño.

**Las Agent Skills con su API** (estables desde el 19 de agosto de 2026). Una *skill* es una carpeta con un archivo `SKILL.md` (instrucciones) y, si hace falta, *scripts* y plantillas, que Claude carga solo cuando la tarea lo pide (los capítulos [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) y [22](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html) las explican para quien usa las apps y Claude Code). En la API se usan así:

- Se declaran en el parámetro `container`, con `type` (`anthropic` o `custom`), `skill_id` y, opcionalmente, `version`.
- **Exigen la herramienta de ejecución de código**: la skill corre dentro de ese contenedor, sin acceso a la red y sin instalar paquetes nuevos.
- **Las de Anthropic** son cuatro, ya hechas: `pptx` (PowerPoint), `xlsx` (Excel), `docx` (Word) y `pdf`. Para Adrián, es la forma de producir de verdad un informe en Excel para el tablero, no una descripción de un informe.
- **Las propias** se suben con la API de Skills (`/v1/skills`), y son privadas del espacio de trabajo. Hasta 20 por pedido; hasta 30 MB cada una; el `name` en minúsculas y guiones (hasta 64 caracteres) y la `description` de hasta 1.024.

Una diferencia importante respecto a Claude Code: en la API, las skills **no son un directorio local**, sino un recurso que subes, versionas y refieres por identificador.

## Comparación: herramienta propia, herramienta del servidor, servidor MCP y skill

| Pieza | Quién la ejecuta | Qué es | Estado | Cuándo conviene |
|---|---|---|---|---|
| Herramienta propia | Tu código | Una función con su esquema | Estable | Datos o acciones de tu sistema (órdenes, tickets) |
| Herramienta del servidor | Anthropic | Búsqueda web, lectura de páginas, ejecución de código | Estable | Información pública o cálculo, sin escribir la herramienta |
| Herramienta del cliente con esquema de Anthropic | Tu código | Bash, editor, memoria, computadora, navegador | Estable | Un agente que actúa sobre archivos o pantallas, en tu entorno |
| Servidor MCP (conector) | Anthropic llama al servidor remoto | Herramientas de un servidor ya hecho, sin cliente propio | Beta | Un servicio que ya publica un servidor MCP |
| Túnel MCP | Anthropic, por un túnel hacia tu red | Lo mismo, con el servidor privado | Estable en Enterprise; vista previa en Platform | El servidor no puede estar en Internet |
| Agent Skill | El contenedor de ejecución de código | Instrucciones y *scripts* que Claude carga a demanda | Estable | Una forma de trabajo repetible (un informe en Excel con tu formato) |

La regla de decisión de Adrián: lo que **solo tu sistema sabe**, herramienta propia; lo **público**, herramienta del servidor; lo que ya **existe como servidor MCP**, conector; un **procedimiento** que se repite, skill. Y en todos los casos, el costo y la seguridad se miden en dos lugares: los *tokens* que se suman y lo que el código de la herramienta puede hacer.

## Documentación oficial

- [Cómo funciona el uso de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works): el ciclo, paso a paso, y las tres cubetas de herramientas.
- [Referencia de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-reference): todas las herramientas, con sus tipos, costos y disponibilidad.
- [Definir herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools) y [uso de herramientas en paralelo](https://platform.claude.com/docs/en/agents-and-tools/tool-use/parallel-tool-use): esquemas, `tool_choice` y los resultados paralelos.
- [El ejecutor de herramientas del SDK](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-runner) y [herramientas asíncronas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/async-tools).
- [Búsqueda de herramientas](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool) y [herramienta asesora](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool).
- [Herramienta de memoria](https://platform.claude.com/docs/en/agents-and-tools/tool-use/memory-tool) y [ejecución de código](https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool).
- [Conector MCP](https://platform.claude.com/docs/en/agents-and-tools/mcp-connector) y [túneles MCP](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview).
- [Agent Skills en la API](https://platform.claude.com/docs/en/build-with-claude/skills-guide): cómo subirlas, declararlas y sus límites.

La idea clave: **Claude decide qué herramienta usar; tu código decide qué hace la herramienta y qué devuelve.**

### Pruébate

- **¿Qué hace Claude y qué hace tu código en el ciclo de una herramienta?**
  Respuesta: Claude decide qué herramienta usar y con qué datos, y lo pide con un bloque `tool_use` (`stop_reason: tool_use`). Tu código ejecuta la función y devuelve un `tool_result` con el mismo `tool_use_id`; entonces Claude redacta la respuesta.
- **¿Por qué el uso en paralelo ahorra idas y vueltas?**
  Respuesta: Porque Claude puede pedir varias herramientas independientes en una sola respuesta. Se devuelven todos los resultados juntos en un solo mensaje, así que tres ciudades cuestan dos vueltas a la API en lugar de cuatro.
- **¿Qué diferencia hay entre una herramienta del cliente y una del servidor?**
  Respuesta: La del cliente la ejecuta tu código (propias, bash, editor, memoria, computadora, navegador); la del servidor la ejecuta Anthropic y el resultado vuelve en la misma respuesta (búsqueda web, lectura de páginas, ejecución de código).
- **¿Para qué sirve la búsqueda de herramientas?**
  Respuesta: Para catálogos de cientos de herramientas: Claude carga solo las pocas relevantes en lugar de todas las definiciones, lo que ahorra contexto (más de 85 %) y mejora la elección.
- **¿Qué requiere una Agent Skill en la API?**
  Respuesta: La herramienta de ejecución de código, porque la skill corre dentro de ese contenedor, sin acceso a la red. Se declara en `container` con `type`, `skill_id` y `version`.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un esquema JSON (*JSON Schema*) y cómo describe los campos de un objeto?
   Pista: busca «JSON Schema introducción propiedades required».
2. ¿Qué es OAuth y por qué lo usan los servidores MCP remotos para actuar en nombre de una persona sin que ella entregue su contraseña?
   Pista: busca «OAuth 2.0 explicación simple».
3. ¿Qué es un contenedor y en qué se diferencia de una máquina virtual?
   Pista: busca «contenedor vs máquina virtual».
4. ¿Qué es un TTL (*time to live*) y qué papel juega, por ejemplo, en el caché de 5 minutos del capítulo 25?
   Pista: busca «TTL time to live explicación cache».
5. ¿Qué es un *timeout* (tiempo de espera) y qué debería hacer un programa cuando una herramienta tarda demasiado?
   Pista: busca «timeout API qué es retry».

### Para saber más

- [«Arneses»: cómo se construye el entorno donde corre un agente](https://aaramirez.github.io/arneses/) · curso hermano
- [«Aplicaciones con IA»: de la llamada a la API al producto](https://aaramirez.github.io/aplicaciones-con-ia/) · curso hermano
- [«Seguridad informática»: la inyección y los límites de un agente](https://aaramirez.github.io/seguridad-informatica/) · curso hermano
- [Capítulo 25: la API, sus precios y sus límites](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) · en este curso
- [Capítulo 28: nubes, SDKs y el protocolo MCP](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html) · en este curso
