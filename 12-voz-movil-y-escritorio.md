---
titulo: "Las apps de Claude: voz, móvil y escritorio"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 12 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Las apps de Claude: voz, móvil y escritorio

*Germán Toledo, jefe de técnicos en la calle, pasa el día entre la camioneta, los postes, las casas de los clientes y la oficina, casi siempre con las manos ocupadas. Este capítulo recorre las superficies de Claude que no son un navegador sentado frente a un escritorio: el modo voz, el dictado, la entrada rápida y la escritura rápida, los atajos y los widgets del celular, el Apple Watch, los enlaces que abren Claude con un pedido listo y la app de escritorio. Cada una dice qué plan la tiene y si es estable o beta. Harás un laboratorio: un día de Germán, momento por momento.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html.

**Germán Toledo**, jefe de técnicos de la empresa de servicios ficticia (120 técnicos en la calle, unas 9.000 visitas al mes, datos todos sintéticos), no trabaja sentado. Su día es una camioneta, un poste, una casa y, al final, una oficina. **Las apps de Claude** (*Claude apps*) son la web, la app de escritorio y las del móvil, y este capítulo mira sobre todo lo que hacen más allá del chat escrito. Las manos casi siempre están ocupadas, y lo que necesita de Claude es corto: dejar anotado el parte de una visita, preguntar un procedimiento, mirar qué viene en la agenda. Para eso importa menos qué hace Claude que **por dónde se le habla**.

**Actualizado al 26 de diciembre de 2026.** Una advertencia que vale para todo el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, así que manda la documentación vigente y el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Los nombres de botones y menús van en inglés, como aparecen en la interfaz, con su traducción la primera vez. Los planes del ejemplo son los de Germán, **Enterprise**, y varias funciones de este capítulo no están en ese plan: es una de las lecciones. Germán, además, está en el piloto de Duet que tiene la empresa (un agente proactivo de trabajo, del [capítulo 19](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html)); aquí no se trata.

## Hablarle a Claude mientras manejas o caminas: el modo voz, sus voces, sus conectores y sus idiomas

Imagina que, en lugar de escribirle una carta a un colega, lo llamas por teléfono. Eso es el **modo voz** (*voice mode*): una conversación hablada en la que Claude también te habla y puede usar tus herramientas conectadas.

> **Imagínalo así.** Es la diferencia entre mandar una carta y hacer una llamada. La carta se piensa y se corrige; la llamada es inmediata y deja las manos libres. Pero en una llamada no ves el texto, y por eso la voz sirve para lo corto y lo oral, no para revisar un contrato.

**Cómo se empieza.** En la web y en la app de escritorio, tocas el símbolo de ondas de sonido, abajo a la derecha de la ventana del chat. En el móvil, el ícono de modo voz que está junto al micrófono, en el campo de texto. Según la ayuda de Anthropic:

- **Manos libres** (*hands-free*) es el modo por defecto: Claude escucha de forma continua y responde en las pausas naturales. En lugares ruidosos conviene cambiar a **pulsar para hablar** (*push-to-talk*), donde mantienes un botón mientras hablas.
- **Voces.** Eliges una al empezar. Para cambiarla en la web o el escritorio, «Settings > Capabilities» (ajustes > capacidades) y «Voice settings» (o «Settings > General» si «Voice» no está ahí). En el móvil, el ícono de engranaje durante la conversación cambia la voz y la velocidad.
- **Conectores.** El modo voz puede usar herramientas conectadas como Gmail, Google Calendar, Google Docs y Slack. El plan Free admite una herramienta conectada y los planes de pago, más. Esa lista es la de la ayuda: **Outlook no figura en ella**, y Germán trabaja con Microsoft 365 y Slack, así que en voz cuenta con Slack. Los conectores son del [capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html).
- **Idiomas.** Desde el 17 de diciembre de 2026 son más, 50 en la lista de la ayuda, y los distintos del inglés están en beta en todos los planes. Se elige en «Settings > Capabilities > Voice > Spoken language» (idioma hablado) o «Settings > General > Voice > Language». El idioma de la interfaz de la app no lo cambia.
- **Planes.** Todos: Free, Pro, Max, Ultra, Team y Enterprise, en móvil, escritorio y web. Las conversaciones de voz **cuentan contra tus límites de uso** como cualquier otra (el [capítulo 2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) los explica).
- **Qué queda guardado.** La conversación queda como **texto** en tu historial; el audio no se guarda por defecto. En Free, Pro, Max y Ultra puedes optar por compartir grabaciones con Anthropic para mejorar la voz y el dictado. El [capítulo 6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) trata el historial.
- **Modelos.** Usa los mismos que el chat de texto: empieza con el último que usaste y pasa a la última generación de ese modelo. **Claude Fable** (el modelo más capaz de la familia; [capítulo 3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html)) **no está disponible en el modo voz.**

