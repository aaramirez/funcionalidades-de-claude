---
titulo: "Claude Docs, Sheets, Slides y Whiteboards"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 10 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude Docs, Sheets, Slides y Whiteboards

*Celia Bastidas necesita una guía de respuesta a reclamos que escriban a la vez ella, otra supervisora y Claude, un seguimiento con cifras, una presentación para la directora de operaciones y una pizarra para ordenar el flujo. Este capítulo muestra las cuatro plantillas de artefacto que sirven para eso: Claude Docs, Claude Sheets, Claude Slides y Claude Whiteboards. Cuenta qué hace cada una, en qué plan está, si es estable o beta, cómo se exporta y cuándo conviene en lugar de Word, Excel o PowerPoint. Harás dos laboratorios: elegir la plantilla correcta y mirar cómo se reparten las ediciones en un documento compartido.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html.

**Celia Bastidas**, supervisora del centro de atención de la empresa de servicios ficticia (90 agentes, unos 40.000 contactos al mes, datos todos sintéticos), tiene esta semana cuatro entregables distintos. Una guía para responder reclamos que revisarán otras supervisoras, un seguimiento con cifras, una presentación corta para la directora de operaciones y un esquema del recorrido de un reclamo. Antes los habría hecho en cuatro programas distintos y los habría mandado por correo. Hoy puede hacerlos en la misma conversación con Claude.

**Actualizado al 26 de diciembre de 2026.** Una advertencia que vale para todo el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana, así que manda la documentación vigente y el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Los nombres de botones y menús van en inglés, como aparecen en la interfaz, con su traducción la primera vez.

## Escribir a cuatro manos con un colega que nunca se cansa: las plantillas de artefacto

Un pianista toca a cuatro manos con otro: cada uno tiene su parte del teclado, los dos oyen lo que toca el otro y nadie tiene que esperar el turno. Un **documento vivo** (*live document*) funciona igual: varias personas y Claude trabajan en el mismo archivo a la vez y se ven los cambios al instante.

> **Imagínalo así.** Es tocar el piano a cuatro manos y no mandarse partituras por correo. Cada quien toca su parte, todos escuchan lo que suena y la pieza es una sola. Lo que no funciona es que cada uno toque en su casa y después se junten las partes: eso es mandarse archivos de un lado a otro.

Todo esto son **plantillas** (*templates*) de **artefacto** (*artifact*, lo que Claude crea y abre al lado de la conversación; el [capítulo 9](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html) explica qué es, cómo se comparte y cómo se retira). Hay siete plantillas: Docs, Slides, Sheets, Whiteboards, Design, Motion y Data. Este capítulo trata las cuatro primeras y el [capítulo 11](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html), las otras tres, junto con 3D Builds, un tipo de artefacto en beta para diseñar objetos.

Se empieza de tres maneras, según la ayuda de Anthropic: pidiéndolo en cualquier conversación («hazme un documento con…»), escribiendo un atajo como `/docs` al principio del mensaje o elegir «Output» (salida) en la caja del mensaje y después la plantilla, o abriendo la pestaña «Artifacts» y eligiendo la plantilla de esa lista. Si no aparecen plantillas, el botón «New» (nuevo) de arriba a la derecha las ofrece. Todo lo que haces queda guardado en esa misma pestaña.

Dos cosas valen para las cuatro plantillas. **Primera:** empiezan privadas, y para trabajar en equipo se comparte con «Share» (compartir), con los niveles lector, comentarista y editor que ya conoces. **Segunda:** el trabajo que Claude hace dentro cuenta contra los límites de uso de tu plan (el [capítulo 2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) explica esos límites).

*Diagrama: **¿Qué plantilla para qué entregable?** Un árbol de decisión de izquierda a derecha. Desde «Quiero entregar…» salen cuatro caminos: un texto que se lee y se comenta lleva a Docs; números con fórmulas y gráficos llevan a Sheets; algo que se presenta ante un grupo lleva a Slides; ideas que se ordenan entre varios con flechas y grupos llevan a Whiteboards. Debajo, en gris, las otras tres plantillas del capítulo 11: diseño o prototipo (Design), animación corta (Motion) y tablero con datos de un almacén (Data). Cada rama indica su estado.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html#10-diagrama-1))

El laboratorio siguiente reproduce esa decisión con los entregables de Celia.

