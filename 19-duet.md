---
titulo: "Duet: el agente que se adelanta"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 19 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Duet: el agente que se adelanta

*Germán Toledo, jefe de técnicos, es una de las diez personas del piloto de Duet en la empresa ficticia. Duet no espera a que le pidan algo: cada mañana le dice qué necesita su atención, revisa su correo y su calendario cada pocas horas, prepara borradores y le pregunta antes de lo importante. Este capítulo explica cómo funciona, qué hace solo y qué pregunta, dónde está disponible, por qué en Enterprise es una beta privada y en qué se parece y se distingue de Cowork. Harás un laboratorio y tres prácticas con la documentación oficial.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html.

**Germán Toledo** coordina a los técnicos en la calle de la empresa ficticia (datos inventados): 120 técnicos, unas 9.000 visitas al mes. Su día empieza antes de llegar a la oficina, con el correo de los proveedores y los mensajes de Slack de los jefes de zona. La empresa entró a la **beta privada de Duet para Enterprise** con un piloto de **10 personas**, y Germán es una de ellas. Duet es distinto de lo que viste hasta ahora: no es una conversación a la que tú le pides cosas, sino un asistente que te escribe primero.

**Actualizado al 21 de diciembre de 2026.** Una advertencia, una sola vez: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026, Claude cambia cada semana y la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Lo marcado como «explicación del curso» o «inferencia» no es una afirmación de Anthropic.

## El asistente que llega antes que tú y te dice qué necesita tu atención

Una asistente de oficina muy buena deja sobre tu escritorio, antes de que llegues, una nota con lo que hay que mirar hoy, y ya adelantó lo que podía: dejó un borrador de respuesta, anotó una reunión. Cuando necesita que decidas algo, te lo marca, y no firma nada importante sin preguntarte. Eso es **Claude Duet** (*Duet*, el agente proactivo de trabajo de Anthropic).

> **Imagínalo así.** La asistente que se adelanta. Con una pregunta (chat) esperas la respuesta; con un encargo (Cowork) esperas el resultado; con Duet, la asistente ya dejó la nota sobre tu escritorio. Y como buena asistente, tiene un límite: lo importante te lo pregunta.

La página oficial lo define como una app donde le escribes a Claude como a una persona. Puede **empezar trabajo antes de que se lo pidas**, usa tus aplicaciones conectadas, te avisa cuando necesita algo y **pregunta antes de las acciones importantes**. Corre en **su propia computadora en la nube**, así que sigue trabajando después de que cierras la app, y reutiliza la **memoria, las skills y los conectores** de tu cuenta de Claude. Salió de *research preview* (vista previa de investigación) el **10 de diciembre de 2026**, y desde entonces no hay lista de espera en los países compatibles. En la empresa ficticia, que es Enterprise, sigue siendo una **beta privada** (*private beta*: una prueba cerrada, a la que se entra por solicitud y no abriendo un interruptor): según la página oficial, se pide al equipo de cuentas o al de ventas de Anthropic, y por eso la empresa empezó con un piloto de 10 personas.

## El resumen de la mañana y la revisión de tus apps cada pocas horas

Cada mañana, Duet envía el **resumen de la mañana** (*morning brief*): un repaso de tu día y de tus prioridades. A veces ya empezó los primeros pasos, como dejar borradores de respuesta para que los revises. Durante el día revisa tus aplicaciones conectadas **cada pocas horas**, avanza trabajo y retoma los hilos que se quedaron detenidos. Un resumen de ejemplo para Germán, inventado para el curso:

> Buenos días, Germán. Tres cosas para hoy. 1. El proveedor de repuestos avisó por correo que 2 de los 12 pedidos se demoran un día. Dejé un borrador de respuesta para que lo revises. 2. Tienes la reunión con proveedores por Google Meet a las 15:00 y no tiene agenda. ¿Quieres que prepare una? 3. Un jefe de zona preguntó en Slack por una visita reasignada. Necesito que me digas si respondo yo.