**Traducción en vivo** (*live translation*, beta, desde el 17 de diciembre). Dos personas que hablan idiomas distintos comparten un teléfono: pides «Ayúdame a hablar con alguien que habla francés», revisas los dos idiomas en la tarjeta, tocas «Start» y Claude muestra y dice en voz alta cada traducción. Usa los mismos idiomas que el modo voz, pide un iPhone o un Android y está en **Pro, Max y Ultra**, así que Germán, con Enterprise, no la tiene. Avisa a la otra persona de que traduce una IA y de que la conversación queda guardada como texto (el audio se borra), y no dependas de ella en temas médicos, legales o de emergencia, porque Claude puede equivocarse.

Un recordatorio de sentido común: «mientras manejas» significa sin tocar el teléfono, y la atención al volante y las normas de tu país mandan sobre cualquier funcionalidad.

*Diagrama: **El modo voz por dentro.** Al centro, la conversación hablada. A la izquierda, lo que entra: tu voz, en uno de dos modos (manos libres, que es el predeterminado, o pulsar para hablar, para lugares ruidosos). A la derecha, lo que sale: la voz de Claude (con la voz y la velocidad que elegiste) y, abajo, la conversación guardada como texto en el historial; el audio no se guarda por defecto. Arriba, los conectores que puede usar (Gmail, Google Calendar, Google Docs y Slack, según la ayuda). Abajo, tres avisos: cuenta contra tu límite de uso, los idiomas distintos del inglés están en beta y Fable no está disponible.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html#12-diagrama-1))

### Práctica (en el navegador): Prueba el modo voz con una nota de visita ficticia

Necesitas una cuenta de Claude (el plan gratuito basta) y un micrófono, en el celular o en la web. Usa solo datos inventados.

1. Abre una conversación nueva y activa el modo voz.
2. Di: «Voy a dictarte la nota de una visita de ejemplo: llegué a las nueve y cuarto, el cliente no estaba y dejé un aviso. Ordénala en tres líneas para un parte».
3. Prueba el modo manos libres y, después, el de pulsar para hablar.
4. Al terminar, abre la conversación en el historial.

**Qué observar:** cuánto tarda en responder; qué pasa con un ruido de fondo en manos libres y en pulsar para hablar; qué quedó guardado en el historial (texto, no audio); y en «Settings > Usage» (ajustes > uso) cuánto contó la conversación. Si no tienes micrófono, lee la ayuda [Use voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode) y responde: ¿qué modelo usa y cuál no puede usar?

## Dictado en el móvil, entrada rápida en Mac y escritura rápida en cualquier aplicación

Tres funciones se parecen y no son lo mismo.

**Dictado en el móvil** (*dictation*). Abres un chat nuevo, tocas el micrófono a la derecha del campo de texto y hablas; la flecha envía y la «X» cancela. La ayuda lista 60 idiomas, entre ellos el español, y los que no son inglés están en beta. **No es modo voz**: el dictado convierte tu voz en texto y Claude responde con texto, mientras que el modo voz es una conversación hablada en la que Claude contesta con voz y puede usar tus herramientas. Está en todos los planes; por defecto, la grabación se borra al convertirse en texto y el pedido queda como texto en el historial.

