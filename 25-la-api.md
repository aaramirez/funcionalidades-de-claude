---
titulo: "La Claude API: mensajes, modelos y costos"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 25 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La Claude API: mensajes, modelos y costos

*Adrián Cuéllar quiere que un programa resuma, cada mes, los 40.000 contactos del centro de atención. Eso no se hace en el chat: se hace llamando a la Claude API. Este capítulo explica qué es una API, qué hay en la consola de desarrolladores, cómo es un pedido a la Messages API y su respuesta, qué hacer con textos muy largos, cómo se calcula el costo (con caché de prompts, lotes, modo rápido y residencia de datos) y cuáles son los límites. Harás dos laboratorios (una calculadora de costo y la anatomía de un pedido) y tres prácticas de lectura e instalación que no cuestan nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html.

**Adrián Cuéllar**, desarrollador de backend de la empresa de servicios ficticia, tiene una propuesta para la directora de operaciones: un programa que cada mes lea los **40.000 contactos** del centro de atención (teléfono, chat y correo) y deje un resumen de cada uno para el tablero de la supervisión. Cada contacto, ya transcrito, pesa unos 2.500 *tokens* de entrada, y el resumen unos 500 *tokens* de salida. En el chat de Claude eso no se puede hacer: haría falta que una persona pegara 40.000 textos. Para eso existe la **Claude API**, la puerta por la que un programa le habla a Claude. Este capítulo sigue el camino de Adrián hasta una pregunta que debe responder antes de empezar: ¿cuánto cuesta? El que sigue, [el 26](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html), agrega las herramientas, y el [27](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html), los agentes.

**Actualizado al 26 de diciembre de 2026.** Una advertencia, una sola vez. Lo que aquí se dice del producto, incluidos los precios (de Estados Unidos, en dólares, vigentes al 26 de diciembre de 2026), se verificó en la documentación oficial de Anthropic ese día y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, y la documentación vigente manda sobre este texto: el [registro de cambios](https://claude.com/changelog) y las [notas de versión de la API](https://platform.claude.com/docs/en/release-notes/overview) dicen qué es nuevo.

## La ventanilla: qué es una API

En una tienda entras, miras los estantes y tomas lo que quieres. En un banco no entras a la bóveda: pides en una **ventanilla** con un formulario, y quien atiende te devuelve una respuesta. No necesitas saber cómo funciona la bóveda; necesitas saber cómo llenar el formulario.

> **Imagínalo así.** La ventanilla. Una **API** (*Application Programming Interface*, interfaz de programación de aplicaciones) es la ventanilla de un programa: un formulario con campos fijos que otro programa llena, y una respuesta con campos fijos que vuelve. El chat de Claude es entrar a la tienda; la Claude API es la ventanilla, pensada para que lo use tu programa, no una persona.

El formulario viaja por Internet, igual que una página web, y la ventanilla es la dirección `api.anthropic.com`. Cada pedido lleva una **clave de API** (*API key*), un texto secreto que dice quién eres y a quién se le cobra. En cambio, el chat de claude.ai tiene su propio plan por suscripción: la API se cobra aparte, por uso, y no tiene nivel gratuito (se compran créditos desde US$5; los planes Max, Ultra y Team incluyen créditos de API).

*Diagrama: **La ventanilla.** De izquierda a derecha: el programa de Adrián llena un formulario (el modelo que quiere, cuántos *tokens* como máximo, el texto del contacto) y lo envía por Internet con su clave de API a `api.anthropic.com`; la ventanilla (la API) valida la clave, pasa el pedido al modelo y devuelve una respuesta con el texto, el motivo de parada y la cuenta de *tokens*. Debajo: el chat de claude.ai es otra puerta al mismo modelo, con otro cobro.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-diagrama-1))

Un **token** (*token*, un trozo de texto: una palabra corta, la mitad de una larga o un signo) es la unidad con que Claude lee y se cobra. Como regla aproximada, una página de texto en español son unos 700 a 800 tokens. «IA generativa» (`https://aaramirez.github.io/ia-generativa/`) explica qué es un token y por qué importa.

## La consola, las claves, los espacios de trabajo y el Playground

La **Claude Console** (la consola de desarrolladores) vive en `platform.claude.com` (la dirección antigua, `console.anthropic.com`, redirige allí). Es el tablero de quien construye: ahí se crean claves, se ven el uso y el costo, y se prueban pedidos. La documentación de la plataforma vive en `platform.claude.com/docs`.

Las piezas de la consola se anidan como cajas:

