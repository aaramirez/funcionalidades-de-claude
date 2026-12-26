---
titulo: "Claude en tu nube, los SDKs y el protocolo MCP"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 28 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude en tu nube, los SDKs y el protocolo MCP

*Adrián Cuéllar, desarrollador de backend, ya sabe llamar a Claude por la API directa. Ahora le preguntan si se puede usar desde la nube donde la empresa ya paga y entra con su identidad corporativa, y qué se pierde al hacerlo. Este capítulo compara las seis ofertas (la API directa, dos formas de Amazon Bedrock, Claude Platform on AWS, dos de Google Cloud y Microsoft Foundry), presenta las bibliotecas oficiales y explica cómo se construye un servidor MCP. Harás un laboratorio que cruza tus necesidades con cada oferta y dos prácticas en la terminal que no cuestan nada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html.

**Adrián Cuéllar** es desarrollador de backend de la empresa de servicios ficticia, la que vende un servicio por suscripción a hogares y pequeños comercios. Después de usar Claude Code y la **API** (*Application Programming Interface*, la puerta por la que los programas usan Claude) directa (capítulos 20 a 27), le llega una pregunta de compras y de seguridad: «¿Podemos contratar Claude dentro de la nube donde ya tenemos factura, usuarios y permisos, en lugar de abrir otra cuenta con otro proveedor?». La respuesta corta es que sí, por varias puertas. La respuesta útil es una tabla de qué funcionalidades llegan por cada una, y de eso trata este capítulo. Es un capítulo para quien desarrolla: hay nombres de bibliotecas, un par de fragmentos de código y comandos de terminal, todos explicados.

**Actualizado al 21 de diciembre de 2026.** Una advertencia que vale para todo el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, y las nubes todavía más, porque cada una tiene su propio calendario. Manda la documentación vigente sobre este texto, y el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces.

## Comprar en la tienda de la marca o en el supermercado: por qué existen las nubes

Un mismo producto se compra en la tienda de la marca o en el supermercado donde ya tienes cuenta. En la tienda de la marca tienes todo el catálogo y las novedades primero. En el supermercado pagas con la tarjeta de siempre, usas los puntos que ya acumulas y no abres otra cuenta, pero a veces el estante no tiene todos los productos.

> **Imagínalo así.** La tienda de la marca y el supermercado. La **API directa** (*Claude API*, en `platform.claude.com`) es la tienda de la marca: Anthropic la opera, la factura y estrena primero cada función. Una **nube** (*cloud*) es el supermercado: Amazon Web Services (AWS), Google Cloud o Microsoft Azure ofrecen los mismos modelos Claude dentro de su plataforma, con su factura, sus permisos y su red. Lo que cambia es quién opera, quién cobra y qué funciones llegan.

Las razones para elegir una nube suelen ser tres: ya hay un contrato con esa nube y el gasto en Claude cuenta contra él; la gente y los programas ya se identifican con los permisos de esa nube (en lugar de manejar una clave de API más); o una regla de la empresa pide que los datos se queden dentro de ese proveedor. Ninguna razón es técnica del modelo: el modelo es el mismo. Por eso hay que mirar la **disponibilidad por funcionalidad**, que es lo que verás en la tabla de comparación.

Hoy, según la documentación oficial, hay seis puertas, agrupadas por quién opera el servicio:

*Diagrama: **Seis puertas a la misma familia de modelos.** A la izquierda, la API directa de Anthropic. En el centro, las puertas de AWS: Claude in Amazon Bedrock (`bedrock-mantle`, operada por AWS), Amazon Bedrock heredada (`bedrock-runtime`) y Claude Platform on AWS (operada por Anthropic dentro de AWS). A la derecha, Google Cloud con dos ofertas (una operada por Anthropic y otra por Google, antes Vertex AI) y Microsoft Foundry. Los recuadros de Anthropic están en un color y los de AWS, Google y Microsoft en otro.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html#28-diagrama-1))

Una regla de oro para todo el capítulo: **quien opera decide qué funciones hay**. Cuando la oferta la opera Anthropic (Claude Platform on AWS, Google Cloud «operada por Anthropic»), llega casi todo. Cuando la opera el dueño de la nube (Bedrock, Google «operada por Google»), el dueño de la nube decide qué trae y cuándo.

## Amazon Bedrock (la versión nueva y la heredada) y Claude Platform on AWS

