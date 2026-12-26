---
titulo: "Cowork: delegar una tarea completa"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 17 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Cowork: delegar una tarea completa

*Celia Bastidas, supervisora del centro de atención, arma cada lunes el informe de la semana anterior. Con Cowork no le pregunta a Claude: le encarga el informe, con su entregable y sus límites, y vuelve a buscar el archivo terminado. Este capítulo explica cómo se escribe un encargo, dónde corre, qué carpetas ve, cómo se aprueba lo que hace, cómo se programa para que se repita y en qué se distingue de un chat y de una tarea programada. Harás dos laboratorios y tres prácticas con la documentación oficial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html.

**Celia Bastidas** es supervisora del centro de atención de la empresa de servicios ficticia (datos inventados, igual que en todo el curso). Cada lunes tiene que contarle a la directora de operaciones cómo le fue al centro la semana anterior. La semana del 7 al 13 de diciembre de 2026 entraron **9.300 contactos**: 4.650 por teléfono, 3.255 por chat y 1.395 por correo. Hoy copia esas cifras de tres reportes a un documento. Con **Cowork** (*Claude Cowork*, el modo de Claude para tareas de varios pasos que terminan en archivos) puede dejar el trabajo encargado y volver a recoger el informe hecho.

**Actualizado al 21 de diciembre de 2026.** Una advertencia, una sola vez en el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026, Claude cambia cada semana y la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Lo que se marca como «explicación del curso» no es una afirmación de Anthropic.

## Encargar en vez de preguntar: de la respuesta al entregable terminado

Preguntarle algo a un compañero de al lado y dejarle una carpeta con instrucciones sobre el escritorio son dos pedidos distintos. En el primero esperas una respuesta ahora; en el segundo describes qué quieres al final, con qué materiales y qué no debe tocar, y te vas a otra cosa. Claude ya hace las dos cosas en la misma conversación.

> **Imagínalo así.** La pregunta y el encargo. Una pregunta se contesta en el momento y se queda en la conversación. Un encargo es como dejarle a una practicante una carpeta con los datos, una nota que dice «quiero un documento de una página» y la orden de no borrar nada: vuelves más tarde y el trabajo está hecho. **Cowork** es la parte de Claude que recibe encargos.

Hoy el chat y Cowork son **una sola experiencia**, en despliegue escalonado (el «Claude unificado», *unified Claude*). La documentación oficial da la forma de saber si ya la tienes: si la caja de mensaje **no** muestra opciones separadas «Chat» y «Cowork», estás en la experiencia unificada. En Pro, Max y Ultra no hay nada que activar y no se puede volver atrás; en Team y Enterprise depende de que el interruptor «Chat and Cowork unified» esté encendido, y eso lo decide un propietario de la organización. Lo anterior se llama *Legacy* (heredado) en los documentos. En la empresa ficticia, Irene Castaño, de seguridad y gobierno, lo dejó encendido; cada grupo tiene Cowork según su decisión: **Atención solo para los supervisores** (Celia es una), Finanzas, Desarrollo y Seguridad y TI.

Dentro de esa conversación, Claude responde una pregunta rápida como siempre o toma un trabajo de varios pasos (buscar, leer tus archivos, ejecutar código, juntar el resultado) y lo devuelve como **archivos terminados** que puedes editar: documentos, hojas con fórmulas, presentaciones. Puedes tener varias tareas corriendo a la vez. La documentación recomienda escribir tres cosas en el pedido: el **resultado** que quieres, el **formato** y las **entradas** (archivos, enlaces o aplicaciones de las que debe partir). Falta una cuarta que ponemos nosotros: los **límites**, lo que Claude no debe hacer.

*Diagrama: **De la pregunta al encargo.** A la izquierda, una pregunta: Celia escribe, Claude responde en la conversación y ahí termina. A la derecha, un encargo: Celia escribe una meta con su entregable y sus límites, Claude recorre sus pasos (leer los archivos, sumar por canal, redactar, guardar) y devuelve un archivo terminado. Debajo, los cuatro ingredientes del pedido: resultado, formato, entradas y límites.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-diagrama-1))

El pedido de Celia tiene los cuatro ingredientes:

### Prompt para la IA: Informe semanal del centro de atención