- La **organización** es la cuenta de la empresa: tiene la facturación, los miembros y los límites generales.
- Los **espacios de trabajo** (*workspaces*) son compartimentos dentro de la organización. Cada uno tiene sus claves, sus miembros y sus propios límites de gasto y de tasa. Toda organización tiene un espacio predeterminado (*default*), que no se puede renombrar ni borrar, y por defecto hasta 1.000 espacios más. Sirven para separar, por ejemplo, el prototipo de Adrián de lo que ya está en producción: un error en uno no gasta el presupuesto del otro.
- Las **claves de API** se crean dentro de un espacio de trabajo. Hay claves personales (actúan como tú y dejan de servir si sales de la organización) y claves de cuentas de servicio (para programas que corren solos y no dependen de una persona). Al crear una clave eliges cuándo vence: tres horas, un día, siete, treinta, una fecha propia o «nunca» (si tu organización lo permite). Una clave vencida devuelve el error 401.

La regla de oro de las claves es la que el PR #128 del capítulo anterior rompió con su clave a la vista: **una clave no se escribe en el código ni se pega en un chat**. Se guarda en una variable de entorno o en un gestor de secretos, y se rota si alguna vez se expone.

*Diagrama: **La consola como cajas anidadas.** Una caja grande, la organización de la empresa ficticia, con su facturación y sus miembros. Dentro, tres espacios de trabajo: «predeterminado», «resumenes-prueba» (con un tope de gasto bajo, para el prototipo de Adrián) y «resumenes-produccion». Cada espacio tiene sus claves. Una flecha muestra que una clave solo abre el espacio donde se creó, y otra que los límites de gasto de un espacio no pasan al vecino. A un lado, el Playground: un lugar de la consola para probar pedidos sin escribir código.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-diagrama-2))

El **Playground** (antes *Workbench*, renombrado el 18 de agosto de 2026) es el lugar de la consola donde se prueba un pedido a mano antes de escribir código. Lo que trae dentro cambia con frecuencia (las herramientas experimentales para generar y mejorar prompts se retiraron en agosto de 2026, según las notas de versión): abre la consola y mira qué hay hoy.

