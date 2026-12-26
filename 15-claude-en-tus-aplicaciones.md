---
titulo: "Claude dentro de Excel, Word, PowerPoint, Outlook, Google y Chrome"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 15 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude dentro de Excel, Word, PowerPoint, Outlook, Google y Chrome

*Óscar Lizarazo, analista de finanzas de la empresa de servicios ficticia, tiene abierto el presupuesto 2027 y quiere cambiar un supuesto sin perder las fórmulas ni salir de Excel. Este capítulo explica los complementos de Microsoft 365 (Excel, Word, PowerPoint y Outlook), la barra lateral de Claude en Google Docs, Sheets y Slides, y la extensión Claude en Chrome, con sus planes, sus modos de aprobación y sus riesgos. Harás dos laboratorios: cambiar un supuesto en una hoja simulada y elegir entre complemento, conector y archivo.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html.

**Óscar Lizarazo** es analista de finanzas en la empresa de servicios ficticia. Tiene abierto el presupuesto 2027, una hoja con cuatro supuestos: **150.000 clientes** al inicio, **2.500 altas** al mes, **1,5 % de bajas** mensuales y una tarifa de **US$30** con un alza del 5 % en abril. La directora de operaciones le pidió ver qué pasa si las bajas suben a 2,0 %. Hasta hoy, Óscar cambiaba la celda, revisaba a mano que todo se recalculara y armaba el resumen en otra aplicación. Con Claude dentro de Excel puede pedirlo en la barra lateral, sin copiar nada. Este capítulo trata de esa idea: en vez de llevarle los papeles al asistente, llevar al asistente al escritorio.

**Actualizado al 21 de diciembre de 2026.** Una advertencia: lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, así que la documentación vigente manda sobre este texto; el [registro de cambios](https://claude.com/changelog) dice qué cambió. Los datos de Óscar son sintéticos, como todos los del curso.

## Llevar al asistente a tu escritorio en vez de llevarle los papeles

Hay tres formas de que Claude trabaje con un archivo de Office. La primera es **subir el archivo al chat**: le llevas los papeles al asistente, que ve una copia. La segunda es el **conector de Microsoft 365** (capítulo 13): en el chat, Claude busca y lee tu correo y tus archivos con tus permisos, sin que estén abiertos. La tercera es el **complemento** (*add-in*): una barra lateral dentro de Excel, Word, PowerPoint u Outlook, donde Claude ve el archivo abierto como tú y edita en el lugar.

> **Imagínalo así.** El asistente sentado a tu lado. Subir el archivo es mandarle una fotocopia a otra oficina. El conector es darle la llave del archivador. El complemento es sentarlo en tu escritorio, frente a la misma pantalla: ve lo que tú ves, señala una celda y te ayuda a cambiarla, y tú miras cada cambio.

*Diagrama: **Tres caminos hacia un archivo de Office.** Tres columnas: subir el archivo al chat (Claude ve una copia, sirve para archivos de fuera o muy grandes), el complemento de Office (ve el archivo abierto, edita en el lugar y conserva fórmulas) y el conector de Microsoft 365 (busca en tu correo, OneDrive y SharePoint con tus permisos, sin necesitar el archivo abierto). Al pie, la regla común: revisa cada cambio antes de aceptarlo y usa solo archivos de fuentes de confianza.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-diagrama-1))

## Claude para Excel: preguntas con citas de celda, supuestos que conservan las fórmulas, modelos y tablas dinámicas