> **Laboratorio interactivo: ¿Qué plantilla uso?**
>
> Elige qué necesitas entregar, a quién y cómo se va a editar, y mira la plantilla recomendada, la alternativa, su estado al 26-12-2026 y qué advertencia conviene tener presente (por ejemplo, que 3D Builds es beta o que un enlace abierto solo deja ver).
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html#10-lab-1

## Claude Docs: documentos vivos con pestañas, comentarios, colaboración en tiempo real y exportación

**Claude Docs** es la plantilla para documentos: informes, guías, minutas, cartas. Según la ayuda, está activado por defecto en Free, Pro, Max, Ultra, Team y Enterprise (en Enterprise, desde el 15-10-2026; alguna fuente dice lo contrario, así que confirma en la consola de tu organización). La tabla de plantillas lo trata como estable, aunque algún artículo de ayuda aún lo llama beta: ante la duda, manda la página oficial.

**Pestañas.** Un documento puede tener varias, como las secciones de un cuaderno. Celia hace una pestaña por reclamo: «R1 cobro duplicado», «R2 visita no realizada», «R3 cambio de plan sin aviso» y una «Respuesta modelo».

**Comentarios.** Seleccionas un texto y dejas un comentario. Si escribes `@Claude` en el comentario, le pides un cambio: Claude responde en el mismo hilo y explica qué cambió. También puede dejar sus propios comentarios para explicar una decisión o hacer una pregunta. Donde Claude está disponible, aparece una casilla «Send to Claude» (enviar a Claude). Para señalar solo una frase, también existe «Edit with Claude» sobre el texto seleccionado.

**Colaboración en tiempo real.** Las personas con permiso de edición trabajan a la vez, los cambios de todos aparecen en vivo y se guardan solos.

**Cómo edita Claude.** Hay dos reglas que importan para una empresa. Claude solo trabaja en un documento **cuando una persona con sesión iniciada se lo pide**, y solo puede hacer lo que **esa persona** tiene permiso de hacer. Cada cambio queda **atribuido** a la persona o a Claude. Quien solo puede ver no obtiene ediciones de Claude. Es decir, Claude no es un usuario invisible con permisos propios: actúa con los de quien lo invoca.

**Compartir.** Con «Share» eliges lector, comentarista o editor. En Team y Enterprise puedes compartir con personas, grupos o toda la organización, y con gente de fuera solo si un propietario lo permite. «Anyone with the link» (cualquiera con el enlace) da solo lectura; desde el 14 de diciembre de 2026 los enlaces nuevos de Docs se abren sin cuenta de Claude, según el registro de cambios. En la empresa de Irene, el enlace público fuera de la organización no se usa. Solo el dueño puede renombrar o borrar un documento, y borrar es permanente.

**Exportar.** Word (`.docx`), PDF, Markdown (`.md`, un texto simple con marcas para títulos y listas) y Google Docs, y, en «More formats» (más formatos), HTML y texto plano. También puedes convertir un documento en una presentación con Slides. **En el celular** (apps de iOS y Android) puedes pedir un documento, verlo a pantalla completa en la pestaña «Artifacts» y editarlo, pero no cambiar cómo se comparte.

*Diagrama: **Un comentario a Claude en un documento compartido.** Cuatro participantes de izquierda a derecha, cada uno con su línea de vida: Celia (editora), una supervisora (editora), una agente (solo lectora) y Claude. Flechas numeradas: ① Celia escribe un comentario con @Claude pidiendo acortar la respuesta modelo; ② Claude actúa con los permisos de Celia; ③ el cambio aparece en vivo, atribuido a Claude a pedido de Celia; ④ Claude responde en el hilo explicando qué cambió; ⑤ la supervisora ve el cambio al instante; ⑥ la agente intenta pedirle algo a Claude y no puede, porque solo lee. Abajo, una nota: Claude no tiene permisos propios.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html#10-diagrama-2))

### Prompt para la IA: Crear la guía de respuesta a reclamos con una pestaña por caso

```
Crea un documento con cuatro pestañas para el centro de atención de una empresa de servicios ficticia. Pestaña 1, «R1 cobro duplicado»: dos cargos de US$30 en noviembre; qué verificar, qué devolver y cómo responder. Pestaña 2, «R2 visita no realizada»: el cliente esperó toda la mañana del 9 de diciembre; qué disculpa y qué nueva cita ofrecer. Pestaña 3, «R3 cambio de plan sin aviso»: el precio pasó de US$30 a US$36; qué decir y qué opciones ofrecer. Pestaña 4, «Respuesta modelo»: un texto de seis líneas, cordial y claro, con un hueco para el nombre del cliente. Usa solo estos datos de ejemplo y no inventes cifras.
```