AWS tiene tres formas de dar Claude, y los nombres se parecen tanto que conviene separarlas desde el principio.

- **Claude in Amazon Bedrock**, o `bedrock-mantle` por el nombre de su punto de acceso (*endpoint*). Es la versión nueva: la opera AWS en su infraestructura y, según la documentación, el personal de Anthropic no tiene acceso a esa infraestructura de inferencia. Usa la **Messages API** (la misma forma de pedido de la API directa) en la ruta `/anthropic/v1/messages`. Se abrió a todos los clientes el 16 de abril de 2026. Te identificas con permisos de AWS: un rol de servicio de Bedrock, un rol asumido con **IAM** (*Identity and Access Management*, gestión de identidades y accesos) o una clave de Bedrock como último recurso.
- **Amazon Bedrock heredada**, o `bedrock-runtime`. Es la forma antigua de pedir (las operaciones `InvokeModel` y `Converse`). Sigue disponible y tiene algo que la nueva no tiene: Claude Fable 5.2, Claude Mythos 5.2 y, al 21 de diciembre de 2026, Claude Opus 5.6 y Claude Sonnet 5.6 se sirven en Bedrock solo aquí, con identificadores como `global.anthropic.claude-opus-5-6`.
- **Claude Platform on AWS**, lanzada el 11 de mayo de 2026. Aquí **Anthropic opera la plataforma completa dentro de AWS**: te identificas con AWS o con una clave, y se factura por AWS Marketplace. Es la puerta de «quiero lo de la tienda de la marca, pero pagando por mi cuenta de AWS».

La diferencia entre la primera y la tercera es la pregunta que más se repite. La nueva de Bedrock es la que da más aislamiento (AWS opera, nadie de Anthropic entra), y a cambio pierde funciones. Claude Platform on AWS trae casi todo, porque la opera Anthropic, y a cambio la operación es de Anthropic, aunque la factura sea de AWS.

*Diagrama: **Tres formas de usar Claude en AWS.** Tres columnas: Claude in Amazon Bedrock (la opera AWS, ruta `/anthropic/v1/messages`, identidad de AWS, factura de AWS, le faltan archivos, herramientas del servidor, Skills, conector MCP y lotes), Amazon Bedrock heredada (`InvokeModel` y `Converse`, la única de Bedrock con Fable 5.2, Mythos 5.2, Opus 5.6 y Sonnet 5.6) y Claude Platform on AWS (la opera Anthropic, factura por AWS Marketplace, plataforma completa salvo el modo rápido, los túneles MCP y partes de la API de administración).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html#28-diagrama-2))

Las dos ofertas de Bedrock traen una ventaja de calendario que se nota en una empresa lenta para migrar: según las notas de retiro, algunos modelos que ya salieron de la API directa siguen en Bedrock heredada (por ejemplo, Claude Sonnet 4.5, retirado de la API directa el 30 de noviembre de 2026). Eso ayuda a una migración con calma, pero no es una razón para elegir la nube.

## Claude Models on Google Cloud: la oferta operada por Anthropic y la operada por Google

En Google Cloud también hay dos ofertas, y la confusión de nombres es parecida. Según la [página oficial de comparación](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview):

- **Claude Models on Google Cloud (Anthropic managed)**, la operada por Anthropic, lanzada el 22 de octubre de 2026. Es la API de Claude completa, servida en `claude.googleapis.com`, con los mismos endpoints y el mismo formato de pedido que la API directa. Te identificas con credenciales de Google Cloud y roles de IAM propios (`roles/claude.admin`, `roles/claude.user` y `roles/claude.viewer`). Se crea una organización nueva de Anthropic para tu proyecto y se factura por Google Cloud Marketplace. Los límites de uso los maneja Anthropic.
- **Claude Models on Google Cloud (Google managed)**, la operada por Google, que se llamaba **Vertex AI** y hoy aparece dentro de la «Agent Platform» de Google. Se pide con los puntos de acceso de predicción de Google (`:rawPredict` y `:streamRawPredict`), el modelo va en la dirección y no en el cuerpo del pedido, se factura como uso de Google Cloud y los límites los maneja Google. Se puede elegir un punto de acceso global, multirregión o regional; el regional cuesta 10 % más que el global.

