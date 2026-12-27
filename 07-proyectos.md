---
titulo: "Proyectos: el espacio de trabajo de un tema"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 07 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Proyectos: el espacio de trabajo de un tema

*Celia Bastidas responde reclamos de clientes todas las semanas y cada vez le explica a Claude lo mismo: cómo se escribe la respuesta, qué dice la política de cobros, qué dice la de visitas. Un proyecto de Claude guarda todo eso una sola vez. Este capítulo explica qué es un proyecto, qué es su conocimiento y cuándo Claude busca solo en documentos grandes, cómo se comparte en Team y Enterprise, qué cambia con la nueva versión en beta que reparte el trabajo en hilos paralelos y cómo se decide entre un proyecto, la memoria y una skill. Harás dos laboratorios: armar el proyecto «Atención: reclamos» y comparar el proyecto clásico con el nuevo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html.

**Celia Bastidas**, supervisora del centro de atención de la empresa ficticia, tiene sobre la mesa tres reclamos de la semana. **R1**: un cliente recibió dos cargos de US$30 por noviembre. **R2**: un técnico no llegó a la visita del 9 de diciembre y el cliente esperó toda la mañana. **R3**: un plan pasó de US$30 a US$36 sin avisar el nuevo precio. Para cada uno, Celia pega el mensaje en Claude y, antes, explica cómo debe sonar la respuesta, cuál es la política que aplica y qué no se puede prometer. Al tercer reclamo ya lo escribe de memoria, y al día siguiente tiene que volver a empezar. Un **proyecto** (*project*) resuelve exactamente eso: lo que se repite en muchas conversaciones se guarda una vez y todas las conversaciones del proyecto lo heredan.

**Actualizado al 26 de diciembre de 2026.** Una advertencia, una sola vez en este capítulo. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, y los proyectos son una de las funciones que más se mueven: la documentación vigente manda sobre este texto, y el [registro de cambios](https://claude.com/changelog) dice qué se movió. Lo que no lleva enlace es explicación de este curso. La empresa y las personas son ficticias y los datos, sintéticos.

## Una carpeta con instrucciones pegadas en la tapa: qué es un proyecto

Imagina una **carpeta de oficina**. Adentro, los documentos de un tema (las políticas, los formatos, los ejemplos). Pegado en la tapa, un papel con las reglas de la casa: «aquí se responde con tono cálido, en tres partes, y no se promete lo que no esté escrito». Cada vez que abres la carpeta y empiezas una conversación, Claude ya leyó la tapa y los documentos.

> **Imagínalo así.** La carpeta con la tapa escrita. Un proyecto es una carpeta de un tema: dentro van los documentos (el conocimiento) y pegadas en la tapa van las instrucciones. Cada conversación nueva que abres dentro de esa carpeta empieza ya con todo leído, y las conversaciones quedan archivadas en la misma carpeta, aparte de las demás.

Según la ayuda oficial, los proyectos son **espacios de trabajo autocontenidos**, con su propio historial de chats y su propia base de conocimiento, disponibles para todos los usuarios, también los de cuentas gratuitas (fuente: [qué son los proyectos](https://support.claude.com/en/articles/9517075-what-are-projects)). En el plan gratuito se pueden crear hasta cinco. Un proyecto tiene tres piezas visibles:

- **Instrucciones del proyecto** (*project instructions*): un texto que da forma a las respuestas, como el tono, el rol o la mirada de una industria.
- **Conocimiento del proyecto** (*project knowledge*): documentos, texto, código y otros archivos que Claude usa como trasfondo en los chats de ese proyecto.
- **Chats del proyecto**: las conversaciones que se abren dentro, con historial propio.

Y una cuarta, menos visible: cada proyecto tiene su **memoria propia**, que se trata más abajo.

*Diagrama: **Anatomía de un proyecto clásico.** El proyecto «Atención: reclamos» de Celia es un espacio con cuatro piezas: las instrucciones (la tapa), el conocimiento (cuatro documentos), los chats (uno por reclamo, con historial separado) y la memoria propia. Abajo, el resultado: un chat nuevo del proyecto arranca con las instrucciones y el conocimiento ya cargados, y Celia solo pega el reclamo.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-diagrama-1))

Lo que va en las instrucciones es lo que Celia antes repetía a mano. Este es el texto del proyecto «Atención: reclamos», que se pega una sola vez:

### Prompt para la IA: Instrucciones del proyecto «Atención: reclamos»

```
Eres un asistente de la supervisora de un centro de atención de una empresa de servicios por suscripción (empresa ficticia). Escribe en español, con tono cálido y respetuoso. Cada respuesta a un reclamo tiene tres partes con su título: 1) Disculpa, 2) Qué haremos, 3) Plazo. Aplica solo lo que digan los documentos del proyecto. Si el documento no dice algo, escribe «Lo consulto con el equipo» y no inventes montos ni plazos. Nunca pidas datos personales completos del cliente; usa solo el nombre y el número de contrato.
```

Fíjate en que la última regla del pedido, «si no está en el documento, no inventes», es la que más protege: sin ella, un asistente servicial rellena el hueco con una promesa creíble y falsa. El laboratorio de esta sección lo muestra con los tres reclamos de Celia.

> **Laboratorio interactivo: Arma el proyecto del centro de atención**
>
> Marca qué documentos van al conocimiento del proyecto (cuatro sirven y el organigrama de 2024 no) y qué instrucciones pegas en la tapa. Cambia entre los reclamos R1, R2 y R3 y mira cómo responde Claude dentro del proyecto. Sin el documento correcto, o sin la instrucción de no inventar, aparece una promesa que nadie autorizó. Abajo ves cuántos reclamos quedaron bien respondidos.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-lab-1

## El conocimiento del proyecto, las instrucciones y la búsqueda automática en documentos grandes (*RAG*, *Retrieval-Augmented Generation*)

Cuando Celia sube la política de cobros y reembolsos, la de visitas técnicas, el aviso de cambios de tarifa y la guía de tono de la empresa (cuatro documentos), Claude puede **leer** esos documentos al responder. Pero un modelo solo puede tener presente una cantidad limitada de texto a la vez: es la ventana de contexto del capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html). ¿Qué pasa cuando los documentos no caben?