### Práctica (en el navegador): Crea un documento vivo y expórtalo

Necesitas el plan gratuito de Claude. Usa solo los datos del curso.

1. Pega el pedido de arriba en una conversación nueva y deja que Claude cree el documento.
2. Abre «Share» y mira las opciones de tu plan; **no compartas**.
3. Selecciona una frase de «Respuesta modelo», deja un comentario que empiece con `@Claude` pidiendo que quede en cuatro líneas y mira la respuesta.
4. Abre el menú de exportar y descarga el documento en Markdown (`.md`) y, si quieres, en Word.
5. Abre el `.md` con el Bloc de notas (Windows) o TextEdit (macOS) y compara con lo que viste en pantalla.

**Qué observar:** cómo aparece el cambio de Claude, a quién se atribuye y si el comentario quedó resuelto; qué formatos de exportación ofrece tu plan, y qué se conserva y qué se pierde (las pestañas, los comentarios, el formato) cuando el documento pasa a un archivo.

## Claude Sheets: fórmulas, gráficos, historial, importar y exportar

**Claude Sheets** es una hoja de cálculo dentro de Claude. Salió de beta el 17 de diciembre de 2026 y está en todos los planes, incluido Free, con despliegue gradual, así que puede que todavía no la veas. Funciona en la web, la app de escritorio y las apps de iOS y Android, y no en Claude Code. En Team viene activada; en la mayoría de las organizaciones Enterprise se activa por defecto el 6 de enero de 2027, salvo que un propietario haya guardado otro ajuste (desde el 18 de diciembre puede elegir «Keep disabled», mantener desactivada). Tú y Claude editan las mismas celdas, y las ediciones de Claude se marcan con un contorno mientras llegan para ver qué cambió.

- **Crear.** Desde una conversación («hazme un seguimiento de reclamos con estas columnas») o desde la pestaña «Artifacts», con la ficha «Sheets», en blanco o con una descripción.
- **Fórmulas.** Escribes `=` en una celda, describes el resultado que quieres y eliges «Write this formula» (escribe esta fórmula); después «Keep» (conservar) o «Discard» (descartar). Las fórmulas quedan visibles en las celdas, y hay más de 350 funciones. Si una celda da error, «Fix with Claude» (arréglalo con Claude).
- **Gráficos.** Seleccionas números y eliges «Insert chart» (insertar gráfico), o describes el gráfico y eliges «Make this chart». Hay barras, líneas y tortas, y otros tipos que Claude puede generar.
- **Resúmenes y filtros.** Tiene **tablas dinámicas** (*pivot tables*, resúmenes que se arman agrupando columnas) y **vistas de filtro** (*filter views*, un filtro guardado que cualquiera con acceso puede elegir).
- **Hojas conectadas** (*connected sheets*). Llenas una pestaña desde un conector y la actualizas con un clic, sin volver a exportar los datos. Ojo: quien pueda abrir la hoja ve los datos cargados, aunque no tenga acceso a la fuente.
- **Probar y entender.** En las **hojas dinámicas** (*dynamic sheets*) pruebas escenarios moviendo deslizadores y rastreas cualquier cifra hasta su fórmula; también puedes describir un **gráfico a tu medida** (*custom visuals*) y pedirle a Claude un **recorrido** (*walkthrough*) paso a paso por una hoja grande.
- **Historial.** Cuando Claude termina, una tarjeta lista lo que cambió y un botón «Undo» deshace solo ese cambio. Para volver más atrás está «Version history» (historial de versiones), que restaura una versión y quita las ediciones posteriores. «View history» en una celda muestra quién la editó y cuándo.
- **Importar y exportar.** Importa CSV (*Comma-Separated Values*, valores separados por comas), Google Sheets, Excel o lo pegado desde esas hojas. Exporta `.xlsx` o CSV. El PDF no está aún. «Send to» (enviar a) la manda a Google Sheets, Airtable, Smartsheet, monday.com o Asana.
- **Compartir.** Empiezan privadas. «Share» da el nivel «Can edit» (puede editar) y se puede comentar celdas con «Send to Claude». En Team y Enterprise, `@` en una celda agrega a una persona de la organización. «Anyone with the link» da solo lectura a quien tenga sesión en Claude, y quien está fuera de la organización no puede comentar.