```
Arma el informe semanal del centro de atención de la semana del 7 al 13 de diciembre de 2026. Parte de los archivos de la carpeta «Contactos de la semana». Entrégame un documento de una página con el total de contactos, el total por canal (teléfono, chat y correo) con su porcentaje y dos frases que resuman la semana. Guárdalo en la carpeta «Informes». No borres, muevas ni renombres ningún archivo y no envíes nada a nadie.
```

Fíjate en que no dice cómo sumar ni qué herramienta usar: dice qué quiere al final y qué está prohibido. Esa es la regla del capítulo, la de la «idea clave»: se delega una meta con su entregable y sus límites, y se revisa el resultado.

## La tarea en la nube y la tarea en tu computadora: qué corre dónde y cuándo hace falta la app de escritorio abierta

Dónde corre la tarea importa porque decide qué ve Claude y qué pasa si cierras la tapa del portátil. En la experiencia unificada, la documentación lo dice así: una conversación empieza como chat y **pasa a la nube** cuando la tarea necesita ejecutar código o trabajar con archivos. Esa nube es un **entorno aislado** (*sandbox*) y temporal en servidores de Anthropic: se crea para esa sesión, no alcanza tu computadora ni la red de tu empresa, se detiene cuando está inactivo y caduca a los 30 días de creado (según la página [Usar Cowork con seguridad](https://claude.com/docs/cowork/safety)). Las tareas nuevas corren en la nube en todos los dispositivos; en Pro, Max y Ultra no hay ajuste para elegir dónde corre. Las tareas anteriores que corrían en tu computadora se quedan allí para terminarlas.

Entonces, ¿para qué sirve tener la app de escritorio? Porque lo que está **en tu computadora** solo se alcanza a través de **Claude Desktop** (*Claude Desktop*, la app de Claude para macOS, Windows y Linux, esta última en beta) abierta. Según la página oficial de superficies, necesitan la app abierta:

- los **archivos locales** de las carpetas que conectaste;
- los **conectores locales** y los **plugins** que los usan (un plugin es un paquete de skills y conectores que se instala de una vez; el [capítulo 14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) lo explica);
- el **navegador integrado** (Claude en Chrome puede trabajar con la app cerrada, el tema del capítulo 18);
- el **uso de la computadora** (*computer use*), que también veremos en el capítulo 18.

Si la app está cerrada, la tarea sigue corriendo, pero no puede tocar tus archivos locales. Cowork está disponible en la web, en la app de escritorio, en el móvil y en el panel lateral de Claude en Chrome, en los planes Pro, Max, Ultra, Team y Enterprise (Team y Enterprise, donde el «Claude unificado» esté activado). Una tarea que empiezas en una pantalla se ve y se puede redirigir en las otras.

*Diagrama: **Qué corre dónde.** Dos paneles. A la izquierda, la nube de Anthropic: un entorno aislado por sesión que ejecuta código, crea archivos y usa los conectores de tu cuenta; la tarea sigue aunque cierres la tapa. A la derecha, tu computadora con Claude Desktop abierto: las carpetas conectadas, el navegador integrado y el uso de la computadora. Una flecha entre ambos dice «solo con la app abierta».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-diagrama-2))

El segundo laboratorio convierte esa regla en una consulta: marcas qué necesita la tarea y ves dónde corre y qué pasa si cierras la tapa.

> **Laboratorio interactivo: ¿Nube o computadora?**
>
> Marca lo que necesita la tarea: archivos de una carpeta de tu computadora, un sitio web con tu sesión iniciada, un programa de escritorio sin conector, datos de aplicaciones conectadas o solo código y archivos nuevos. Después decide si debe repetirse cada lunes a las 9:00 y si cierras la tapa del portátil. El esquema ilumina la nube, tu computadora o las dos, y la lectura dice dónde corre la tarea, si sigue con la tapa cerrada y si la corrida del lunes ocurre aunque la computadora esté apagada. Es un esquema del curso, no la interfaz real.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-lab-2

Fíjate en el patrón: lo que viene de una aplicación conectada (por ejemplo, OneDrive o SharePoint por el conector de Microsoft 365, que el [capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) explica) vive en tu cuenta y no depende de tu máquina; lo que vive en una carpeta local, sí.

## Las carpetas de confianza y la protección contra borrados

