---
titulo: "Memoria, historial y privacidad de la conversación"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 06 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Memoria, historial y privacidad de la conversación

*Celia Bastidas usa Claude todos los días y se cansa de repetir que prefiere respuestas cortas, que supervisa un centro de atención y que el informe sale los viernes. La memoria de Claude resuelve eso, pero también guarda cosas que Celia no quiere guardar. Este capítulo explica qué recuerda Claude entre conversaciones, cómo se pausa, se reinicia o se apaga, qué hace un chat incógnito, cómo se busca en chats anteriores y cómo se comparte, se borra o se exporta una conversación. Harás dos laboratorios: una semana de conversaciones con la memoria en distintos estados y un compartir con cuidado.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html.

**Celia Bastidas**, supervisora del centro de atención de la empresa ficticia, abre Claude el lunes y escribe lo mismo que escribió el viernes: «Responde corto y con viñetas, que superviso un centro de atención». Hace tres semanas que lo repite. La **memoria** (*memory*) de Claude existe para eso: que la segunda vez no haga falta. Pero la memoria también plantea preguntas que a Celia no le gustan: ¿qué guardó exactamente?, ¿puede ver alguien más esa libreta?, ¿qué pasa si un día habla de algo que no quiere que quede? Este capítulo responde esas preguntas con las reglas de la ayuda oficial, que Celia, como referente de inteligencia artificial (*artificial intelligence*, IA) de su área, necesita saber antes de enseñárselas a sus agentes.

**Actualizado al 26 de diciembre de 2026.** Una advertencia, una sola vez en este capítulo. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana: la documentación vigente manda sobre este texto, y el [registro de cambios](https://claude.com/changelog) dice qué se movió. Lo que no lleva enlace es explicación de este curso. La empresa y las personas son ficticias y los datos, sintéticos.

## La libreta del asistente: la memoria por temas, la revisión en segundo plano y el historial de 30 días

Piensa en un asistente que lleva una **libreta**. No transcribe cada conversación: anota hechos sueltos, uno por tema, para consultarlos cuando haga falta. «Prefiere respuestas cortas con viñetas.» «Supervisa un centro de atención.» Esa libreta es la memoria de Claude.

> **Imagínalo así.** La libreta del asistente. Claude no guarda tus conversaciones enteras en la memoria: anota hechos como entradas separadas, una por tema, y las relee antes de contestarte. Cada tanto, alguien ordena la libreta: junta lo repetido y pasa a un cajón lo que ya no sirve, donde queda 30 días antes de tirarse.

Según la ayuda oficial, la memoria se guarda como **temas individuales** (*topics*) durante las conversaciones, no como resúmenes escritos cuando terminan. Claude anota por su cuenta, y tú puedes pedirle «recuerda esto». Con la memoria encendida, Claude busca y usa solo lo que sea relevante para la conversación en curso. Esto se está desplegando de forma gradual en Pro, Max y Ultra; las cuentas más antiguas pueden tener la versión anterior, la **memoria heredada** (*legacy memory*), que se basaba en un resumen diario. Fuente: [usar la búsqueda y la memoria de Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context).

La libreta se ordena sola. En Pro, Max y Ultra existe una **revisión en segundo plano** (*background review*): Claude enlaza notas relacionadas, junta duplicados y mueve las líneas desactualizadas a una sección llamada «History» (Historial) dentro de la misma nota. No agrega hechos nuevos. Lo que sale de la libreta se conserva hasta 30 días y después se borra; durante 14 días se puede pedir a soporte que lo restaure.

*Diagrama: **La libreta por temas.** Celia dice que prefiere respuestas cortas y que supervisa el centro de atención. Claude anota un tema por hecho. Una revisión en segundo plano une los duplicados y manda lo viejo a «History», donde se conserva hasta 30 días. Abajo, los tres botones de Celia: pausar, reiniciar o apagar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-diagrama-1))

