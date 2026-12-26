---
titulo: "Extender Claude Code: skills, plugins, hooks, subagentes, MCP y mods"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 22 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Extender Claude Code: skills, plugins, hooks, subagentes, MCP y mods

*Adrián Cuéllar descubre que Claude Code se puede ampliar de siete maneras distintas y que elegir mal cuesta contexto, tiempo o seguridad. Este capítulo explica el mapa de extensiones, las skills y las skills incluidas, los plugins y su evaluación, los hooks que se ejecutan siempre, los subagentes, los servidores MCP y los mods. Harás un laboratorio: diez necesidades de un equipo de desarrollo y la extensión que resuelve cada una.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html.

**Adrián Cuéllar**, desarrollador de la empresa de servicios ficticia, ya tiene su `portal-clientes` con un `CLAUDE.md` y reglas de permisos (capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html)). Ahora su equipo quiere más: dar formato a cada archivo que Claude edite, consultar el sistema de tickets, publicar versiones con un procedimiento fijo y compartir todo eso entre cinco repositorios. Hay una pieza para cada necesidad; la dificultad es no confundirlas.

**Actualizado al 21 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Los datos del equipo son ejemplos sintéticos.

## Una caja de herramientas con piezas de distinto tamaño: el mapa de extensiones

En un taller hay herramientas de mano, máquinas fijas y juegos completos que se llevan a otra obra. Claude Code se amplía igual, con piezas que se distinguen por **cuándo** actúan y **quién decide** usarlas (fuente: [panorama de extensiones](https://code.claude.com/docs/en/features-overview)).

> **Imagínalo así.** La caja de herramientas del taller. El CLAUDE.md es el cartel en la pared con las reglas del lugar. La skill es el manual que se saca del estante cuando hace falta. El hook es el sensor que corta la máquina sin preguntar. El subagente es el ayudante que trabaja en otra mesa y trae un resumen. El servidor MCP es el teléfono a otros departamentos. El plugin es la valija que lleva varias piezas a otra obra, y el mod es una modificación al propio taller.

Resumido en una línea cada una:

- **CLAUDE.md** (y reglas con `paths`): contexto fijo que Claude lee en cada sesión.
- **Skills** (*skills*): procedimientos y conocimiento que se cargan cuando hacen falta.
- **Hooks** (*hooks*, «ganchos»): scripts que corren solos en un evento, con o sin el permiso de Claude.
- **Subagentes** (*subagents*): trabajan en su propia ventana de contexto y devuelven un resumen.
- **Servidores MCP** (*Model Context Protocol*, «protocolo de contexto de modelos»): conectan sistemas externos.
- **Plugins** (*plugins*): empaquetan varias de las anteriores para instalarlas juntas.
- **Mods**: plugins con código que cambian la interfaz de Claude Code.

*Diagrama: **El mapa de extensiones.** En el centro, el bucle del agente (leer, actuar, verificar). Alrededor, cinco piezas que le hablan: CLAUDE.md (contexto fijo en cada sesión), skills (procedimientos que se cargan a demanda), subagentes (trabajan en un contexto aparte y devuelven un resumen), hooks (un script en cada evento, antes o después de actuar) y servidores MCP (conectan tickets, datos y navegador). Abajo, dos piezas con flechas punteadas: mods (paneles, comandos y reglas con código propio) y el plugin, un paquete que empaqueta skills, subagentes, hooks, servidores MCP y mods.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html#22-diagrama-1))

Las piezas también se distinguen por su **costo de contexto**. Lo que se carga al abrir la sesión (el `CLAUDE.md`, el nombre y la descripción de cada skill y subagente) ocupa espacio aunque no lo uses; el texto completo de una skill solo entra cuando se invoca. Por eso conviene un `CLAUDE.md` corto y pocas skills activas.

*Diagrama: **Cuándo se carga cada pieza.** Tres columnas. Al abrir la sesión: el CLAUDE.md completo, el nombre y la descripción de cada skill y subagente, y los nombres de las herramientas MCP (el detalle se pide después). A demanda: el texto completo de una skill cuando se invoca o hace falta, las reglas con `paths` al tocar un archivo que coincide, y el subagente en su propia ventana. En un evento: un hook corre sin pasar por Claude y no gasta contexto, salvo que devuelva salida. Debajo, un recuadro: lo que se carga al abrir ocupa espacio, lo uses o no; `/context` muestra cuánto.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html#22-diagrama-2))

## Skills y las skills incluidas

Una **skill** es una carpeta con un archivo `SKILL.md` (más archivos de apoyo, si hacen falta). El archivo tiene un encabezado con una **descripción** —lo que Claude lee para decidir cuándo usarla— y las instrucciones. Se guarda en `~/.claude/skills/<nombre>/SKILL.md` (personal) o en `.claude/skills/` del proyecto (compartida por git). Se invoca con `/nombre` o Claude la usa solo cuando la descripción encaja con lo que se pide. En el capítulo [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) viste las skills desde el lado de quien usa Claude; aquí es el mismo formato, ahora en el proyecto. El curso [Arneses](https://aaramirez.github.io/arneses/) explica el concepto general.

Un ejemplo corto, la skill de publicar del portal:

```
---
description: Publica una versión del portal siguiendo los ocho pasos del equipo. Úsala cuando pidan publicar o hacer un release.
---

1. Confirma que estás en la rama main y sin cambios sin guardar.
2. Corre npm test y detente si algo falla.
3. Sube la versión en package.json y actualiza CHANGELOG.md.
(… los pasos 4 a 8 siguen igual …)
```

Claude Code trae **skills incluidas** (*bundled skills*) que no tienes que escribir. La documentación las lista en la página de comandos; entre ellas: `/run` y `/verify` (lanzar la aplicación y comprobar que un cambio funciona de verdad), `/batch` (cambios masivos en paralelo), `/loop` (repetir una tarea), `/simplify` (limpiar el código cambiado), `/code-review`, `/debug`, `/doctor`, `/claude-api` y `/ship`, entre otras. Los capítulos 23 y siguientes retoman varias. Con `/` y las primeras letras, Claude Code muestra las disponibles en tu versión.

## Plugins y marketplaces, plugins de inteligencia de código y la evaluación de plugins

Cuando las piezas deben viajar a otros repositorios o a otras personas, se empaquetan como **plugin**: una carpeta con un archivo `.claude-plugin/plugin.json` (JSON, *JavaScript Object Notation*: un formato de texto de pares nombre-valor, el que usan casi todas las configuraciones) y, dentro, las carpetas `skills/`, `agents/`, `hooks/hooks.json` y un `.mcp.json`. Un **marketplace** (*marketplace*, catálogo) es el lugar donde se publican plugins; la organización puede tener el suyo. Se instalan con `/plugin` (o `claude plugin install nombre@marketplace`), y `/reload-plugins` los recarga. Las skills de un plugin llevan su nombre delante: `/portal-equipo:publicar`.

*Diagrama: **Anatomía del plugin `portal-equipo`.** Cinco filas, cada una con un archivo y lo que aporta: `.claude-plugin/plugin.json` (el nombre y los datos del plugin), `skills/publicar/SKILL.md` (el comando `/portal-equipo:publicar`), `agents/auditor.md` (un subagente), `hooks/hooks.json` (hooks en sus eventos) y `.mcp.json` (el servidor MCP de tickets). Debajo, tres pasos: un marketplace publica los plugins, `/plugin install portal-equipo@mi-organizacion` lo instala y el plugin activo carga sus piezas en cada sesión.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html#22-diagrama-5))

Desde el 19 de diciembre de 2026, un administrador puede llevar a las personas de un plugin a una copia revisada en un marketplace de la organización con el ajuste administrado **`pluginRedirects`** (redirección de plugins): se conservan el estado (encendido o apagado) y las opciones que no son secretas (fuente: [novedades de la semana](https://claude.com/changelog/also-shipped-december-14-2026)).

Existen también **plugins de inteligencia de código** (*code intelligence*), que le dan a Claude información del lenguaje (tipos, referencias, errores de compilación) para que entienda el código como lo hace un editor. Y para quien escribe plugins, `claude plugin eval` (desde la versión 2.1.269) ejecuta una **evaluación**: pruebas definidas por ti para comprobar que las skills del plugin se activan y funcionan. Cuidado: la evaluación hace llamadas reales a un modelo y cuenta contra tu uso (fuente: [plugins](https://code.claude.com/docs/en/plugins) y [evaluación de plugins](https://code.claude.com/docs/en/plugin-evals)). Un plugin trae instrucciones y a veces scripts; instala solo los de fuentes que conoces.

## Hooks: automatizaciones fijas en cada evento

Un **hook** es un comando de tu elección que Claude Code ejecuta solo en un momento definido, como «antes de usar una herramienta» o «al terminar». Se define en `settings.json`, por evento, con un filtro (`matcher`) que dice a qué herramientas aplica. Los eventos más usados: `PreToolUse` (antes de una herramienta), `PostToolUse` (después), `Notification` (cuando Claude necesita atención), `SessionStart` (al iniciar o reanudar; con el filtro `compact` corre después de compactar), y `Stop` (cuando Claude termina de responder).

La diferencia con una skill es de fondo: **el hook es determinista**. No depende de que Claude lo recuerde ni de que lo decida: ocurre cada vez. Y puede **bloquear**: un hook de `PreToolUse` que termina con código de salida 2 impide la herramienta y devuelve a Claude el mensaje que escribió en la salida de error. Es lo que convierte la regla «no se toca `src/legado/`» de petición a garantía.

```
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": ".claude/hooks/proteger-legado.sh" }
        ]
      }
    ]
  }
}
```

El script, adaptado de la guía oficial de hooks, lee por la entrada estándar los datos de la herramienta (en JSON) y decide:

```
#!/bin/bash
# Bloquea ediciones dentro de src/legado/
ruta=$(jq -r '.tool_input.file_path // empty')
if [[ "$ruta" == *"/src/legado/"* ]]; then
  echo "src/legado/ no se toca: pide un cambio en el módulo nuevo." >&2
  exit 2
fi
exit 0
```

Notas: el script usa `jq`, un programa para leer JSON que hay que instalar aparte. Y en Windows las rutas llegan con `\`, así que `*"/src/legado/"*` no coincidiría; allí se compara también con `\src\legado\`.

*Diagrama: **El hook que protege `src/legado/`.** Cuatro participantes: Claude, Claude Code, el script del hook y la herramienta de edición. Claude pide editar `legado/x.ts`; Claude Code llama al script con los datos de la herramienta en JSON; el script ve que la ruta está en `legado/` y sale con código 2; Claude Code bloquea la edición y devuelve el motivo a Claude. O bien, si la ruta es otra, el script sale con 0 y la edición ocurre; después otro hook corre Prettier.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html#22-diagrama-3))

El menú `/hooks` muestra los hooks configurados. Otro hook típico es el de `PostToolUse` que da formato con Prettier a cada archivo editado. Los hooks corren **con tus permisos**: lee antes los de un plugin que no escribiste.

## Subagentes con contexto propio, servidores MCP, eventos y canales

Un **subagente** es una instancia de Claude con su propia ventana de contexto, sus herramientas y, si quieres, su propio modelo. Hace un trabajo ruidoso (leer cien archivos buscando claves escritas en el código) y devuelve solo un resumen, de modo que tu conversación queda limpia. Claude Code trae subagentes incluidos (Explore, Plan, un general) y tú defines otros en `.claude/agents/*.md`, con un encabezado de `name`, `description`, `tools` y `model`. Se usan solos, cuando la descripción encaja, o por pedido.

Un **servidor MCP** (*Model Context Protocol*, el estándar con que Claude se conecta a otros sistemas; el capítulo [13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) lo explica para quien usa Claude) se agrega con un comando como `claude mcp add --transport http tickets https://…`, o con un archivo `.mcp.json` en el proyecto para que todo el equipo lo tenga. `/mcp` muestra sus estados. En la terminal es el equivalente de un conector. Además de herramientas, un servidor MCP puede entregar **skills** propias (disponibles de forma general desde el 18 de diciembre de 2026): el capítulo [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) dice en qué planes vienen encendidas, y como pueden indicar a Claude que ejecute código, agrega solo servidores de confianza. Dos funciones más nuevas están marcadas como no estables: los **eventos MCP** (beta pública, desde la versión 2.1.345 y para Pro, Max y Ultra) permiten que un servidor avise a Claude de algo que pasó, y los **canales** (*channels*, vista previa de investigación) empujan mensajes desde Telegram, Discord o iMessage a una sesión; en Team y Enterprise, la organización debe habilitarlos.

Lo que dice el [curso Agentes personales](https://aaramirez.github.io/agentes-personales/) sobre agentes con herramientas conectadas aplica aquí: cada servidor es una puerta, y lo que se conecta debe estar justificado.

## Mods, estilos de salida, barra de estado y atajos

Un **mod** es un plugin con código (JavaScript o TypeScript) que puede dibujar paneles junto a la conversación, agregar comandos y reaccionar a eventos. Funciona en la CLI, en la pestaña Code del escritorio y en VS Code. Como ese código corre **con tus permisos**, instala solo mods de fuentes de confianza. Algunas funciones de Claude Code que ves integradas, como `/diff`, se construyen así; la documentación tiene un repositorio de ejemplo (`claude-code-playground`) y la skill `plugin-authoring` ayuda a escribir uno (fuente: [mods](https://code.claude.com/docs/en/mods)).

Tres ajustes de aspecto, más ligeros: los **estilos de salida** (*output styles*) cambian cómo responde Claude (por ejemplo, más conciso o explicando lo que hace); la **barra de estado** (*status line*) muestra datos de la sesión (modelo, rama, contexto usado) en la parte inferior; y los **atajos de teclado** se reasignan en `~/.claude/keybindings.json`.

### Práctica (en la terminal): Mira qué trae tu Claude Code para extenderlo

No instalas nada ni llamas a ningún modelo. Pide la ayuda de los comandos de plugins y busca las piezas de este capítulo.

```
# Windows (PowerShell)
claude plugin --help
claude mcp --help
```

```
# macOS y Linux
claude plugin --help
claude mcp --help
```

Después abre la guía oficial [Panorama de extensiones](https://code.claude.com/docs/en/features-overview) y la sección de hooks de la [guía de hooks](https://code.claude.com/docs/en/hooks-guide).

1. Anota los subcomandos de `claude plugin` (por ejemplo instalar, listar, evaluar).
2. En el panorama, busca la tabla que compara una skill con un subagente y anota una diferencia.
3. En la guía de hooks, busca los eventos disponibles y anota tres.

**Qué observar:** que cada pieza del capítulo tiene un comando o un archivo concreto, y que la documentación oficial tiene su propia tabla de «cuál usar»; compárala con la del laboratorio.

## Comparación: CLAUDE.md, skill, hook, subagente, MCP, plugin y mod

| Pieza | Cuándo actúa | Quién decide | Lo que resuelve |
|---|---|---|---|
| **CLAUDE.md** | En cada sesión | Siempre cargado | Convenciones y comandos del proyecto |
| **Skill** | Cuando la invocas o encaja | Claude o tú | Un procedimiento que se usa a veces |
| **Hook** | En un evento | El sistema, siempre | Lo que debe ocurrir cada vez, o bloquearse |
| **Subagente** | Al delegarle | Claude o tú | Trabajo ruidoso en contexto aparte |
| **Servidor MCP** | Cuando Claude llama a una herramienta | Claude | Datos y acciones de sistemas externos |
| **Plugin** | Al instalarlo | Quien lo instala | Llevar varias piezas a otros equipos |
| **Mod** | Al abrir la interfaz y en eventos | El código del mod | Cambiar la interfaz con código propio |

*Diagrama: **Escalera de decisión.** Seis preguntas en orden, cada una con su respuesta si es que sí. ¿Tiene que ocurrir siempre, aunque Claude no lo decida? Hook. ¿Es un hecho o una regla que Claude debe saber en cada sesión? CLAUDE.md, o una regla con `paths` si es de una parte del proyecto. ¿Es un procedimiento o conocimiento que se usa a veces? Skill. ¿Necesita datos o acciones de un sistema externo? Servidor MCP. ¿Un trabajo ruidoso llenaría la conversación de resultados? Subagente. ¿Quieres cambiar la interfaz o reaccionar a eventos con tu propio código? Mod. Al pie: si alguna debe viajar a otros repositorios o personas, se empaqueta como plugin.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html#22-diagrama-4))

El laboratorio es esta escalera con diez necesidades reales del equipo de Adrián.

> **Laboratorio interactivo: ¿Con qué lo resuelvo?**
>
> Diez necesidades del equipo de Adrián (proteger `src/legado/`, dar formato después de cada edición, un procedimiento de publicación, consultar tickets, auditar claves en el código…) y siete extensiones para elegir. Después de cada respuesta ves cuál recomienda la documentación y por qué. Algunas necesidades admiten dos respuestas válidas y el laboratorio lo dice.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html#22-lab-1

> **Un caso real.** Un operador de fibra hasta el hogar de la región tiene cinco repositorios de servicios internos. Cada uno repetía el mismo `CLAUDE.md`, una skill de release y un hook de formato. Un equipo lo convirtió en un plugin publicado en el marketplace de la organización; ahora un repositorio nuevo lo instala con un comando y las mejoras llegan a todos a la vez. Lo único que no migró fue el contexto propio de cada servicio, que sigue en su `CLAUDE.md`.

## Documentación oficial: extensiones, skills, plugins, hooks, subagentes, MCP y mods

- [Panorama de extensiones](https://code.claude.com/docs/en/features-overview): cuál usar y cuándo se carga cada una.
- [Skills](https://code.claude.com/docs/en/skills) y [comandos](https://code.claude.com/docs/en/commands): crear skills y la lista de comandos y skills incluidos.
- [Plugins](https://code.claude.com/docs/en/plugins) y [evaluación de plugins](https://code.claude.com/docs/en/plugin-evals): estructura, marketplaces y pruebas.
- [Guía de hooks](https://code.claude.com/docs/en/hooks-guide): eventos, formato y ejemplos.
- [Subagentes](https://code.claude.com/docs/en/sub-agents): definirlos y usarlos.
- [MCP](https://code.claude.com/docs/en/mcp) y [canales](https://code.claude.com/docs/en/channels): conectar sistemas externos.
- [Mods](https://code.claude.com/docs/en/mods), [estilos de salida](https://code.claude.com/docs/en/output-styles), [barra de estado](https://code.claude.com/docs/en/statusline) y [atajos](https://code.claude.com/docs/en/keybindings).

La idea clave: **Lo que debe pasar siempre va en un hook; lo que Claude decide cuándo usar va en una skill.**

### Pruébate

- **¿Por qué «no se toca `src/legado/`» es mejor como hook que como línea del CLAUDE.md?**
  Respuesta: Porque el CLAUDE.md es contexto y Claude puede no seguirlo; un hook de PreToolUse que sale con código 2 bloquea la edición siempre.
- **¿Cuándo se prefiere una skill a poner el procedimiento en el CLAUDE.md?**
  Respuesta: Cuando solo se necesita a veces: la skill se carga al invocarla y no ocupa contexto el resto del tiempo; el CLAUDE.md se carga en cada sesión.
- **¿Qué gana un subagente que no gana una skill?**
  Respuesta: Trabaja en su propio contexto y devuelve solo un resumen, así que un trabajo ruidoso no llena la conversación.
- **¿Qué es un plugin y qué puede llevar adentro?**
  Respuesta: Un paquete para instalar varias piezas juntas: skills, subagentes, hooks, servidores MCP y mods.
- **¿Qué precaución comparten los hooks, los plugins y los mods?**
  Respuesta: Corren con tus permisos, así que se instalan solo de fuentes de confianza y se leen antes.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **código de salida** (*exit code*) en la terminal y por qué 0 significa «bien»?
   Pista: busca «exit code 0 y 1 shell».
2. ¿Qué errores hacen que un archivo JSON no sea válido (comas, comillas) y cómo se detectan?
   Pista: busca «validar JSON errores comunes».
3. ¿Qué es un **linter** o un formateador como Prettier y qué problema evita en un equipo?
   Pista: busca «qué es Prettier».
4. ¿Qué es una **cadena de suministro de software** (*supply chain*) y por qué importa al instalar plugins ajenos?
   Pista: busca «ataque a la cadena de suministro de software».