Una **carpeta de confianza** (*trusted folder*) es una carpeta de tu computadora a la que le das permiso a Claude para leer, crear y organizar archivos. Se conectan desde Claude Desktop y quedan listadas en «Trusted folders» (Carpetas de confianza) dentro de los ajustes; la carpeta donde Cowork guarda su trabajo aparece como «Storage folder» (Carpeta de almacenamiento). La documentación de seguridad da cuatro consejos que conviene copiar: dale **una carpeta de trabajo** y no un acceso amplio, deja fuera documentos financieros, credenciales y registros personales, conserva copias de lo importante y revisa lo que hace.

Hay además una protección que viene encendida: antes de **borrar de forma permanente** archivos de una carpeta conectada, Cowork te pide permiso explícito («Allow», permitir). Ese permiso vale para toda la carpeta durante el resto de la sesión. Y la documentación es precisa en lo que la protección **no** cubre: el uso de la computadora, las extensiones de escritorio, los servidores locales y los archivos que la propia tarea guarda para sí misma, sean de la nube o de tu computadora.

*Diagrama: **Carpetas conectadas y carpetas que no.** Tres carpetas de la computadora de Celia. «Contactos de la semana» y «Informes» están conectadas (con marca verde): Claude puede leer y crear archivos allí. «Documentos personales» no está conectada (borde punteado): Claude no la ve. Un candado en el borde de las conectadas dice que borrar de forma permanente pide permiso. Debajo, lo que la protección no cubre: uso de la computadora, extensiones de escritorio, servidores locales y los archivos propios de la tarea.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-diagrama-3))

### Práctica (en el navegador): Mira los consejos de seguridad de Cowork