**Lo que Sheets no hace**, según la propia ayuda: no corre macros, VBA (*Visual Basic for Applications*, el lenguaje de las macros de Excel), Power Query, DAX (*Data Analysis Expressions*, un lenguaje de fórmulas de análisis de datos) ni diseños de impresión de Excel; y admite hasta un millón de celdas con contenido. Los tableros de Claude Data pueden usar una hoja como fuente de datos; los documentos y las presentaciones, no. No está en configuraciones compatibles con HIPAA (*Health Insurance Portability and Accountability Act*, la ley estadounidense de privacidad de datos de salud) y viene apagada en organizaciones con claves de cifrado propias o retención cero de datos. En el [capítulo 15](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html) verás **Claude para Excel**, el complemento que trabaja sobre tus libros de Excel de siempre; aquí hablamos de la hoja nativa de Claude.

Para el seguimiento de Celia, una hoja con columnas de reclamo, canal, monto y estado y una fórmula que sume lo pendiente de devolver (en R1 son US$30, el cargo duplicado; en R3 son US$6 por mes de diferencia, de US$30 a US$36) es un caso típico: datos chicos, fórmulas simples y varias personas mirando.

## Claude Slides: presentaciones que se editan, se presentan y se exportan

**Claude Slides** hace presentaciones. Según la ayuda de artefactos, puedes **editar cualquier diapositiva directamente**, **presentar sin salir de Claude** (con las flechas para cambiar de diapositiva y `Esc` para terminar) y **exportar** a PowerPoint, a PDF y a Google Slides. Slides está disponible en todos los planes y activado por defecto; según el registro de cambios, en la app de escritorio algunas notas de versión lo llamaron beta y en la versión para nubes de terceros, estable, así que, si te importa la etiqueta, mira el registro de cambios. **No hay un artículo de ayuda propio de Slides**: lo que está documentado es lo anterior, dentro del artículo de artefactos.

Hay un atajo útil: un documento de Claude Docs se puede **convertir en presentación**. Celia puede partir de su «Guía de respuesta a reclamos» y pedir un resumen de cinco diapositivas para la directora de operaciones. Si en lugar de eso ya tiene una presentación en PowerPoint, trabaja con **Claude para PowerPoint** (el complemento, que tratamos en el capítulo 15), no con esta plantilla.

El teclado también cuenta: la ayuda tiene una tabla de atajos para Slides y un artículo de accesibilidad con teclado y lector de pantalla.

## Claude Whiteboards: hablar, escribir y dibujar mientras Claude arma el diagrama

**Claude Whiteboards** es una pizarra compartida donde tú, tu equipo y Claude esbozan ideas. Salió de beta el 17 de diciembre de 2026 y está en todos los planes, con despliegue gradual, en la web, en la app de escritorio y en el celular. En Free las pizarras son privadas y no se pueden compartir. En Team viene activada; en la mayoría de las organizaciones Enterprise se activa por defecto el 6 de enero de 2027, salvo que un propietario haya guardado otro ajuste, como «Keep disabled» (mantener desactivada). Está apagada por defecto en organizaciones con claves de cifrado propias o retención cero de datos, y no está disponible en configuraciones HIPAA ni en organizaciones con condiciones K-12 (escolares) o despliegue híbrido.

Se pide a Claude en cualquier conversación o con la ficha «Whiteboard» de la pestaña «Artifacts». Puedes **dictar** con el micrófono de la caja del mensaje (la marca de verificación termina y la «X» o `Esc` descartan), **escribir** o **dibujar**; Claude agrupa ideas relacionadas, ordena pasos y conecta lo que depende de otra cosa con formas, flechas y secciones. Puedes pedirle que reagrupe por tema o como línea de tiempo, o que encuentre huecos entre los pasos; con clic derecho en una zona vacía y «Comment on an area…» (comentar un área) lo enfocas en una región. Lo que Claude agrega lo ve todo el que pueda abrir la pizarra.

Para el equipo: los compañeros editan en vivo y puedes seguirlos por la pizarra; a gente de fuera de la organización se la invita por correo, si la organización lo permite. **Exportar:** pedirle a Claude que la convierta en documento o presentación, «Send to» (enviar a) Lucid, Miro o Zoho Vani, o «Share > Export > PNG» (una imagen). No se puede importar una pizarra desde un archivo. Cabe un máximo de 3.000 elementos (con flechas) y unos 3,5 MB. «Ask Claude» no está en el celular: ahí se le pide en el chat.