Para ver qué pasa dentro de cada pedido existe además el trazado con **OpenTelemetry** (un estándar abierto para enviar registros y métricas a la herramienta de observabilidad que ya uses), estable en la Claude Platform desde el 16 de diciembre de 2026: cada [traza](https://platform.claude.com/docs/en/manage-claude/opentelemetry) muestra los pedidos (también los de lotes), las herramientas que usó Claude, incluidos los servidores MCP, y los *tokens* y errores, también por usuario final.

### Práctica (en la terminal): Llama a la ventanilla sin llave

Vas a ver cómo contesta la API cuando alguien llega a la ventanilla sin identificarse. No necesitas cuenta ni clave, no cuesta nada y no se envía ningún dato. Abre la terminal (PowerShell en Windows; Terminal en macOS y Linux) y ejecuta una línea a la vez.

```
# Windows (PowerShell)
curl.exe -s https://api.anthropic.com/v1/models
curl.exe -s -X POST https://api.anthropic.com/v1/messages -H "content-type: application/json" -d "{}"

# macOS y Linux
curl -s https://api.anthropic.com/v1/models
curl -s -X POST https://api.anthropic.com/v1/messages -H "content-type: application/json" -d '{}'
```

1. Anota el campo `type` del error y su `message`.
2. Anota el `request_id`: es el número de ticket que Anthropic te pediría si reportaras un problema.
3. Repite una de las líneas y compara los dos `request_id`.

**Qué observar:** la ventanilla contesta en JSON, con la misma disciplina que la respuesta de un pedido válido: un `type` (`authentication_error`), un mensaje que dice que falta la cabecera `x-api-key` y un identificador de pedido distinto en cada llamada. Observa que lo primero que revisa la API es quién eres, y que un programa que reciba un `authentication_error` no debe reintentar: el problema es la clave, no la red.

## La Messages API: el pedido y la respuesta

La **Messages API** es el pedido principal: `POST /v1/messages` (*POST* es el verbo con que un programa envía datos a una dirección web). Es **sin memoria**: Claude no recuerda el pedido anterior, así que, para una conversación, tu programa envía en cada pedido toda la historia. Un pedido mínimo con la herramienta `curl` se ve así:

```
curl https://api.anthropic.com/v1/messages \
  -H "x-api-key: $ANTHROPIC_API_KEY" \
  -H "anthropic-version: 2026-10-21" \
  -H "content-type: application/json" \
  -d '{
    "model": "claude-sonnet-5-6",
    "max_tokens": 500,
    "system": "Resume el contacto en tres líneas: motivo, qué se hizo y qué falta.",
    "messages": [
      {"role": "user", "content": "Cliente de datos sintéticos: llamó por un cobro duplicado de noviembre…"}
    ]
  }'
```

Cada parte tiene su oficio. Las líneas `-H` son **cabeceras** (*headers*): la clave (`x-api-key`, que aquí sale de una variable de entorno), la versión de la API (`anthropic-version`, hoy `2026-10-21`; los **SDK** (*Software Development Kit*, kits de desarrollo: bibliotecas oficiales que arman el pedido por ti) recientes la envían solos) y el formato. El **cuerpo** es un JSON (*JavaScript Object Notation*, un formato de texto con campos y valores) con cuatro campos básicos: `model` (quién responde, por su identificador, como `claude-sonnet-5-6`), `max_tokens` (tope de la respuesta, no una meta), `system` (las instrucciones fijas) y `messages` (la conversación, con turnos `user` y `assistant`). La respuesta vuelve con la misma disciplina:

```
{
  "id": "msg_01…",
  "type": "message",
  "role": "assistant",
  "content": [{ "type": "text", "text": "Motivo: cobro duplicado de noviembre. …" }],
  "model": "claude-sonnet-5-6",
  "stop_reason": "end_turn",
  "usage": { "input_tokens": 2480, "output_tokens": 112 }
}
```

`content` es una lista de **bloques** (texto, y más adelante, llamadas a herramientas). `usage` dice cuántos *tokens* se cobran. Y `stop_reason` dice **por qué paró** Claude: `end_turn` (terminó su respuesta), `max_tokens` (llegó a tu tope y la respuesta quedó cortada: se sube el tope o se continúa), `stop_sequence` (apareció un texto que pediste como señal de alto), `tool_use` (quiere usar una herramienta, capítulo 26), `pause_turn` (una herramienta del servidor llegó a su límite de vueltas: se reenvía para continuar), `refusal` (rehusó responder), `model_context_window_exceeded` (llenó la ventana de contexto) y, en los modelos posteriores a la familia 5.5, `schema_enforcement_failed` (la respuesta no pudo cumplir el esquema que pediste, se explica más abajo). Un programa serio siempre mira `stop_reason`: una respuesta cortada que se trata como completa es un error silencioso.

Hay dos detalles que importan en los modelos que **siempre piensan** antes de responder, como Sonnet 5.6 y Opus 5.6. Primero, `content` puede empezar con bloques `thinking` (pensamiento), así que el programa debe leer cada bloque por su `type` y dejar margen en `max_tokens`, porque pensar también cuenta. Segundo, por defecto la API devuelve un error 400 si reenvías esos bloques después de haber editado el sistema, las herramientas o los mensajes anteriores: conviene reenviar la historia tal como llegó. Aparte, desde el 18 de diciembre de 2026 la API está cambiando sus certificados de seguridad a claves P-384: un programa o *proxy* (intermediario de red) viejo que use TLS 1.2 (*Transport Layer Security*, el cifrado de las conexiones) sin P-384 debe activar TLS 1.3 ([errores de TLS](https://platform.claude.com/docs/en/api/errors#tls-handshake-errors)).

*Diagrama: **Anatomía de un pedido y su respuesta.** A la izquierda, el pedido: cabeceras (clave, versión, formato) y cuerpo con `model`, `max_tokens`, `system` y `messages`. En el centro, la ventanilla con el modelo. A la derecha, la respuesta: `content` (los bloques de texto), `stop_reason` (por qué paró) y `usage` (tokens de entrada y de salida). Debajo, tres campos opcionales que cambian el comportamiento: `output_config.effort` (el esfuerzo), `stream` (respuesta por partes) y `cache_control` (el caché).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-diagrama-3))

> **Laboratorio interactivo: La anatomía de un pedido**
>
> Arma un pedido campo por campo: elige el modelo, el tope de *tokens* de la respuesta, si lleva instrucciones de sistema y cuál de tres contactos de ejemplo se resume. El laboratorio muestra el JSON que se enviaría y la respuesta de ejemplo (escrita de antemano: no llama a ninguna API), con su `stop_reason` y sus *tokens*. Con un tope muy bajo, la respuesta queda cortada y el motivo de parada cambia a `max_tokens`.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-lab-2

La mejor forma de ver que todo esto existe como piezas de código es instalar la biblioteca oficial.

### Práctica (en la terminal): Instala el SDK de Python y mira su versión

Vas a instalar la biblioteca oficial, `anthropic`, en un entorno virtual (una carpeta aislada para no tocar el resto del sistema) y a preparar un cliente **sin clave real**. No se llama a la API, no cuesta nada y no hace falta cuenta. Necesitas Python 3. Ejecuta una línea a la vez, desde una carpeta de pruebas.

```
# Windows (PowerShell)
python -m venv venv
venv\Scripts\python -m pip install anthropic
venv\Scripts\python -c "import anthropic; print(anthropic.__version__)"
venv\Scripts\python -c "import anthropic; c = anthropic.Anthropic(api_key='no-es-una-clave'); print(c.base_url); print([n for n in dir(c.messages) if not n.startswith('_')])"

# macOS y Linux
python3 -m venv venv
venv/bin/python -m pip install anthropic
venv/bin/python -c "import anthropic; print(anthropic.__version__)"
venv/bin/python -c "import anthropic; c = anthropic.Anthropic(api_key='no-es-una-clave'); print(c.base_url); print([n for n in dir(c.messages) if not n.startswith('_')])"
```

1. Anota la versión que imprime la tercera línea.
2. En la cuarta línea, anota la dirección base y los nombres de las operaciones de `c.messages`.
3. Cuando termines, borra la carpeta `venv`.

**Qué observar:** la dirección base es `https://api.anthropic.com`, la ventanilla del capítulo. Entre las operaciones de `messages` están `create` (el pedido de este capítulo), `stream` (la respuesta por partes), `count_tokens` (el conteo antes de enviar) y `batches` (los lotes): todo lo que dice el capítulo existe como un método. La versión que viste el 16 de diciembre de 2026 era la 2.22.0; la tuya puede ser más nueva.

Alrededor de ese núcleo hay funciones que se agregan al pedido, casi todas estables:

- **Streaming** (*streaming*): la respuesta llega por partes, a medida que se escribe, en lugar de esperar al final. Es lo que hace que un chat «escriba».
- **Imágenes y PDF**: Claude lee fotos, gráficos y documentos enteros (texto, imágenes, tablas), no solo texto.
- **Pensamiento adaptativo** (*adaptive thinking*): Claude decide si piensa y cuánto antes de responder. En Fable 5 y posteriores, en Opus 5.5 y 5.6 y en Sonnet 5.6 está siempre activo: los pedidos que intentan apagarlo o fijar un presupuesto manual de *tokens* devuelven error 400 (en Sonnet 5.6 también el ajuste `between_tools`, que en Sonnet 5.5 quitaba el pensamiento inicial). El pensamiento se ve resumido solo si lo pides (`thinking.display`), y en Opus 5.6 y Sonnet 5.6 cada resumen llega de una sola vez, al terminar de razonar, mientras la respuesta sigue llegando por partes. Para mostrar avance, existen en beta los [títulos de pensamiento](https://platform.claude.com/docs/en/build-with-claude/thinking/titles) (`display: "titles"`), frases cortas sobre lo que Claude está haciendo.
- **Esfuerzo** (*effort*): `output_config.effort`, de `low` a `max`, controla cuántos *tokens* gasta Claude. Por defecto es `medium` en Opus 5.6, Sonnet 5.6 y Haiku 5.5, y `high` en Fable 5.2. Es la misma perilla del selector del chat, capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html).
- **Salidas estructuradas** (*structured outputs*): la respuesta sale como un JSON que sigue un esquema que defines, estables desde enero de 2026. En Opus 5.6 y Sonnet 5.6 la API **ya no garantiza** que cumpla el esquema: en casos raros la respuesta termina con `stop_reason: "schema_enforcement_failed"` (en Amazon Bedrock llega, por ahora, un error 400), y el programa debe descartarla y manejar ese caso ([qué hacer](https://platform.claude.com/docs/en/build-with-claude/structured-outputs/troubleshooting)). Para el tablero de Adrián, un esquema con `motivo`, `resuelto` y `pendiente` evita tener que «leer» un párrafo.
- **Mensajes reanudables** (*Resumable Messages*, **beta** desde el 22 de diciembre de 2026): si una respuesta larga se corta porque llegó a `max_tokens` o al tiempo máximo del servidor, la API puede devolver una **ficha de reanudación** (*resumption token*). Tu programa la manda de vuelta y Claude sigue desde donde quedó, en vez de empezar otra vez. Es un separador de libro: marca la página para retomar la lectura. Se activa con la cabecera `resumption-2026-10-08`, los SDK pueden reanudar solos y cada pedido se cobra. Una respuesta corta puede no traer la ficha ([guía](https://platform.claude.com/docs/en/build-with-claude/resumption)).
- **Citas** (*citations*): Claude señala los pasajes exactos del documento en que se apoya.
- **Conteo de *tokens***: un servicio gratuito (`/v1/messages/count_tokens`) calcula cuántos *tokens* tendrá un pedido antes de enviarlo.

Hay dos cambios recientes que rompen programas viejos. Los parámetros de muestreo `temperature`, `top_p` y `top_k` devuelven error 400 con valores no predeterminados en Claude 4.7 y posteriores, y la versión de API `2026-10-21` los elimina. Y rellenar de antemano el principio de la respuesta del asistente (*prefill*) tampoco se admite en Fable 5 y posteriores ni en Opus 5.6 y Sonnet 5.6.

## Contexto largo: un millón de *tokens*, compactación, edición de contexto e hilos de mensajes

La **ventana de contexto** (*context window*) es lo máximo que Claude puede tener «a la vista» en un pedido: todo lo que envías más lo que responde. Los modelos de la familia 5 admiten hasta **un millón de *tokens*** al precio normal (más de mil páginas de texto por pedido) y una respuesta de hasta 128.000. Haiku 5.5 es la excepción en el precio: cuando el pedido supera los 100.000 *tokens*, cobra una tarifa más alta (más abajo).

Una conversación larga que se acerca al tope se maneja con tres recursos, todos en **beta** y para la API directa:

- **Compactación** (*compaction*): la API resume sola las partes viejas de la conversación, ya sea al llegar a un umbral o cuando tú lo pides.
- **Edición de contexto** (*context editing*): borra resultados de herramientas y bloques de pensamiento antiguos que ya no hacen falta.
- **Hilos de mensajes** (*message threads*): en agentes largos, envías solo los mensajes nuevos en vez de reenviar toda la historia en cada vuelta, y la primera respuesta llega antes.

Para los 40.000 contactos de Adrián nada de esto hace falta: cada pedido es independiente y cabe de sobra. Importan cuando un agente trabaja horas sobre el mismo hilo (capítulo [27](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html)).

## Costos: precio por millón de *tokens*, caché, lotes, Files API, modo rápido y residencia

Se paga por **millón de *tokens*** (MTok), con un precio para los de entrada y otro, más alto, para los de salida. Estos son los precios de los cuatro modelos vigentes, vigentes el 26-12-2026 según la [página de precios](https://platform.claude.com/docs/en/about-claude/pricing):

| Modelo | Entrada | Salida | Costo de los 40.000 contactos al mes |
|---|---|---|---|
| Haiku 5.5 | US$0,10 por millón (hasta 100.000 *tokens* por pedido) | US$0,50 por millón | US$20 |
| Sonnet 5.6 | US$2 por millón | US$10 por millón | US$400 |
| Opus 5.6 | US$4 por millón | US$20 por millón | US$800 |
| Fable 5.2 | US$8 por millón | US$40 por millón | US$1.600 |

La cuenta de Adrián: 40.000 pedidos × 2.500 *tokens* de entrada = 100 millones de *tokens* de entrada, y 40.000 × 500 = 20 millones de salida. Con Sonnet 5.6: 100 × US$2 + 20 × US$10 = US$200 + US$200 = **US$400 al mes**. La diferencia entre modelos es enorme: de US$20 a US$1.600 para el mismo trabajo. Elegir el modelo es la primera decisión de costo, y la regla del capítulo 3 sigue valiendo: el modelo más barato que cumple la tarea. Una nota de datos: para el prototipo, Adrián usa contactos sintéticos; llevar contactos reales de clientes a la API es una decisión de datos personales que trata el capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html).

Opus 5.6 y Sonnet 5.6 salieron el 21 de diciembre de 2026 al mismo precio que los 5.5, que siguen activos, y no se retirarán antes del 21 de diciembre de 2027. Un requisito aparte: Opus 5.6 exige que la organización guarde los datos 30 días, salvo que califique para retención cero de datos (*ZDR*, *Zero Data Retention*); si no se cumple, la API directa responde error 400 (capítulo 30).

Cuatro recursos más bajan la cuenta o la cambian:

- **Caché de prompts** (*prompt caching*): si cada pedido empieza con el mismo texto (las instrucciones, un manual, la lista de reglas), Claude puede guardar ese **prefijo** ya procesado y reusarlo. Escribir el prefijo en el caché cuesta un poco más que leerlo normal (1,25 veces el precio de entrada, para un caché de 5 minutos; 2 veces para uno de 1 hora), pero **leerlo** cuesta una fracción: 0,1 veces en la mayoría de los modelos, 0,05 veces en Opus 5.6, Sonnet 5.6 y los 5.5, y 0,025 veces en Fable 5.2. Se activa con un campo `cache_control` en el pedido, y con uno solo a nivel superior el sistema mueve el punto de caché solo. El prefijo debe tener un mínimo de 512 *tokens* en estos modelos; si es más corto, no se guarda y no avisa. Con un solo acierto de lectura, el caché de 5 minutos ya se paga.
- **La Batch API** (la API de lotes): envías hasta 100.000 pedidos juntos (o 256 MB) y a cambio recibes un **50 % de descuento** en entrada y salida. Se procesan de forma asíncrona: la mayoría de los lotes termina en menos de una hora, y siempre antes de 24. Los descuentos se acumulan con el caché. Para un resumen mensual que nadie espera en vivo, es la opción natural: con Sonnet 5.6, US$200 al mes.
- **La Files API**: subes un archivo una vez y lo refieres por su identificador (`file_id`) en los pedidos, en lugar de reenviarlo.
- **El modo rápido** (*fast mode*) hace lo contrario de ahorrar: hasta 2,5 veces más *tokens* por segundo, a precio premium (US$16 y US$80 por millón en Fable 5.2; US$8 y US$40 en Opus 5.5 y en Opus 5.6). En la API directa lo tienen Fable 5.2 y Opus 5.5; Opus 5.6, por ahora, solo en Google Cloud. No se combina con los lotes. Y la **residencia de datos** (`inference_geo: "us"`) obliga a que el procesamiento ocurra solo en Estados Unidos, con un recargo de 1,1 veces en todas las categorías.

*Diagrama: **El caché de prompts.** Dos pedidos seguidos, uno arriba del otro. En cada uno, una barra: a la izquierda, el prefijo fijo (las instrucciones, 2.000 *tokens*) y a la derecha la parte nueva (el contacto, 500 *tokens*). Primer pedido: el prefijo se escribe en el caché (cuesta 1,25 veces). Segundo pedido: el mismo prefijo se lee del caché (cuesta 0,1 veces, o menos según el modelo) y solo la parte nueva se cobra completa. A un lado, una cuenta: el caché solo ayuda si el prefijo se repite y está al principio.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-diagrama-4))

La Batch API cambia la forma de trabajar, no solo el precio: el programa deja de esperar con la conexión abierta.

*Diagrama: **La Batch API, de enviar a recoger.** El tiempo corre hacia abajo, entre tres participantes: el programa de Adrián, la Batch API y Claude. Primero se envía el lote y la API responde de inmediato con un identificador (pasos 1 y 2). Después Claude procesa cada pedido sin prisa (3 y 4), mientras el programa consulta cada tanto si ya terminó (5 y 6). Al final, el programa pide los resultados y recibe una respuesta por pedido, cada una con el `custom_id` que él mismo le puso, porque no llegan en el orden en que se enviaron (7 y 8). A la derecha, las cuatro fases.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-diagrama-5))

Con estos recursos, la calculadora muestra qué pasa con la cuenta de Adrián.

> **Laboratorio interactivo: Calculadora de costo de la API**
>
> Elige el modelo, el número de pedidos, los *tokens* de entrada y de salida por pedido, y activa el caché, los lotes, el modo rápido o la residencia en Estados Unidos. La calculadora muestra el costo, lo que cuesta cada pedido, una comparación de los cuatro modelos con tus mismos datos y si el total cabe en el tope mensual de cada nivel de uso. Los valores de partida son los de Adrián: 40.000 pedidos de 2.500 *tokens* de entrada y 500 de salida. Precios del 26-12-2026.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-lab-1

Fíjate en el orden de impacto: el modelo cambia el costo por un factor de 80, los lotes lo parten por la mitad y el caché ahorra una parte de la entrada, que en este caso pesa la mitad de la cuenta. Con Sonnet 5.6, un prefijo fijo de 2.000 *tokens* (el 80 % de la entrada) y un 95 % de aciertos del caché, la entrada baja de US$200 a US$57,60 y el total, de US$400 a US$257,60; con el lote, US$128,80.

### Práctica (en el navegador): Lee los precios y repite la cuenta de Adrián

No necesitas cuenta. Abre la [página de precios de la plataforma](https://platform.claude.com/docs/en/about-claude/pricing) y, en otra pestaña, la calculadora del laboratorio de este capítulo (el laboratorio de arriba trae los precios ya cargados: no tiene campos donde escribirlos).

1. En la tabla «Model pricing», anota la entrada y la salida por millón de *tokens* de Sonnet 5.6 y de Haiku 5.5, y la nota sobre los pedidos de más de 100.000 *tokens*.
2. Busca en la sección de lotes (*Batch processing*) el precio de Sonnet 5.6 por lotes y verifica que es la mitad.
3. En la calculadora, selecciona Sonnet 5.6 y luego Haiku 5.5 (con los valores de partida: 40.000 pedidos, 2.500 *tokens* de entrada y 500 de salida) y compara con lo que leíste: deben dar US$400 y US$20 al mes.
4. Sube los *tokens* de entrada a 150.000 por pedido con Haiku 5.5 y anota qué pasa con el costo.

**Qué observar:** que el costo sale de multiplicar *tokens* por precio, sin trucos, y que Haiku 5.5 cambia de tarifa cuando el pedido supera los 100.000 *tokens*. Observa también la fecha de la página: si el precio cambió desde el 26 de diciembre de 2026, manda la página.

## Límites de tasa, niveles de uso, límites de gasto, rechazos y respaldo, y la versión de la API

Una API compartida necesita reglas para que nadie sature a los demás. Hay dos tipos de límites, y se confunden con facilidad:

- **Los límites de tasa** (*rate limits*) frenan cuánto puedes pedir **por minuto**: pedidos por minuto (RPM), *tokens* de entrada por minuto (ITPM) y *tokens* de salida por minuto (OTPM), por clase de modelo. Si te pasas, recibes un error **429** con la cabecera `retry-after`, que dice cuántos segundos esperar. Se aplican con el algoritmo del «cubo de fichas» (*token bucket*): la capacidad se repone de a poco, sin reinicios fijos. Una subida brusca de uso también puede dar 429 (*ramp limits*). Hay una ventaja del caché: en el ITPM, los *tokens* leídos del caché **no cuentan**, así que el caché también sube tu capacidad.
- **Los límites de gasto** (*spend limits*) frenan cuánto puedes gastar **por mes**. Cada **nivel de uso** (*usage tier*) trae un tope: Start, US$500; Build, US$1.000; Scale, US$200.000; y Custom (a medida), sin tope. Las organizaciones nuevas pueden empezar en un nivel de evaluación con límites menores, y suben solas con el historial de uso. Puedes fijar un límite propio por debajo del tope, también por espacio de trabajo. Al llegar al tope del nivel, la API deja de responder hasta las 00:00 UTC (hora universal coordinada, la misma en todo el mundo) del primer día del mes siguiente, y reintentar no sirve.

El segundo límite pega en el ejemplo de Adrián: Fable 5.2 con los 40.000 contactos son US$1.600, más que el tope del nivel Build, y Opus 5.6 (US$800) no cabe en Start. Es la razón por la que la calculadora los compara. (Los topes reales de una organización los muestra su consola, y el nivel Custom se acuerda con el equipo de cuentas de Anthropic.)

Dos cosas más completan el cuadro. Los **rechazos** (*refusals*): los modelos Fable, Opus y Sonnet recientes tienen clasificadores de seguridad, y cuando uno salta la respuesta trae `stop_reason: "refusal"` y un campo `stop_details.category`; una respuesta rehusada sin texto no se cobra. Para esos casos hay **respaldo** (*fallback*): reintentar con otro modelo, ya sea desde tu código (una función de los SDK) o, en beta, desde el servidor. Y la **versión de la API** (`2026-10-21`) fija el comportamiento del formato: un cambio que rompe algo llega como una versión nueva, no de golpe.

*Diagrama: **¿Cómo bajo la cuenta de la API?** Un árbol de decisión de arriba abajo. Primera pregunta: ¿alguien espera la respuesta en vivo? Si no, usa la Batch API (la mitad del precio). Segunda: ¿los pedidos empiezan con el mismo texto de al menos 512 *tokens*? Si sí, activa el caché de prompts. Tercera: ¿un modelo más barato cumple la tarea con una muestra de prueba? Si sí, cámbiate (Haiku o Sonnet antes que Opus o Fable). Cuarta: ¿necesitas más velocidad que ahorro? Solo entonces, modo rápido. Al final, un recordatorio: antes de lanzar todo, calcula y fija un límite de gasto propio.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html#25-diagrama-6))

Hay una regla simple que Adrián copia: con una muestra de 200 contactos y los tres modelos más baratos, compara los resúmenes **antes** de elegir; la calidad se mide, no se supone. Y cuando el cálculo dice US$200, se fija un límite de gasto de US$300 en el espacio de trabajo, no el tope del nivel.

## Comparación: tiempo real o por lotes, con o sin caché, y modelo por modelo en costo

Para los mismos 40.000 contactos de 2.500 *tokens* de entrada y 500 de salida, esto cuesta cada combinación al mes, modelo por modelo:

| Forma de llamar | Cuándo conviene | Haiku 5.5 | Sonnet 5.6 | Opus 5.6 | Fable 5.2 |
|---|---|---|---|---|---|
| Tiempo real, sin caché | Una persona espera la respuesta | US$20 | US$400 | US$800 | US$1.600 |
| Por lotes (Batch API), sin caché | Nadie espera: resumen mensual | US$10 | US$200 | US$400 | US$800 |
| Tiempo real, con caché (prefijo de 2.000 *tokens*, 95 % de aciertos) | Muchas llamadas con las mismas instrucciones | US$13,26 | US$257,60 | US$515,20 | US$1.015,20 |
| Por lotes y con caché | Mensual y con instrucciones largas | US$6,63 | US$128,80 | US$257,60 | US$507,60 |

Lee la tabla por columnas y por filas. Por columnas, el modelo manda: Fable cuesta 80 veces más que Haiku. Por filas, el lote y el caché se combinan para bajar la cuenta hasta a un tercio. Y ninguna fila reemplaza a la prueba de calidad: un resumen barato que omite el motivo del contacto cuesta más de lo que ahorra.

## Documentación oficial

- [Visión general de las funciones de la plataforma](https://platform.claude.com/docs/en/build-with-claude/overview): qué funciones hay y en qué nubes está cada una.
- [Trabajar con mensajes](https://platform.claude.com/docs/en/build-with-claude/working-with-messages): el pedido, la respuesta y los turnos.
- [Razones de parada](https://platform.claude.com/docs/en/build-with-claude/handling-stop-reasons): qué significa cada `stop_reason` y qué hacer.
- [Caché de prompts](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) y [procesamiento por lotes](https://platform.claude.com/docs/en/build-with-claude/batch-processing).
- [Precios](https://platform.claude.com/docs/en/about-claude/pricing) y [límites de tasa](https://platform.claude.com/docs/en/api/rate-limits): lo que se paga y lo que se puede pedir por minuto y por mes.
- [Espacios de trabajo](https://platform.claude.com/docs/en/manage-claude/workspaces) y [claves de API](https://platform.claude.com/docs/en/manage-claude/api-keys): cómo se organiza la consola.
- [Ventanas de contexto](https://platform.claude.com/docs/en/build-with-claude/context-windows) y [rechazos y respaldo](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback).
- [Notas de versión de la API](https://platform.claude.com/docs/en/release-notes/overview): qué cambió y cuándo.

La idea clave: **En la API se paga por *token*: el caché y los lotes son la forma más simple de bajar el costo.**

### Pruébate

- **¿Cuánto cuesta resumir los 40.000 contactos con Sonnet 5.6, y cuánto por lotes?**
  Respuesta: US$400 al mes en tiempo real: 100 millones de tokens de entrada a US$2 por millón son US$200, y 20 millones de salida a US$10 por millón son otros US$200. Con la Batch API, que da 50 % de descuento, US$200.
- **¿Para qué sirve `stop_reason` y qué pasa si un programa lo ignora?**
  Respuesta: Dice por qué paró Claude: `end_turn` si terminó, `max_tokens` si llegó al tope y la respuesta quedó cortada, `tool_use` si quiere una herramienta, `refusal` si rehusó, `schema_enforcement_failed` si no pudo cumplir el esquema, entre otros. Ignorarlo puede hacer que el programa trate como completa una respuesta cortada.
- **¿Cuándo conviene el caché de prompts y cuándo no?**
  Respuesta: Cuando muchos pedidos empiezan con el mismo texto de al menos 512 tokens (en estos modelos): escribirlo cuesta 1,25 veces, pero leerlo cuesta una fracción. No ayuda si el texto cambia en cada pedido o si es más corto que el mínimo, porque entonces no se guarda y no avisa.
- **¿Cuál es la diferencia entre un límite de tasa y un límite de gasto?**
  Respuesta: El de tasa limita cuánto pides por minuto (pedidos y tokens) y da un error 429 con `retry-after`; el de gasto limita cuánto gastas por mes según el nivel de uso (Start, US$500; Build, US$1.000), y al llegar al tope la API se detiene hasta el primer día del mes siguiente.
- **¿Por qué una clave de API no se escribe en el código?**
  Respuesta: Porque quien lea el código, el repositorio o una captura puede usarla y se te cobra a ti. Se guarda en una variable de entorno o un gestor de secretos, se le pone vencimiento y se rota si se expone.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el formato JSON y qué reglas de escritura tiene (comillas, comas, llaves)?
   Pista: busca «JSON explicación sintaxis».
2. ¿Qué son los eventos enviados por el servidor (*server-sent events*, SSE), que usa el *streaming*?
   Pista: busca «server-sent events MDN».
3. ¿Qué es una variable de entorno y cómo se define en Windows, macOS y Linux?
   Pista: busca «variables de entorno qué son».
4. ¿Qué es la **latencia** y qué es el «tiempo hasta el primer *token*» (*TTFT*) de una respuesta en streaming?
   Pista: busca «time to first token latency LLM».
5. ¿Qué es el reintento con espera exponencial (*exponential backoff*) y por qué se recomienda tras un error 429?
   Pista: busca «exponential backoff with jitter».

### Para saber más

- [«IA generativa»: qué es un token y cómo funciona un modelo de lenguaje](https://aaramirez.github.io/ia-generativa/) · curso hermano
- [«Aplicaciones con IA»: cómo se construye un producto sobre un modelo](https://aaramirez.github.io/aplicaciones-con-ia/) · curso hermano
- [«IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [Capítulo 3: los modelos y la ventana de contexto en las apps](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html) · en este curso
- [Capítulo 30: qué pasa con los datos que envías a la API](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) · en este curso