Las dos usan credenciales de Google Cloud y se ven en la misma factura de Google. Para saber cuál estás usando en un programa existente, la documentación sugiere mirar el nombre del cliente en el código: si dice `AnthropicGoogleCloud`, es la operada por Anthropic; si dice `AnthropicVertex`, es la de Google.

*Diagrama: **El camino de un pedido según la puerta.** Cuatro filas, una por puerta (API directa, Bedrock, Google Cloud, Foundry), con cuatro cajas cada una: tu programa y su cliente de la biblioteca, cómo te identificas (clave de API, firma de AWS, credenciales de Google o Microsoft Entra ID), el punto de acceso al que llega el pedido y quién cobra (Anthropic, AWS, Google o Azure). Una marca destaca que en la API directa y en las ofertas operadas por Anthropic la identidad es de Anthropic o de la nube con una organización de Anthropic, y en las operadas por el dueño de la nube es la de la nube.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html#28-diagrama-3))

## Claude en Microsoft Foundry y qué funcionalidades no están en cada nube

**Microsoft Foundry** es la plataforma de Microsoft para usar modelos de varios proveedores; Claude llegó a ella el 18 de noviembre de 2025. Te identificas con una clave de API o con **Microsoft Entra ID** (el directorio de identidades de Microsoft) y se factura por Azure Marketplace. Admite la Messages API, el caché de *prompts*, el pensamiento, la lectura de PDF y de imágenes, con los modelos de la familia 5. Según la página oficial, no ofrece la API de administración ni la de cumplimiento, los lotes, los agentes gestionados, la herramienta asesora ni el respaldo del lado del servidor, y, cuando el alojamiento es el de Azure, tampoco la ejecución de código, las Skills, la API de archivos ni la llamada de herramientas desde código.

Esa idea, que cada nube deja fuera algo distinto, es lo central. La tabla siguiente la resume con lo que dice la documentación oficial. Una celda vacía de datos no significa «no»: significa que la página que leímos no lo dice, y hay que mirar la sección de disponibilidad de la funcionalidad en la documentación.

| Funcionalidad | API directa | Bedrock (nueva) | Platform on AWS | Google (Anthropic) | Google (Google) | Foundry |
|---|---|---|---|---|---|---|
| Messages API (mensajes de texto) | Sí | Sí | Sí | Sí | Sí | Sí |
| Caché de *prompts* y pensamiento | Sí | Sí | Sí | Sí | Sí | Sí |
| API de archivos | Sí | No | Sí | Sí | No | No (en Azure) |
| Lotes (Batch API) | Sí | No | Sí | Sí | No | No |
| Herramientas del servidor | Sí | No | Sí | Sí | Parcial (solo búsqueda web) | Parcial |
| Agent Skills | Sí | No | Sí | Sí | No | No (en Azure) |
| Conector MCP | Sí (beta) | No | Sí | Sí | No | Consultar |
| Managed Agents (beta) | Sí | Sí (beta) | Sí | Sí | No | No |
| Claude Fable 5.2 | Sí | No | Consultar | Sí | Sí | Consultar |
| Claude Opus 5.6 y Sonnet 5.6 | Sí | No (solo en la heredada) | Sí | Sí | Sí | Sí |

Dos avisos sobre los modelos 5.6 en las nubes. Opus 5.6 pide guardar los datos 30 días, salvo que la organización califique para retención cero: en Bedrock y en Google «operada por Google» hay que activarlo antes de usarlo, o la petición se rechaza (capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html)); y en Foundry, Opus 5.6 existe solo alojado en Anthropic.

El laboratorio de este capítulo parte de esta misma tabla. Escribe lo que tu proyecto necesita y mira qué puertas lo cubren.

> **Laboratorio interactivo: ¿Qué nube?**
>
> Elige dónde tiene su cuenta principal la empresa (AWS, Google Cloud, Microsoft Azure o ninguna en particular) y marca las funcionalidades que necesitas. La tabla cruza cada necesidad con las seis puertas: verde si la oferta la tiene, rojo si no, gris si hay que consultar la documentación. La lectura dice qué puertas cubren todo lo marcado, cuáles quedan descartadas y por qué, y si alguna necesita confirmación. Los datos son los de la documentación oficial del 21-12-2026.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html#28-lab-1

## Los SDKs oficiales, la CLI ant, Terraform y el inicio de sesión con Claude