Dos límites que la documentación declara: Duet **no monitorea en tiempo real**: revisa a intervalos y puede pasar por alto algo urgente; y puede leer mal un hilo o juzgar mal la urgencia, así que **se revisan los borradores y las solicitudes de aprobación** antes de confirmar. Además, el trabajo en segundo plano (el resumen y las revisiones) cuenta para el **límite semanal** de tu plan, aunque no para el límite de 5 horas; el [capítulo 2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) explica los límites. Para gastar menos se puede apagar el resumen o las revisiones, detener las rutinas o pausar todo el trabajo en segundo plano («Pause all scheduled tasks»).

*Diagrama: **Un día con Duet.** Una línea de tiempo de izquierda a derecha. En la mañana, llega el resumen con las prioridades y borradores ya empezados. Durante el día, cada pocas horas, Duet revisa las aplicaciones conectadas y avanza el trabajo. Cuando necesita una decisión, te avisa y espera tu aprobación. Al terminar un trabajo grande, lo deja en la pestaña «Make». Debajo, una banda dice que el trabajo en segundo plano cuenta para el límite semanal.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html#19-diagrama-1))

## El hilo principal, los canales por tema y las pestañas de tareas y de trabajos terminados

La app se organiza en cuatro piezas:

- El **hilo principal** (*main thread*) es una conversación continua: Duet retoma donde la dejaste.
- Los **canales** (*channels*) son conversaciones separadas por tema o flujo de trabajo, por ejemplo uno para proveedores y otro para la reunión semanal. Todos comparten la misma memoria.
- La pestaña **Tasks** (tareas) es una lista de pendientes compartida entre tú y Duet: tareas activas, guardadas para después e historial. Las que necesitan tu respuesta aparecen resaltadas; si agregas o aceptas una tarea sugerida, empieza al instante, y Duet avisa en el hilo principal cuando termina o necesita una decisión.
- La pestaña **Make** (hacer) guarda el trabajo grande ya terminado, como archivos que revisas y editas: informes de investigación, modelos financieros, presentaciones o tableros.

*Diagrama: **La app por dentro.** En el centro, el hilo principal. A su alrededor, tres canales por tema (proveedores, reunión semanal, zona norte), todos unidos por una banda de memoria compartida. A un lado, las pestañas «Tasks» (lista de pendientes compartida) y «Make» (trabajos terminados). Arriba, el rincón «Settings > Rules» con las reglas permanentes, y abajo, la computadora y el navegador en la nube donde Duet trabaja.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html#19-diagrama-2))

## Su computadora y su navegador en la nube, las reglas permanentes y lo que siempre pregunta antes

Duet trabaja en **su propia computadora en la nube**, con su navegador, de modo parecido al navegador en la nube del [capítulo 18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html): puedes **tomar el control** cuando hace falta, por ejemplo para iniciar sesión. No ve los archivos de tu computadora, salvo los que le adjuntes, y en la app de Mac, las carpetas y aplicaciones que le permitas (en Team y Enterprise, un propietario debe habilitarlo antes).