**Entrada rápida en Mac** (*Quick entry*). Con la app de escritorio en macOS, **tocar dos veces la tecla Option** abre un cuadro de texto para un chat nuevo desde cualquier programa (también se puede usar Option + Espacio u otra combinación). Aparece «Drag to take a screenshot» (arrastra para capturar la pantalla): seleccionas un área, o haces clic en una ventana, y se adjunta a tu mensaje. Hay también un atajo de dictado con la tecla de mayúsculas fijas (Caps Lock), apagado por defecto, que requiere macOS 14 o posterior. Pide macOS 12 o posterior, funciona en todos los planes y solo en macOS; en «Settings > Desktop app» (ajustes > app de escritorio) se configura.

**Escritura rápida** (*Quick write*, beta; en los ajustes se llama «Dictate anywhere», dictar en cualquier parte). Mantienes una tecla, hablas y el texto aparece **en el cursor de casi cualquier aplicación**. Desde el 17 de diciembre de 2026 se despliega en macOS, Windows y Linux con X11 (no Wayland), y pide la app de escritorio 19.28495.0 o posterior y, en Mac, macOS 14 o posterior. Se enciende en «Settings > Desktop app» con «Dictate anywhere» bajo «Quick write», y en macOS pide permisos de Accesibilidad y Micrófono. Para dictar mantienes Right Command (macOS) o Right Ctrl (Windows y Linux), y con otras dos combinaciones le pides a Claude, hablando o escribiendo, que redacte, edite o responda. Con «Clean up dictation» (limpiar el dictado) Claude ordena lo que dijiste; si lo apagas, quedan tus palabras exactas. Las teclas se pueden cambiar, `Esc` cancela y el dictado se corta solo a los dos minutos. En una computadora con política de dispositivo de Claude queda apagada hasta que un administrador la encienda.

**La trampa del plan**: la escritura rápida es de **Free, Pro, Max y Ultra**, es decir, **no está en Team ni en Enterprise**. Germán, con Enterprise, no la tiene. Tampoco escribe en terminales, gestores de contraseñas ni campos seguros, y los pedidos no aparecen en el historial pero cuentan contra los límites de uso. Y, como todo texto de Claude, puede traer errores: se revisa antes de enviarlo.

## Atajos, Siri, widgets de iOS y Android, y los widgets que Claude te fabrica (beta)

Un **widget** es una pequeña ventana en la pantalla de inicio del teléfono que muestra algo o abre una función con un toque. Claude tiene los suyos.

**En iOS** (iOS 18 o posterior), según la ayuda:

- **«Ask Claude»** (preguntarle a Claude) es una acción que manda una pregunta o tarea a Claude sin abrir la app, desde **Siri**, la búsqueda **Spotlight**, el menú de compartir o cualquier app que acepte intenciones de iOS. Usa el modelo predeterminado de la app.
- **Atajos** (*Shortcuts*): encadenas «Ask Claude» con otras apps y acciones, por ejemplo un atajo «Resumir con Claude» en el menú de compartir.
- **El widget de Claude**, en la pantalla de inicio o en la vista Hoy, con botones para un chat nuevo, para abrir la app en modo dictado y para tomar una foto y compartirla con Claude.
- **El control «Analyze Photo with Claude»** (analizar foto con Claude), desde el Centro de control o la pantalla de bloqueo, sin desbloquear el teléfono.
- Estas interacciones cuentan contra tu límite de uso.

**En Android** (Android 8.0 o posterior), el widget estándar de Claude tiene tres botones: un chat nuevo, la cámara para compartir una foto y el dictado por voz. Cuenta también contra el límite.