Un detalle útil: las conversaciones **dentro de un proyecto** no usan la memoria de la cuenta de la misma forma. Cada proyecto tiene la suya, y la sección siguiente explica cómo. Las tareas de Cowork en la nube y los chats compartidos tampoco usan la recuperación de memoria. En Free, Pro, Max y Ultra la memoria viene encendida por defecto; en Team y Enterprise la controlan los administradores: los **Owners** (propietarios, las personas con el rol de administración más alto de la organización) deciden si está disponible. En la empresa ficticia, **Irene Castaño**, de seguridad y gobierno, la dejó activada para todo el personal, y el capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) muestra ese interruptor. Si un Owner apaga la memoria de toda la organización, las personas no pueden volver a encenderla y lo que ya estaba guardado no se borra.

El primer laboratorio recorre la semana de Celia. Cada día tiene una conversación; tú decides en qué modo se tuvo y con la memoria de la cuenta en qué estado.

> **Laboratorio interactivo: ¿Qué recuerda Claude?**
>
> Cinco conversaciones de Celia, de lunes a viernes. Elige para cada una si fue un chat normal, uno con la memoria apagada o uno en incógnito, y cambia el estado de la memoria de la cuenta entre encendida y en pausa. A la derecha ves la libreta de memoria y el historial de chats. Prueba también permitir los temas sensibles y reiniciar la memoria.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-lab-1

## Pausar, reiniciar o apagar la memoria; la memoria de cada proyecto y los temas sensibles que no se guardan

La memoria se controla en «Settings > Your Claude» (Ajustes > Tu Claude), con el interruptor «Generate memory from chats» (generar memoria a partir de los chats). A partir de ahí hay cuatro movimientos distintos, y confundirlos es la causa de la mayoría de los sustos:

- **Pausar** (*pause*): Claude conserva lo que ya tiene guardado, pero deja de usarlo y de crear entradas nuevas. Las conversaciones durante la pausa no se agregan después. Al reanudar, vuelven la memoria general y la de temas sensibles.
- **Reiniciar** (*reset*, el botón «Reset memory»): borra **todas** las memorias, incluidas las de los proyectos, de forma permanente. No se deshace. Las conversaciones no se borran.
- **Apagar para un solo chat**: antes de enviar el primer mensaje, en el menú «+» se desactiva «Memory». El chat queda en el historial y otros chats todavía pueden encontrarlo al buscar, pero ese chat no usa ni guarda memoria. Después del primer mensaje ya no se puede cambiar.
- **Apagar todo**: el mismo interruptor «Generate memory from chats».

La diferencia entre «apagar la memoria de un chat» e **incógnito** (siguiente sección) es una de las preguntas más frecuentes: con la memoria apagada, la conversación sigue en tu historial y se puede buscar desde otros chats; en incógnito, no.

**La memoria de cada proyecto.** Cada proyecto tiene su propia memoria. Dentro de un proyecto, Claude usa la memoria de ese proyecto y la de la cuenta que viene de chats fuera de proyectos, pero nunca la de otros proyectos; y lo nuevo que se aprende ahí queda en ese proyecto. Para aislar un proyecto del todo, se apaga «Use account memory» (usar la memoria de la cuenta) en la sección «Memory» de la página del proyecto. El capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html) trata los proyectos.

**Los temas sensibles.** Por defecto, Claude no guarda temas como salud, raza, etnia, religión, política o identidad de género. Para permitirlos, se activa «Include sensitive topics in memory» (incluir temas sensibles en la memoria) en «Settings > Your Claude», o se acepta el aviso que Claude muestra la primera vez que se niega a guardar algo sensible. El cambio rige hacia adelante, no hacia atrás, y cada recuerdo sensible genera un aviso; rechazarlo, o apagar el ajuste, borra lo sensible ya guardado. Y hay información que Claude **nunca** guarda, ni pidiéndoselo: números de documentos de identidad, antecedentes penales, números de cuentas financieras y situación migratoria.

*Diagrama: **Tres estados de una conversación.** Tabla de tres columnas (memoria encendida, memoria apagada en ese chat e incógnito) y cuatro filas: si usa lo que recuerda, si guarda recuerdos nuevos, si queda en el historial y si otros chats pueden buscarla. Con la memoria encendida, las cuatro respuestas son sí. Con la memoria apagada, no, no, sí, sí. En incógnito, las cuatro son no. Abajo, cómo se elige cada estado.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-diagrama-2))