Cuando un sitio pide contraseña, la escribes en un formulario aparte que la envía al navegador sin pasar por el chat. Desde el 18 de diciembre de 2026 puedes además [guardar ese inicio de sesión](https://claude.com/changelog/saved-logins-for-browser-tasks) (*saved logins*) para que Claude lo use la próxima vez. Está en beta, se despliega poco a poco en los planes Pro, Max y Ultra de Estados Unidos, así que no llega a la empresa ficticia. Por defecto la contraseña queda protegida con tu **llave de acceso** (*passkey*, la huella, el rostro o el bloqueo de tu equipo) y apruebas cada entrada. Con «Always allow», Claude puede entrar sin preguntarte casi siempre, y en ese caso Anthropic guarda la clave que permite abrir la contraseña. Algunos inicios de sesión no se pueden guardar, entre ellos los de muchos bancos. La [ayuda sobre inicios de sesión guardados](https://support.claude.com/en/articles/19073289) añade que en la app de Duet para Android todavía no funcionan.

Las **reglas permanentes** (*standing rules*) le dicen qué pasos puede dar sin preguntarte. Se cambian hablándole o en «Settings > Rules» (Ajustes > Reglas). Importante: las reglas **no quitan** las aprobaciones de las acciones de mayor riesgo. Según la página oficial:

| Acción | Qué hace Duet |
|---|---|
| Guardar un borrador de correo; agregar un evento al calendario sin invitados | Lo hace sin preguntar |
| Enviar un correo desde tus cuentas conectadas | Pide tu aprobación |
| Pagar | Siempre pide aprobación, también si hay una regla o una rutina; cada compra usa una tarjeta de un solo uso, limitada al monto aprobado |
| Escribir a tus sesiones, tareas o proyectos | Pregunta, salvo que elijas «Always allow» (permitir siempre) |
| Operar valores en bolsa, mover dinero entre cuentas, entrar a la cuenta de otra persona | Nunca, ni con aprobación |

La aprobación llega como una tarjeta con la opción «Allow once» (permitir una vez). Sobre **borrar**, que el temario menciona, la página oficial que se leyó no lo trata de forma específica: solo dice que Duet pregunta antes de las acciones importantes en general. Ante la duda, se asume que pregunta, y se mira la página vigente.

*Diagrama: **Qué hace solo, qué pregunta y qué nunca hace.** Tres columnas. La primera, «Lo hace solo»: guardar un borrador de correo, agregar un evento sin invitados, el resumen de la mañana y las revisiones. La segunda, «Te pregunta»: enviar correos, pagar con una tarjeta de un solo uso, escribir a tus sesiones o tareas. La tercera, «Nunca»: operar valores, mover dinero entre cuentas, entrar a la cuenta de otra persona. Debajo, una frase: las reglas no quitan las aprobaciones de mayor riesgo.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html#19-diagrama-3))

El laboratorio recorre una semana de Germán: cada día trae el resumen y tres situaciones. Ajusta las reglas y mira qué hace Duet solo, qué te pregunta y qué se niega a hacer.

> **Laboratorio interactivo: Una semana con Duet**
>
> Elige un día de la semana y mira lo que Duet encuentra en el correo, el calendario y Slack (todo simulado). Activa o apaga las reglas permanentes (borradores y eventos sin invitados, que Duet puede hacer solo) y pausa el trabajo en segundo plano; enviar correos y pagar siempre preguntan, y mover dinero nunca se hace. Cada situación sale como «lo hace solo», «te pregunta» (con tarjeta «Permitir una vez» o «No»), «nunca» o «en pausa». La lectura suma la semana: cuántas cosas hizo solo, cuántas aprobaste y cuántas se negó a hacer. Es un esquema del curso, no la interfaz real.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html#19-lab-1

### Práctica (en el navegador): Haz la lista de lo que Duet pregunta y de lo que nunca hace

No necesitas cuenta de Claude. Abre la página oficial [Primeros pasos con Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) (en inglés) y busca las secciones «Choose when Claude Duet asks first», «Work with projects, Claude Code, and Cowork» y «Limitations».

1. Copia las dos cosas que Duet hace sin preguntar y las que siempre pregunta (enviar correo, pagar y escribir a tus sesiones, tareas o proyectos).
2. Anota las tres cosas que no hará ni con aprobación.
3. Escribe una regla permanente que le darías a Duet para el correo de proveedores de Germán y una que no le darías nunca.

**Qué observar:** que las reglas amplían lo que Duet hace solo, pero no quitan las aprobaciones de las acciones de mayor riesgo; y que la página no dice nada específico sobre borrar. Anota la fecha de la página: manda sobre este capítulo.

## Duet en iOS, Android, la web y la app de Mac; pagos con tarjeta de un solo uso (en algunos países)

Duet se usa en **iPhone, Android, la app de Mac y la web** en `claude.ai/duet`. La **app de Duet para Mac** (*Claude Duet for Mac*) es para Mac con chip Apple y macOS 26.5 o posterior. Tiene su propia ventana, llamadas de voz (con el atajo Control + Comando + T), acceso a Calendario y a Recordatorios (en Estados Unidos), acceso a las carpetas que permitas, el uso de la computadora en beta y apagado por defecto, y control de tu Mac desde el móvil.

Los **pagos** merecen su propia línea. Duet puede pagar con **Link** (la cartera digital de Stripe, una empresa de pagos) o con **Shop Pay** (la cartera de Shopify, una plataforma de tiendas en línea): ambas generan una tarjeta de un solo uso limitada al monto que aprobaste. Son para los planes Pro, Max y Ultra, y **solo en algunos países**: según la [ayuda oficial](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) leída el 26 de diciembre de 2026, Shop Pay está en Estados Unidos, y Link, en Estados Unidos, Brasil, Canadá, Japón, México y Singapur. En los demás países, o en una cuenta de empresa, el pago lo sigue haciendo una persona.

*Diagrama: **Dónde está Duet.** Dos grupos de cajas. Superficies: iPhone, Android, la web `claude.ai/duet` y la app de Mac (con chip Apple y macOS 26.5 o posterior). Planes: Pro, Max, Ultra y Team incluyen Duet sin costo extra; Free no; Enterprise, beta privada por ventas. Debajo, la disponibilidad por país: 153 países según dónde se factura el plan, y no en Reino Unido, Suiza ni el Espacio Económico Europeo, donde hay lista de espera.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html#19-diagrama-4))

## Disponibilidad: planes, países y Enterprise en beta privada; lo que todavía no hace

**Planes.** Pro, Max, Ultra y Team **incluyen Duet sin costo adicional**; usa los límites de tu plan. Free no es elegible. En **Team**, Duet tiene que estar activado para la organización: en la mayoría de los países compatibles viene encendido y un propietario puede apagarlo (algunas organizaciones, por ejemplo las que tienen apagada la salida a la red, no se encienden automáticamente). En **Enterprise** es una **beta privada** que se solicita al equipo de cuentas o a ventas (así lo dice la página oficial). La página oficial de Duet no describe controles de administración propios para Enterprise: lo que decide la empresa ficticia sobre el piloto es una decisión de Irene Castaño, y el [capítulo 29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) muestra la consola.

**Países.** 153, según **dónde se factura tu plan de pago**; no están los planes facturados en el Reino Unido, Suiza ni el Espacio Económico Europeo, donde hay lista de espera. (Un sitio de terceros que aún diga «solo Estados Unidos y con lista de espera» está desactualizado: de ahí la regla del curso de confiar en la fecha de la página oficial.)

**Modelo y esfuerzo.** Desde el 21 de diciembre de 2026, en Pro, Max y Ultra eliges el modelo y el esfuerzo en los ajustes (*Settings*) de Duet, y en Team si los ajustes de tu organización lo permiten ([anuncio](https://claude.com/changelog/choose-claude-duet-model-on-more-plans)); la ayuda de Duet dice que en Enterprise ocurre lo mismo que en Team. La elección vale para el chat y las tareas que tú inicias: el resumen de la mañana, las revisiones y las tareas programadas usan los valores por defecto de Duet. Los modelos que ves dependen de tu plan y de tu organización, y Claude Fable está en Max, Ultra y casi todos los asientos Team Premium. Los trabajos grandes, Fable y el esfuerzo alto gastan los límites más rápido (el [capítulo 3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html) explica los modelos).

**Lo que todavía no hace**, según la página oficial:

- No llama por teléfono ni manda mensajes de texto a otras personas.
- No opera valores, no mueve dinero entre cuentas y no entra a la cuenta de otra persona, ni con aprobación.
- No usa «Personal Finance» (finanzas personales).
- No ve los archivos de tu computadora, salvo los que adjuntes o, en la app de Mac, las carpetas que permitas.
- No puede escribir a los proyectos clásicos (la página oficial lo dice así); sí puede trabajar con los demás proyectos, con sesiones de Claude Code y con tareas de Cowork, y pregunta antes de escribirles, salvo que elijas «Always allow».
- No usa por completo algunos conectores (en Slack, por ejemplo, tiene funciones limitadas).
- **Se puede equivocar**: puede leer mal un hilo o juzgar mal una urgencia.

### Práctica (en el navegador): Comprueba si Duet está disponible para ti y desde cuándo

No necesitas cuenta. Abre la página [Claude Duet](https://claude.com/product/claude-duet) y la entrada del registro de cambios [Duet sale de la vista previa](https://claude.com/changelog/claude-duet-out-of-research-preview).

1. Anota la fecha en que Duet salió de *research preview* y qué dice sobre la lista de espera.
2. En la página de ayuda de Duet, busca la lista de países y mira si el tuyo aparece, y en qué plan estarías.
3. Busca en la web una nota o video de terceros sobre Duet y compara su fecha con la de la página oficial.

**Qué observar:** si lo que dice un tercero coincide con la fecha y las condiciones oficiales. Cuando no coinciden, manda la página oficial con fecha.

## Comparación: Duet frente a Cowork y a las tareas programadas

No existe una página oficial de Anthropic que compare Duet con Cowork. Lo que sigue es una **inferencia del curso** a partir de lo que dicen las páginas de cada producto: en Cowork **tú das una meta** dentro de una conversación y Claude la ejecuta; Duet es **otra app**, con su propia computadora en la nube, que **se adelanta**. Una tarea programada es el punto medio: repetida, pero sin iniciativa.

|  | Cowork (encargo) | Tarea programada | Duet |
|---|---|---|---|
| Quién inicia | Tú, con una meta | El reloj, a la hora fijada | Duet, también sin que se lo pidas |
| Dónde vive | En la conversación del Claude unificado | En la página «Scheduled» | En su propia app: iPhone, Android, Mac y web |
| Dónde corre | La nube; lo local, con Claude Desktop abierto | La nube, o tu computadora si usa carpeta | Su propia computadora en la nube |
| Qué te entrega | Un archivo terminado | Un resultado por corrida | Resumen diario, avisos, borradores y trabajos en «Make» |
| Cómo le pones límites | Modo de permiso, carpetas y el pedido | Las instrucciones y el modo de la tarea | Reglas permanentes y aprobaciones |
| Planes | Pro, Max, Ultra; Team y Enterprise con el Claude unificado | Todos los de pago | Pro, Max, Ultra, Team; Enterprise en beta privada |
| En el caso de la empresa | Germán no tiene Cowork (su grupo, Técnicos, no lo tiene activado); para Celia: «Arma el informe de esta semana» | Para Celia: «Cada lunes a las 9:00, arma el informe». Germán no la tiene: las tareas programadas son de Cowork | Germán, en el piloto: el resumen de las 7:00 que ya trae un borrador. Celia no está en el piloto |

*Diagrama: **Quién da el primer paso.** Tres carriles horizontales. En Cowork, el primer paso es tuyo: escribes una meta y Claude la ejecuta. En la tarea programada, el primer paso es del reloj: a la hora fijada la tarea corre sola. En Duet, el primer paso es del agente: te escribe, adelanta trabajo y se detiene donde hace falta tu aprobación. Una nota dice que esta comparación es una inferencia del curso, no una afirmación de Anthropic.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/19-duet.html#19-diagrama-5))

Para elegir entre todos los caminos del curso, el [capítulo 32](https://aaramirez.github.io/funcionalidades-de-claude/32-que-uso-para-que.html) los pone lado a lado.

## Documentación oficial: Claude Duet y Duet para Mac

- [Primeros pasos con Claude Duet](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet): qué es, el resumen de la mañana, reglas, aprobaciones, planes, países, modelo y esfuerzo, límites y lo que no hace.
- [Guardar inicios de sesión para que Claude entre por ti](https://support.claude.com/en/articles/19073289): dónde funciona, los dos modos de permiso y qué se guarda.
- [Instalar y usar Claude Duet para Mac](https://support.claude.com/en/articles/18942477-install-and-use-claude-duet-for-mac): requisitos, ventana propia, voz, carpetas y uso de la computadora.
- [Página de producto de Claude Duet](https://claude.com/product/claude-duet): presentación y enlaces para empezar.
- [Duet sale de la vista previa de investigación](https://claude.com/changelog/claude-duet-out-of-research-preview): la entrada del registro de cambios.
- [Fin de la lista de espera de Duet](https://claude.com/blog/claude-duet-waitlist-lifted): el anuncio en el blog.
- [Claude Duet (artículo de recursos)](https://claude.com/resources/articles/claude-duet): explicación del producto.
- [Seguridad, privacidad y protección en Duet](https://claude.com/resources/articles/claude-duet-safety-privacy-and-security): cómo se tratan los datos y qué salvaguardas tiene.

La idea clave: **Un agente proactivo se configura con reglas claras de qué puede hacer solo y qué tiene que preguntar.**

### Pruébate

- **¿Qué distingue a Duet de una conversación común con Claude?**
  Respuesta: Que se adelanta: te manda un resumen cada mañana, revisa tus aplicaciones conectadas cada pocas horas, retoma hilos detenidos y empieza trabajo sin que se lo pidas. Corre en su propia computadora en la nube y sigue trabajando aunque cierres la app.
- **Según la página oficial, ¿qué hace Duet sin preguntar y qué siempre pregunta?**
  Respuesta: Sin preguntar: guardar un borrador de correo o agregar un evento al calendario sin invitados. Siempre pregunta antes de enviar correo desde tus cuentas y antes de cualquier pago, incluso con una regla o dentro de una rutina.
- **¿Qué no hará Duet ni siquiera con aprobación?**
  Respuesta: Operar valores en bolsa, mover dinero entre cuentas y entrar a la cuenta de otra persona.
- **¿Por qué la empresa ficticia usa Duet en un piloto de 10 personas y no en toda la plantilla?**
  Respuesta: Porque en Enterprise Duet es una beta privada que se pide a ventas, y la página oficial no describe controles de administración para Enterprise. La decisión del piloto es de Irene; Germán es una de las 10 personas.
- **¿Cuál es la diferencia entre Duet y una tarea programada de Cowork?**
  Respuesta: En la tarea programada el reloj da el primer paso y repite una instrucción fija. En Duet el agente decide qué mirar y cuándo avisarte, con reglas y aprobaciones. Es una inferencia del curso, no una afirmación oficial.
- **¿Quién puede elegir el modelo y el esfuerzo de Duet, y a qué se aplica la elección?**
  Respuesta: Pro, Max y Ultra, y Team y Enterprise si la organización lo permite. Se aplica al chat y a las tareas que tú inicias; el resumen, las revisiones y las tareas programadas usan los valores por defecto.
- **¿Qué pasa con los límites de uso cuando Duet trabaja en segundo plano?**
  Respuesta: Ese trabajo (el resumen y las revisiones) cuenta para el límite semanal del plan, aunque no para el de 5 horas; los trabajos grandes, Fable y el esfuerzo alto gastan más.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un **agente** de inteligencia artificial y en qué se diferencia de un asistente que solo responde?
   Pista: busca «agente de IA qué es explicación para no técnicos» y mira el curso «Agentes personales».
2. ¿Qué es una **tarjeta virtual de un solo uso** y por qué limita el daño si se filtra?
   Pista: busca «tarjeta virtual de un solo uso cómo funciona».
3. ¿Qué es el **Espacio Económico Europeo** y por qué algunos productos de IA llegan allí más tarde?
   Pista: busca «Espacio Económico Europeo países» y «AI Act de la Unión Europea resumen».
4. ¿Qué significa **chip Apple** (*Apple silicon*) y cómo se sabe si tu Mac lo tiene?
   Pista: busca «cómo saber si mi Mac tiene chip Apple».

### Para saber más

- [«Agentes personales»: cómo se construye un agente propio](https://aaramirez.github.io/agentes-personales/) · curso hermano
- [«IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [«IA generativa»: cómo funciona un modelo de lenguaje](https://aaramirez.github.io/ia-generativa/) · curso hermano
