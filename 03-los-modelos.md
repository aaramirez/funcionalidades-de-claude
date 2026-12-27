---
titulo: "Los modelos: Fable, Opus, Sonnet y Haiku"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 03 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Los modelos: Fable, Opus, Sonnet y Haiku

*Celia necesita responder un reclamo en dos minutos, Óscar quiere entender por qué dos tableros muestran cifras distintas y Adrián tiene que resumir 40.000 contactos al mes. Las tres tareas no piden el mismo cocinero. Este capítulo presenta la familia Claude 5 (Fable 5.2, Opus 5.6, Sonnet 5.6 y Haiku 5.5), los modelos anteriores y los retirados, el selector, el esfuerzo y el pensamiento, la ventana de contexto, el enrutador automático y el modo rápido. Harás dos laboratorios: elegir el modelo para diez tareas y ver cómo se llena la ventana de contexto.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html.

Es la semana del 14 de diciembre de 2026 en la empresa de servicios ficticia. **Celia Bastidas**, supervisora del centro de atención, tiene un cliente en línea y necesita una respuesta amable al reclamo R1, el cobro duplicado de noviembre (dos cargos de US$30). **Óscar Lizarazo**, analista de finanzas, quiere averiguar por qué un tablero muestra US$4,62 millones de ingreso mensual recurrente y otro, US$4,50. **Adrián Cuéllar**, desarrollador, tiene que resumir los 40.000 contactos del mes. Las tres tareas piden la misma herramienta, Claude, pero no el mismo modelo ni el mismo esfuerzo. Elegir bien ahorra tiempo, uso y dinero, y el capítulo [2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) mostró que ese gasto sale del límite de cada plan.

