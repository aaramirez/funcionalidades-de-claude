---
titulo: "Claude en el equipo: Meetings y Claude Tag en Slack"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 16 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude en el equipo: Meetings y Claude Tag en Slack

*Celia Bastidas, supervisora del centro de atención de la empresa de servicios ficticia, ya no le pide cosas a Claude a solas: lo etiqueta en el canal de Atención de Slack y todo el equipo ve qué hace. Y Óscar Lizarazo, de finanzas, lo invita a su reunión de seguimiento en Google Meet. Este capítulo explica Claude Meetings (beta) y Claude Tag, qué guardan, cuánto cuestan, quién los activa y qué cambia cuando Claude trabaja para un grupo. Harás un laboratorio con una reunión simulada.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html.

Hasta ahora, Claude era una conversación entre una persona y el asistente. En este capítulo, Claude entra a lugares donde hay más gente. **Celia Bastidas**, supervisora del centro de atención de la empresa de servicios ficticia (90 agentes, unos 40.000 contactos al mes), escribe en el canal de Atención de Slack: «@Claude, resume los reclamos de cobro duplicado de esta semana». La respuesta aparece en el hilo, y la ve el equipo de Atención (95 personas en el grupo). Y **Óscar Lizarazo**, de finanzas, invita a Claude a la reunión de seguimiento del presupuesto 2027, en Google Meet, para que tome notas y deje las tareas por escrito.

**Actualizado al 26 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Los datos de la empresa son ficticios.

## Un integrante más del equipo, visible para todos

Cuando Claude trabaja a solas con una persona, lo que pasa es privado. Cuando trabaja en un canal o en una llamada, cambia algo: **todos ven que está ahí, ven qué le piden y ven qué responde**. Las dos funciones de este capítulo (Claude Meetings y Claude Tag) comparten esa característica, y de ella salen las reglas: quién puede invitarlo, qué guarda y qué no, quién paga, y quién ve los resultados.

> **Imagínalo así.** Un compañero nuevo en la oficina. Un asesor que te atiende a puerta cerrada puede equivocarse sin que nadie se entere. Un compañero sentado en la reunión, o escribiendo en el canal de todos, está a la vista: cualquiera ve lo que hizo, lo corrige y sabe qué papeles tiene en la mano. Por eso las reglas del equipo importan: a un compañero nuevo se le dice a qué reuniones puede entrar y a qué archivos puede acceder.

En la empresa de la historia, **Irene Castaño** (seguridad y gobierno) activó Claude Tag en dos canales de Slack, Atención y Desarrollo, con un límite de gasto de la organización de **US$500 al mes**. Claude Meetings está activado para Finanzas y Seguridad y TI (tecnologías de la información), no para Atención.

## Claude Meetings (beta): se une a Google Meet, toma notas, responde y crea documentos