Un **SDK** (*Software Development Kit*, kit de desarrollo de software) es una biblioteca que esconde los detalles del pedido: tú escribes «crea un mensaje» y la biblioteca arma el pedido, firma, reintenta y lee la respuesta. Anthropic publica una por lenguaje, todas con licencia **Apache 2.0** (una licencia de código abierto que permite usar y modificar el código, también en productos comerciales) desde las versiones mayores de octubre de 2026. Los paquetes se bajan de los catálogos públicos de cada lenguaje (**PyPI** para Python, **npm** para TypeScript, NuGet, RubyGems y otros). Estas son las versiones más nuevas leídas el 16 de diciembre de 2026 en la documentación oficial:

| Lenguaje | Paquete | Versión |
|---|---|---|
| Python | `anthropic` (PyPI) | 2.22.0 |
| TypeScript | `@anthropic-ai/sdk` (npm) | 1.22.0 |
| C# | `Anthropic` (NuGet) | 13.22.0 |
| Go | `github.com/anthropics/anthropic-sdk-go/v2` | 2.24.0 |
| Java | `com.anthropic:anthropic-java` | 3.24.0 |
| PHP | `anthropic-ai/sdk` | 1.22.0 |
| Ruby | `anthropic` (RubyGems) | 2.22.0 |
| Rust | crate `anthropic` (crates.io) | [beta pública](https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust) desde el 16-12-2026 |

Cada SDK trae el cliente para las nubes: en Python, `pip install "anthropic[bedrock]"` agrega lo necesario para Bedrock, y para TypeScript hay **un paquete por nube** (`@anthropic-ai/bedrock-sdk`, `@anthropic-ai/vertex-sdk`, `@anthropic-ai/foundry-sdk`, entre otros), de modo que, al cambiar de nube, se instala el paquete de la nube nueva. Esto es lo que hace razonable cambiar de puerta: si tu programa usa el cliente de la biblioteca, cambiar de nube suele ser cambiar el nombre del cliente y de la identidad, no reescribir el programa. Como un fragmento ejemplo, esta es la diferencia entre la API directa y Bedrock (nueva) en Python, adaptada de la [página oficial de Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock):

```
from anthropic import Anthropic, AnthropicBedrockMantle

directo = Anthropic()                                  # lee ANTHROPIC_API_KEY
en_aws = AnthropicBedrockMantle(aws_region="us-east-1")  # usa tus credenciales de AWS

# el pedido es igual; cambia el cliente y el identificador del modelo
# (en Bedrock nueva lleva «anthropic.»: anthropic.claude-opus-5-5; Opus 5.6 va en la heredada)
```

Alrededor de los SDKs hay más piezas oficiales:

- **La CLI `ant`** (*Command Line Interface*, interfaz de línea de comandos; versión 2.21.0), una herramienta para la API que puede aplicar recursos descritos en un archivo **YAML** (un formato de texto para escribir configuraciones). Se instala, por ejemplo, con `brew install anthropics/tap/ant`.
- **El proveedor de Terraform** `anthropics/anthropic` (beta) para describir espacios de trabajo y agentes como infraestructura.
- **La compatibilidad con el SDK de OpenAI**, que la documentación recomienda solo para pruebas, no para producción.
- **Iniciar sesión con Claude** (*Sign in with Claude*, beta): que las personas entren a tu aplicación con su cuenta de Claude y que, con la facturación enlazada, el uso lo pague su propia organización. Desde el 16 de diciembre de 2026 las aplicaciones se pueden crear sin pedir acceso.

### Práctica (en la terminal): Instala el SDK de Python y mira los clientes de cada nube, sin llamar a nada

No necesitas cuenta ni clave: vas a instalar la biblioteca oficial de Python en un entorno virtual aislado y a mirar qué clientes trae. Necesitas Python 3.10 o más nuevo (es lo que pide el paquete en PyPI) y Node.js, que trae `npm` para la segunda parte. **No se hace ninguna llamada a la API**, porque costaría dinero y pediría una cuenta.