Los modelos y su ventana de contexto son tema de este capítulo. Cómo funciona por dentro un modelo de lenguaje (los **tokens**, que son los trozos de texto en que divide lo que lee y escribe; el entrenamiento; las alucinaciones) lo trata el curso [«IA generativa»](https://aaramirez.github.io/ia-generativa/) (la IA es la inteligencia artificial). Los precios de la **API** (*Application Programming Interface*, la puerta por la que los programas le hacen pedidos a Claude) se leen aquí en la tabla de comparación, y el capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) los desarrolla.

**Actualizado al 26 de diciembre de 2026.** Lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026, y los nombres de los modelos cambian rápido (los cuatro modelos vigentes se lanzaron entre octubre y diciembre de 2026). Si algo difiere, manda el [registro de cambios](https://claude.com/changelog) y la página oficial de cada modelo.

## Cuatro cocineros con distinta experiencia y distinta velocidad

En una cocina trabajan cuatro cocineros. Hay un **chef de alta cocina**, el más capaz y el más caro, al que se le encargan los platos que nadie más sabe hacer. Hay un **jefe de cocina**, que resuelve casi todo bien y es el que se llama por defecto. Hay un **cocinero de línea**, rápido y muy bueno en lo cotidiano. Y hay un **ayudante veloz**, que corta, ordena y sirve cientos de porciones por hora. Nadie contrata al chef de alta cocina para pelar papas, ni al ayudante para el plato de la boda.

> **Imagínalo así.** Los cuatro cocineros. **Fable 5.2** es el chef de alta cocina; **Opus 5.6**, el jefe de cocina; **Sonnet 5.6**, el cocinero de línea; **Haiku 5.5**, el ayudante veloz. Es una analogía de este curso, no una clasificación de Anthropic. Se elige por el plato (la tarea), no por el prestigio.

Esto es lo que dice la documentación oficial de los cuatro modelos vigentes al 26 de diciembre de 2026. Los cuatro leen texto e imágenes, escriben texto, tienen una **ventana de contexto** (*context window*, lo que caben leyendo a la vez) de un millón de tokens y pueden escribir hasta 128.000 tokens de una vez. Su conocimiento fiable llega hasta junio de 2026 en Fable 5.2 y Haiku 5.5, y hasta octubre de 2026 en Opus 5.6 y Sonnet 5.6:

- **Claude Fable 5.2**: el más capaz abierto a todos. Lanzado el 9 de noviembre de 2026. Piensa siempre: su pensamiento no se puede apagar (se explica más abajo; en la API se llama *adaptive thinking*, pensamiento adaptativo). Pide retención de datos de 30 días: no es compatible con la retención cero clásica (*ZDR*, *Zero Data Retention*, un acuerdo por contrato para que no se guarden los datos) (el capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) lo explica).
- **Claude Opus 5.6**: la recomendación general de la documentación para «la mayoría de las cargas», pensado para trabajos largos de programación y de oficina. [Lanzado el 21 de diciembre de 2026](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6). También pide retención de 30 días, salvo en las organizaciones que califican para usarlo con retención cero; para los planes Free, Pro, Max y Ultra [no cambia nada](https://claude.com/changelog/claude-opus-5-6-data-retention).
- **Claude Sonnet 5.6**: el equilibrio entre velocidad e inteligencia. Lanzado el 21 de diciembre de 2026.
- **Claude Haiku 5.5**: el más rápido. Lanzado el 7 de octubre de 2026.

Opus 5.5 y Sonnet 5.5 (lanzados el 22 y el 28 de septiembre de 2026) siguen activos y al mismo precio que sus sucesores. Algunos productos todavía los usan: según la ayuda oficial, [Research](https://support.claude.com/en/articles/11088861-use-research-on-claude) (la investigación profunda) corre sobre Opus 5.5.

*Diagrama: **Los cuatro cocineros.** Cuatro columnas de izquierda a derecha, de más capaz a más veloz: Fable 5.2 (el chef de alta cocina: lo más difícil), Opus 5.6 (el jefe de cocina: casi todo), Sonnet 5.6 (el cocinero de línea: lo cotidiano, rápido) y Haiku 5.5 (el ayudante veloz: volumen y rapidez). Debajo de cada una, el precio por millón de tokens de entrada y de salida: US$8 y US$40, US$4 y US$20, US$2 y US$10, y desde US$0,10 y US$0,50. Una flecha de izquierda a derecha dice «más capacidad» y otra, de derecha a izquierda, «más velocidad y menos costo».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html#03-diagrama-1))

Una pregunta frecuente es qué significan los números. «5.6» es el número de versión: cada modelo nuevo de la familia sube. Hay modelos con el mismo nombre y distinta versión (por ejemplo, Sonnet 5.5 y Sonnet 5.6), y la versión importa porque cambia el precio, lo que sabe y los planes donde está.

## Los modelos anteriores que siguen disponibles, los retirados, Mythos y cómo se anuncia un retiro

Los modelos viejos no desaparecen de un día para otro. La documentación de la plataforma (la de la API) mantiene una tabla de estado con tres situaciones:

- **Activos**. Siguen respondiendo, con una fecha mínima de retiro (*retirement*). Al 26 de diciembre de 2026 están, entre otros, Fable 5.1 y Fable 5, Opus 5.5, Opus 5, Opus 4.8, 4.7 y 4.6, Sonnet 5.5, Sonnet 5 y Sonnet 4.6, y Haiku 4.5.
- **Deprecados** (*deprecated*): ya se anunció que se van, pero todavía responden. Opus 4.5 se declaró deprecado el 23 de noviembre de 2026 y se retira el 22 de enero de 2027.
- **Retirados** (*retired*): ya no responden; las solicitudes devuelven un error 404. Sonnet 4.5 se retiró el 30 de noviembre de 2026, Opus 4.1 el 5 de agosto y Opus 4 y Sonnet 4 el 15 de junio.

Así se anuncia un retiro: primero aparece en la página de [deprecaciones de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations) con la fecha de deprecación y la fecha de retiro, y se avisa por el registro de cambios y a los clientes de la API. Quien usa un modelo por la API tiene que cambiar a otro **antes** de esa fecha. Una advertencia con prudencia: la tabla de estado de Haiku 4.5 marca «no antes del 15 de octubre de 2026», una fecha ya pasada, y a la fecha de verificación seguía activo; mira la página oficial antes de depender de él.

Hay además una familia de acceso restringido: **Claude Mythos** (la versión 5.2 está disponible para organizaciones verificadas, por ejemplo las del Programa de Verificación en Ciberseguridad). No está en los planes de las apps ni se contrata como los otros: es una excepción para casos específicos.

*Diagrama: **La vida de un modelo.** Una línea de tiempo con cuatro estados: lanzado, activo, deprecado (con una flecha «se anuncia en la página de deprecaciones y en el registro de cambios») y retirado (las solicitudes dan error 404). Debajo, ejemplos del 26 de diciembre de 2026: Sonnet 5.6 está activo; Opus 4.5 se declaró deprecado el 23 de noviembre y se retira el 22 de enero de 2027; Sonnet 4.5 se retiró el 30 de noviembre. Al lado, una caja aparte para Mythos: acceso limitado a organizaciones verificadas.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html#03-diagrama-2))

## El selector de modelos y el cambio automático de modelo en una conversación

En el chat, el **selector de modelos** es el nombre del modelo que aparece junto al botón de enviar. Se hace clic en él y se elige uno; con «More models» (más modelos) aparecen los demás. En el móvil se toca el nombre en la caja de mensaje (a veces hay que tocar primero la caja). La lista que se ve a finales de diciembre de 2026 incluye Fable 5.2, 5.1 y 5, Opus 5.6, 5.5, 5, 4.7 y 4.6, Sonnet 5.6, 5.5, 5 y 4.6, y Haiku 5.5, y cambia: los modelos más viejos van saliendo del selector. No memorices la lista; mira la tuya.

Tres precisiones de planes: Free tiene Sonnet y Haiku, sin Opus ni Fable; Fable no está en Free; y el modo voz no ofrece Fable (el capítulo [12](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html) lo cuenta).

Puede pasar algo que sorprende: **Claude cambia de modelo en medio de una conversación**. La ayuda oficial tiene artículos dedicados a explicar por qué Claude cambió de modelo, por ejemplo, en una conversación con modelos Fable. El curso no inventa la razón: lo publicado es el título y la existencia de esos artículos, y el detalle vigente se lee en la [ayuda oficial de modelos](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings), que enlaza a ellos. Lo que sí conviene hacer es mirar siempre qué modelo respondió, porque un cambio de modelo cambia la calidad y el consumo.

En una organización con Enterprise, el administrador puede apagar modelos o niveles de esfuerzo para ciertos roles y fijar el modelo y el esfuerzo por defecto de las conversaciones nuevas. Haiku siempre está disponible. Además, en Enterprise, Opus 5.6 y Sonnet 5.6 [vienen apagados](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6) hasta que un propietario los encienda en Organization settings > Models (la configuración de la organización, sección de modelos). El 5 de enero de 2027 el acceso y los valores por defecto se actualizan según la configuración de cada organización, salvo que un propietario lo rechace antes. En la empresa ficticia, Irene decidió qué modelos ven los grupos; el capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) muestra esa pantalla.

## El esfuerzo y el pensamiento que se ve en una sección desplegable

El **esfuerzo** (*effort*) es cuánta atención le pone Claude a la tarea. Es como pedirle al cocinero que lo haga «rápido» o «con toda calma». Se elige en el selector de modelos: se hace clic en el nombre del modelo y luego en «Effort». Los niveles, según la [ayuda oficial](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings):

- **Low** (bajo) y **Medium** (medio): tareas rutinarias, con menos uso.
- **High** (alto): el mejor equilibrio general entre calidad y velocidad.
- **Extra high** (*xhigh*, extra alto): tareas largas de programación y de agentes; está en Opus 4.7 y modelos más nuevos.
- **Max** (máximo): lo más a fondo, para el razonamiento más profundo.

Cada modelo tiene un nivel recomendado marcado «Default» (por defecto). En la API, por ejemplo, los [valores por defecto](https://platform.claude.com/docs/en/build-with-claude/effort) son: Fable 5.2 en «high», y Opus 5.6, Sonnet 5.6 y Haiku 5.5 en «medium». Sonnet 5.5 tenía «high»: quien pase de él a Sonnet 5.6 debe probar los niveles en sus propias tareas. Más esfuerzo significa más **uso**: es una de las cuatro perillas del capítulo 2.

El **pensamiento** (*thinking*) es el razonamiento previo a la respuesta, y según la ayuda oficial tiene dos casos. En los modelos nuevos de las apps (Fable 5.2 y 5.1, Opus 5.6, 5.5 y 5, Sonnet 5.6 y 5.5, y Haiku 5.5) el pensamiento **está siempre activo y no se puede apagar**: no aparece ningún interruptor y, para que Claude piense menos, se baja el esfuerzo. En la API a esto se le llama *pensamiento adaptativo* (*adaptive thinking*): el modelo decide cuánto razonar según el nivel de esfuerzo. Sonnet 5.6 cambia una cosa respecto de Sonnet 5.5: [tampoco en la API se puede saltar el pensamiento previo](https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on), y un programa que lo pida recibe un error. Además, Opus 5.6 y Sonnet 5.6 [estiman con más realismo](https://claude.com/changelog/better-time-estimates) cuánto tardará su propio trabajo en la API y en las plataformas en la nube. En los demás modelos sí hay un interruptor «Thinking» (o «Extended», en los modelos sin niveles de esfuerzo) en el menú del modelo, al pasar el cursor sobre «Effort». Cuando Claude piensa, aparece un indicador «Thinking» con un cronómetro; al terminar, sobre la respuesta hay una sección desplegable «Thinking» que muestra un **resumen** de su razonamiento. A veces el pensamiento se corta con un aviso de que el resto no está disponible, porque los sistemas de seguridad marcaron el contenido; reformular el pedido suele ayudar.

*Diagrama: **El selector, el esfuerzo y el pensamiento.** Un esquema simplificado (no es la interfaz real) de una caja de mensaje con tres controles: el nombre del modelo junto al botón de enviar, que abre una lista de modelos con «More models»; dentro de la lista, un submenú «Effort» con cinco niveles (Low, Medium, High, Extra high y Max) y uno de ellos marcado «Default»; y un interruptor «Thinking» que solo aparece en los modelos donde el pensamiento no está siempre activo. Debajo, una respuesta con una sección desplegable «Thinking» y su resumen. Una flecha indica que más esfuerzo es más uso.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html#03-diagrama-3))

## La ventana de contexto: hasta un millón de tokens y lo que pasa cuando se llena

Imagina un escritorio. Todo lo que Claude puede considerar a la vez, la conversación, los archivos adjuntos y sus propias respuestas, tiene que caber sobre ese escritorio. Su tamaño es la **ventana de contexto**. Se mide en **tokens** (los trozos de texto del principio del capítulo: una palabra común son uno o dos, y una palabra rara, varios). Según la ayuda oficial, en los planes de pago la ventana llega a **un millón de tokens** en los modelos más nuevos (y a 500.000 o 200.000 en otros). (Sonnet 5.6 y 5.5 se quedan en 500.000 si tu cuenta ya tiene el chat y Cowork, la función de tareas largas, unidos en una sola experiencia). Es muchísimo: sirve para varios documentos largos a la vez. Pero se llena, sobre todo con archivos grandes y conversaciones de muchas vueltas, y cada mensaje nuevo **vuelve a leer** todo lo anterior (por eso una conversación larga gasta más que muchas cortas).

Cuando se acerca al límite, la ayuda explica que los chats largos usan **gestión automática de contexto**; y para el límite de longitud la recomendación es abrir una conversación nueva o usar un **proyecto** (capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html)). La ayuda que revisamos no publica el algoritmo exacto, así que lo que muestra el segundo laboratorio, resumir lo más antiguo, es una ilustración del curso (la idea general, que en la API se llama **compactación**, *compaction*), no una descripción del comportamiento interno de Anthropic.

Un detalle de costo que sí es oficial: desde Opus 4.7 los modelos usan un tokenizador nuevo, que produce más o menos un 30 % más de tokens para el mismo texto. Por eso el mismo documento «pesa» más en un modelo nuevo que en uno viejo.

*Diagrama: **El escritorio de Claude.** Un rectángulo ancho, la ventana de contexto de un millón de tokens, dividido en bloques de izquierda a derecha: las instrucciones, tres archivos adjuntos y la conversación que crece. Una barra de ocupación muestra tres momentos: 30 % (hay espacio), 90 % (cerca del límite) y 100 % (lleno). A la derecha del 100 %, dos salidas: «gestión automática de contexto» (Claude resume o recorta lo más viejo) y «empieza una conversación nueva o usa un proyecto».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html#03-diagrama-4))

### Práctica (en el navegador): Compara los modelos y sus precios en la documentación

No necesitas cuenta. Abre la [visión general de modelos](https://platform.claude.com/docs/en/models/overview) y la [página de precios de la API](https://platform.claude.com/docs/en/about-claude/pricing).

1. Anota, para Fable 5.2, Opus 5.6, Sonnet 5.6 y Haiku 5.5, su precio de entrada y de salida por millón de tokens, su ventana de contexto y su fecha de lanzamiento.
2. Busca la tabla de modelos anteriores y anota uno que esté deprecado y uno ya retirado, con sus fechas.
3. Abre la página de ayuda [Cambiar el modelo, el esfuerzo y el pensamiento](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings) y anota los cinco niveles de esfuerzo y para qué sirve cada uno.
4. Si tienes cuenta de Claude, gratuita o de tu organización, abre el selector de modelos y anota cuáles ves y cuál dice «Default». Usa solo datos de ejemplo del curso.

**Qué observar:** cuántos modelos distintos hay y cómo la fecha de lanzamiento y el precio se relacionan con el tamaño. Observa también si tu selector muestra menos modelos que la tabla de la API: lo que ves depende de tu plan y de tu administrador.

## El enrutador automático de modelos (beta, Enterprise) y el modo rápido

Para que nadie tenga que elegir modelo en cada conversación, existe el **enrutador de modelos** (*model router*), llamado «Auto». Un clasificador elige, por cada **conversación nueva**, el modelo (Haiku, Sonnet u Opus, siempre la versión más reciente) y el esfuerzo. En Enterprise, los modelos lanzados en diciembre de 2026 entran en el enrutador el 5 de enero de 2027. Está en **beta** desde el 14 de diciembre de 2026, solo para **Enterprise**, lo activa el administrador y no está disponible en organizaciones con retención cero, con HIPAA (*Health Insurance Portability and Accountability Act*, la ley estadounidense de datos de salud) o con claves propias (*CMEK*, *Customer-Managed Encryption Keys*, claves de cifrado que controla el cliente). Es una explicación útil del curso (inferencia): el enrutador cambia al usuario la decisión que este capítulo enseña a tomar.

El **modo rápido** (*fast mode*) es otra cosa: el mismo modelo, pero hasta unas 2,5 veces más rápido en tokens por segundo, a un precio mayor. En la API de Anthropic cuesta US$16 y US$80 por millón de tokens con Fable 5.2 (el doble del precio normal) y US$8 y US$40 con Opus 5.5, y es estable para ambos. Con Opus 5.6, por ahora, [solo está en Claude sobre Google Cloud](https://platform.claude.com/docs/en/build-with-claude/fast-mode). En Claude Code se enciende con `/fast` y el administrador lo habilita en Team y Enterprise. Se usa cuando la rapidez vale más que el costo: una sesión en vivo, no un trabajo por lotes.

## Comparación: modelo por modelo en capacidad, velocidad, costo y planes donde está

| Modelo | Es bueno para | Velocidad | API por millón de tokens (entrada / salida) | Dónde está |
|---|---|---|---|---|
| **Fable 5.2** | Lo más difícil: análisis largos, código complejo | La más lenta de las cuatro | US$8 / US$40 | Pro (con créditos de uso), Max, Ultra, Team y Enterprise; no en Free |
| **Opus 5.6** | Casi todo; es el recomendado general | Media | US$4 / US$20 | Pro y superiores; no en Free; en Enterprise hay que encenderlo |
| **Sonnet 5.6** | Trabajo cotidiano rápido y bueno | Rápida | US$2 / US$10 | Todos los planes, incluido Free; en Enterprise hay que encenderlo |
| **Haiku 5.5** | Volumen, clasificar, resumir, respuestas cortas | La más rápida | Desde US$0,10 / US$0,50 | Todos los planes, incluido Free |

Dos notas. La velocidad es una clasificación cualitativa de este curso a partir de cómo describe la documentación a cada modelo, no una medida. Y el precio de Haiku 5.5 sube a US$0,50 y US$2,50 si el pedido supera los 100.000 tokens; los demás modelos de la familia 5 cobran lo mismo con el contexto completo.

> **En la práctica.** Un reparto razonable de la empresa ficticia, como ejemplo del curso (no como regla de Anthropic): **Celia** redacta respuestas a reclamos con Sonnet 5.6 y esfuerzo medio, y sube a Opus 5.6 solo para los casos delicados. **Óscar** usa Opus 5.6 para auditar el cierre y reserva Fable 5.2 con esfuerzo alto para la pregunta de por qué dos tableros difieren. **Adrián**, que resume los 40.000 contactos del mes (2.500 tokens de entrada y 500 de salida cada uno), compara los cuatro modelos por costo en el capítulo [25](https://aaramirez.github.io/funcionalidades-de-claude/25-la-api.html) y descubre que la diferencia entre Haiku y Fable es de ochenta veces. Como la empresa está en Enterprise, Irene tiene que encender antes Opus 5.6 y Sonnet 5.6.

> **Laboratorio interactivo: Elige el modelo**
>
> Elige una de diez tareas del trabajo de la empresa ficticia, y después un modelo y un esfuerzo. El laboratorio estima la calidad (si el modelo alcanza para esa tarea), el tiempo y el costo a tarifa de API del 26-12-2026, y te dice cuál es la combinación más barata que da una calidad buena. Las dificultades y las velocidades son estimaciones del curso, no mediciones: sirven para ver la idea de que más modelo y más esfuerzo no siempre es mejor.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html#03-lab-1

El segundo laboratorio muestra qué pasa con la ventana de contexto. Agrega documentos y mensajes y mira cuándo se llena y qué quedaría resumido en la ilustración del curso.

> **Laboratorio interactivo: La ventana de contexto se llena**
>
> Elige el tamaño de la ventana (1 millón, 500.000 o 200.000 tokens), marca los documentos que adjuntas y mueve el control de la cantidad de mensajes. La barra muestra cuánto se ocupa. Si se pasa del límite, la ilustración del curso marca qué parte de lo más antiguo quedaría resumida. Los tamaños de los documentos son supuestos del curso.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html#03-lab-2

## Documentación oficial: los artículos de modelos y esfuerzo, y la página de modelos de la plataforma

- [Cambiar el modelo, el esfuerzo y el pensamiento](https://support.claude.com/en/articles/8664678-change-the-model-effort-and-thinking-settings): el selector, los niveles de esfuerzo y la sección «Thinking».
- [Los modelos Fable en tu plan](https://support.claude.com/en/articles/15424964-claude-fable-models-on-your-plan): cuánto de Fable va incluido y cuándo va con créditos.
- [Tamaño de la ventana de contexto en los planes de pago](https://support.claude.com/en/articles/8606394-how-large-is-the-context-window-on-paid-claude-plans): cuántos tokens caben.
- [El enrutador de modelos en Claude unificado (beta)](https://support.claude.com/en/articles/18415222-model-router-in-unified-claude-beta): cómo funciona «Auto».
- [Claude Opus 5.6 y Claude Sonnet 5.6](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6): el anuncio de los modelos del 21 de diciembre.
- [Visión general de modelos](https://platform.claude.com/docs/en/models/overview): todos los modelos, sus precios, contextos y estados.
- [Deprecaciones de modelos](https://platform.claude.com/docs/en/about-claude/model-deprecations): fechas de deprecación y retiro.
- [Elegir un modelo](https://platform.claude.com/docs/en/about-claude/models/choosing-a-model): la guía oficial para decidir.
- [Esfuerzo](https://platform.claude.com/docs/en/build-with-claude/effort) y [modo rápido](https://platform.claude.com/docs/en/build-with-claude/fast-mode) en la API.

La idea clave: **Más modelo y más esfuerzo no siempre es mejor: se elige por la tarea.**

### Pruébate

- **Celia quiere una respuesta amable al reclamo R1. ¿Qué modelo y esfuerzo parecen adecuados y por qué?**
  Respuesta: Un modelo ligero como Sonnet 5.6 o Haiku 5.5, con esfuerzo bajo o medio: la tarea es corta y cotidiana. Un modelo grande con esfuerzo máximo gasta uso de más sin mejorar la respuesta.
- **¿Qué diferencia hay entre un modelo «deprecado» y uno «retirado»?**
  Respuesta: Deprecado: ya se anunció que se va, pero todavía responde. Retirado: ya no responde; las solicitudes devuelven un error 404.
- **¿Qué es la ventana de contexto y por qué una conversación larga gasta más que varias cortas?**
  Respuesta: Es lo que Claude puede considerar a la vez, medido en tokens. Cada mensaje nuevo vuelve a leer todo lo anterior, así que una conversación larga consume más.
- **¿Qué hace el enrutador «Auto» y quién lo puede usar?**
  Respuesta: Elige el modelo y el esfuerzo de cada conversación nueva. Está en beta desde el 14-dic-2026, solo para Enterprise, y lo activa el administrador.
- **¿Qué cambia el modo rápido y qué no?**
  Respuesta: Hace al mismo modelo hasta unas 2,5 veces más rápido, a un precio mayor. No cambia lo que sabe ni la calidad: cambia la velocidad y el costo.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Cómo decide un tokenizador dónde cortar un texto (*byte pair encoding*) y qué efecto tiene eso en el número de tokens de un texto en español frente a uno en inglés?
   Pista: busca «byte pair encoding explicación» y prueba un contador de tokens en línea con un párrafo tuyo.
2. ¿Qué es la **fecha de corte de conocimiento** (*knowledge cutoff*) de un modelo y qué pasa con lo que ocurrió después?
   Pista: busca «knowledge cutoff modelo de lenguaje».
3. ¿Qué es la **latencia** y qué es el **tiempo hasta el primer token**?
   Pista: busca «time to first token latency LLM».
4. ¿Qué es la **cadena de pensamiento** (*chain of thought*) y por qué razonar paso a paso mejora algunas respuestas pero no todas?
   Pista: busca «chain of thought prompting explicación».

### Para saber más

- [Modelos de Anthropic: página de producto (inglés)](https://claude.com/product/overview) · referencia
- [Claude Academy: cursos oficiales gratuitos (inglés)](https://academy.claude.com/) · cursos
- [Contexto de la ventana de contexto en la API (inglés)](https://platform.claude.com/docs/en/build-with-claude/context-windows) · referencia
- [«IA generativa»: cómo funciona un modelo de lenguaje](https://aaramirez.github.io/ia-generativa/) · curso hermano