Celia usa la pizarra para dibujar el recorrido de un reclamo (llega por teléfono, chat o correo; se clasifica; se verifica el cargo; se responde; se cierra) y deja que Claude marque en qué paso se pierden más reclamos.

*Diagrama: **Qué sale de cada plantilla.** Cuatro filas, una por plantilla, con su estado (las cuatro, estables) y a la derecha los formatos de salida: Docs, a Word, PDF, Markdown, Google Docs, HTML y texto plano; Sheets, a .xlsx y CSV (el PDF todavía no); Slides, a PowerPoint, PDF y Google Slides; Whiteboards, a PNG, a un documento o presentación, o a Lucid, Miro o Zoho Vani. Una nota: antes de mandar un archivo exportado, ábrelo y mira qué se perdió.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html#10-diagrama-3))

## Comparación: Claude Docs frente a Word o Google Docs, Sheets frente a Excel y Slides frente a PowerPoint con Claude

No es una competencia: son herramientas para trabajos distintos. La tabla reúne lo que dice la documentación y lo que propone el curso.

|  | Claude Docs, Sheets o Slides | Word, Excel o PowerPoint con Claude adentro | Google Docs, Sheets o Slides con Claude adentro |
|---|---|---|---|
| Dónde vive el archivo | En tu biblioteca de artefactos de Claude | En tu computadora o en OneDrive y SharePoint | En Google Drive |
| Cómo se trabaja con Claude | La misma conversación crea y cambia el archivo | Un complemento en la barra lateral (estable en Excel y PowerPoint, según la documentación oficial y el registro de cambios) | Una barra lateral (beta) |
| Qué trae | Colaboración en vivo, exportar a varios formatos y, en Sheets, historial, tablas dinámicas y hojas conectadas | Todo lo que ya tiene Office: macros, tablas dinámicas, plantillas de la empresa | Archivos nativos de Google |
| Qué no tiene | Macros, Power Query, DAX; PDF desde Sheets | Hay que instalar el complemento; en Outlook, el administrador de Microsoft 365 da el consentimiento | Archivos de Office sin convertir; no funciona en Firefox |
| Cuándo elegirlo | Un documento nuevo que se arma entre varios y se comenta | Un archivo existente, o formatos que el cliente exige en Office | Una cuenta de Google ya en uso |

En la empresa de Irene, **todos** tienen activados Docs, Sheets y Slides y también los complementos de Claude para Excel, Word, PowerPoint y Outlook, sobre una empresa que trabaja en Microsoft 365. La regla práctica de Celia: si el archivo nace en la conversación y lo escriben varias personas, usa la plantilla de Claude; si ya existe un libro de Excel con macros o una presentación con la plantilla corporativa, usa el complemento. El Google Docs, Sheets y Slides con Claude es una prueba con una cuenta personal, y se tratará en el capítulo 15.

*Diagrama: **Archivos que van y vienen frente a un documento vivo.** Dos columnas. A la izquierda, «Archivos por correo»: una persona escribe y manda «guia_v3_final.docx», otra lo edita y manda «guia_v3_final_B.docx», una tercera mezcla a mano, y al final no se sabe cuál es la buena. A la derecha, «Documento vivo»: un solo documento, tres personas y Claude escribiendo a la vez, con cada cambio atribuido y comentarios en el mismo lugar. Debajo de cada columna, una línea de riesgo: versiones que se pierden frente a permisos que hay que cuidar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html#10-diagrama-4))

El segundo laboratorio simula esa colaboración. No es la interfaz de Claude: es un esquema con tres personas y Claude editando un documento de tres pestañas.

> **Laboratorio interactivo: Un documento que se escribe en equipo**
>
> Tres personas (Celia, una supervisora y una agente que solo lee) y Claude trabajan sobre la guía de reclamos. Haz que cada una edite una pestaña, pídele cosas a Claude como cada persona y observa quién queda como autor de cada cambio, qué puede hacer una lectora y qué pasa cuando dos personas tocan la misma pestaña.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html#10-lab-2

> **En la práctica.** Un equipo, hipotético, acuerda tres reglas para su guía compartida: una pestaña por tema con un responsable, los cambios de fondo se piden con comentario y no se escriben encima del texto de otro, y la versión que se manda al cliente se exporta a PDF desde el documento. La ayuda no detalla cómo se mezclan dos ediciones simultáneas en la misma frase, y por eso el hábito conviene: cada quien en su pestaña.