Para eso existe la **generación aumentada por recuperación** (**RAG**, *Retrieval-Augmented Generation*). En lugar de leer todo cada vez, Claude **indexa** los documentos (hace un índice, como el de un libro), y ante cada pregunta busca los fragmentos que la responden y trae solo esos. Según la ayuda oficial, el «enhanced project knowledge with RAG» (conocimiento de proyecto mejorado con RAG) está disponible en los planes de pago: cuando el conocimiento se acerca al límite del contexto, Claude pasa al **modo de recuperación** (*retrieval mode*), y eso puede **ampliar la capacidad hasta diez veces** manteniendo la calidad de las respuestas.

*Diagrama: **Documentos pequeños y documentos grandes.** A la izquierda, pocos documentos: caben enteros en el contexto y Claude los lee completos. A la derecha, muchos: se parten en fragmentos, se indexan y, para cada pregunta, se traen solo los relevantes. Debajo, un ejemplo: la pregunta del reclamo R2 busca en el índice de 40 manuales y trae los tres párrafos de la política de visitas. Abajo, la capacidad: hasta diez veces más en planes de pago.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-diagrama-2))

Tres consecuencias prácticas:

1. **No hace falta resumir los documentos antes de subirlos.** Se suben tal cual; Claude los recupera por fragmentos.
2. **Un documento más no siempre mejora la respuesta.** El organigrama del laboratorio no sirve para ningún reclamo: ocupa lugar y puede traer ruido. Se sube lo que se va a consultar.
3. **La búsqueda trae fragmentos, no el documento entero.** Si una respuesta depende del contexto de todo un documento (un contrato largo, por ejemplo), conviene pedirle explícitamente que lo lea completo y verificar la respuesta en el original.

### Práctica (en el navegador): Arma un proyecto pequeño en tu cuenta