Abre la página oficial [Usar Cowork con seguridad](https://claude.com/docs/cowork/safety) (en inglés, sin cuenta) y busca «Files on your computer» y «Deletion protection».

1. Anota qué carpetas dice que conviene dejar fuera.
2. Anota las tres cosas que la protección de borrado no cubre.
3. Escribe qué carpeta le darías tú a Claude para el informe de Celia y cuál no.

**Qué observar:** que la seguridad de Cowork depende de **qué le dejas ver y qué le dejas hacer**, y que la protección de borrado es una red, no una garantía. Observa la fecha de la página.

## Los modos de permiso: automático y manual, y las aprobaciones desde el móvil

El **modo de permiso** (*permission mode*) decide cuándo Claude te pregunta antes de actuar. Se cambia en la parte baja de la caja de mensaje («Manual» o «Auto») y en el móvil se toca «+» y después «Permission»; en Cowork, el móvil y la consola de administración se llaman «Automatically approve» (aprobar automáticamente) y «Manually approve» (aprobar manualmente). Son dos:

- **Auto** (automático): Claude sigue trabajando sin detenerse a preguntar cada paso, y unas revisiones automáticas de seguridad corren antes de la mayoría de las acciones.
- **Manual**: Claude pregunta antes de usar herramientas nuevas o abrir sitios nuevos.

Por defecto, los planes Pro, Max, Ultra y Team suelen empezar en Auto, y **Enterprise empieza en Manual**, salvo en el panel lateral de Claude en Chrome. La empresa ficticia es Enterprise: salvo que Irene cambie algo, Celia empieza en Manual. En Team y Enterprise, además, el administrador puede apagar Auto para toda la organización. El modo vale para toda la conversación y se puede cambiar o detener la tarea en cualquier momento.

Un aviso con fecha sobre el modo Auto: según el registro de cambios del 18 de diciembre de 2026, desde el **16 de febrero de 2027** exigirá que las revisiones de seguridad se hagan en los servidores, así que conviene actualizar Claude Desktop a la versión 19.9903.1 o posterior; si no, podrías perder el modo Auto (fuente: [cambios del modo automático](https://claude.com/changelog/auto-mode-changes-february-16); el [capítulo 21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) lo detalla).

Si una tarea en el navegador se topa con una pantalla de acceso, desde el 18 de diciembre de 2026 hay dos ayudas: Claude puede buscar el **código de verificación** (*verification code*, el número de un solo uso que algunos sitios envían por correo) en una aplicación conectada y escribirlo si tú lo autorizas, y puede pedirte un PIN (número de identificación personal) o una clave en un **formulario seguro** (*secure form*), aparte del chat. El [capítulo 18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) explica planes y cuidados.

Cada herramienta de un conector (por ejemplo, «enviar un correo») tiene además su propio permiso, y los dos mandos trabajan juntos. Son **tres niveles**: *Always allow*, *Always ask* (antes llamado *Needs approval*, el mismo nivel con un nombre nuevo) y *Blocked*; el [capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) explica los nombres.

| Permiso de la herramienta | En modo Manual | En modo Auto |
|---|---|---|
| Siempre permitir (*Always allow*) | Se aprueba sola | Corre sin preguntar y sin la revisión automática (salvo herramientas marcadas como destructivas) |
| Preguntar siempre (*Always ask*, antes *Needs approval*) | Pregunta | Corre sin preguntar, a menos que la revisión automática la marque como riesgosa |
| Bloqueada (*Blocked*) | Negada | Negada |

La documentación recomienda cambiar a Manual cuando la tarea toca archivos, cuentas o sitios sensibles, cuando usas por primera vez una herramienta o un sitio, y cuando un error sería difícil de deshacer, como enviar mensajes o hacer compras. En cualquier modo, vigila las tareas con consecuencias reales. **Las aprobaciones desde el móvil** funcionan porque una tarea que empiezas en la web o el escritorio aparece en la app para iOS y Android: puedes ver su avance, contestar las preguntas de Claude y redirigirla, y recibes una notificación cuando termina o necesita algo. (Un modo más permisivo, «Skip all approvals», existe solo en la versión heredada; la página dice que se use únicamente si confías por completo en cada acción, conector, archivo y aplicación.)

*Diagrama: **Cómo se decide una aprobación.** Claude quiere hacer algo. Si la acción es borrar de forma permanente en una carpeta conectada, siempre te pide «Allow». Si no, depende del modo. En Manual, te pregunta antes de herramientas o sitios nuevos y la pregunta llega también al móvil como notificación. En Auto, una revisión automática decide: si la marca como riesgosa, te pregunta; si no, sigue. Al final, aprobar o rechazar vuelve a la tarea.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-diagrama-4))

El primer laboratorio junta todo lo anterior en el informe de Celia: tu pedido, las carpetas y el modo cambian lo que pasa paso a paso.

> **Laboratorio interactivo: Encarga el informe semanal de Celia**
>
> Arma el pedido marcando sus ingredientes (resultado, entradas, destino y límites), elige qué carpetas están conectadas y el modo de permiso, y avanza paso a paso. Verás qué lee Claude, cuántas aprobaciones te pide en Manual, qué pasa si falta una carpeta o un límite (con la protección contra borrado en acción) y el entregable final con las cifras de la semana: 9.300 contactos. Es un esquema hecho de antemano: el laboratorio no llama a ninguna IA.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-lab-1

## Tareas programadas: «cada lunes a las 9», la página de tareas programadas y cuándo corren aunque la computadora esté apagada

Una **tarea programada** (*scheduled task*) es un encargo que se repite solo. Se crea describiendo en cualquier conversación qué hacer y cada cuánto; el ejemplo de la documentación oficial es casi el de Celia: «Every Monday at 9 AM, summarize last week's messages in my team's Slack channels» (cada lunes a las 9, resume los mensajes de la semana pasada en los canales de mi equipo). Claude puede pedir detalles, te muestra nombre, horario e instrucciones para confirmar con «Schedule» (programar), y a partir de ahí llega un resultado nuevo cada lunes. Las tareas programadas están disponibles en todos los planes de pago.

### Prompt para la IA: La tarea programada de Celia

```
Cada lunes a las 9:00, arma el informe semanal del centro de atención de la semana anterior (de lunes a domingo) con los datos de la carpeta «Contactos de la semana» en OneDrive: total de contactos, total por canal (teléfono, chat y correo) con su porcentaje y dos frases de resumen. Guárdalo como documento en la carpeta «Informes» de OneDrive. No borres ni muevas archivos y no envíes nada a nadie. Cada corrida empieza de cero: usa solo lo que te digo aquí.
```

Las tareas se ven y se administran en «Scheduled» (Programadas), en la barra lateral, o en `claude.ai/scheduled-task`: de ahí puedes ver las próximas corridas y las pasadas, editar instrucciones, frecuencia o modo, pausar, reanudar, ejecutar al momento o borrar. Los campos de una tarea hecha a mano son el nombre, la instrucción, el modo de aprobación, la frecuencia (por hora, a diario, semanal, entre semana o manual), el modelo (opcional) y una carpeta (opcional).

La pregunta que decide si el informe sale con la computadora apagada es **dónde corre** la tarea. Según la página oficial:

- Una tarea **en la nube** corre en su horario aunque tu computadora esté dormida o Claude Desktop cerrado; trabaja con tus conectores y con los archivos guardados en tu cuenta.
- Una tarea que usa una **carpeta** o tiene activado «Require this computer» (requerir esta computadora) corre **solo mientras la computadora esté despierta y Claude Desktop abierto**.
- Una tarea guardada en tu computadora puede pasarse a la nube con «Move to cloud» (mover a la nube); una que usa carpeta sigue necesitando tu computadora después de moverse.

Por eso el pedido de Celia lee y guarda en OneDrive por el conector, y no en una carpeta de su disco: así corre el lunes a las 9:00 aunque ella no haya encendido el portátil. (La empresa tiene aprobado el conector de Microsoft 365, decisión de Irene.)

*Diagrama: **Qué pasa un lunes a las 9:00.** Un reloj en «lunes 9:00» dispara la tarea. Si la tarea lee de una aplicación conectada (por ejemplo, OneDrive), corre en la nube y llega el informe aunque la computadora esté apagada. Si la tarea usa una carpeta local o «Require this computer», corre solo con la computadora despierta y Claude Desktop abierto. En los dos casos el resultado queda en la página «Scheduled», donde Celia lo revisa.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html#17-diagrama-5))

Una tarea programada corre cuando nadie mira, y la documentación pide cuidado extra: **empieza simple** (resúmenes o investigación), **evita acciones con consecuencias** (acceder a archivos sensibles, enviar mensajes en tu nombre, hacer compras), **nombra los sitios** que debe usar y **revisa cada corrida**. Cada corrida empieza de cero, así que todo lo que necesita va en las instrucciones. Borrar una tarea puede borrar las sesiones que inició: guarda antes lo que quieras conservar.

### Práctica (en el navegador): Redacta una tarea programada con la documentación en la mano

Abre la página oficial [Programar tareas recurrentes](https://claude.com/docs/cowork/scheduled-tasks) (en inglés, sin cuenta). Si tu plan incluye Cowork, también puedes probar con datos de ejemplo del curso: nunca uses datos de tu empresa.

1. Busca la sección «Where tasks run» y copia las dos condiciones en que una tarea corre solo con tu computadora.
2. Redacta, para el informe de Celia, una instrucción con resultado, entradas, destino y límites. Pídele que empiece de cero cada corrida.
3. Anota qué haría falta en «Scheduled» para pausar la tarea si Celia sale de vacaciones.

**Qué observar:** qué parte del encargo depende de una carpeta de tu computadora y qué parte puede vivir en una aplicación conectada, y qué cuidados pide la página para tareas que corren sin nadie mirando.

## Proyectos en Cowork, seguir una tarea desde el móvil, el retiro de Dispatch y cómo pasar una tarea a Claude Code

Cuatro cosas más que conviene ubicar, en una línea cada una.

**Proyectos.** Un proyecto agrupa tareas y conversaciones de un mismo tema. Los proyectos de Cowork (en beta en su versión nueva) se explican en el [capítulo 7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html); aquí basta saber que un proyecto creado desde una carpeta de tu computadora **se mueve a tu cuenta** sin subir los archivos, y que en la versión nueva una conversación puede repartir el trabajo en hilos paralelos en la nube.

**Seguir una tarea desde el móvil.** Una tarea iniciada en la web o el escritorio también aparece en la app de Claude para iOS y Android. Desde ahí ves el avance, respondes a Claude y rediriges el trabajo; también puedes empezar una tarea desde el teléfono, y Claude sigue en la nube.

**El retiro de Dispatch.** *Dispatch* era la función para mandarle mensajes a Claude desde el móvil y que trabajara en tu computadora. Se **retiró el 11 de diciembre de 2026**. Los reemplazos oficiales son los proyectos (versión nueva, en beta) y Cowork en la nube. Si tenías tareas programadas en Dispatch que seguían en tu computadora, dejaron de correr; las que ya se habían movido a la nube siguen. No lo confundas con **Remote Control** (*Remote Control*, control remoto), que sigue existiendo pero es de **Claude Code**: continuar desde el móvil una sesión de código que corre en tu máquina, tema del [capítulo 20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html).

**Pasar una tarea a Claude Code.** Para trabajo que debe correr solo en tu computadora, la documentación manda a **Claude Code** en la app de escritorio. Para llevarte una tarea de Cowork: abre la tarea y elige «Download task data» (descargar los datos de la tarea), descomprime la descarga, abre esa carpeta en Claude Code y escribe `/port-task-data` para retomar con tu contexto. Para guardar solo la transcripción, escribe `/export` en la tarea.

Cómo se escribe un buen pedido lo explica el [capítulo 4](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html); el [capítulo 6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) cuenta qué recuerda Claude entre tareas. Dónde está cada cosa si ya usabas Cowork: el chat y las tareas están juntos en «Recents» (Recientes), y las preferencias globales de Cowork pasaron a «Instructions for Claude» (Instrucciones para Claude) en «Settings > Your Claude».

### Práctica (en el navegador): Averigua qué pasó con Dispatch y qué cambió hace poco

Abre la página oficial [Qué pasó con Dispatch](https://support.claude.com/en/articles/13947068-what-happened-to-dispatch-in-claude-cowork) y el [registro de cambios de Cowork](https://claude.com/docs/cowork/changelog). No necesitas cuenta.

1. Anota la fecha del retiro de Dispatch y qué dice la página que puedes conservar.
2. En el registro de cambios, busca las dos entradas más recientes y anota la fecha de cada una.
3. Escribe qué te dice esto sobre cuánto tiempo puede estar vigente una captura de pantalla o un video de internet sobre Cowork.

**Qué observar:** que una funcionalidad puede desaparecer con semanas de aviso, y que la fecha de la página y del registro de cambios son la prueba de si algo sigue vigente.

## Comparación: chat, Cowork y una tarea programada

Las tres son la misma conversación de Claude con distinto grado de delegación. La tabla compara las tres con el caso de Celia.

|  | Chat (pregunta) | Cowork (encargo) | Tarea programada |
|---|---|---|---|
| Qué es | Una respuesta en la conversación | Un trabajo de varios pasos que termina en archivos | Un encargo que se repite solo |
| Quién lo inicia | Tú, cada vez | Tú, una vez | El reloj, cada vez que toca |
| Cuánto esperas | Segundos | Minutos; puedes irte y volver | Nada: llega solo |
| Dónde corre | En la conversación | En la nube; lo local necesita Claude Desktop abierto | En la nube, o con tu computadora si usa carpeta |
| Qué recibes | Texto en la conversación | Documento, hoja o presentación | Un resultado nuevo en «Scheduled» |
| Riesgo principal | Una respuesta equivocada | Que haga más de lo pedido | Que repita un error sin que nadie mire |
| En el caso de Celia | «¿Cuántos contactos entraron por chat?» | «Arma el informe de esta semana» | «Cada lunes a las 9:00, arma el informe» |
| Planes | Todos | Pro, Max, Ultra; Team y Enterprise donde esté el Claude unificado | Todos los de pago |

Una cuarta opción, que se parece pero es distinta, es **Duet**, el agente que se adelanta y te escribe primero: tema del [capítulo 19](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html). Y para elegir entre todas las funcionalidades del curso, el [capítulo 32](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html) las pone lado a lado.

## Documentación oficial: Cowork, superficies, seguridad y tareas programadas

- [Cowork y el chat en una sola conversación](https://claude.com/docs/cowork/overview): cómo saber si tienes el Claude unificado, cómo escribir un pedido, los modos de permiso y los límites de uso.
- [Usar Cowork en la web, el escritorio y el móvil](https://claude.com/docs/cowork/surfaces): dónde corre cada tarea, qué necesita Claude Desktop abierto y cómo llevar una tarea a Claude Code.
- [Usar Cowork con seguridad](https://claude.com/docs/cowork/safety): aprobaciones, carpetas, sitios, protección de borrado y qué hacer ante una tarea sospechosa.
- [Programar tareas recurrentes](https://claude.com/docs/cowork/scheduled-tasks): crear, mover a la nube y administrar tareas programadas.
- [Primeros pasos con Claude Cowork (ayuda)](https://support.claude.com/en/articles/13345190-get-started-with-claude-cowork): el artículo de inicio en el centro de ayuda.
- [El chat y Cowork son un solo Claude (ayuda)](https://support.claude.com/en/articles/16761823-claude-cowork-and-chat-are-one-claude): la experiencia unificada y su despliegue.
- [Colección de Cowork en el centro de ayuda](https://support.claude.com/en/collections/19667525-claude-cowork): todos los artículos del producto.
- [Qué pasó con Dispatch](https://support.claude.com/en/articles/13947068-what-happened-to-dispatch-in-claude-cowork): el retiro del 11 de diciembre de 2026 y los reemplazos.
- [Cowork en Team y Enterprise (ayuda)](https://support.claude.com/en/articles/13455879-use-claude-cowork-on-team-and-enterprise-plans): lo que decide el administrador.

La idea clave: **Se delega una meta con su entregable y sus límites, y se revisa el resultado, no cada paso.**

### Pruébate

- **¿Qué cuatro ingredientes lleva un buen encargo a Cowork?**
  Respuesta: El resultado que quieres, el formato, las entradas (archivos, enlaces o aplicaciones) y los límites (lo que no debe hacer). Los tres primeros los recomienda la documentación; el cuarto es el hábito que propone este curso.
- **Celia pide el informe y cierra la tapa del portátil. ¿Cuándo termina la tarea y cuándo no?**
  Respuesta: Una tarea que corre en la nube sigue aunque cierres la tapa. Pero si necesita una carpeta de su computadora, el navegador integrado o el uso de la computadora, necesita Claude Desktop abierto: sin la app, la tarea sigue pero no alcanza esos recursos.
- **¿Qué modo de permiso empieza por defecto en Enterprise y por qué importa?**
  Respuesta: Manual (salvo en el panel lateral de Chrome). Importa porque en Manual Claude pregunta antes de usar herramientas o sitios nuevos; en Auto, una revisión automática decide la mayoría de las acciones.
- **¿Qué cubre la protección contra borrados y qué no?**
  Respuesta: Cubre el borrado permanente en las carpetas que conectaste: pide un «Allow» que vale para la carpeta durante la sesión. No cubre el uso de la computadora, las extensiones de escritorio, los servidores locales ni los archivos que la tarea guarda para sí misma.
- **¿Por qué la tarea programada de Celia lee de OneDrive y no de una carpeta de su disco?**
  Respuesta: Porque una tarea que usa una carpeta local corre solo con la computadora despierta y Claude Desktop abierto; una que usa aplicaciones conectadas corre en la nube aunque la computadora esté apagada.
- **¿Qué pasó con Dispatch y qué es Remote Control?**
  Respuesta: Dispatch se retiró el 11 de diciembre de 2026; lo reemplazan los proyectos nuevos y Cowork en la nube. Remote Control sigue existiendo, pero es de Claude Code, no de Cowork.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **zona horaria** y por qué «cada lunes a las 9:00» puede ser una hora distinta para dos personas de una misma empresa?
   Pista: busca «zona horaria UTC explicación para no técnicos».
2. ¿Qué es una **expresión cron** y cómo se escribe «cada lunes a las 9:00» en una?
   Pista: busca «cron expresión semanal ejemplo».
3. ¿Qué diferencia hay entre una carpeta **local** y una carpeta **sincronizada con la nube** como OneDrive?
   Pista: busca «OneDrive archivos a petición cómo funciona».
4. ¿Qué es una **copia de seguridad** (*backup*) y qué significa la regla 3-2-1?
   Pista: busca «regla de respaldo 3-2-1».

### Para saber más

- [«IA en la empresa»: cómo se decide qué IA se activa y para quién](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [«IA generativa»: cómo funciona un modelo de lenguaje](https://aaramirez.github.io/ia-generativa/) · curso hermano
- [«Seguridad informática»: la inyección de instrucciones y otros ataques](https://aaramirez.github.io/seguridad-informatica/) · curso hermano