**Widgets que Claude te fabrica** (*custom widgets*, beta). Le pides a Claude un widget («hazme un contador de agua») o eliges una plantilla en «Settings > Widgets» (ajustes > widgets), y queda en la pantalla de inicio. Es **beta y solo para Pro, Max y Ultra**, en iPhone o iPad con iOS o iPadOS 26.4 o posterior y en Android 12 o posterior; Claude los hace mejor con el Opus o el Sonnet más nuevos. Cada widget puede consultar a Claude **30 veces al día por dispositivo**; después muestra «Daily limit reached» (límite diario alcanzado). Los datos que escribes **se quedan en ese dispositivo**: no se sincronizan, no aparecen en copias de seguridad y se pierden si cierras sesión, borras la app, cambias de teléfono o borras el widget. No se pueden compartir, no se pueden hacer desde un chat incógnito, y los que usan aplicaciones conectadas, tu ubicación o sitios web esperan a que toques «Allow» (permitir). Algunas aplicaciones de finanzas y salud no son compatibles. Si uno falla, «Fix with Claude».

Para Germán, que no tiene los widgets personalizados por ser Enterprise, el widget estándar y «Ask Claude» sí están, porque son de todos los planes.

*Diagrama: **Las puertas del teléfono hacia Claude.** Un mapa con el teléfono al centro y cinco puertas alrededor. En iOS: Siri o Spotlight o el menú de compartir (la acción «Ask Claude»), un atajo de Shortcuts encadenado a otras apps, el widget de Claude (chat nuevo, dictado, foto) y el control «Analyze Photo with Claude» en la pantalla de bloqueo. En Android: el widget estándar con tres botones. Aparte, con borde distinto y etiqueta «beta, Pro, Max y Ultra»: los widgets que Claude te fabrica, con tres avisos: 30 consultas al día por dispositivo, los datos se quedan en el dispositivo y no se comparten. Todas cuentan contra el límite de uso.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html#12-diagrama-2))

## Claude en el Apple Watch y los enlaces que abren Claude con un pedido listo

**Claude en el Apple Watch.** Pide un reloj con watchOS 26 o posterior y un iPhone emparejado con la última versión de Claude para iOS; el reloj inicia sesión a través del iPhone, que debe estar cerca más o menos cada 14 días. Desde el reloj tocas «New session» (sesión nueva) o eliges un chat reciente y empiezas a hablar; la pantalla muestra si Claude escucha, piensa o habla. Durante la conversación silencias, subes el volumen, terminas o cambias la voz, el idioma, la velocidad o el modelo. **Funciona sin el iPhone cerca** si el reloj tiene Wi-Fi o datos móviles.

Claude puede **leer** ubicación, calendario y recordatorios del reloj, según lo que elijas en «Settings > Connectors» (siempre, preguntar o nunca), pero **no puede crear ni cambiar eventos ni recordatorios** desde el reloj. Cuando necesita permiso para una acción (por ejemplo, enviar un mensaje), aparece una tarjeta: «Show details» (ver detalles) y eliges «Allow once» (permitir una vez), «Always allow» (permitir siempre) o «Decline» (rechazar). Para ubicación, calendario y recordatorios solo hay «Allow once» y «Decline». En los chats en modo Auto (un modo en que Claude aprueba solo las acciones que juzga seguras; el [capítulo 21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) lo explica para Claude Code), algunas acciones pueden correr sin aprobación.

Planes: Free, Pro, Max, Ultra, Team y Enterprise, con excepciones: no está en organizaciones con HIPAA (*Health Insurance Portability and Accountability Act*, la ley estadounidense de privacidad de datos de salud), claves de cifrado propias (CMEK, *customer-managed encryption keys*), FERPA (*Family Educational Rights and Privacy Act*, la ley estadounidense de privacidad de datos educativos), el chat apagado o el móvil bloqueado, y la ubicación no está en Team ni en Enterprise. **En Enterprise viene apagado hasta que un propietario lo active.** En la empresa del ejemplo, Irene no lo activó: en el laboratorio, es una casilla que puedes cambiar.

*Diagrama: **La tarjeta de aprobación en el reloj.** Tres participantes con su línea de vida: Germán, Claude en el reloj y la herramienta (por ejemplo, enviar un mensaje); el tiempo corre hacia abajo. ① Germán pide algo que exige una acción. ② Claude muestra una tarjeta con «Show details». ③ Germán elige «Allow once», «Always allow» o «Decline»; una nota recuerda que para ubicación, calendario y recordatorios solo hay «Allow once» y «Decline». ④ Si permitió, Claude ejecuta la acción en la herramienta. ⑤ Claude dice qué hizo, o que no lo hizo si Germán rechazó. A la derecha, las fases: pedir, aprobar y actuar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html#12-diagrama-3))

