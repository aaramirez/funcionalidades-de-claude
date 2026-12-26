---
titulo: "Artefactos: páginas y aplicaciones que se tocan"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 09 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Artefactos: páginas y aplicaciones que se tocan

*Celia Bastidas armó con Claude un panel de contactos de la semana y quiere que lo vean sus cuatro compañeras supervisoras. Germán Toledo, por su lado, pidió convertir un artefacto en una app de escritorio que le avise de las órdenes de trabajo, y le tocó a Irene Castaño, de seguridad y gobierno, decidir qué se permite, en especial si la app puede tocar las carpetas y los programas del equipo. Este capítulo recorre lo que un artefacto es en la aplicación de Claude, con quién se comparte, qué datos guarda, cómo usa a Claude y tus conectores, cómo se instala como app y qué permisos pide, y cómo se retira. Harás dos laboratorios: una matriz de permisos y un esquema de quién ve qué.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html.

**Irene Castaño**, de seguridad y gobierno en la empresa de servicios ficticia (800 empleados, 150.000 clientes, datos todos sintéticos), administra Claude en la organización. Esta semana le llegaron dos solicitudes sobre el mismo tipo de objeto: **Celia Bastidas**, supervisora del centro de atención, quiere compartir con otras cuatro supervisoras un panel que armó con Claude, y **Germán Toledo**, jefe de técnicos, pidió instalar como app de escritorio una herramienta que le avise cuando llegue una orden de trabajo. Los dos hablan de **artefactos** (*artifacts*), y Irene tiene que decidir qué se les permite.

**Actualizado al 21 de diciembre de 2026.** Una advertencia que vale para todo el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, así que manda la documentación vigente y el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Los nombres de botones y menús van en inglés, tal como aparecen en la interfaz, con su traducción la primera vez.

## La conversación y lo que queda servido en la mesa

Piensa en un restaurante. La conversación con Claude es la cocina: ahí pides, corriges y pruebas. El **artefacto** es el plato que sale a la mesa y se queda a tu lado: algo que puedes mirar, tocar, llevarte y mostrarle a otra persona sin volver a la cocina.

> **Imagínalo así.** La conversación es la cocina y el artefacto es el plato servido en la mesa. En la cocina se habla; en la mesa se come. Un plato bueno se puede llevar a otra mesa, y uno malo se puede devolver, pero no se prepara dos veces la misma receta si ya está servida.

Según la ayuda de Anthropic, un artefacto es contenido que Claude hace y que tú le mostrarías a otra persona: un documento, una presentación, un diseño, un tablero, un diagrama o una herramienta pequeña e interactiva. Se abre **al lado de la conversación**, y puedes editarlo, volver a él y compartirlo. Claude suele crear uno cuando el contenido es sustancial (más de unas 15 líneas), autocontenido y probablemente reutilizable. Hay artefactos en todos los planes (Free, Pro, Max, Ultra, Team y Enterprise), también en Claude Code en los planes que lo incluyen, y crear o editar artefactos en el chat exige tener activada la capacidad «Create and edit files» (crear y editar archivos) en los ajustes o en los ajustes de la organización.

**Dónde se guardan.** Todo lo que haces queda en la página de artefactos (`claude.ai/artifacts`). En la web y en la app de escritorio, para Free, Pro, Max y Ultra, esa página se llama «Your library» (tu biblioteca) y tiene una pestaña «Artifacts» desde la que ves, ordenas y creas artefactos nuevos a partir de **plantillas** (*templates*). Lo creado antes del 16 de septiembre de 2026 es un **artefacto antiguo** (*legacy artifact*): sigue funcionando y puede publicarse o compartirse, pero ya no se pueden crear más de ese tipo. En el celular puedes pedir diseños, presentaciones y documentos, verlos en la pestaña «Artifacts» y editarlos; cambiar cómo se comparten exige la web o el escritorio.

*Diagrama: **De la conversación a la biblioteca.** A la izquierda, la conversación con Claude. En el centro, el artefacto abierto al lado, con las siete plantillas debajo (Docs, Slides y Design, estables según la ayuda y activadas por defecto, aunque la etiqueta varía entre fuentes; Data, para tableros con datos de la empresa, en los planes de pago; Sheets y Whiteboards, estables en todos los planes; Motion, estable solo en Team y Enterprise) y, aparte, 3D Builds, en beta en Pro, Max y Ultra. A la derecha, la biblioteca «Artifacts» donde queda guardado todo. Una nota recuerda que un artefacto empieza privado. Es un esquema, no la interfaz real.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-diagrama-1))