```
# Windows (PowerShell)
python -m venv fcl-nubes
.\fcl-nubes\Scripts\python -m pip install anthropic
.\fcl-nubes\Scripts\python -c "import anthropic; print(anthropic.__version__)"
.\fcl-nubes\Scripts\python -c "import anthropic; print([n for n in dir(anthropic) if n.startswith('Anthropic')])"
npm view @anthropic-ai/sdk version
npm view @anthropic-ai/bedrock-sdk version
npm view @anthropic-ai/vertex-sdk version
npm view @anthropic-ai/foundry-sdk version

# macOS y Linux
python3 -m venv fcl-nubes
./fcl-nubes/bin/python -m pip install anthropic
./fcl-nubes/bin/python -c "import anthropic; print(anthropic.__version__)"
./fcl-nubes/bin/python -c "import anthropic; print([n for n in dir(anthropic) if n.startswith('Anthropic')])"
npm view @anthropic-ai/sdk version
npm view @anthropic-ai/bedrock-sdk version
npm view @anthropic-ai/vertex-sdk version
npm view @anthropic-ai/foundry-sdk version
```

1. Anota la versión de la biblioteca de Python y compárala con la de TypeScript y con la tabla de esta sección.
2. Mira la lista de clientes que empiezan por `Anthropic` y empareja cada uno con una puerta del mapa de este capítulo.
3. Compara con los paquetes de `npm`: en Python todos los clientes de nube vienen en el mismo paquete, y en TypeScript cada nube tiene su propio paquete (`bedrock-sdk` para Bedrock, `vertex-sdk` para la de Google operada por Google, `foundry-sdk` para Foundry). Anota cuál es el motivo práctico: quien cambia de nube en TypeScript instala el paquete de la nube nueva, no solo cambia una línea.
4. Al terminar, borra la carpeta `fcl-nubes` (con el explorador de archivos o con `Remove-Item -Recurse fcl-nubes` en PowerShell y `rm -rf fcl-nubes` en macOS y Linux).

**Qué observar:** que la misma biblioteca de Python trae un cliente por puerta (`Anthropic`, `AnthropicBedrock`, `AnthropicBedrockMantle`, `AnthropicAWS`, `AnthropicGoogleCloud`, `AnthropicVertex` y `AnthropicFoundry`), y que el de Google «operada por Anthropic» se llama distinto del de «operada por Google». Las versiones que ves son las de hoy, así que pueden ser más nuevas que las de la tabla.