**Enlaces que abren Claude con un pedido listo** (*deep links*). Un enlace que empieza con `claude://` abre la app. Según la ayuda, `claude://claude.ai/new` abre un chat nuevo, y con el parámetro `q` el texto del pedido queda **escrito en la caja para que lo revises antes de enviar**; los valores deben estar codificados para URL, y el pedido se corta a unos 14.000 caracteres. También hay enlaces a un chat o proyecto, a una sesión de **Claude Code** (el asistente de programación de Anthropic; [capítulo 20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html); `claude://code/new`) y a una de **Cowork** (el modo de tareas con carpetas; [capítulo 17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html); `claude://cowork/new`, que acepta `folder` y `file`). En iOS y Android, `claude://code` abre la pestaña de Code, y funcionan los enlaces universales bajo `https://claude.ai/code` (abren el navegador si la app no está instalada); requieren acceso a Claude Code. Un detalle de seguridad: **las carpetas que llegan por un enlace se consideran no confiables**, y la app de escritorio siempre muestra un cuadro de confirmación antes de usarlas, aunque antes hayas confiado en esa carpeta.

Un uso práctico: la jefatura de técnicos puede dejar en su portal interno un enlace «Resumir la visita» que abre Claude con el pedido ya escrito, y cada técnico solo pega la nota y envía. Un enlace con el pedido listo es cómodo, pero no confíes en uno de origen desconocido: lee el texto antes de enviar.

## La app de escritorio: instalación, canales de actualización estable y reciente, extensiones y lo que no tiene la web

La app de escritorio de Claude está para **macOS 13 (Ventura) o superior, Windows 10 o superior y Linux (beta)** con Ubuntu 22.04 o Debian 12, en procesadores x64 o arm64. En Mac y Windows se descarga de la página de descargas, se abre el archivo, se inicia Claude y se entra con la cuenta.

**Linux (beta).** Se recomienda el repositorio apt de Anthropic para recibir actualizaciones con las del sistema, porque «la app no se actualiza sola». No tiene uso de la computadora y el atajo para dictar un mensaje nuevo no funciona; el atajo global de la entrada rápida va en X11 y en Wayland depende del portal de atajos del escritorio. Cowork (el modo de tareas, [capítulo 17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html)) en Linux pide unos 25 GB de disco libre, 8 GB de memoria y virtualización por hardware (KVM, *Kernel-based Virtual Machine*, la virtualización de Linux).

**Canales de actualización** (*release channels*, desde el 17 de noviembre de 2026, en Mac y Windows). **Stable** (estable, el predeterminado) recibe cambios con menos frecuencia y más pruebas; las versiones y arreglos nuevos pueden llegar unos días después que en Latest. **Latest** (reciente) recibe versiones nuevas casi cada día: trae arreglos y funciones antes, pero puede ser menos confiable. Se cambia en «Settings > Desktop app > Release channel» y se aplica en la siguiente revisión de actualizaciones («Claude > Check for Updates» en Mac, «Help > Check for Updates» en Windows). No hay canales en Linux, en instalaciones de Microsoft Store ni en computadoras bajo una política de TI (tecnologías de la información) de Claude, que siguen Stable; si instalaste con un instalador antiguo de Windows, el selector aparece gris y hay que reinstalar; se necesita la versión 4.29.0 o posterior. **Volver a Stable no baja de versión**: te quedas con la de Latest hasta que salga una Stable más nueva y, mientras tanto, no recibes las actualizaciones de Stable, ni las de seguridad. Reinstalar no se recomienda, porque puede poner en riesgo datos locales.

**Extensiones de escritorio** (*desktop extensions*). En «Settings > Desktop app», «Manage» al lado de «Extensions». Conectan a Claude con aplicaciones y datos locales (archivos, calendarios, correo, mensajería) con un clic; hay un directorio curado, con firma de código, almacenamiento cifrado para datos sensibles como claves y controles de política para empresas. El [capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) las trata.