> **En la práctica.** Celia deja la memoria encendida y le enseña a su equipo una regla de dos líneas: lo que sea sobre una persona identificable (un cliente, una agente, su salud) va a un chat en incógnito o no va; lo que sea sobre cómo trabajamos («respuestas cortas, español neutro») sí puede quedar en la memoria. Es una costumbre de equipo, no una función de Claude.

## Importar memoria desde otra IA y exportar la de Claude (experimental)

Si Celia venía usando otro asistente de IA, no tiene por qué empezar de cero. La ayuda oficial describe un camino en tres pasos (fuente: [importar y exportar tu memoria de Claude](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude)):

1. En el otro servicio, se usa el pedido que ofrece la ayuda para que liste sus memorias en un bloque de código, con fechas si las tiene; antes de pegarlo, se pueden quitar los detalles sensibles.
2. En «Settings > Your Claude» (o «Settings > Memory» en el diseño anterior), se elige «Import» (Importar).
3. Se pega el texto y se pulsa «Add to memory» (agregar a la memoria). Claude lo guarda como entradas individuales, que se revisan en el panel de memoria.

*Diagrama: **Importar la memoria de otro asistente y exportar la de Claude.** Léelo de arriba abajo, con una línea de vida por participante: el otro asistente de IA, Celia y Claude. Paso 1: Celia le pide al otro asistente que liste sus memorias. Paso 2: este las devuelve en un bloque de código, con fechas. Paso 3: Celia quita lo sensible. Paso 4: pega el texto en «Import» y pulsa «Add to memory». Paso 5: Claude guarda entradas individuales que Celia revisa en «Manage». Pasos 6 y 7, al revés: Celia pide la memoria de Claude y guarda el texto en un archivo. A la derecha, las fases.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-diagrama-6))

Para **exportar** la memoria de Claude, se entra a «Settings > Your Claude» y se pulsa «Manage» (Administrar) junto a «Your memory» (tu memoria), o se le pide a Claude en un chat que escriba sus memorias tal cual y se guarda el resultado en un archivo. Hay una skill integrada llamada `import-memory` que automatiza parte del camino; las **skills** (*skills*, instrucciones que Claude carga cuando las necesita) son el tema del capítulo [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html).

Dos cautelas de la ayuda. La primera: Claude se centra en temas de trabajo, así que puede no conservar detalles personales importados que no tengan que ver con el trabajo; se pueden agregar a mano. La segunda: la función es **experimental** y está en desarrollo activo, y Claude puede no incorporar siempre lo que le importas. Está disponible en todos los planes, en la web y en Claude Desktop; las organizaciones Enterprise con la memoria heredada no pueden importar.

## La búsqueda en chats anteriores y su interruptor

Además de la libreta de temas, Claude puede **buscar en tus conversaciones pasadas**. No es lo mismo: la memoria es una nota corta que Claude lee antes de responder; la **búsqueda en chats anteriores** (*chat search*) es una consulta que Claude hace, cuando hace falta, al historial real, y aparece en la conversación como una llamada a una herramienta. Si Celia escribe «retoma lo que acordamos del reclamo R1», Claude puede ir a buscar esa conversación.

Según la ayuda, está en Pro, Max, Ultra, Team y Enterprise, en la web, el escritorio y el móvil. Busca en los chats fuera de proyectos; las conversaciones de un proyecto quedan limitadas a ese proyecto. Los chats en los que Claude usó cuentas vinculadas de Personal Finance (finanzas personales, una función beta solo para Estados Unidos del capítulo [12](https://aaramirez.github.io/funcionalidades-de-claude/12-voz-movil-y-escritorio.html)) no se buscan. Se apaga con «Search and reference chats» (buscar y referenciar chats) en «Settings > Your Claude» (Ajustes > Tu Claude; «Settings > Capabilities», Ajustes > Capacidades, en el móvil). Ese mismo interruptor controla si **Duet**, el agente proactivo del capítulo [19](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html), puede mirar tus chats pasados. En la mayoría de las organizaciones Team y Enterprise creadas desde el 8 de diciembre de 2026 viene encendido por defecto.

*Diagrama: **Cuatro formas de darle contexto a Claude.** Cuatro columnas: las instrucciones personales (las escribes tú y valen siempre), la memoria por temas (la escribe Claude y se usa sola), la búsqueda en chats anteriores (Claude la hace cuando hace falta y se ve como una llamada) y el conocimiento de un proyecto (archivos e instrucciones que valen solo dentro del proyecto). Abajo, la idea: una conversación nueva empieza con lo que aplique de las cuatro.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-diagrama-3))