Quién usa qué lo explica la sección de la API del capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html), y los agentes del capítulo [27](https://aaramirez.github.io/funcionalidades-de-claude/27-agentes-sdk-y-managed-agents.html). Aquí importa solo que existe una biblioteca por lenguaje y que cambiar de puerta rara vez obliga a cambiar de lenguaje.

## El protocolo MCP: servidores, clientes, la especificación y las MCP Apps

El **protocolo de contexto de modelos** (*Model Context Protocol*, MCP) es un estándar abierto que define cómo una aplicación de inteligencia artificial (IA) se conecta a herramientas y datos. Los conectores del capítulo [13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) y el conector de la API del capítulo [26](https://aaramirez.github.io/funcionalidades-de-claude/26-herramientas-mcp-y-skills-en-la-api.html) lo usan. Aquí se mira desde el lado de quien construye. Según su documentación oficial, tiene tres participantes:

- El **anfitrión** (*host*): la aplicación de IA, por ejemplo Claude Code o Claude Desktop.
- El **cliente** (*client*): una pieza dentro del anfitrión que mantiene una conexión con un servidor. El anfitrión crea un cliente por cada servidor.
- El **servidor** (*server*): el programa que ofrece contexto. Puede correr en tu computadora o en otro lugar.

El servidor ofrece tres clases de cosas (se llaman **primitivas**): **herramientas** (*tools*, funciones que la IA puede invocar, como consultar una base de datos), **recursos** (*resources*, datos de contexto, como el contenido de un archivo) e **indicaciones** (*prompts*, plantillas reutilizables). El cliente, por su parte, puede ofrecer la **elicitación** (*elicitation*): que el servidor le pida un dato o una confirmación a la persona. Hay dos formas de transporte: **stdio** (la entrada y la salida estándar de un programa local, sin red) y **HTTP con flujo** (*Streamable HTTP*; HTTP, *HyperText Transfer Protocol*, es el protocolo de las páginas web; sirve para servidores remotos, donde la especificación recomienda **OAuth** (un estándar para dar permisos sin compartir contraseñas) para obtener las credenciales).

*Diagrama: **Anfitrión, clientes y servidores.** A la izquierda, un anfitrión (una aplicación de IA) con tres clientes dentro. Cada cliente tiene una conexión propia hacia un servidor: un servidor local (por ejemplo, de archivos, con transporte stdio), otro local (una base de datos) y uno remoto (con HTTP con flujo y OAuth). Cada servidor muestra sus tres primitivas: herramientas, recursos e indicaciones.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html#28-diagrama-4))

La versión vigente de la especificación leída el 16 de diciembre de 2026 es la [`2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28), y su [lista de cambios](https://modelcontextprotocol.io/specification/2026-07-28/changelog) trae dos cosas que conviene saber para no seguir tutoriales viejos. Primero, el protocolo pasa a ser **sin estado** (*stateless*): desaparece el saludo inicial (`initialize`) y cada pedido lleva la versión del protocolo y las capacidades del cliente. Los servidores deben ofrecer además `server/discover`, un pedido con el que anuncian qué versiones y capacidades soportan, y que el cliente puede hacer antes de cualquier otro. Segundo, las funciones de cliente **roots** y **sampling**, y el **registro** (*logging*) del protocolo, quedan marcadas como **obsoletas** (*deprecated*): siguen funcionando mientras dura la transición, pero el código nuevo no debe adoptarlas. Como salidas, la lista sugiere pasar las carpetas por los parámetros de la herramienta o por la configuración del servidor, conectarse directamente a la API del proveedor del modelo en lugar de usar *sampling*, y escribir los registros en `stderr` (el canal por donde un programa sale con sus mensajes de error) o con **OpenTelemetry** (un estándar abierto para enviar registros y métricas).

Cada vez que una IA usa una herramienta MCP ocurre el mismo diálogo corto: el cliente pregunta qué herramientas hay (`tools/list`), el modelo elige una, y el cliente la ejecuta (`tools/call`) y devuelve el resultado al modelo.

*Diagrama: **Una herramienta MCP en tres pasos.** Cuatro participantes en columnas: la persona, el anfitrión con su modelo, el cliente MCP y el servidor MCP. Paso 1: el cliente pide `tools/list` y el servidor responde con la lista (por ejemplo, `weather_current`). Paso 2: el modelo decide usar una herramienta. Paso 3: el cliente envía `tools/call` con los argumentos y el servidor responde con el contenido. El anfitrión le pasa el resultado al modelo, que redacta la respuesta final para la persona.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/28-nubes-sdks-y-mcp.html#28-diagrama-5))

Las **MCP Apps** son una extensión del protocolo para que un servidor devuelva una aplicación interactiva que se muestra dentro del cliente (lo que el capítulo 13 llama conectores interactivos). La misma versión sacó las **tareas** (*Tasks*) del núcleo y las dejó como una extensión oficial para pedidos largos: el servidor devuelve un identificador y el cliente consulta después cómo va. Y hay SDKs oficiales de MCP en varios lenguajes: TypeScript, Python, C#, Go, Rust, Ruby y Swift están en el nivel 1; Java en el 2; PHP y Kotlin en el 3.

Para construir un servidor, la documentación oficial tiene una guía paso a paso («Build an MCP server»), y existe una herramienta pública de pruebas, el [**MCP Inspector**](https://modelcontextprotocol.io/docs/tools/inspector), que permite conectarse a un servidor y llamar a sus herramientas a mano.

### Práctica (en la terminal): Mira el SDK de MCP y la especificación, sin construir nada

Vas a instalar en un entorno virtual el SDK oficial de MCP para Python y a mirar su versión, y a comprobar en la red que la especificación vigente existe. No arranca ningún servidor y no se envía ningún dato tuyo.

```
# Windows (PowerShell)
python -m venv fcl-mcp
.\fcl-mcp\Scripts\python -m pip install mcp
.\fcl-mcp\Scripts\python -m pip show mcp
npm view @modelcontextprotocol/sdk version
curl.exe -s -o NUL -w "%{http_code}" -L https://modelcontextprotocol.io/specification/2026-07-28

# macOS y Linux
python3 -m venv fcl-mcp
./fcl-mcp/bin/python -m pip install mcp
./fcl-mcp/bin/python -m pip show mcp
npm view @modelcontextprotocol/sdk version
curl -s -o /dev/null -w "%{http_code}" -L https://modelcontextprotocol.io/specification/2026-07-28
```

1. Anota la versión del paquete `mcp` de Python y la del paquete de TypeScript.
2. Abre en el navegador la [lista de cambios de la especificación](https://modelcontextprotocol.io/specification/2026-07-28/changelog) y busca la sección «Deprecated»: ahí están roots, sampling y el registro.
3. Borra la carpeta `fcl-mcp` al terminar.

**Qué observar:** que el SDK de Python y el de TypeScript son dos implementaciones independientes de la misma especificación, con números de versión distintos del protocolo (que es `2026-07-28`). Observa también si la especificación que abres sigue siendo la misma fecha: el protocolo avanza por versiones con fecha.

## Comparación: la API directa frente a cada nube

Esta es la tabla para llevar a la reunión de compras y de seguridad. Resume lo que dice la documentación oficial, al 21 de diciembre de 2026, sobre quién opera, cómo se factura y qué se pierde.

| Puerta | Quién la opera | Cómo te identificas | Cómo se factura | Qué cambia o falta |
|---|---|---|---|---|
| **API directa** | Anthropic | Clave de API, federación de identidad de cargas de trabajo (*WIF*, *Workload Identity Federation*: un programa que corre en una nube se identifica con la identidad que ya tiene allí, sin guardar una clave de API) o inicio de sesión de la CLI `ant` | Anthropic, por consumo | Nada: es el catálogo completo y estrena primero |
| **Claude in Amazon Bedrock** (`bedrock-mantle`) | AWS | Credenciales y roles de IAM | AWS | Sin archivos, herramientas del servidor, Skills, conector MCP ni lotes; sin Fable 5.2, Opus 5.6 ni Sonnet 5.6; cuota por defecto de 2 millones de *tokens* de entrada por minuto |
| **Amazon Bedrock heredada** (`bedrock-runtime`) | AWS | IAM | AWS | Forma antigua de pedir; Fable 5.2, Mythos 5.2, Opus 5.6 y Sonnet 5.6 solo aquí |
| **Claude Platform on AWS** | Anthropic, dentro de AWS | AWS o clave de API | AWS Marketplace, en CCU (*Claude Consumption Unit*, US$0,01 cada una) | Sin modo rápido, túneles MCP ni partes de la API de administración |
| **Google Cloud (operada por Anthropic)** | Anthropic | Credenciales de Google Cloud | Google Cloud Marketplace, en CCU | API completa; se crea una organización de Anthropic |
| **Google Cloud (operada por Google)** | Google | Credenciales y roles de Google | Google Cloud | Otro formato de pedido; el regional cuesta 10 % más |
| **Microsoft Foundry** | Anthropic, alojado en Azure o en Anthropic | Clave o Microsoft Entra ID | Azure Marketplace, en CCU | Sin administración, cumplimiento, lotes ni agentes gestionados; alojado en Azure, tampoco archivos ni Skills |

Tres consejos de lectura. Uno: el precio por *token* de cada modelo lo publica Anthropic para su API directa; en Bedrock y en Google «operada por Google» mandan los precios y la facturación del proveedor, así que se confirman en su página. Dos: **los datos** los gobierna quien opera. En Bedrock nueva, la documentación remite a la protección de datos de Amazon Bedrock; en las ofertas operadas por Anthropic, a la política de retención de Anthropic (capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html)). Tres: ninguna nube cambia el modelo. Si una función de Claude Code o de la API no aparece en tu nube, no es un defecto tuyo: la página de cada función tiene una sección de disponibilidad que nombra las ofertas donde existe.

> **En la práctica.** Adrián le entrega a compras una hoja de dos columnas: «lo que necesitamos» y «lo que cubre cada puerta». Su necesidad principal es resumir contactos con Haiku y Sonnet por lotes, y eso decide casi todo: si lo que quiere es la **API de lotes** (que ahorra la mitad), la puerta nueva de Bedrock queda fuera y la elección va entre la API directa y las ofertas operadas por Anthropic. Antes de contratar, el equipo de seguridad abre la página de cada oferta, lee la sección de disponibilidad y firma lo que acepta perder. La decisión es de la empresa, no del curso.

## Documentación oficial: las páginas de cada nube, los SDKs y modelcontextprotocol.io

- [Visión general de las ofertas de Claude en la nube](https://platform.claude.com/docs/en/home): la sección «Use Claude on your cloud» enlaza a cada oferta.
- [Claude in Amazon Bedrock](https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock): identidad, modelos, regiones, cuotas y funciones no soportadas de `bedrock-mantle`.
- [Claude Platform on AWS](https://platform.claude.com/docs/en/build-with-claude/claude-platform-on-aws): la plataforma de Anthropic dentro de AWS.
- [Claude Models on Google Cloud](https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview): cómo se distinguen las dos ofertas de Google Cloud y cuál usas.
- [Claude in Microsoft Foundry](https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry): modelos, autenticación y funcionalidades que faltan.
- [SDKs, CLI y bibliotecas](https://platform.claude.com/docs/en/cli-sdks-libraries/overview): una página por lenguaje, la CLI `ant`, Terraform y la compatibilidad con OpenAI.
- [Qué es MCP](https://modelcontextprotocol.io/docs/getting-started/intro): la introducción oficial al protocolo.
- [Arquitectura de MCP](https://modelcontextprotocol.io/docs/learn/architecture): anfitrión, cliente, servidor, primitivas y transportes.
- [SDKs de MCP](https://modelcontextprotocol.io/docs/sdk): los lenguajes y sus niveles de soporte.

La idea clave: **La misma familia de modelos llega por varias nubes, pero no todas las funcionalidades llegan a todas.**

### Pruébate

- **¿Qué diferencia hay entre Claude in Amazon Bedrock y Claude Platform on AWS?**
  Respuesta: La primera la opera AWS (sin acceso del personal de Anthropic) y le faltan funciones como archivos, lotes, Skills y conector MCP. La segunda la opera Anthropic dentro de AWS, se factura por AWS Marketplace y trae la plataforma completa salvo el modo rápido, los túneles MCP y partes de la API de administración.
- **Un programa tiene el cliente `AnthropicVertex`. ¿Qué oferta usa?**
  Respuesta: La de Google Cloud «operada por Google» (antes Vertex AI). La operada por Anthropic usa el cliente `AnthropicGoogleCloud`.
- **Adrián necesita la API de lotes para ahorrar la mitad del costo. ¿Qué puertas descarta la tabla de este capítulo?**
  Respuesta: Claude in Amazon Bedrock (`bedrock-mantle`), la de Google operada por Google y Microsoft Foundry, que no tienen la Batch API.
- **¿Cuáles son los tres participantes de MCP y qué hace cada uno?**
  Respuesta: El anfitrión (la aplicación de IA), el cliente (la pieza que mantiene una conexión con un servidor; hay uno por servidor) y el servidor (el programa que ofrece herramientas, recursos e indicaciones).
- **¿Qué dos cosas de la especificación MCP `2026-07-28` conviene saber?**
  Respuesta: Que el protocolo es sin estado (cada pedido lleva la versión y las capacidades) y que las funciones roots, sampling y el registro del protocolo quedan obsoletas: siguen funcionando, pero el código nuevo no debe adoptarlas, según la lista de cambios.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. Si tu empresa exige que los datos no salgan de un país, ¿qué debes mirar en la página de cada oferta de este capítulo, y qué diferencia hay entre dónde se **procesa** un pedido y dónde se **guarda** un dato?
   Pista: busca la sección de regiones de la página de la oferta y «data residency vs data processing».
2. ¿Qué diferencia de seguridad hay entre un servidor MCP local (stdio) y uno remoto: qué puede leer cada uno de tu computadora?
   Pista: busca «MCP security best practices».
3. ¿Qué es la **firma de pedidos SigV4** de AWS y por qué un pedido firmado no necesita una clave que viaje en claro?
   Pista: busca «AWS Signature Version 4 explicación».
4. ¿Qué es **JSON-RPC** y por qué MCP lo usa?
   Pista: busca «JSON-RPC 2.0 especificación».
5. Si el protocolo MCP ya no guarda estado entre pedidos, ¿cómo sigue una conversación larga con un servidor?
   Pista: lee en la lista de cambios de la especificación la parte sobre «handles» emitidos por el servidor.

### Para saber más

- [MCP Inspector: herramienta pública para probar servidores MCP](https://github.com/modelcontextprotocol/inspector) · herramienta
- [Servidores de referencia de MCP](https://github.com/modelcontextprotocol/servers) · código de ejemplo
- [Guía para construir un servidor MCP (inglés)](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server) · tutorial
- [Cursos de Claude Academy sobre MCP, la API y las nubes (inglés)](https://academy.claude.com/courses) · cursos oficiales
- [Capítulo 25 del curso: la API y sus precios](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) · en este curso
- [«Plataforma agéntica empresarial»: una plataforma interna con modelos de varios proveedores](https://aaramirez.github.io/plataforma-agentica-empresarial/) · curso hermano