**Lo que tiene el escritorio y la web no**, según lo que la ayuda describe como propio del escritorio: Cowork puede leer y escribir en las carpetas que conectas sin que subas nada a mano (el [capítulo 17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html) lo explica); las extensiones; la entrada rápida con su atajo global; la escritura rápida; el **uso de la computadora** (*computer use*, Claude ve la pantalla y hace clic, solo en Mac y Windows; el [capítulo 18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) lo trata); e **instalar un artefacto como app** ([capítulo 9](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html)). En la empresa de Irene, el uso de la computadora está apagado para todos salvo Desarrollo.

*Diagrama: **Los dos canales de actualización de la app de escritorio.** Dos columnas. A la izquierda, «Stable» (el predeterminado): cambios menos frecuentes y más probados, más confiable; las novedades y los arreglos llegan unos días después. A la derecha, «Latest»: una versión nueva casi cada día, novedades y arreglos antes, algo menos confiable. En el centro, una flecha doble con el texto «Settings > Desktop app > Release channel». Abajo, una nota: volver a Stable no baja de versión, y no hay canales en Linux, Microsoft Store ni computadoras gestionadas por TI, que siguen Stable.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html#12-diagrama-4))

## Finanzas personales (beta, solo Estados Unidos) y otras funcionalidades por región

No todo está en todas partes. Tres ejemplos que aparecen en la documentación oficial y el registro de cambios, para aprender a mirar la disponibilidad antes de prometerla.

**Personal Finance** (finanzas personales, beta). Es de planes individuales (Pro, Max y Ultra) y solo con bancos de Estados Unidos, con despliegue gradual. Funciona con **Plaid**, una red que conecta aplicaciones con bancos y se encarga del inicio de sesión, de modo que Claude no recibe tu contraseña. Es **solo de lectura**: «no puede mover, administrar ni invertir tu dinero». Desde el 18 de diciembre tiene un **modo de privacidad** (*privacy mode*) que oculta tus saldos a quien mire la pantalla, aunque no oculta los chats; en la web y el escritorio se enciende en el menú de tres puntos de Personal Finance, y en el celular, en sus ajustes. Se pueden vincular hasta 16 bancos y Claude lee hasta 24 meses de movimientos. No se usa en tareas programadas, tareas de Cowork ni Claude Code, y los chats que usan tus cuentas quedan fuera de la memoria y del resumen mensual. La ayuda advierte que Claude se puede equivocar y que no da consejos de inversión. Germán no la tiene: es de planes individuales en Estados Unidos y no aplica a su cuenta de Enterprise.