Necesitas una cuenta de Claude, con el plan gratuito o con el de tu organización. Usa solo el texto de ejemplo de abajo: no subas documentos de tu empresa.

1. Crea un proyecto nuevo llamado «Atención de prueba» y pega como instrucciones el texto del recuadro «Instrucciones del proyecto» de este capítulo.
2. Guarda el texto de abajo en un archivo `politica-de-visitas.txt` y súbelo como conocimiento del proyecto.
3. Abre un chat dentro del proyecto y pega: «El cliente esperó toda la mañana del 9 de diciembre y el técnico no llegó. Responde.»
4. Repite en un chat fuera del proyecto, con el mismo mensaje y sin pegar la política.

```
Política de visitas técnicas (texto de ejemplo, empresa ficticia)
1. Si el técnico no llega en la franja acordada, la visita se reprograma dentro de 48 horas.
2. Se acredita un valor de US$10 en la próxima factura.
3. Una visita no realizada no se cobra nunca.
```

**Qué observar:** si la respuesta del proyecto cita los 48 horas y los US$10 (están en el documento) y si la del chat sin proyecto inventa otros valores o dice que los consulta. Observa también que no tuviste que repetir las reglas de la tapa en el segundo chat del proyecto.

Al terminar, borra el proyecto de prueba «Atención de prueba» (desde su menú, y confirma que sea el de prueba) y el chat que hiciste fuera del proyecto.

## Compartir un proyecto en Team y Enterprise: ver o editar

En una organización Team o Enterprise, un proyecto **clásico** se puede compartir. Según la ayuda oficial, hay dos niveles de permiso: **«Can view»** (puede ver), que deja ver el contenido y conversar pero no cambiar nada, y **«Can edit»** (puede editar), que deja cambiar las instrucciones y el conocimiento y administrar miembros. Quien crea el proyecto puede compartirlo con personas concretas, en bloque o con toda la organización, y los **Owners** (propietarios, las personas con el rol de administración más alto de la organización) pueden apagar el compartir. Las conversaciones que cada persona abre en el proyecto son suyas.

En la empresa ficticia, Celia comparte «Atención: reclamos» con las 90 agentes como «Can view» y con las 4 supervisoras restantes como «Can edit». Así, las agentes usan las instrucciones y los documentos sin poder cambiarlos, y quien actualiza una política lo hace en un solo lugar. Cuando la política de cobros cambia, se reemplaza el archivo una vez y todas responden con la versión nueva.

*Diagrama: **Ver o editar.** Celia es la creadora del proyecto y elige con quién compartirlo: una persona, un grupo en bloque o toda la organización. Dos niveles: «Can view», que ve y conversa sin cambiar nada (las 90 agentes), y «Can edit», que cambia las instrucciones y el conocimiento y administra miembros (Celia y las 4 supervisoras). Los Owners pueden apagar el compartir; la nueva versión de los proyectos no se comparte.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-diagrama-3))

Hay un detalle que importa mucho en Enterprise: la guía de administración habla de la visibilidad y del compartir de proyectos, y de que la nueva versión es una opción que la organización activa. El capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) muestra esas políticas.