**Claude Meetings** (*reuniones con Claude*) está en **beta**, en los planes Team y Enterprise, y funciona con **Google Meet**. Según la documentación oficial (fuente: [usar Claude Meetings](https://support.claude.com/en/articles/18325154-use-claude-meetings)), Claude se une a la llamada como un participante visible, con su ficha de estado, y puedes hablarle por voz o escribirle en el chat de Meet. Lo que responde en el chat de la llamada lo ve cualquiera de los participantes.

**Cómo entra.** Hace falta que el **conector de Google Calendar** esté habilitado por un **Owner** (propietario de la organización, quien la administra). Después, la persona que organiza elige la reunión y pulsa **Add Claude** (Agregar a Claude), o activa **Auto-join** (unión automática) en Settings > Capabilities > Meetings; los Owners no pueden forzar la unión automática por los demás.

**Qué hace.** Escucha, responde preguntas, crea **documentos, pizarras y presentaciones** que se adjuntan a la página de la reunión, y puede usar tus conectores (por ejemplo, buscar un dato en Slack) con el permiso de cada persona que se lo pide; la primera vez te pide permiso. Se puede pausar o quitar a Claude en cualquier momento. Una reunión puede durar hasta ocho horas.

**Qué guarda y qué no.** Guarda la **transcripción**, el **resumen** y las **descripciones de lo que se comparte en pantalla**. **No guarda el audio.** Después de la reunión queda una página con las notas, las tareas y lo que Claude creó, y llega un correo de resumen a los miembros de tu organización que estaban invitados.

*Diagrama: **Qué se ve y qué se guarda.** A la izquierda, la llamada en Google Meet: las personas, Claude como participante visible con su ficha de estado y un aviso en el chat; lo que Claude escriba allí lo ve toda la llamada. A la derecha, la página de la reunión, que solo ve la organización: transcripción en vivo, notas con resumen y tareas, y lo que Claude creó. Abajo, a la izquierda, lo que se guarda (transcripción, resumen y descripciones de pantalla) y, a la derecha, lo que no se guarda (el audio).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html#16-diagrama-1))

*Diagrama: **Antes, durante y después.** Antes: conectar Google Calendar (lo habilita un Owner), elegir la reunión y pulsar «Add Claude» o activar la unión automática. Durante: hablarle o escribirle en el chat de Meet, pedirle documentos, pizarras o presentaciones, dejar que use conectores con permiso de cada persona, y poder pausarlo o quitarlo; se queda hasta ocho horas. Después: la página de la reunión con resumen, tareas, transcripción y lo creado; un correo de resumen a los miembros invitados de la organización; y en un chat normal se puede preguntar por reuniones pasadas. Nota al pie: solo Google Meet, solo Team y Enterprise, y en beta.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html#16-diagrama-2))

**Los invitados externos.** Si hay alguien de otra empresa, manda un ajuste del administrador: **Meetings with external guests** (reuniones con invitados externos). Si no está permitido, Claude no entra o se retira de la llamada. Si está permitido, Claude escucha pero **no responde por el chat**, y los invitados externos **no reciben** la página de la reunión ni el correo de resumen. En Team viene permitido de partida; en Enterprise, un Owner debe activarlo.

**Costo.** Según la documentación, los documentos y las pizarras que crea Claude en las reuniones son **gratis hasta el 10 de febrero de 2027**; el uso de herramientas conectadas cuenta en el consumo de la persona que lo pidió.

> **Laboratorio interactivo: La reunión de seguimiento**
>
> Una reunión simulada de Óscar con Claude. Cambia lo que está listo antes (el conector, la invitación, un invitado externo y la política) y lo que pasa durante (pedir un documento, pedir un dato a Slack, pausar a Claude) y mira qué hace Claude, qué se guarda, quién recibe el resumen y qué consume. Prueba con invitado externo y política «no permitidas», y luego «permitidas».
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html#16-lab-1

> **En la práctica.** **La reunión de seguimiento del presupuesto.** Óscar agrega a Claude a la reunión del lunes. Durante la llamada le pide «anota las tareas con responsable» y, más tarde, «prepara un documento con las tres decisiones». Al terminar, la página de la reunión tiene la transcripción, el resumen, las tareas y el documento; Celia, invitada, recibe el correo de resumen como miembro de la organización. Si hubiera estado un proveedor externo en la llamada y el administrador permitiera invitados externos, Claude habría escuchado, pero no habría respondido por el chat ni enviado nada al proveedor.

## Claude Tag: se le escribe a @Claude en un canal o mensaje directo

**Claude Tag** (*etiquetar a Claude*) es Claude en **Slack**, para los planes Team y Enterprise. Reemplazó a «Claude en Slack» desde el 3 de agosto de 2026 y está disponible de forma general, sin etiqueta de beta. Cualquier persona puede escribir **@Claude** en un canal, en un hilo o en un mensaje directo, y también usar el panel del asistente de IA (inteligencia artificial) de Slack. Claude responde ahí mismo, y en un canal lo ve todo el canal.

Un rasgo práctico: cuando Claude trabaja en una tarea, la documentación explica que lo hace en un **entorno aislado temporal** (*sandbox*): se crea cuando empieza la conversación, guarda el código o los archivos con los que trabaja, y se descarta cuando la conversación queda inactiva. No trabaja en tu computadora (fuente: [Claude Tag, visión general](https://claude.com/docs/claude-tag/overview)). Tag parte sin acceso propio a tus sistemas externos: el administrador conecta los servicios, y los miembros pueden dejar que Claude use sus propios conectores para sus pedidos.

**Elegir el esfuerzo en un hilo.** Desde el 19 de diciembre de 2026, en Slack puedes mencionar a Claude con **`!effort`** y un nivel, por ejemplo `!effort xhigh`, para fijar cuánto se esfuerza en ese hilo. El **esfuerzo** (*effort*) es cuánto razona Claude antes de responder: más esfuerzo puede dar respuestas más trabajadas, pero tarda más y consume más (el [capítulo 3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html) lo explica; fuente: [novedades de la semana](https://claude.com/changelog/also-shipped-december-14-2026)). Como Tag se cobra por uso, conviene subirlo solo cuando la tarea lo pide.

**Memoria por canal.** Claude Tag recuerda según el lugar: tiene memoria por canal, y los Owners pueden ver, editar o borrar esa memoria (fuente: [qué recuerda Claude Tag](https://claude.com/docs/claude-tag/users/memory.md)). Las conversaciones de Slack y las de la web no aparecen en el historial de la otra.

*Diagrama: **De un mensaje a una respuesta en el hilo, y cuánto cuesta.** Una persona escribe «@Claude, resume los reclamos de la semana» en el canal de Atención; Claude Tag trabaja con identidad propia y memoria por canal; responde en el hilo, que ve todo el canal. Debajo, quién paga: las menciones en canales y los mensajes directos de grupo se cobran a la organización; los mensajes directos uno a uno, a la cuenta de Claude de la persona. Al pie, una barra con el límite de gasto de la organización del ejemplo, US$500 al mes, con alertas al 75 % (US$375) y al 90 % (US$450), y el aviso de que al llegar al tope el trabajo nuevo se rechaza.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html#16-diagrama-3))

## Rutinas programadas en Slack y cómo se cobra Tag

Tag puede trabajar sin que nadie lo etiquete cada vez: la documentación habla de tareas programadas, de vigilar un canal y de disparadores (fuente: [proactividad de Claude Tag](https://claude.com/docs/claude-tag/users/proactivity.md)). Las tareas programadas de Tag se ven en una página de actividad: Organization settings > Claude Tag > Activity.

**Cuánto cuesta.** Agregar Claude a Slack no suma un cobro por asiento. Se cobra **por uso**: el trabajo en canales, hilos y mensajes directos de grupo se descuenta de un saldo de la organización, bajo un **límite de gasto** que fija un Owner; los mensajes directos uno a uno de una persona con cuenta de Claude conectada corren por su propia cuenta. Hay un tope para toda la organización y se pueden poner límites por canal. Las alertas llegan al **75 %** y al **90 %** del límite: la del límite de la organización se publica en Slack y se envía por correo a quienes administran la facturación. Si se llega al tope, el trabajo nuevo **se rechaza**.

En la empresa de la historia el límite es de **US$500 al mes**: la alerta del 75 % llega a los **US$375** y la del 90 % a los **US$450**. Con dos canales activos, Atención y Desarrollo, Irene mira la pantalla de uso por canal y ajusta los límites si uno de los canales gasta mucho más que el otro.

### Práctica (en el navegador): Calcula las alertas de un límite de gasto

No necesitas cuenta. Abre la guía [Poner un límite de gasto a Claude Tag](https://claude.com/docs/claude-tag/admins/set-spend-limit.md).

1. Anota qué pasa cuando el uso llega al límite.
2. Con un límite imaginario de US$800 al mes, calcula en qué cifras llegan las alertas del 75 % y del 90 %. (Respuesta de comprobación: US$600 y US$720.)
3. Anota si un mensaje directo uno a uno cuenta en el límite de la organización.

**Qué observar:** que Tag se cobra por uso y no por asiento, y que el límite se pone antes de que alguien empiece a usarlo, no después del susto de la factura.

## Quién lo activa y quién lo puede usar en Team y Enterprise

*Diagrama: **Quién activa y quién usa, en Team y Enterprise.** Una tabla de dos columnas. Meetings, estado de partida: en Team activado (el Owner puede apagarlo), en Enterprise apagado (el Owner lo activa). Meetings, para quién: en Team para la organización; en Enterprise para todos o para parte, con roles personalizados. Tag, quién puede etiquetar: en Team, cualquiera de los espacios de Slack conectados o solo miembros de la organización; en Enterprise, solo roles con acceso a Claude Tag. Tag, quién lo configura: el Primary Owner (el propietario principal de la organización) o un Owner; en Enterprise se delega con «Claude Tag Admin». Invitados externos: en Meetings, permitidos de partida en Team y a activar por un Owner en Enterprise. Al pie: ninguno está en Free, Pro, Max ni Ultra.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/16-meetings-y-tag.html#16-diagrama-4))

**Meetings.** En Team viene **activado** de partida y el Owner puede apagarlo; en Enterprise viene **apagado** y el Owner lo activa para todos o para ciertos roles. Se administra en Organization settings > Products > Claude Meetings. Tiene tres ajustes de administrador: quién puede usarlo, si se permiten invitados externos y si se permite usar los conectores de cada miembro dentro de las reuniones. No está disponible con retención cero de datos (ZDR, *zero data retention*), con HIPAA (*Health Insurance Portability and Accountability Act*, la ley de EE. UU. sobre datos de salud) ni con claves gestionadas por el cliente (CMEK, *customer-managed encryption keys*).

**Tag.** Lo configura un Owner. En Team se elige quién puede etiquetar a Claude: cualquiera de los espacios de Slack conectados o solo los miembros de la organización. En Enterprise, solo los roles con acceso a Claude Tag; los roles personalizados necesitan la capacidad «Claude Tag in Slack», y el permiso **Claude Tag Admin** permite delegar la configuración. Hay también un ajuste para los **invitados de Slack**: «Allow Claude to respond to guests», con tres opciones (restringir, que es la de partida; solo en el canal; permitir).

En la empresa de la historia, Irene eligió Tag para dos canales y Meetings solo para dos grupos: Finanzas y Seguridad y TI. Por eso Celia, que supervisa Atención, usa Tag pero no Meetings; cuando Óscar la invita a una reunión, ella la sigue como invitada de la organización.

### Prompt para la IA: Resumir un canal antes de la reunión

```
@Claude, resume lo que se habló en este canal esta semana sobre reclamos de cobro duplicado (R1): cuántos casos aparecieron, qué respuesta se dio y qué quedó pendiente. Termina con tres preguntas que me convendría hacer en la reunión de mañana. Si algo no está claro en el canal, dilo en vez de suponerlo.
```

### Práctica (en el navegador): Ubica cada ajuste en una de las dos funciones

No necesitas cuenta. Abre la ayuda [¿Qué es Claude Tag?](https://support.claude.com/en/articles/15594475-what-is-claude-tag) y la de [Claude Meetings](https://support.claude.com/en/articles/18325154-use-claude-meetings).

1. Anota cuál de las dos viene activada de partida en Team y cuál apagada en Enterprise.
2. Anota el ajuste de invitados externos de cada una: cómo se llama y cuál es su valor de partida.
3. Anota una diferencia entre cómo se cobra Tag y cómo se cobran los documentos de Meetings.

**Qué observar:** que las dos funciones tienen interruptores del administrador separados y que ninguna está en los planes individuales.

## Comparación: Meetings, Tag, una conversación compartida y un proyecto de equipo

|  | Meetings | Claude Tag | Conversación compartida | Proyecto de equipo |
|---|---|---|---|---|
| **Dónde ocurre** | En la llamada de Google Meet | En un canal, hilo o mensaje directo de Slack | En claude.ai, con un enlace | En claude.ai, con archivos e instrucciones comunes |
| **Quién ve a Claude** | Todos los de la llamada | Todos los del canal | Quienes tengan acceso al enlace, según cómo se comparta | Los miembros del proyecto |
| **Qué guarda** | Transcripción, resumen y descripciones de pantalla; no el audio | Memoria por canal (los Owners la ven y la borran) | La conversación compartida | Los archivos y las instrucciones del proyecto |
| **Cómo se paga** | Incluido en el plan; documentos y pizarras gratis hasta el 10-02-2027 | Por uso, con límite de gasto de la organización | Incluido en el plan | Incluido en el plan |
| **Planes** | Team y Enterprise (beta) | Team y Enterprise | Según el plan | Según el plan |
| **Ideal cuando** | Hay una reunión y se necesitan notas y tareas | El equipo ya conversa en Slack y quiere ayuda a la vista | Compartir un resultado ya hecho | Muchas personas trabajan el mismo tema con los mismos documentos |

La regla de elección: si el trabajo ocurre **en una llamada**, Meetings; si ocurre **en un canal**, Tag; si ya está hecho y solo hay que **mostrarlo**, una conversación compartida; si se va a **repetir con los mismos documentos**, un proyecto de equipo (capítulo 7).

## Documentación oficial: Claude Meetings y Claude Tag

- [Usar Claude Meetings](https://support.claude.com/en/articles/18325154-use-claude-meetings): cómo se une a la reunión, qué guarda, ajustes de administrador e invitados externos.
- [Claude Meetings en beta (registro de cambios)](https://claude.com/changelog/claude-meetings-beta): el anuncio de la beta.
- [¿Qué es Claude Tag?](https://support.claude.com/en/articles/15594475-what-is-claude-tag): qué hace, planes, memoria, cobro y quién puede etiquetar.
- [Claude Tag: visión general](https://claude.com/docs/claude-tag/overview): dónde corre, cobro y límites de gasto, y cómo empezar como administrador o usuario.
- [Seguridad y datos de Claude Tag](https://claude.com/docs/claude-tag/concepts/security-and-data.md): el modelo de seguridad y qué puede restringir un administrador.

La idea clave: **Cuando Claude trabaja para un grupo, todo el grupo sabe que está ahí y qué guarda.**

### Pruébate

- **¿Qué guarda Claude Meetings de una reunión y qué no?**
  Respuesta: Guarda la transcripción, el resumen y las descripciones de pantalla; no guarda el audio.
- **¿Qué pasa si hay un invitado externo y la opción de invitados externos está permitida?**
  Respuesta: Claude escucha, pero no responde por el chat; los invitados externos no reciben la página de la reunión ni el correo de resumen. Si no está permitida, Claude no entra o se retira.
- **¿Cómo se cobra Claude Tag?**
  Respuesta: Por uso, no por asiento: el trabajo en canales y mensajes directos de grupo se descuenta de un saldo de la organización, bajo un límite de gasto que fija un Owner; los mensajes directos uno a uno corren por la cuenta de la persona.
- **¿Cuándo llegan las alertas con un límite de US$500 al mes?**
  Respuesta: Al 75 % (US$375) y al 90 % (US$450); al llegar al tope, el trabajo nuevo se rechaza.
- **¿Por qué Celia usa Tag pero no Meetings?**
  Respuesta: Porque la organización activó Tag para los canales Atención y Desarrollo, y Meetings solo para Finanzas y Seguridad y TI.
- **¿Qué recuerda Claude Tag y quién lo controla?**
  Respuesta: Tiene memoria por canal; los Owners pueden ver, editar o borrar esa memoria.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **Google Meet** y en qué se diferencia de otras herramientas de videollamada?
   Pista: busca «Google Meet qué es».
2. ¿Qué es un **espacio de trabajo de Slack** (*workspace*) y qué diferencia hay entre un canal público, uno privado y un mensaje directo?
   Pista: busca «Slack canales públicos y privados».
3. ¿Qué leyes o políticas internas piden avisar a los participantes de una reunión que se está transcribiendo?
   Pista: busca «consentimiento grabación de reuniones» en tu país.
4. ¿Qué es un **entorno aislado** (*sandbox*) en informática y por qué se usa?
   Pista: busca «sandbox seguridad informática».

### Para saber más

- [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso hermano
- [«Adopción de IA»](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