**Resumen mensual** (*monthly recap*). Un resumen de cómo usaste Claude; requiere memoria y está en Free, Pro, Max y Ultra, no en Team ni Enterprise. Salió de beta el 24 de noviembre de 2026, con despliegue gradual. Hay una contradicción menor entre fuentes sobre si es para todas las regiones o solo para Estados Unidos, así que mira la entrada de esa fecha en el [registro de cambios](https://claude.com/changelog).

**Otras limitaciones por región o por plan** que se ven en este curso: Duet salió de la vista previa el 10 de diciembre de 2026 en 153 países, pero no en el Reino Unido, Suiza ni el Espacio Económico Europeo (el [capítulo 19](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html) es su dueño); Explore (capítulo 9) y los idiomas hablados distintos del inglés también tienen etiquetas de beta o de disponibilidad por región.

La regla es la misma de siempre: antes de contarle a un compañero «Claude hace esto», mira en la ayuda de tu plan y tu región si lo hace.

## Comparación: qué se puede hacer en la web, en el escritorio, en el móvil y en el reloj

| Funcionalidad | Web | Escritorio | Móvil | Reloj |
|---|---|---|---|---|
| Modo voz | Sí | Sí | Sí | Sí, hablando |
| Dictado | No figura | Atajo de dictado en Mac y escritura rápida | Sí (micrófono del campo de texto) | No |
| Traducción en vivo (beta) | No | No | iPhone y Android, en Pro, Max y Ultra | No |
| Entrada rápida | No | Solo macOS | No | No |
| Escritura rápida (beta) | No | Mac, Windows y Linux X11; no en Team ni Enterprise | No | No |
| Widgets | No | No | Estándar en iOS y Android; hechos por Claude (beta) en Pro, Max y Ultra | No |
| Atajos y Siri | No | No | iOS 18 o posterior | No |
| Carpetas locales con Cowork | No | Sí | No | No |
| Extensiones de escritorio | No | Sí | No | No |
| Uso de la computadora | No | Mac y Windows; no Linux | No | No |
| Instalar un artefacto como app | No | Sí | No | No |
| Cambiar cómo se comparte un artefacto | Sí | Sí | No | No |
| Aprobar acciones de herramientas | Sí | Sí | Sí | Sí (tarjeta con Allow o Decline) |

La tabla resume lo que dicen las ayudas citadas. «No» quiere decir que la documentación consultada no lo describe en esa superficie, no que sea imposible para siempre. Y varias de estas funciones, como cualquiera de las de «Apple Watch» o «Quick write», dependen del plan y de lo que active la organización.

*Diagrama: **Qué hace cada superficie.** Una cuadrícula con cuatro columnas (web, escritorio, móvil y reloj) y cinco filas de capacidades: conversar por voz, dictar, escribir rápido en cualquier app, tener un widget y trabajar con carpetas y programas del equipo. Cada celda lleva un círculo lleno si la documentación lo describe y vacío si no, más una etiqueta corta cuando depende del plan (por ejemplo, «Pro, Max y Ultra» en los widgets hechos por Claude y «no en Enterprise» en la escritura rápida). Debajo, la regla del capítulo: la mejor superficie es la que tienes a mano, si trae la funcionalidad que necesitas.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html#12-diagrama-5))

El laboratorio reúne todo esto en un día de Germán.

> **Laboratorio interactivo: El día de Germán**
>
> Elige un momento del día de Germán (manejando, en el poste con guantes, parado en la camioneta, en el almuerzo o en la oficina), la superficie y el modo (voz, dictado, widget, reloj, escritura rápida o escritorio) y el plan (Enterprise, el de Germán, o una cuenta personal Pro). Mira si sirve, con qué límites y por qué. Prueba la casilla «Irene activó el reloj».
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html#12-lab-1

### Prompt para la IA: Dictar un parte de visita para convertirlo en un registro

```
Te voy a dictar la nota de una visita de ejemplo, sin datos reales. Cuando termine, ordénala en estas líneas: hora de llegada, qué encontré, qué hice, qué quedó pendiente y si hay que volver. Si algo no te lo dije, escribe «sin dato» en lugar de inventarlo. Háblame breve y dime al final qué te faltó para completar el parte.
```

### Práctica (en el navegador): Mira qué plan tiene cada función de este capítulo

No necesitas cuenta. Abre las ayudas [Use Quick write in Claude Desktop](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop) y [Use Claude for Apple Watch](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch).

1. Anota en qué planes está la escritura rápida y en cuáles no.
2. Anota qué dice la ayuda del reloj sobre Enterprise y sobre la ubicación en Team y Enterprise.
3. Escribe una frase: ¿qué funciones de este capítulo tendría Germán con Enterprise sin que nadie cambie nada?
4. Anota la fecha de cada página.

**Qué observar:** que dos funciones del mismo capítulo («Quick write» y el reloj) tienen reglas de plan opuestas, y que la disponibilidad que importa es la de tu plan y la de lo que active tu organización, no la de la página de producto.

> **En la práctica.** Una jefatura de técnicos, hipotética, arma una tabla de una hoja con tres columnas: situación (manejando, en altura, en la camioneta, en la oficina), modo recomendado (voz, reloj, dictado, escritorio) y qué no usar. Después de dos semanas descubre que el modo manos libres falla en el viento de las azoteas y agrega una línea: «en ruido, pulsar para hablar o dictar con el teléfono en la mano». Lo valioso fue anotar cada falla del modo en una tabla compartida y no dejarla en el recuerdo de cada técnico.

La idea clave: **La mejor superficie es la que tienes a mano en ese momento, siempre que tenga la funcionalidad que necesitas.**

### Pruébate

- **Germán está en un poste, con guantes y mucho viento. ¿Qué modo del celular le conviene y por qué?**
  Respuesta: La voz en pulsar para hablar o, mejor, el reloj si está activado, porque el manos libres falla con ruido y el dictado necesita el teléfono en la mano. Con las manos ocupadas, lo que sirve es hablar.
- **¿Qué diferencia hay entre el dictado y el modo voz?**
  Respuesta: El dictado convierte tu voz en texto y Claude responde con texto; el modo voz es una conversación hablada en la que Claude contesta con voz y puede usar tus conectores.
- **¿Por qué Germán no puede usar la escritura rápida?**
  Respuesta: Porque está en Free, Pro, Max y Ultra, y no en Team ni en Enterprise, que es su plan.
- **Un widget hecho por Claude guarda el contador de visitas de Germán. ¿Qué pasa si cambia de teléfono?**
  Respuesta: Los datos se pierden: se quedan en el dispositivo, no se sincronizan ni aparecen en copias de seguridad. Además, esos widgets son de Pro, Max y Ultra y no de Enterprise.
- **Un enlace de la intranet abre Claude con el pedido «Resumir la visita» ya escrito. ¿Se envía solo?**
  Respuesta: No: el texto queda escrito en la caja para que lo revises y lo envíes tú.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **latencia** y por qué importa en una conversación por voz?
   Pista: busca «qué es la latencia en una llamada de voz».
2. ¿Qué significa **codificar para URL** (*URL encoding*) un texto, y por qué un espacio se vuelve `%20`?
   Pista: busca «URL encoding qué es».
3. ¿Qué es **Bluetooth de baja energía** (*Bluetooth LE*) y por qué un reloj necesita un teléfono cerca para funcionar bien?
   Pista: busca «Bluetooth Low Energy cómo funciona un smartwatch».
4. ¿Qué diferencia hay entre **X11** y **Wayland**, los dos sistemas que dibujan las ventanas en Linux?
   Pista: busca «X11 frente a Wayland explicado».

## Documentación oficial

- [Use voice mode](https://support.claude.com/en/articles/11101966-use-voice-mode): iniciar, manos libres, voces, conectores, idiomas y planes.
- [Use dictation on Claude mobile](https://support.claude.com/en/articles/10065434-use-dictation-on-claude-mobile): dictado en iOS y Android.
- [Install Claude Desktop](https://support.claude.com/en/articles/10065433-install-claude-desktop): instalación, Linux, canales de actualización y extensiones.
- [Use live translation](https://support.claude.com/en/articles/19080023-use-live-translation): la traducción en vivo (beta).
- [Use Quick entry with Claude Desktop on Mac](https://support.claude.com/en/articles/12626668-use-quick-entry-with-claude-desktop-on-mac): la entrada rápida.
- [Use Quick write in Claude Desktop](https://support.claude.com/en/articles/18981055-use-quick-write-in-claude-desktop): la escritura rápida (beta).
- [Make your own home screen widgets with Claude for iOS](https://support.claude.com/en/articles/18999074-make-your-own-home-screen-widgets-with-claude-for-ios): los widgets que Claude fabrica.
- [Use Claude for Apple Watch](https://support.claude.com/en/articles/18637277-use-claude-for-apple-watch): el reloj y la aprobación de acciones.
- [Use Personal Finance in Claude](https://support.claude.com/en/articles/18185620-use-personal-finance-in-claude): finanzas personales (beta, solo Estados Unidos).

### Para saber más

- [Registro de cambios de Claude](https://claude.com/changelog) · novedades de cada semana
- [Estado de los servicios de Claude](https://status.claude.com) · si algo falla, mira aquí primero
- [«Línea de comandos y PowerShell»](https://aaramirez.github.io/linea-de-comandos/) · curso hermano