Además, desde el 18 de diciembre de 2026, las organizaciones Enterprise elegibles cuentan con las [etiquetas de proyecto](https://claude.com/changelog/project-tags-is-now-generally-available) (*project tags*): códigos que la organización ya usa, como el de un centro de costo, que se ponen a proyectos, chats y sesiones para ver la mayor parte de su gasto por etiqueta. No cambia nada hasta que un Owner crea la primera etiqueta, y todos en la organización ven sus nombres y valores.

## La nueva versión de los proyectos (beta): una conversación que reparte el trabajo en hilos paralelos en la nube y reemplaza a Dispatch

Celia tiene un problema que el proyecto clásico no resuelve: los tres reclamos son independientes y los escribe uno tras otro. Para eso existe la **nueva versión de los proyectos**, en **beta**. Es otro modo de trabajar, según la ayuda oficial (fuente: [la nueva versión de los proyectos](https://support.claude.com/en/articles/18672918)): describes el trabajo en **una** conversación; Claude arranca un **hilo** (*thread*) por cada pieza, los corre **en paralelo** y te avisa dónde necesita tu decisión. Los hilos comparten las instrucciones del proyecto; los que corren en la nube parten además con sus archivos, sus repositorios y su memoria. Un área llamada **Context** (contexto) junta los archivos que agregas y los que Claude produce. Los hilos en la nube siguen corriendo aunque cierres la computadora.

*Diagrama: **El proyecto nuevo reparte el trabajo.** Celia escribe una sola petición («prepara la respuesta de los tres reclamos de la semana»). Claude abre un hilo por reclamo (R1, R2 y R3) y los corre en paralelo en la nube. Los archivos de Celia y los que Claude produce quedan en Context. Cuando necesita una decisión, avisa. Abajo, la advertencia: es beta, los proyectos nuevos son privados y el administrador decide si se activan.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-diagrama-4))

Lo que hay que saber de la beta, todo de la ayuda oficial:

- **Dónde está.** En beta pública en Team y Enterprise; con despliegue en etapas en Pro, Max y Ultra. No está disponible para organizaciones con HIPAA (*Health Insurance Portability and Accountability Act*, la ley estadounidense de datos de salud), retención cero de datos (*zero data retention*, ZDR), claves de cifrado propias (*CMEK*, *customer-managed encryption keys*), ciertas retenciones personalizadas ni proveedores de nube de terceros como Amazon Bedrock.
- **Quién la activa.** En Enterprise, un Owner la enciende en «Organization settings > Projects» (Configuración de la organización > Proyectos); el interruptor de la organización se llama «Projects». En Team, la activa un Owner o, en las organizaciones elegibles, **desde el 17 de diciembre de 2026 empieza a encenderse sola**, salvo que un administrador elija «Keep disabled» (mantener desactivada) antes. Si se apaga después, los proyectos nuevos quedan de solo lectura y sus tareas programadas se detienen.
- **Qué necesita.** La experiencia unificada (chat y Cowork en una sola conversación) y las sesiones en la nube de Claude Code (el capítulo [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) explica Claude Code). Esto pesa en la empresa ficticia, como se ve más abajo. Para que un hilo corra en tu propia computadora hace falta activar Remote Control, que viene apagado.
- **Privacidad.** Cada proyecto nuevo es **privado** para quien lo crea: no se comparte con otros miembros y no hay forma de compartirlo.
- **Convive con el clásico.** Los proyectos clásicos siguen existiendo y ambos tipos aparecen en la misma lista. Al crear uno, en el diálogo «New project» (nuevo proyecto) un interruptor «Project coordinator» (coordinador de proyecto) está encendido por defecto; apagándolo, se crea uno clásico. Actualizar un clásico a la versión nueva es opcional y por proyecto: el original queda archivado y se puede restaurar, pero lo hecho en el nuevo no vuelve. Normalmente solo puede actualizarlo quien lo creó, y no se puede desde el móvil.
- **Los proyectos se escriben entre sí.** Desde el 22 de diciembre de 2026, en beta y solo en Pro, Max y Ultra, un proyecto puede mandarles mensajes a tus otros proyectos. Es como pasarle una nota a la oficina de al lado: el proyecto «Viaje» le avisa al proyecto «Presupuesto» que cambió el precio del hotel. La primera vez te pide permiso, y eliges **Allow once** (permitir una vez) o **Always allow** (permitir siempre). Se apaga por proyecto, en sus ajustes. Conviene empezar con «permitir una vez», para ver qué información pasa de un proyecto al otro (fuente: [mensajes entre proyectos](https://claude.com/changelog/projects-can-message-each-other)).
- **Lo que aún falta.** Las exportaciones de datos todavía no incluyen la versión nueva.

También reemplaza algo: **Dispatch**, la función que dejaba escribirle a Claude desde el móvil para que trabajara en tu computadora, se **retiró el 11 de diciembre de 2026**, y sus reemplazos oficiales son la nueva versión de los proyectos más Cowork en la nube. Cowork, que delega tareas completas, es el tema del capítulo [17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html).

En la empresa ficticia, el proyecto de Celia es **clásico**, y es además el único que ella puede usar hoy. La versión nueva necesita Claude Code y sus sesiones en la nube, y en la empresa solo los equipos de Desarrollo y de Seguridad y TI (tecnologías de la información) los tienen: Celia no puede usarla. Es un caso **hipotético**: si Irene Castaño se lo activara a su rol, Celia la usaría para trabajos que reparte y revisa ella sola, como los tres reclamos de la semana, pero no para el proyecto que comparte con las agentes, porque el nuevo es privado.

> **Laboratorio interactivo: Clásico o nuevo**
>
> Elige un trabajo de Celia, ajusta cuántas piezas independientes tiene y marca si debes compartir el proyecto y si un Owner activó la nueva versión. Mira cómo lo resuelve cada versión: una pieza tras otra en el clásico y en paralelo en el nuevo, con el tiempo y el uso que gasta cada una. Las unidades son una ilustración del curso, no tiempos medidos.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-lab-2

## Mover tus conversaciones a un proyecto y la memoria propia de cada proyecto

Si ya tienes conversaciones sueltas sobre un tema, la nueva versión permite **moverlas a un proyecto**. Según el registro de cambios del 14 de diciembre de 2026, mover tus propios chats a proyectos privados está en beta para Pro, Max y Ultra (fuente: [mover chats a proyectos](https://claude.com/changelog/move-chats-into-projects)). En la cuenta Enterprise de Celia, no está entre lo que ese anuncio cubre; ella copia lo que necesita a un chat del proyecto.

Además, la ayuda cuenta que algunos proyectos clásicos de Pro, Max y Ultra se están pasando a la versión nueva: no se borra nada, y las instrucciones, los archivos, el historial completo y las tareas programadas se mudan con ellos. Quien usó un proyecto en los últimos 30 días recibe antes un aviso por correo.

**La memoria propia de cada proyecto** ya se vio en el capítulo [6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html): cada proyecto tiene la suya, usa la de la cuenta que viene de chats fuera de proyectos y lo que aprende se queda en el proyecto; con «Use account memory» apagado, el proyecto queda aislado. Las conversaciones del proyecto no se buscan desde otros chats: la búsqueda en chats anteriores respeta esa frontera.

> **En la práctica.** Celia hace un hábito semanal: cada viernes revisa los chats del proyecto «Atención: reclamos», lee la memoria del proyecto y borra lo que ya no aplique, como una regla vieja de compensación. Una política que cambió y sigue en la memoria hace que Claude responda con la regla anterior. Es un hábito del curso: los documentos se reemplazan, la memoria se revisa.

## Comparación: proyecto clásico, proyecto nuevo, memoria y skill

Cuatro maneras de que una pieza de información o un procedimiento se repita sin que lo escribas cada vez. La fila «Para qué sirve» es explicación de este curso.

|  | Proyecto clásico | Proyecto nuevo (beta) | Memoria | Skill |
|---|---|---|---|---|
| Qué es | Carpeta con instrucciones, conocimiento y chats | Una conversación que reparte el trabajo en hilos en la nube | Notas por tema que escribe Claude | Instrucciones y archivos que Claude carga cuando los necesita |
| Quién lo escribe | Tú y tu equipo | Tú; Claude coordina | Claude, o tú con «recuerda esto» | Tú o tu organización |
| Dónde vale | Dentro del proyecto | Dentro del proyecto, en hilos paralelos | En tus conversaciones fuera de proyectos | En cualquier conversación donde sea relevante |
| ¿Se comparte? | Sí, en Team y Enterprise, con «Can view» o «Can edit» | No: es privado | No | Sí: de la organización |
| Estado | Estable | Beta | Estable | Estable |
| Para qué sirve | «Así se responde un reclamo, con estas políticas» | «Prepara estas tres respuestas a la vez» | «Prefiere respuestas cortas» | «Así se escribe una carta de compensación en toda la empresa» |

*Diagrama: **¿Dónde va?** Un árbol: lo que habla de ti y vale siempre va a las instrucciones personales o a la memoria; lo de un tema repetido va al conocimiento de un proyecto; lo que describe cómo trabaja el equipo va a una skill (capítulo 14); y si hay varias tareas que deben correr a la vez, es un proyecto de la nueva versión. Abajo, la regla: lo que se repite en muchas conversaciones va al proyecto, no a cada mensaje.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html#07-diagrama-5))

## Documentación oficial: qué son los proyectos y la nueva versión

- [Qué son los proyectos](https://support.claude.com/en/articles/9517075-what-are-projects): conocimiento, instrucciones, RAG, planes, límites y compartir.
- [Crear y administrar proyectos](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects): los pasos para crearlos y manejarlos.
- [La nueva versión de los proyectos (Team y Enterprise)](https://support.claude.com/en/articles/18672918): cómo funciona, quién la activa y las diferencias con los clásicos.
- [Organizar tareas con proyectos en Claude Cowork](https://support.claude.com/en/articles/14116274-organize-your-tasks-with-projects-in-claude-cowork): los proyectos que usa Cowork.
- [Visibilidad y compartir proyectos en la organización](https://support.claude.com/en/articles/9519189-manage-project-visibility-and-sharing): lo que controla el administrador.

La idea clave: **Lo que se repite en muchas conversaciones va al proyecto, no a cada mensaje.**

### Pruébate

- **¿Qué tres piezas visibles tiene un proyecto clásico y cuál es la cuarta, menos visible?**
  Respuesta: Instrucciones, conocimiento y chats; la cuarta es la memoria propia del proyecto.
- **Los documentos de un proyecto ya no caben en el contexto. ¿Qué hace Claude?**
  Respuesta: En los planes de pago pasa al modo de recuperación: indexa los documentos, busca los fragmentos que responden a la pregunta y trae solo esos, lo que puede ampliar la capacidad hasta diez veces. El modo de recuperación es de los planes de pago.
- **Celia comparte su proyecto con las 90 agentes. ¿Qué permiso les da y por qué?**
  Respuesta: «Can view»: pueden ver el contenido y conversar, pero no cambiar las instrucciones ni el conocimiento. Los cambios los hacen ella y las supervisoras con «Can edit».
- **¿En qué se parece y en qué se diferencia la nueva versión de los proyectos del proyecto clásico?**
  Respuesta: En los dos hay instrucciones y archivos. En la nueva, una conversación reparte el trabajo en hilos paralelos en la nube, junta los archivos en Context, es beta, privada y no se comparte; el clásico es estable y se comparte en Team y Enterprise.
- **¿Qué reemplazó a Dispatch y cuándo se retiró?**
  Respuesta: Se retiró el 11 de diciembre de 2026; sus reemplazos oficiales son la nueva versión de los proyectos y Cowork en la nube.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **índice invertido** y por qué lo usan los buscadores y los sistemas de recuperación de documentos?
   Pista: busca «índice invertido explicado sencillo».
2. ¿Qué es un **embedding** (vector numérico de un texto) y cómo se usa para encontrar fragmentos parecidos a una pregunta?
   Pista: busca «embeddings explicados sin matemáticas».
3. ¿Qué significa que un proceso corra **en paralelo** y por qué no siempre es más rápido?
   Pista: busca «procesamiento en paralelo ley de Amdahl para no técnicos».
4. ¿Qué es la **retención cero de datos** (ZDR) y por qué desactiva funciones como la nueva versión de los proyectos?
   Pista: busca «zero data retention qué significa» en la documentación de Anthropic.

### Para saber más

- [Registro de cambios de Claude (inglés)](https://claude.com/changelog) · para confirmar el estado de la beta
- [«IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [Capítulo 14 de este curso: skills y plugins](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) · curso
- [Capítulo 29 de este curso: administrar la organización](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) · curso