## Los chats incógnito: qué no se guarda y qué no se puede hacer en ellos

Un **chat incógnito** (*incognito chat*) es una conversación temporal. Se inicia con el ícono del fantasma, arriba a la derecha, fuera de un proyecto; ves un borde negro y la etiqueta «Incognito chat» arriba a la izquierda, y se cierra con la «x». Según la ayuda (fuente: [usar chats incógnito](https://support.claude.com/en/articles/12260368-use-incognito-chats)), no se guarda en el historial ni en la memoria, Claude no lo busca después y tampoco se usa para entrenar el modelo. Al empezar uno, Claude no usa tu memoria existente ni alimenta la futura, aunque sí conoce la información de tu perfil, como tus preferencias de estilo. El resumen mensual deja afuera su contenido, aunque cuenta el tiempo que pasaste.

Hay límites que se deben conocer antes de depender de él:

- No se puede convertir en un chat normal ni guardarlo en el historial; una vez cerrado, no se vuelve a abrir.
- No está disponible dentro de proyectos.
- En la experiencia nueva, Claude no puede crear archivos ni ejecutar código en un chat incógnito (el capítulo [8](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html) explica esas funciones).
- Los cierres no son un borrado inmediato: los chats incógnito cerrados se conservan 30 días por defecto, y en Enterprise ese plazo puede ser mayor según la **retención personalizada** de la organización.
- En Team y Enterprise, los Owners ven los chats incógnito en las exportaciones de datos de la organización, y en Enterprise entran en la Compliance API (la interfaz de cumplimiento).

Es decir: incógnito es privacidad **frente a tu propia memoria y tu historial**, no invisibilidad frente a la organización. En la cuenta de la empresa, lo que se escribe sigue regido por las políticas de retención que decida el administrador; el capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) explica esas políticas y qué pasa con los datos según el plan.

### Práctica (en el navegador): Compara un chat normal con uno en incógnito

Usa una cuenta gratuita de Claude (plan Free) o la de tu organización. Pon solo datos inventados: nada de tu empresa ni de personas reales. Si la cuenta es tuya, borra al final lo que hayas guardado.

1. En un chat normal escribe: «Soy supervisora de un centro de atención ficticio y prefiero respuestas cortas con viñetas. Recuérdalo.»
2. Abre «Settings > Your Claude» y mira en la memoria (con «Manage») si apareció un tema nuevo y con qué texto.
3. Abre un chat en incógnito (ícono del fantasma) y pregunta: «¿Qué recuerdas de mí?». Después escribe «Mi nombre ficticio es Marta». Cierra el chat.
4. Abre un chat normal y pregunta: «¿Qué sabes de Marta?». Mira si lo dice, y revisa de nuevo la memoria.
5. Al terminar, borra solo lo que creaste: en «Manage» elimina la entrada de prueba (la de las respuestas cortas) y, en la barra lateral, borra el chat normal de prueba. No uses «Reset memory»: borra **toda** la memoria de la cuenta, no solo la de prueba.

**Qué observar:** que lo dicho en el chat normal aparece como un tema aparte, que el chat en incógnito no usó esa memoria ni dejó nada después, y que el chat incógnito cerrado no se puede reabrir. Observa también si tu plan muestra la opción de apagar la memoria de un solo chat en el menú «+».

## Compartir una conversación con personas o con un enlace público, renombrar, borrar y exportar tus datos; el resumen mensual

**Compartir con personas.** En todos los planes se puede compartir una conversación con personas concretas: «Share» (compartir) arriba a la derecha, y en «People with access» (personas con acceso) se escriben sus correos. Según la ayuda (fuente: [compartir un chat con personas concretas](https://support.claude.com/en/articles/16762496-share-a-chat-with-specific-people)), lo que ven es una **instantánea** (*snapshot*) de solo lectura tomada en ese momento, con los mensajes y los artefactos hasta ahí y tu nombre como quien compartió. Lo que escribas después no se ve hasta que pulses «Update shared chat» (actualizar el chat compartido). La invitación sirve solo para el correo indicado y vence a los 30 días si no se abre. Quien recibe no puede editar el chat. Tampoco puede continuarlo ni descargar sus archivos, con una excepción que la ayuda menciona: en Team y Enterprise, los miembros de tu organización pueden, en algunos casos, abrir los archivos del chat y continuarlo por su cuenta. Los archivos adjuntos no se ven si el compartir salió de la organización. Compartir no está todavía en la app móvil, aunque quien recibe puede abrir el enlace en cualquier dispositivo.

**El enlace público.** En los planes individuales (Free, Pro, Max y Ultra) existe además el **enlace público**: cualquiera que lo tenga ve la instantánea (fuente: [compartir y dejar de compartir chats](https://support.claude.com/en/articles/10593882-share-and-unshare-chats)). Se apaga cambiando «Public» (público) por «Private» (privado), o en «Settings > Privacy > Shared chats». Borrar la conversación original desactiva el enlace y borra las copias. La ayuda advierte que la instantánea puede incluir cifras de cuentas vinculadas de Personal Finance.

**En Team y Enterprise** las reglas cambian: el compartir queda por defecto **dentro de la organización**; las invitaciones a personas de fuera exigen que un administrador active «Share chats externally» (compartir chats hacia afuera), que viene apagado; y **no hay enlaces públicos**. Si se apaga el compartir externo, el acceso de los de fuera se pierde y no vuelve al reactivarlo. Y quien es de la organización y abre el chat puede continuarlo por su cuenta: conviene tenerlo presente antes de compartir. La opción de compartir con «Anyone at [tu organización]» (cualquiera en tu organización) existe cuando el administrador lo permite.

*Diagrama: **Cómo se comparte una conversación.** La conversación de Celia se convierte en una instantánea de solo lectura. A la izquierda, el plan individual: invitación por correo y enlace público. A la derecha, Team y Enterprise: dentro de la organización, y a personas de fuera solo si el administrador activa «Share chats externally»; no hay enlace público. Abajo, las precauciones antes de compartir.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-diagrama-4))

> **Laboratorio interactivo: Compartir con cuidado**
>
> Elige el plan (individual u organización) y con quién compartes: una persona del equipo, una de fuera, toda la organización o cualquiera con el enlace. Activa o apaga el permiso del administrador, marca si la conversación tiene datos de un cliente y si escribes más mensajes después de compartir. Mira quién puede verla, qué ve y cómo se apaga.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-lab-2

**Renombrar y borrar.** En la web, se pasa el puntero por la conversación en la barra lateral, se pulsa «⋮» y se elige «Rename» (renombrar) o «Delete» (borrar); borrar pide una segunda confirmación. Según la ayuda (fuente: [renombrar y borrar conversaciones](https://support.claude.com/en/articles/8230524)), la conversación desaparece de tu historial de inmediato y se borra de los sistemas internos de Anthropic en un plazo de hasta 30 días. Los proyectos y los datos de la cuenta no se tocan.

**Exportar tus datos.** En la web o en Claude Desktop, «Settings > Privacy > Export data» (Ajustes > Privacidad > Exportar datos). No se puede desde las apps de iOS ni Android. El enlace llega por correo, solo sirve con la sesión iniciada y **vence a las 24 horas** (a veces sirve una sola vez), así que conviene bajarlo enseguida. La exportación incluye las conversaciones, los datos de la cuenta y la lista de tus artefactos con un enlace a cada uno, y no incluye los archivos originales que subiste ni el texto de los artefactos. Está en Free, Pro, Max y Ultra; en Team y Enterprise, los miembros exportan solo si un Owner activó «Allow members to export their own data» (permitir que los miembros exporten sus datos) (fuente: [exportar tus datos de Claude](https://support.claude.com/en/articles/9450526-export-your-claude-data)).

*Diagrama: **Qué se puede hacer con una conversación.** Un menú de cuatro acciones, no un proceso con orden. Renombrar para encontrarla, borrar (también quita la instantánea compartida), exportar (Settings > Privacy > Export data, enlace por correo que vence en 24 horas, sin los archivos que subiste) y el resumen mensual (requiere memoria; existe en Free, Pro, Max y Ultra, no en Team ni Enterprise). Un recuadro dice qué trae la exportación y otro qué hace falta en Team y Enterprise.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html#06-diagrama-5))

**El resumen mensual** (*monthly recap*). Es una mirada a cómo usaste Claude: en qué temas trabajaste, cuándo lo usas y dónde podrías probar algo nuevo. Requiere que la memoria esté encendida, existe en Free, Pro, Max y Ultra (no en Team ni Enterprise) y funciona en la web, el escritorio y el móvil, con despliegue gradual (fuente: [ver tu resumen mensual](https://support.claude.com/en/articles/15672559-see-your-monthly-recap)). No tiene interruptor propio: sigue al de la memoria. Una prudencia sobre la región: el artículo de ayuda dice que está en todas las regiones, pero un resumen del registro de cambios la limita a Estados Unidos; si no lo ves, esa puede ser la razón, y manda lo que diga la documentación vigente. **Celia, que trabaja en un plan Enterprise, no lo tiene**; quien use una cuenta personal sí.

### Práctica (en el navegador): Lee las reglas de tu plan para compartir y exportar

No necesitas cuenta. Abre la ayuda [Compartir un chat con personas concretas](https://support.claude.com/en/articles/16762496-share-a-chat-with-specific-people) y [Exportar tus datos de Claude](https://support.claude.com/en/articles/9450526-export-your-claude-data).

1. Anota qué cambia entre un plan individual y Team o Enterprise al compartir una conversación.
2. Anota cuánto dura un enlace de exportación y qué archivos no incluye.
3. Escribe una frase con la fecha de hoy y qué harías con una conversación que contiene datos de un cliente.

**Qué observar:** que las reglas dependen del plan y del administrador, no solo de ti, y que la instantánea no se actualiza sola. Observa también si alguna regla cambió desde la fecha de este capítulo.

## Comparación: memoria, búsqueda en chats, instrucciones personales y conocimiento de un proyecto

Las cuatro formas de que Claude «sepa» algo de antes se parecen y no son lo mismo. La fila «Para qué sirve» es explicación de este curso; el resto sigue la documentación oficial.

|  | Instrucciones personales | Memoria | Búsqueda en chats anteriores | Conocimiento de un proyecto |
|---|---|---|---|---|
| Quién lo escribe | Tú | Claude, o tú con «recuerda esto» | Nadie: son tus chats | Tú: archivos e instrucciones |
| Cuándo se usa | En todas las conversaciones | Sola, cuando es relevante | Cuando Claude lo necesita; se ve como una llamada | Dentro de ese proyecto |
| Dónde se ve y se controla | «Settings > Your Claude» | «Settings > Your Claude > Manage» | Interruptor «Search and reference chats» | Página del proyecto |
| Qué no entra | — | Temas sensibles (salvo que los permitas) y datos que nunca se guardan | Chats de incógnito y de Personal Finance | Chats de otros proyectos |
| Para qué sirve | «Escribe en español» | Tu rol, tus preferencias | «Retoma lo que acordamos» | Las políticas de reclamos |

Ninguna reemplaza a las otras. Lo que cambia es **quién la mantiene**: las instrucciones, tú; la memoria, Claude; el proyecto, tu equipo. En el capítulo [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html) se suma una quinta: la skill.

## Documentación oficial: memoria y búsqueda en chats, incógnito, compartir y exportar

- [Usar la búsqueda y la memoria de Claude](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context): memoria por temas, revisión, pausar y reiniciar, proyectos y temas sensibles.
- [Importar y exportar tu memoria](https://support.claude.com/en/articles/12123587-import-and-export-your-memory-from-claude): los tres pasos de importación y cómo sacar la memoria de Claude (experimental).
- [Usar chats incógnito](https://support.claude.com/en/articles/12260368-use-incognito-chats): qué no se guarda, límites y reglas para Team y Enterprise.
- [Compartir un chat con personas concretas](https://support.claude.com/en/articles/16762496-share-a-chat-with-specific-people): instantáneas, invitaciones y reglas de la organización.
- [Compartir y dejar de compartir chats](https://support.claude.com/en/articles/10593882-share-and-unshare-chats): el enlace público y cómo apagarlo.
- [Exportar tus datos de Claude](https://support.claude.com/en/articles/9450526-export-your-claude-data): qué incluye, cuánto dura el enlace y las reglas de Team y Enterprise.
- [Renombrar y borrar conversaciones](https://support.claude.com/en/articles/8230524): cómo se hace y cuánto tarda el borrado interno.
- [Ver tu resumen mensual](https://support.claude.com/en/articles/15672559-see-your-monthly-recap): requisitos, planes y cómo se apaga.

La idea clave: **La memoria ayuda, pero se decide qué recuerda: lo sensible va en incógnito o no va.**

### Pruébate

- **Celia pausa la memoria el miércoles y la reanuda el viernes. ¿Qué pasa con las conversaciones del miércoles al jueves?**
  Respuesta: Durante la pausa Claude conserva lo ya guardado pero no lo usa ni crea entradas nuevas, y esas conversaciones no se agregan después, aunque se reanude. Quedan en el historial como cualquier chat.
- **¿Qué diferencia hay entre apagar la memoria de un chat y abrir uno en incógnito?**
  Respuesta: Con la memoria apagada, el chat no usa ni guarda memoria, pero queda en el historial y otros chats pueden buscarlo. En incógnito no queda en el historial, ni en la memoria, ni se busca desde otros chats; y no se puede reabrir.
- **Un día Celia le pide a Claude que recuerde un número de cuenta bancaria de ejemplo. ¿Lo guarda?**
  Respuesta: No. Hay datos que Claude nunca guarda, ni pidiéndoselo: números de documentos de identidad, antecedentes penales, números de cuentas financieras y situación migratoria. Los temas sensibles como la salud tampoco se guardan, salvo que se permita.
- **¿Por qué un chat incógnito no es invisible para la organización?**
  Respuesta: Porque en Team y Enterprise los Owners lo ven en las exportaciones de datos y se retiene 30 días o más según la política de la organización; en Enterprise, además, entra en la Compliance API. Incógnito protege frente a tu memoria y tu historial.
- **Celia comparte una conversación y después escribe tres mensajes más. ¿Los ve quien recibió el enlace?**
  Respuesta: No. Ve una instantánea del momento de compartir; los mensajes nuevos no se ven hasta que Celia pulse «Update shared chat».

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **retención de datos** y por qué una empresa puede decidir conservar o borrar conversaciones?
   Pista: busca «política de retención de datos qué es y por qué se aplica».
2. ¿Qué es la **minimización de datos** como principio de privacidad?
   Pista: busca «principio de minimización de datos para no técnicos».
3. ¿Qué diferencia hay entre **anonimizar** y **seudonimizar** un dato personal?
   Pista: busca «anonimización frente a seudonimización».
4. ¿Qué es el **cifrado en tránsito y en reposo** y por qué importa cuando se exporta o se comparte un archivo con datos de personas?
   Pista: busca «cifrado en tránsito y en reposo explicado para no técnicos».

### Para saber más

- [Registro de cambios de Claude (inglés)](https://claude.com/changelog) · para ver qué cambió esta semana
- [«Protección de datos»: qué es un dato personal y cómo se protege](https://aaramirez.github.io/proteccion-de-datos/) · curso hermano
- [«IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [Capítulo 30 de este curso: datos, retención y entrenamiento](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) · curso