La idea clave: **Cuando el trabajo es de varios, se hace en un documento vivo y no en archivos que van y vienen.**

### Pruébate

- **Celia necesita números con fórmulas y un gráfico, y que otras dos personas los editen. ¿Qué plantilla y qué advertencia?**
  Respuesta: Claude Sheets; las otras personas necesitan nivel de edición. La advertencia es que no corre macros y que, en una hoja conectada, quien la abre ve los datos cargados aunque no tenga acceso a la fuente.
- **Una agente que solo puede leer el documento le pide un cambio a Claude. ¿Qué pasa?**
  Respuesta: Nada: Claude solo trabaja cuando una persona con permiso se lo pide y solo puede hacer lo que esa persona puede. Quien solo ve no obtiene ediciones de Claude.
- **¿Qué plantilla usarías para ordenar entre cuatro personas las etapas de un reclamo con flechas y grupos?**
  Respuesta: Claude Whiteboards: se dibuja, escribe o dicta, y Claude agrupa y conecta. Se exporta a PNG, a documento o presentación, o a Lucid o Miro.
- **¿En qué formatos sale un documento de Claude Docs?**
  Respuesta: Word, PDF, Markdown y Google Docs, y en «More formats», HTML y texto plano. También se puede convertir en presentación con Slides.
- **Una presentación de PowerPoint con la plantilla de la empresa necesita cambios. ¿Slides o complemento?**
  Respuesta: El complemento Claude para PowerPoint, porque el archivo ya existe y usa la plantilla de Office de la empresa. Slides es para una presentación que nace en Claude.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué hay dentro de un archivo **.docx** (*Office Open XML*) y por qué se puede abrir con un programa de descompresión?
   Pista: busca «qué contiene un archivo docx por dentro».
2. ¿Qué es un **conflicto de edición** (*edit conflict*) y cómo lo resuelven los editores colaborativos cuando dos personas cambian la misma frase?
   Pista: busca «conflicto de edición colaborativa explicado».
3. ¿Por qué los equipos que escriben documentación guardan sus textos en Markdown y no en `.docx`, y qué se pierde al hacerlo?
   Pista: busca «Markdown frente a Word para documentación».
4. ¿En qué se diferencia una **tabla dinámica** (*pivot table*) de una fórmula de suma condicional como `SUMAR.SI`?
   Pista: busca «tabla dinámica frente a SUMAR.SI».

## Documentación oficial

- [What are artifacts and how do I use them](https://support.claude.com/en/articles/17153992-what-are-artifacts-and-how-do-i-use-them): las plantillas, su estado por plan, Slides, exportar y editar con Claude.
- [Get started with Claude Docs](https://support.claude.com/en/articles/16923645-get-started-with-claude-docs): crear, pestañas, comentarios, compartir, exportar y ajustes de administración.
- [Claude Docs keyboard shortcuts](https://support.claude.com/en/articles/17458093-claude-docs-keyboard-shortcuts): atajos de teclado de Docs.
- [Get started with Claude Sheets](https://support.claude.com/en/articles/18324300-get-started-with-claude-sheets): fórmulas, gráficos, historial, importar, exportar y límites.
- [Get started with Claude Whiteboards](https://support.claude.com/en/articles/18324319-get-started-with-claude-whiteboards): crear, dictar, exportar y disponibilidad.
- [Use artifacts with a keyboard or screen reader](https://support.claude.com/en/articles/17457950-use-artifacts-with-a-keyboard-or-screen-reader): accesibilidad de artefactos y atajos de Slides.

### Para saber más

- [Registro de cambios de Claude](https://claude.com/changelog) · novedades de cada semana
- [Claude Sheets ya es estable](https://claude.com/changelog/claude-sheets-is-generally-available) · novedad del 17-12-2026
- [Claude Whiteboards ya es estable](https://claude.com/changelog/claude-whiteboards-is-now-generally-available) · novedad del 17-12-2026
- [Claude Docs: los enlaces se abren sin cuenta](https://claude.com/changelog/claude-docs-links-open-without-an-account) · novedad del 14-12-2026
- [«Artefactos interactivos en Claude»: iterar y compartir](https://aaramirez.github.io/artefactos-en-claude/03-iterar-versionar-y-compartir.html) · curso hermano