**Claude para Excel** (*Claude for Excel*) es un complemento que lleva a Claude dentro de la hoja de cálculo. Según la documentación, está disponible de forma general (*GA*, *generally available*) para los planes Pro, Max, Team y Enterprise, y funciona en Excel para la web, en Excel para Windows con una suscripción de Microsoft 365 y en Excel para Mac. No funciona en Excel 2016 ni 2019 de licencia perpetua, ni en iPad ni en Android (fuente: [Claude para Excel](https://claude.com/docs/office-agents/excel)). Se instala desde Microsoft AppSource (la tienda de complementos de Microsoft; allí se llama «Claude for Microsoft 365») y se inicia sesión con la cuenta de Claude; una organización lo despliega desde el centro de administración de Microsoft 365.

Lo que hace, según la documentación:

- **Responder preguntas con citas de celda** (*cell-level citations*): la respuesta señala las celdas de donde sale cada cifra, y al hacer clic te lleva a ellas.
- **Ajustar supuestos conservando las relaciones entre fórmulas**: Claude cambia el valor y las celdas que dependen de él se recalculan solas. Es el caso de Óscar.
- **Encontrar y explicar errores**, como un `#REF!` o un `#DIV/0`.
- **Construir modelos nuevos o llenar plantillas** a partir de una descripción, trabajar entre varias hojas y operar con las funciones propias de Excel: ordenar, filtrar, editar tablas dinámicas (*pivot tables*, que resumen una lista larga de datos por categorías), formato condicional y listas desplegables de validación.
- Traer contexto externo con **conectores** (la documentación nombra S&P Global, LSEG (*London Stock Exchange Group*, grupo de la bolsa de Londres) y Daloopa) y aplicar las **skills** que tengas activadas (capítulo 14).

Hay cosas que no hace: tablas de datos (*data tables*) ni macros (VBA, *Visual Basic for Applications*, el lenguaje de las macros de Excel). Y hay una protección útil: avisa antes de sobrescribir datos existentes. La documentación no lo recomienda para entregables finales a clientes sin revisión humana, para cálculos críticos para una auditoría sin verificar ni para modelos con datos muy sensibles o regulados sin controles.

*Diagrama: **Cambiar un supuesto con Claude para Excel.** Seis pasos en dos filas. Pides el cambio; Claude lee el libro abierto; cambia solo la celda del supuesto y deja las fórmulas intactas; las celdas dependientes se recalculan; Claude responde con citas de celda en las que se hace clic; y tú revisas qué cambió antes de aceptar o pedir que lo deshaga. Una nota al pie: ante una operación riesgosa, el complemento pide confirmar antes de ejecutarla.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-diagrama-2))

El primer laboratorio recrea ese flujo con una hoja simulada del presupuesto de Óscar. Pides el cambio de 1,5 % a 2,0 %, miras qué celdas cambian y cuáles no, y comparas con la alternativa de escribir el total a mano.

> **Laboratorio interactivo: Óscar ajusta un supuesto**
>
> Una hoja simulada del presupuesto 2027 con sus supuestos y su proyección mensual. Pídele a Claude que cambie las bajas de 1,5 % a 2,0 %, o mueve el deslizador, y mira qué celdas cambian (en color), cuáles quedan igual y qué cita Claude. Activa «Ver fórmulas» para comprobar que no cambiaron. Luego prueba la otra forma de cambiar: «Alguien pega el total a mano en D14», y mueve el supuesto otra vez: el total ya no cuadra con los meses.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-lab-1

Con esos supuestos, el ingreso de 2027 es de **US$56,60 millones** y diciembre cierra con 152.764 clientes. Con bajas de 2,0 %, el ingreso baja a **US$54,89 millones** (US$1,72 millones menos, un 3,0 %) y diciembre cierra con 144.618 clientes. Con 1,5 %, las altas superan a las bajas y la base crece; con 2,0 %, las bajas del primer mes (3.000) superan a las altas (2.500) y la base se encoge. Medio punto de un supuesto marca la diferencia entre una empresa que crece y una que se achica: por eso conviene que el cambio se vea, se cite y se revise.

**La advertencia de seguridad es de la propia documentación.** Los archivos de fuentes externas (plantillas descargadas, archivos de proveedores, datos importados) pueden traer instrucciones escondidas que traten de manipular al complemento para extraer datos, modificar registros o hacer acciones destructivas; por eso se usa solo con hojas de confianza y se empieza con una copia. Y la actividad del complemento no hereda la retención personalizada de la organización ni aparece en los registros de auditoría de Enterprise, aunque sí está cubierta por la API (*application programming interface*, interfaz para que otros programas lean datos) de cumplimiento si está activada (el capítulo 30 explica esos términos). El historial del chat se guarda en tu navegador, no en la nube.

### Práctica (en el navegador): Lee qué no hace Claude para Excel