Las plantillas y su estado, al 21-12-2026 (los capítulos [10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) y [11](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html) las explican una por una):

| Plantilla | Planes | Estado |
|---|---|---|
| Docs, Slides y Design | Todos | Estable según la ayuda y activadas por defecto (la etiqueta varía entre fuentes: ver capítulos 10 y 11) |
| Data (**Claude Data**: tableros y relatos con datos de la empresa) | Pro, Max, Ultra, Team y Enterprise | Estable (consultas certificadas y compartir en vivo, solo Team y Enterprise) |
| Sheets y Whiteboards | Todos, incluido Free (ahí las pizarras no se comparten) | Estable desde el 17-12-2026, en despliegue gradual |
| Motion | Solo Team y Enterprise | Estable desde el 17-12-2026 |
| 3D Builds (diseñar objetos en 3D; [capítulo 11](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html)) | Pro, Max y Ultra | Beta |

En Enterprise, Sheets, Whiteboards y Motion se activan por defecto el 6 de enero de 2027, salvo que un propietario haya guardado otro ajuste.

Un artefacto que no viene de una plantilla (una herramienta interactiva, un tablero hecho a mano, un juego) es la forma más libre y es la que el curso hermano trata a fondo. Para el vocabulario de las partes de una página (tarjeta, selector, pestañas), el curso «Anatomía de una página web» ([aaramirez.github.io/anatomia-de-una-pagina-web](https://aaramirez.github.io/anatomia-de-una-pagina-web/)) es el diccionario.

En la empresa de Irene, los artefactos están activados para todos, pero con una regla: **ninguno se comparte con un enlace público fuera de la organización**. Los dos pedidos de esta semana se deciden con esa regla.

## Compartir: ver, comentar y editar, dentro y fuera de la organización, y el enlace público

Un artefacto **empieza privado**: solo lo ve quien lo creó. Para compartirlo eliges un alcance y un nivel de acceso. Lo que cada plan permite lo explica con detalle el [capítulo 3 del curso hermano](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html); aquí va lo que necesita una administradora:

| Plan | Cómo puede compartir |
|---|---|
| Free | Solo documentos, presentaciones y hojas, por enlace, y la cuenta debe tener al menos 30 días |
| Pro, Max y Ultra | Por enlace y por invitación a personas concretas por correo (beta) |
| Team | Con la organización, por enlace y por invitación |
| Enterprise | Lo de Team, más compartir con grupos |

Los **niveles de acceso** (*access levels*) son cuatro. **Viewer** (lector) lee el artefacto y sus comentarios y puede exportar casi todos los documentos. **Commenter** (comentarista) suma comentar. **Contributor** (colaborador, solo Team y Enterprise) puede cambiar los **datos guardados** del artefacto, pero no el artefacto, y solo existe en artefactos con datos compartidos. **Editor** puede cambiarlo todo.

Sobre el **enlace público** hay cuatro detalles que casi nadie conoce:

- La mayoría de los artefactos compartidos por enlace se abren sin cuenta de Claude, pero los documentos más antiguos y todas las hojas piden iniciar sesión, y quien llega por el enlace solo puede ver.
- Quien está fuera de la organización o no inició sesión ve una versión reducida: lo que usa a Claude o a las aplicaciones conectadas no funciona para esa persona, y no puede comentar.
- Un artefacto que se conecta a otros sitios web, o que tiene archivos subidos que aún no se aprobaron, no se puede compartir por enlace.
- En Team y Enterprise, compartir por enlace exige que esté activado «External sharing» (compartir con el exterior), salvo que un propietario lo permita para un artefacto concreto.

Lo que decide la organización: los **propietarios** (*Owners*) controlan si se permite compartir fuera y si se permiten invitaciones por correo a personas de fuera (en Team vienen activadas y en Enterprise, apagadas), pueden quitar el acceso externo a un artefacto y pueden dejar de compartir artefactos de la organización desde los ajustes de administración. Cuando se invita a gente de fuera, hay un máximo de 50 personas por artefacto (contando invitaciones pendientes y aceptadas) y cada invitación pendiente vence a los 30 días. Una organización con configuración compatible con HIPAA (*Health Insurance Portability and Accountability Act*, la ley estadounidense de privacidad de datos de salud) no puede compartir por enlace ni invitar al exterior.

El caso de Celia se resuelve fácil: sus cuatro compañeras están dentro de la organización, así que basta «cualquiera en la organización» o una invitación a cada una, con nivel **Viewer** o **Commenter**. Lo que Irene no permite, y la política del curso refleja, es el enlace público.

> **Laboratorio interactivo: ¿Quién lo ve?**
>
> Cambia el alcance con que Celia comparte su panel (solo ella, personas invitadas, toda la organización o el enlace), el nivel de acceso y la versión (la 1, o la 2 con la pestaña «Por agente»), y mira qué ve cada una de cinco personas. Activa y desactiva «Compartir fuera de la organización» para ver por qué la política de Irene bloquea el enlace público.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-lab-1

### Práctica (en el navegador): Mira qué opciones de compartir te da tu plan

Necesitas una cuenta de Claude, el plan gratuito basta. No subas datos de tu empresa: usa los del curso.

1. En Claude, escribe: «Hazme una tabla con los tres reclamos de Celia: R1 cobro duplicado de noviembre (dos cargos de US$30), R2 visita técnica no realizada el 9 de diciembre y R3 cambio de plan sin aviso, de US$30 a US$36. Que sea un documento».
2. Abre el artefacto y pulsa «Share» (compartir). Anota cuántos alcances ofrece tu plan y cuáles aparecen apagados.
3. **No compartas nada.** Cierra el cuadro.
4. Abre la ayuda [Compartir artefactos](https://support.claude.com/en/articles/9547008-share-artifacts) y busca la fila de tu plan.

**Qué observar:** si las opciones que viste coinciden con la fila de tu plan, y cuáles de ellas (por ejemplo, invitar al exterior) dependen de un ajuste que en una organización decide un propietario.

## Artefactos que guardan datos y que usan Claude y tus conectores sin claves de API

Un artefacto puede hacer más que mostrar: puede **recordar** y puede **llamar a Claude**. Las tres capacidades que importan son estas.

**Persistencia** (*persistence*): el artefacto guarda datos entre una visita y la siguiente. Está en Pro, Max, Ultra, Team y Enterprise, no en Free. Hay dos formas, **almacenamiento personal** (*personal storage*: lo que escribe cada persona queda separado) y **almacenamiento compartido** (*shared storage*: todos trabajan con los mismos datos). Por defecto son 100 MB y 25.000 registros guardados, lo que se alcance primero; los archivos subidos tienen un tope de 20 MB cada uno y hasta 1 GB en total. Antes de escribir algo sensible en un artefacto, mira si usa almacenamiento compartido y quién puede editarlo. El capítulo [4 del curso hermano](https://aaramirez.github.io/artefactos-en-claude/04-datos-para-un-artefacto.html) enseña a diseñar esos datos.

**Claude adentro** (*AI-powered artifacts*): el artefacto puede llamar a Claude. Quien lo usa inicia sesión con su propia cuenta de Claude, así que **no hace falta una clave de API** (*API key*, la llave que identifica a un programa ante un servicio) y el uso cuenta contra el plan de cada persona, no contra el de quien lo creó. En Team y Enterprise, un propietario puede apagar este ajuste («AI-powered artifacts») en «Organization settings > Capabilities» (ajustes de la organización > capacidades).

**Conectores** (*connectors*, los puentes entre Claude y otras aplicaciones; el [capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) es su dueño): un artefacto puede usar los que ya tienes, como Slack o un calendario, y también conectores personalizados. Claude te pide aprobar las aplicaciones y las herramientas la primera vez, puedes apagar herramientas sueltas y esa elección se conserva. La regla de oro es que **cada persona conecta sus propias aplicaciones, aun en un artefacto compartido**: dos supervisoras que abren el panel de Celia ven lo que cada una tiene permiso de ver. La excepción es el **compartir en vivo** de Claude Data (la plantilla de tableros con datos de la empresa; capítulo [11](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html)), que muestra resultados con la conexión de quien comparte. En Enterprise viene apagado y, en Team, un propietario puede apagar esa excepción para toda la organización.

*Diagrama: **Quién pone qué cuando se abre un artefacto compartido.** Arriba, el artefacto de Celia. Debajo, tres personas lo abren: Celia, una supervisora y una agente. De cada una sale una flecha hacia su propio plan («el uso de Claude cuenta aquí») y otra hacia sus propios conectores («cada quien conecta lo suyo»). A la derecha, una caja aparte, con línea punteada: el almacenamiento compartido, al que todos escriben si tienen nivel Contributor o Editor. Abajo, una nota: sin claves de API.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-diagrama-2))

Hay un asunto de confianza que se olvida: Claude te pide aprobar un conector una vez, y esa aprobación sigue valiendo. Antes de abrir un artefacto ajeno que pide tus aplicaciones, conviene preguntarse quién lo escribió y para qué usa cada herramienta.

### Prompt para la IA: Revisar qué pide un artefacto antes de aprobarlo

```
Soy administradora de Claude en mi empresa. Te pego la descripción de un artefacto que un compañero quiere compartir con su equipo: «Panel de contactos de la semana: muestra totales por canal (teléfono, chat y correo), permite filtrar por día y guarda una nota por supervisora». Dime: 1) qué datos guardaría y si el almacenamiento sería personal o compartido; 2) si necesitaría conectores y para qué herramientas; 3) si llamaría a Claude y a cargo de quién; 4) tres preguntas que debería hacerle al autor antes de aprobarlo. Responde en una tabla corta.
```

## Explore (beta) y los perfiles públicos de Claude (beta, Max y Ultra)

**Explore** es una página donde la gente comparte los artefactos que hizo con Claude para que otros los abran, los usen y hagan su propia versión. Está en beta, en la web y en la app de escritorio (no en el celular ni en organizaciones con configuración compatible con HIPAA, y la disponibilidad varía por región). Tiene dos colecciones. «Everyone» es un conjunto pequeño que selecciona Anthropic y que cualquiera puede mirar. «Your org» (solo Team y Enterprise) muestra lo que tus compañeros compartieron con la opción «Show on Explore» (mostrar en Explore) activada. Publicar ahí exige elegir esa opción al compartir.

Tres cosas de Explore conviene tener presentes. **Primera:** Anthropic no verifica los artefactos de otras personas, así que antes de poner información o conectar aplicaciones, hay que confiar en el autor. **Segunda:** quien copia un artefacto de la organización se lleva sus archivos y los datos guardados que pueda ver. **Tercera:** en la colección pública no se pueden usar aplicaciones conectadas, ni descargar archivos, ni guardar cambios ni comentar; para usar uno a fondo, hay que hacer tu propia versión.

Los controles de la organización: Explore viene activado por defecto en Team y apagado en Enterprise; los propietarios pueden cambiarlo, decidir si los miembros ven quién vio un artefacto («Viewer activity»), destacar o quitar artefactos y encender o apagar las recomendaciones personalizadas. En la empresa del ejemplo, Explore no figura entre lo que Irene activó, así que está apagado.

Los **perfiles de Claude** (*Claude profiles*, beta) son otra cosa: una página pública con un nombre de usuario (`claude.ai/u/…`) donde una persona reúne sus artefactos, con su foto, su biografía y sus enlaces. Solo existen en planes **Max y Ultra de cuentas personales**: no en Free, Pro, Team ni Enterprise, ni en la app móvil, y las organizaciones no pueden tener perfil propio. El perfil nace privado, y agregar un artefacto a la colección lo vuelve **público aunque el perfil sea privado**; los artefactos de organizaciones Team y Enterprise no pueden agregarse. Para Irene es un dato útil: un empleado puede tener un perfil con su cuenta personal, pero lo que hace con la cuenta de la empresa no sale por ahí.

## Instalar un artefacto como app de escritorio (beta): los cinco permisos

Esta es la funcionalidad que preocupa a Irene. Un artefacto puede **instalarse como app de escritorio** (*Install as app*, beta): en el menú del título del artefacto, con clic derecho o en «Share > Install as app», se instala en Mac, Windows o Linux (no en la web ni en el móvil). Pide la app de escritorio de Claude en una versión reciente (6.28899.0 o posterior en Mac y Windows, 18.19841.1 en Linux). Funciona en Free, Pro, Max, Ultra, Team y Enterprise, y no está disponible en organizaciones con configuración compatible con HIPAA. Las apps usan a Claude y tus conectores como cualquier artefacto.

No todo se puede instalar: las plantillas Docs, Slides y Sheets no, los artefactos antiguos no y los artefactos de Cowork (el modo de tareas del [capítulo 17](https://aaramirez.github.io/funcionalidades-de-claude/17-cowork.html)) tampoco.

Una app instalada puede pedir **cinco permisos**, cada uno con «Allow» o «Don't allow» (permitir o no permitir):

| Permiso | Qué le deja hacer a la app | Riesgo que conviene mirar |
|---|---|---|
| **Notifications** (notificaciones) | Avisarte con mensajes del sistema | Bajo: distrae, no actúa |
| **Keyboard shortcuts** (atajos de teclado) | Responder a combinaciones de teclas | Bajo a medio: escucha teclas definidas |
| **Floating over other windows** (flotar sobre otras ventanas) | Quedarse siempre visible encima | Bajo: ocupa pantalla |
| **Menu bar or system tray item** (ícono en la barra de menú o la bandeja) | Quedarse residente y accesible | Bajo a medio: corre aunque no la mires |
| **Full access to the computer** (acceso completo al equipo) | Usar tu computadora: archivos y programas | Alto: puede arrancar programas y cambiar cosas |

Cada negativa se recuerda hasta que la cambies, y los permisos se gestionan en el menú de la app (la barra de menú en macOS, la barra de título en Windows o «File > Apps» en la app de Claude). Dos reglas importantes: **después de cualquier actualización, incluidas las tuyas, Claude vuelve a preguntar**, y las apps que cargan código de otros sitios pueden cambiar ese código sin pedir permiso de nuevo.

Quién decide, según el plan. En **Free, Pro, Max y Ultra**, decide la persona. En **Team**, la función viene activada pero el acceso completo está apagado hasta que un administrador lo active. En **Enterprise**, toda la función está apagada hasta que un propietario la encienda en «Organization settings > Artifacts» (ajustes de la organización > artefactos). Además, Claude por lo general no deja que una app pida acceso completo si una persona de fuera de la organización escribió parte de ella o si no puede confirmar quién es el autor, y Anthropic no revisa las apps antes de instalarlas: la advertencia dice «Only allow it if you trust everyone who wrote the app» (solo permítelo si confías en todos los que escribieron la app).

*Diagrama: **Los cinco permisos y quién puede cerrarlos.** Arriba, la app instalada en la computadora de Germán. Debajo, cinco tarjetas en fila con los permisos; cuatro con borde normal y la quinta (acceso completo al equipo) con borde grueso de otro color. Una franja horizontal por encima de las tarjetas representa la política de la organización: sobre el acceso completo lleva un candado cerrado, con el rótulo «Irene lo bloquea». Una flecha punteada de la persona hacia cada tarjeta dice «tú respondes Allow o Don't allow». Abajo, una nota: tras cada actualización, vuelve a preguntar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-diagrama-3))

*Diagrama: **Instalar, permitir y volver a preguntar.** Tres participantes con su línea de vida: Germán, la app de escritorio de Claude y la app instalada; el tiempo corre hacia abajo. ① Germán elige Share > Install as app. ② Claude instala la app, que es el mismo artefacto. ③ La app pide un permiso con una tarjeta. ④ Germán responde Allow o Don't allow y cada negativa se recuerda; una nota marca que en la empresa de Irene el acceso completo está bloqueado y no se concede. ⑤ Alguien actualiza el artefacto. ⑥ La app vuelve a preguntar los permisos. A la derecha, las fases: instalar, permisos y actualizar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-diagrama-4))

La decisión de Irene, que el capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) vuelve a mostrar en su consola: la función está encendida para quien la use, pero el **acceso completo está bloqueado para todos**. Germán puede tener su app con notificaciones, ícono en la bandeja y ventana flotante; no puede darle permiso para recorrer carpetas ni lanzar programas del equipo. Es un buen reparto de riesgo: lo que la app necesita para cumplir su función de avisar no requiere tocar la computadora.

> **Laboratorio interactivo: La matriz de permisos**
>
> Elige qué hace la app (leer archivos, avisar, flotar, ejecutar programas), el plan, la política de la organización, el tipo de artefacto y quién escribió la app. El laboratorio marca qué permiso pide cada acción, cuáles se pueden dar, cuáles bloquea la organización y por qué una app puede no instalarse.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-lab-2

### Práctica (en el navegador): Encuentra en la documentación quién activa las apps de escritorio

No necesitas cuenta. Abre la ayuda [Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app).

1. Anota los cinco permisos con el nombre exacto de cada uno.
2. Busca qué ocurre con los permisos después de una actualización.
3. Busca qué pasa con los programas que la app lanzó si pierdes acceso al artefacto, y cuánto puede tardar.
4. Escribe en una línea qué tendría que hacer un propietario de Enterprise para que Germán pueda instalar la app, y qué dejaría apagado Irene.

**Qué observar:** que el acceso completo es el único permiso que la organización puede cerrar sola, que ninguna app lo recibe sin que lo pidas y lo aceptes, y que después de cada cambio del artefacto se vuelve a preguntar. Mira también la fecha y el número de versión mínimo: manda la página vigente.

## Actualizar, dejar de compartir o eliminar un artefacto, también si alguien ya lo instaló

Un artefacto no es una foto: es un objeto vivo, y lo que le haces llega a quienes lo usan. Estas son las reglas de la documentación.

- **Actualizar.** La app instalada **refleja el artefacto**: «es el mismo artefacto; cuando tú u otro editor lo cambia, la app cambia también». Por eso los permisos se vuelven a pedir tras cada cambio.
- **Dejar de compartir.** Para cortar el acceso, se vuelve a «Only you» (solo yo) o a «Only people invited» (solo personas invitadas) y se quita a cada persona que corresponda. Si alguien instaló la app y pierde el acceso, los programas que la app había lanzado se detienen; puede tardar unos 20 minutos, o más si Claude no puede verificar el acceso (porque la persona está sin conexión o sin sesión).
- **Eliminar.** Borrar el artefacto quita el acceso a todos. En cambio, **borrar la conversación donde se hizo puede no dejar de compartirlo**. Cuando alguien desinstala la app, se le quitan los permisos pero el artefacto sigue; si el artefacto se borra, se retira o deja de compartirse, Claude suele ofrecer desinstalar la app al abrirla.
- **Artefactos antiguos.** Despublicar uno es permanente: se borran sus datos guardados y no se puede volver a publicar. Y solo su creador puede dejar de compartirlo.

Hay algo que **no** hace nada de lo anterior: desactivar el acceso completo no deshace los cambios que la app ya hizo en el equipo. Quita los programas en marcha, pero lo ya escrito queda escrito.

*Diagrama: **Qué le pasa a una app instalada cuando algo cambia.** Un árbol de decisión con cuatro ramas desde el artefacto original. Si se actualiza: la app cambia también y vuelve a pedir permisos. Si se deja de compartir con quien la instaló: los programas que lanzó se detienen en unos 20 minutos o más. Si se elimina el artefacto: se retira el acceso de todos y la app ofrece desinstalarse. Si la persona desinstala: se van sus permisos y el artefacto sigue. Una nota final: lo que ya cambió en el equipo no se deshace.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html#09-diagrama-5))

> **En la práctica.** Un equipo de operaciones, hipotético y sin cifras, decide que toda app de escritorio hecha con un artefacto pase por tres preguntas antes de instalarse: quién la escribió y quién puede editarla, qué permisos pide y cuáles son indispensables, y quién la retira si su autor se va de la empresa. La tercera es la que más se olvida: un artefacto sigue vivo mientras alguien tenga acceso, y si el autor deja la empresa y nadie hereda el artefacto, la app queda sin dueño.

## Cómo pedirlos, iterarlos y una galería: en el curso «Artefactos interactivos en Claude»

Este capítulo trata de lo que rodea a un artefacto: compartirlo, darle datos, instalarlo, retirarlo. **Cómo se pide uno bien, cómo se mejora de a un cambio por vez y una galería de ejemplos** son del curso hermano [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/), con estos capítulos para empezar: [qué es un artefacto](https://aaramirez.github.io/artefactos-en-claude/01-que-es-un-artefacto.html), [cómo pedirlo](https://aaramirez.github.io/artefactos-en-claude/02-como-pedir-un-artefacto.html), [iterar y compartir](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) y [lo que puede y no puede hacer](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html). Aquí no se repiten.

Lo que sigue en este curso: los artefactos con forma de documento, hoja, presentación y pizarra están en el [capítulo 10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html); los de diseño, animación y datos, en el [capítulo 11](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html); y los límites de lo que se activa para una organización, en el [capítulo 29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html).

La idea clave: **Un artefacto es software: se comparte con intención, se revisa lo que pide y se puede retirar.**

### Pruébate

- **Celia quiere que sus cuatro compañeras de la organización vean el panel. ¿Qué alcance usarías y por qué no el enlace público?**
  Respuesta: Invitar a cada una o usar «cualquiera en la organización», con nivel de lector o comentarista. El enlace público abre el artefacto a quien lo reciba y, en esta empresa, la política lo bloquea; además, quien llega de fuera ve una versión reducida.
- **Dos supervisoras abren el mismo panel, que lee un conector. ¿Ven los mismos datos?**
  Respuesta: No necesariamente: cada persona usa sus propios conectores y ve lo que su cuenta tiene permiso de ver. La excepción es el compartir en vivo de Claude Data, que muestra resultados con la conexión de quien comparte.
- **¿Quién paga las consultas a Claude de un artefacto con IA?**
  Respuesta: Cada persona que lo usa, con su propio plan. No hay claves de API que cuidar ni costo para quien lo creó.
- **¿Por qué Irene bloquea el acceso completo y no la app entera?**
  Respuesta: Porque cuatro de los cinco permisos (avisar, atajos, ventana flotante, ícono residente) bastan para que la app de Germán avise de las órdenes, y solo el acceso completo deja usar archivos y programas del equipo. Se cierra el de mayor riesgo y se conserva la utilidad.
- **Germán edita su app y la actualiza. ¿Qué ocurre con los permisos que ya dio?**
  Respuesta: Claude vuelve a preguntar después de cualquier actualización, incluidas las del propio autor.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es una **sandbox** (*aislamiento de programas*) y por qué se usa para ejecutar código que no escribiste?
   Pista: busca «qué es un sandbox en seguridad informática».
2. ¿Qué es el **principio de mínimo privilegio** (*least privilege*) y cómo se aplica a los permisos de una app?
   Pista: busca «principio de mínimo privilegio explicación».
3. ¿Qué es un **ataque a la cadena de suministro de software** (*software supply chain attack*) y por qué una app que carga código de otros sitios puede cambiar sin avisar?
   Pista: busca «supply chain attack explicado sin tecnicismos».
4. ¿Qué es la **autorización** (*OAuth*) que usa un conector para entrar a una aplicación tuya sin pedirte tu contraseña?
   Pista: busca «OAuth explicado sin código».

## Documentación oficial

- [What are artifacts and how do I use them](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them): qué son, plantillas, exportar, persistencia, Claude y conectores dentro de un artefacto.
- [Share artifacts](https://support.claude.com/en/articles/9547008-share-artifacts): alcances por plan, niveles de acceso, enlace público, controles de la organización.
- [Use Explore to find and make your own artifacts](https://support.claude.com/en/articles/18944521-use-explore-to-find-and-make-your-own-artifacts): la página Explore, sus colecciones y su privacidad.
- [Create a Claude profile and choose a username](https://support.claude.com/en/articles/18519800-create-a-claude-profile-and-choose-a-username): perfiles públicos en Max y Ultra.
- [Install an artifact as an app](https://support.claude.com/en/articles/18516354-install-an-artifact-as-an-app): los cinco permisos, el control de la organización, actualizar y retirar.
- [Available beta and research preview features](https://support.claude.com/en/articles/14503520-available-beta-and-research-preview-features): la lista oficial de funciones en beta.

### Para saber más

- [Registro de cambios de Claude](https://claude.com/changelog) · novedades de cada semana
- [«Artefactos interactivos en Claude»: capítulo 5, límites de los artefactos](https://aaramirez.github.io/artefactos-en-claude/05-limites-de-los-artefactos.html) · curso hermano
- [«Anatomía de una página web»](https://aaramirez.github.io/anatomia-de-una-pagina-web/) · curso hermano
- [«IA en la empresa»: adopción y gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