No necesitas cuenta. Abre la documentación de [Claude para Excel](https://claude.com/docs/office-agents/excel).

1. Anota los planes en que está disponible y las versiones de Excel que no admite.
2. Busca la sección de limitaciones y anota las dos capacidades que no admite y los tres casos para los que no se recomienda.
3. Busca la advertencia sobre inyección de instrucciones y escribe con tus palabras qué debe hacer Óscar antes de abrir la hoja de un proveedor.

**Qué observar:** que la documentación pone los límites por escrito y que la mayoría son de criterio, no técnicos: revisión humana, verificación y archivos de confianza. Si tu versión de Excel no aparece entre las admitidas, ya sabes qué hacer: Excel para la web.

## Word, PowerPoint y Outlook, y el contexto compartido entre las aplicaciones

El mismo complemento («Claude for Microsoft 365») existe para otras tres aplicaciones. Según la página oficial de cada una, están en los mismos planes que Excel; confírmalo ahí, porque los planes cambian:

- **Claude para Word** redacta y edita con **control de cambios** (*tracked changes*) y comentarios. Desde el 16 de diciembre de 2026 puedes pedirle que trabaje sobre las marcas de la otra parte: en el modo de control de cambios, cada edición de Claude llega como un cambio marcado y todas quedan listadas en un solo lugar, para que las aceptes o rechaces una por una (fuente: [Claude para Word](https://claude.com/changelog/claude-for-word-redlining)).
- **Claude para PowerPoint** lee, edita y genera diapositivas. Desde el 16 de diciembre de 2026 arma varias en paralelo, parte de tus plantillas, respeta el aspecto y las convenciones de la presentación a la que agregas y elige un gráfico acorde con tus datos.
- **Claude para Outlook** ayuda a priorizar la bandeja, redactar en tu voz, resumir hilos y buscar horarios; el administrador da el consentimiento de Microsoft Graph, la interfaz de Microsoft para que otras aplicaciones lean el correo y el calendario.

Lo más útil es que se hablan entre sí. Con **«Let Claude work across files»** (Dejar que Claude trabaje entre archivos) encendido en cada complemento, una sola conversación puede leer de una aplicación y escribir en otra: pasar cifras de un modelo de Excel a una diapositiva, resumir un documento de Word en diapositivas o responder un hilo de Outlook con una cifra de la hoja. La función viene activada de fábrica en Pro y Max y apagada en Team y Enterprise; el interruptor es por dispositivo, y un **Owner** (propietario de la organización, quien la administra) puede apagarla para toda la organización en Organization settings > Products > Office Agents. Tiene límites: Claude solo lee y escribe en los archivos que están **abiertos** y no puede crear, abrir ni cerrar archivos (fuente: [trabajar entre apps de Microsoft 365](https://claude.com/docs/office-agents/work-across-apps)).

*Diagrama: **Una conversación, cuatro aplicaciones.** En el centro, «una conversación»; alrededor, Excel (el modelo de presupuesto), PowerPoint (la presentación), Word (la nota) y Outlook (el hilo de correo), unidos por flechas de ida y vuelta. Al pie, los requisitos: archivos abiertos, complemento activado y «Let Claude work across files» encendido en cada uno; encendido de fábrica en Pro y Max, apagado en Team y Enterprise.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-diagrama-3))

En la empresa de la historia, **Irene** dejó activados para todos los complementos de Excel, Word, PowerPoint y Outlook; los de Microsoft 365 se despliegan desde el centro de administración de Microsoft. Cada complemento tiene sus propias **instrucciones permanentes** (*persistent instructions*) en Settings, por ejemplo «formatea los números con separador de miles»; las de Excel solo valen en Excel. Desde el 16 de diciembre de 2026, además, quien administra un plan Enterprise puede revisar los controles de seguridad de estos cuatro complementos en **Organization settings > Security posture** (ajustes de la organización, postura de seguridad), que los compara con la configuración que recomienda Anthropic (fuente: [centro de seguridad](https://claude.com/changelog/security-center-covers-microsoft-365)).

## Claude en Google Docs, Sheets y Slides (beta): ediciones en el lugar y cuándo pide permiso

La empresa de la historia no usa Google Docs en lo corporativo (usa Microsoft 365), así que este apartado se muestra con una **cuenta personal de prueba** y documentos de ejemplo, nunca con datos de la empresa. Es una función en **beta**: Claude aparece como una barra lateral en Google Docs, Sheets y Slides. Se instala una vez desde Google Workspace Marketplace («Claude») y se abre en **Extensions > Claude > Open Claude** (Extensiones > Claude > Abrir Claude). Está en Pro, Max, Ultra, Team y Enterprise.

Funciona solo con archivos nativos de Google (un Word o un Excel hay que convertirlo con «Guardar como Documentos de Google»), en Chrome, Edge o Safari, no en Firefox. Una operación puede durar hasta seis minutos y la barra lateral debe seguir abierta: si la cierras, la tarea se detiene. Tiene límites por producto: en Docs no lee ni resuelve comentarios; en Slides los gráficos entran como imágenes que no se actualizan solas (fuente: [Claude en Google Docs, Sheets y Slides](https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides)).

La clave está en el **selector de modo**, al pie de la barra lateral:

- **Ask before edits** (preguntar antes de editar), el modo de partida: Claude describe cada acción y espera a que hagas clic en «Allow».
- **Accept all edits** (aceptar todas las ediciones): hace las ediciones de contenido sin pausar, pero **sigue pidiendo aprobación** para enlaces, imágenes externas, direcciones web y cambios en el acceso a archivos.

*Diagrama: **Dos modos de edición en Google.** A la izquierda, «Ask before edits» (el modo de partida): Claude describe cada acción y espera tu clic en Allow; sirve para empezar y para archivos importantes. A la derecha, «Accept all edits»: hace las ediciones de contenido sin pausar, pero sigue pidiendo aprobación para enlaces, imágenes externas, direcciones web y cambios de acceso. Abajo, lo común: las ediciones quedan a tu nombre en el historial de versiones, así que se pueden deshacer o restaurar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-diagrama-4))

Las ediciones quedan registradas a tu nombre en el historial de versiones, de modo que puedes deshacerlas o volver a una versión anterior. Los datos de los planes Pro, Max y Ultra se rigen por los términos de consumidor y los de Team y Enterprise por los comerciales; el capítulo 30 explica la diferencia.

### Práctica (en el navegador): Compara los dos modos de edición de Google

No necesitas cuenta. Abre la ayuda [Claude en Google Docs, Sheets y Slides](https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides).

1. Anota los nombres exactos de los dos modos y cuál es el de partida.
2. Anota qué cosas sigue pidiendo aprobación aun en «Accept all edits».
3. Anota qué dice sobre las versiones: ¿dónde quedan registrados los cambios?

**Qué observar:** que ni en el modo más permisivo Claude hace todo solo: los enlaces, las imágenes externas y los cambios de acceso son lo más fácil de abusar y siguen pidiendo permiso. Si quieres probarlo, hazlo con una cuenta de prueba y un documento sin datos reales.

## Claude en Chrome: el panel lateral, varias pestañas, flujos grabados, tareas programadas y cómo usarlo con seguridad

**Claude en Chrome** (*Claude in Chrome*) es una extensión del navegador Google Chrome que deja a Claude leer, hacer clic y navegar por sitios web junto a ti. Está en Pro, Max, Ultra, Team y Enterprise, y solo en Google Chrome (no en otros navegadores basados en Chromium ni en el móvil). Se instala desde la tienda de extensiones, pide permisos amplios (la documentación lista 15, incluido el de depuración para hacer clic, escribir y capturar la pantalla) y se abre desde el ícono en la barra de herramientas (fuente: [primeros pasos con Claude en Chrome](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome)).

Qué ofrece:

- **Panel lateral** que sigue visible mientras navegas; en la mayoría de los planes funciona como una sesión de Cowork (capítulo 17), que se guarda y se puede retomar desde la web, el escritorio o el móvil.
- **Varias pestañas**: arrastras pestañas al grupo de Claude y puede ver y actuar sobre todas.
- **Flujos grabados** (*recorded workflows*): grabas tus pasos y los guardas como atajo; solo en el panel clásico.
- **Tareas programadas** diarias, semanales, mensuales o anuales, y **atajos**: un pedido guardado que se invoca con «/».

Y la parte seria. La propia documentación dice que Claude en Chrome «está mejorado con clasificadores de seguridad, pero sigue siendo riesgoso». La guía de uso seguro enumera el riesgo y las precauciones: una página, un correo o un documento puede traer instrucciones escondidas que traten de desviar a Claude; Claude toma capturas de las pestañas con las que trabaja, así que lo que está a la vista puede entrar en la conversación; y conviene empezar con sitios de confianza, usar un perfil de navegador aparte, y no usarlo para cuentas financieras, documentos legales, información médica ni cuentas de trabajo con datos sensibles de la empresa (fuente: [usar Claude en Chrome con seguridad](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely)). El panel parte en «Automatically approve» (Claude revisa cada acción y pregunta cuando hace falta); para revisar todo, se pasa a «Manually approve». En Team y Enterprise, los administradores pueden permitir o bloquear sitios. Dos ayudas recientes para iniciar sesión durante una tarea (códigos de verificación y un formulario seguro para claves) también valen en Claude en Chrome; las explica el [capítulo 18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html).

*Diagrama: **Qué puede hacer Claude en Chrome y cómo usarlo con cuidado.** A la izquierda, sus funciones: panel lateral, varias pestañas, flujos grabados (solo en el panel clásico), tareas programadas y atajos. A la derecha, las precauciones: es una extensión de Chrome y no corre en el móvil; en Team y Enterprise los administradores pueden permitir o bloquear sitios; el panel parte en Automatically approve; y una página puede traer instrucciones escondidas, así que se usa en sitios de confianza. Debajo, dos notas: las tareas con archivos locales necesitan la app de escritorio abierta, y el capítulo 18 compara Chrome con el navegador integrado y con el uso de la computadora.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-diagrama-5))

En la empresa de la historia, Claude en Chrome está activado para Atención (solo supervisores, entre ellos Celia), Finanzas, Desarrollo y Seguridad y TI (tecnologías de la información). La regla de Irene es la de la guía: sitios de trabajo conocidos, nada de cuentas sensibles en el mismo perfil del navegador.

### Práctica (en el navegador): Lista riesgos y precauciones de Claude en Chrome

No necesitas cuenta. Abre la guía [Usar Claude en Chrome con seguridad](https://support.claude.com/en/articles/12902428-use-claude-in-chrome-safely).

1. Anota los tres riesgos principales que describe.
2. Anota tres precauciones concretas y qué ajuste del panel cambia cómo aprueba Claude las acciones.
3. Escribe una frase con un ejemplo de tu trabajo en el que **no** usarías la extensión.

**Qué observar:** que dos de los tres riesgos (instrucciones escondidas y datos a la vista) no dependen de tu buena fe sino de lo que haya en la página. Observa también que la lista de lo que no se debe hacer incluye las cuentas de trabajo con datos sensibles de la empresa.

## Comparación: el complemento de Office, el conector de Microsoft 365 y subir el archivo al chat

|  | Complemento de Office | Conector de Microsoft 365 | Subir el archivo al chat |
|---|---|---|---|
| **Dónde trabajas** | Dentro de Excel, Word, PowerPoint u Outlook | En el chat de Claude | En el chat de Claude |
| **Qué ve Claude** | El archivo abierto (y otros abiertos, si activas el trabajo entre archivos) | Tu correo, OneDrive, SharePoint y OneNote, con tus permisos | Una copia del archivo que subes |
| **Edita** | Sí, en el lugar, conservando fórmulas | Según las herramientas que permitas (capítulo 13) | Te devuelve un archivo nuevo para descargar |
| **Planes** | Excel: Pro, Max, Team y Enterprise | Todos | Todos |
| **Quién lo controla** | El administrador de Microsoft 365 y Organization settings > Products | Organization settings > Connectors | La política de subir archivos y de crear archivos |
| **Riesgo principal** | Una hoja de fuera con instrucciones escondidas | Una acción no deseada con tus permisos | Un archivo con instrucciones escondidas, sin acceso a tus sistemas |
| **Ideal cuando** | Ya tienes el archivo abierto y quieres cambiarlo | Hay que buscar algo en tu almacén | El archivo es de fuera, suelto o muy grande |

La regla de elección: si el archivo **está abierto y es tuyo**, el complemento; si hay que **buscarlo**, el conector; si es **de fuera o suelto**, subirlo al chat (idealmente una copia, sin conectores que puedan actuar). Los tres comparten la misma disciplina: revisar cada cambio antes de aceptarlo.

> **Laboratorio interactivo: ¿Complemento, conector o archivo?**
>
> Siete tareas de la empresa ficticia. Para cada una, elige el camino: complemento de Office, conector de Microsoft 365 o subir el archivo al chat. Después de cada elección ves la recomendación y el porqué, y al final cuántas coinciden.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html#15-lab-2

### Prompt para la IA: Revisar un supuesto antes de aceptarlo

```
Estoy revisando los supuestos de un presupuesto 2027 de una empresa ficticia: 150.000 clientes iniciales, 2.500 altas al mes, 1,5 % de bajas mensuales y una tarifa de US$30 con un alza del 5 % en abril. Si las bajas pasan a 2,0 %, ¿qué dos cifras anuales cambian más y por qué? Explícame el cálculo mes a mes con una fórmula simple (clientes al cierre = clientes del mes anterior × (1 − bajas) + altas) y dime qué verificaría una persona antes de aceptar el cambio en la hoja. No uses datos de ninguna empresa real.
```

## Documentación oficial: complementos, Google y Chrome

- [Claude para Excel](https://claude.com/docs/office-agents/excel): instalación, qué hace, límites y advertencia de seguridad.
- [Claude para Word](https://claude.com/docs/office-agents/word), [para PowerPoint](https://claude.com/docs/office-agents/powerpoint) y [para Outlook](https://claude.com/docs/office-agents/outlook): una página por aplicación.
- [Trabajar entre aplicaciones de Microsoft 365](https://claude.com/docs/office-agents/work-across-apps): requisitos, interruptores y límites.
- [Conectores y skills en los complementos](https://claude.com/docs/office-agents/connectors-and-skills): qué se puede sumar al complemento.
- [Almacenamiento de datos de los complementos](https://claude.com/docs/office-agents/data-storage): dónde se guarda el historial y qué hacer ante un problema conocido con las actualizaciones de Microsoft.
- [Claude en Google Docs, Sheets y Slides](https://support.claude.com/en/articles/16951679-use-claude-in-google-docs-sheets-and-slides): instalación, modos y límites.
- [Claude en Chrome: primeros pasos](https://support.claude.com/en/articles/12012173-get-started-with-claude-in-chrome) y [controles de administración](https://support.claude.com/en/articles/13065128-claude-in-chrome-admin-controls): qué hace y qué controla la organización.

La idea clave: **Claude dentro de la aplicación ve lo que ves tú y edita en el lugar: se revisa cada cambio antes de aceptarlo.**

### Pruébate

- **¿Qué ventaja tiene que Claude para Excel ajuste el supuesto en vez de que alguien escriba el total a mano?**
  Respuesta: Conserva las relaciones entre fórmulas: las celdas que dependen del supuesto se recalculan solas y el total no queda desactualizado. Un total escrito a mano queda congelado y deja de cuadrar con los meses.
- **¿Qué pasa con las bajas del presupuesto al pasar de 1,5 % a 2,0 %?**
  Respuesta: El ingreso de 2027 baja de US$56,60 M a US$54,89 M (US$1,72 M menos) y diciembre cierra con 144.618 clientes en vez de 152.764: con 2,0 % las bajas superan a las altas y la base se encoge.
- **¿Qué sigue pidiendo aprobación en «Accept all edits» de Google?**
  Respuesta: Los enlaces, las imágenes externas, las direcciones web y los cambios de acceso a archivos.
- **¿Por qué no se debe usar el complemento de Excel con la hoja de un proveedor desconocido?**
  Respuesta: Porque los archivos de fuentes externas pueden traer instrucciones escondidas para extraer datos o hacer acciones destructivas; la documentación pide usarlo solo con hojas de confianza y empezar con una copia.
- **¿Qué necesita «Let Claude work across files» para funcionar?**
  Respuesta: Los complementos instalados y activados, los archivos abiertos y la opción encendida en cada uno; en Pro y Max viene encendida y en Team y Enterprise apagada.
- **¿En qué se diferencia el complemento de Outlook del conector de Microsoft 365?**
  Respuesta: El complemento ve el correo que tienes abierto y ayuda a redactar y resumir ahí; el conector busca en todo tu buzón y tus archivos desde el chat, con tus permisos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué diferencia hay entre instalar un complemento desde la tienda y que el administrador lo despliegue a toda la empresa, y qué ventaja tiene lo segundo?
   Pista: busca «implementar complementos de Office centro de administración».
2. ¿Qué otras aplicaciones, además de Outlook, piden el consentimiento de un administrador antes de leer datos de toda la organización, y qué riesgo evita ese paso?
   Pista: busca «consentimiento del administrador aplicaciones empresariales riesgos».
3. ¿Qué es una **tabla dinámica** y qué hace una **tabla de datos** (*data table*) de Excel?
   Pista: busca «tabla dinámica Excel para qué sirve» y «tabla de datos análisis de hipótesis Excel».
4. ¿Qué hace que un archivo de Office de un proveedor, con macros o sin ellas, sea un riesgo para quien lo abre con un asistente de IA y no solo a mano?
   Pista: busca «macros de Office riesgo» y «prompt injection en documentos».

### Para saber más

- [Colección «Claude in Chrome» del centro de ayuda (inglés)](https://support.claude.com/en/collections/18031491-claude-in-chrome) · referencia
- [«Artefactos interactivos en Claude»: pedir, iterar y compartir](https://aaramirez.github.io/artefactos-en-claude/) · curso hermano
- [«Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso hermano
