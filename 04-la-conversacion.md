---
titulo: "La conversación: pedir, adjuntar y personalizar"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 04 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# La conversación: pedir, adjuntar y personalizar

*Celia Bastidas, supervisora del centro de atención, tiene tres reclamos sobre su escritorio: un cobro duplicado, una visita técnica que no se hizo y un cambio de plan sin aviso. Le escribe a Claude «respóndele al cliente» y recibe una carta correcta y vacía. Este capítulo explica cómo escribir un pedido que funcione (contexto, tarea, formato y ejemplos), qué archivos se pueden subir y con qué límites, cómo se personaliza Claude, qué contenido visual aparece en el chat y qué cosas no hace. Harás dos laboratorios: un constructor de pedidos y un verificador de archivos.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html.

**Celia Bastidas** supervisa el centro de atención de la empresa de servicios ficticia: 90 agentes, unos 40.000 contactos al mes por teléfono, chat y correo. Hoy tiene tres reclamos para resolver. **R1**: un cobro duplicado de noviembre (dos cargos de US$30). **R2**: una visita técnica que no se hizo (el cliente esperó toda la mañana del 9 de diciembre). **R3**: un cambio de plan sin aviso del nuevo precio (de US$30 a US$36). Abre Claude, copia el primer reclamo y escribe: «Respóndele al cliente». Recibe una carta educada, correcta y vacía: «Lamentamos los inconvenientes, revisaremos su caso». Podría ser la respuesta a cualquier reclamo de cualquier empresa. Lo que le falta no es un mejor modelo: es un mejor pedido. Los datos son inventados, como todos los de la empresa.

**Actualizado al 21 de diciembre de 2026.** Lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana: la documentación vigente manda sobre este texto, y el [registro de cambios](https://claude.com/changelog) dice qué cambió.

## Pedirle a Claude como a un colega nuevo: contexto, tarea, formato y ejemplos

Imagina que hoy entra a trabajar una persona muy lista, que lee rapidísimo y no sabe nada de tu empresa. Si le dices «respóndele al cliente», te devolverá lo único que puede: algo genérico. Para que lo haga bien necesita cuatro cosas, y son las mismas que le darías a un colega nuevo: **contexto** (qué pasó y quién es quién), **tarea** (qué quieres exactamente), **formato** (cómo lo quieres entregado) y **ejemplos** (cómo suena una buena respuesta).

> **Imagínalo así.** El colega nuevo. Claude es un colega muy capaz que llegó hoy y no conoce tu empresa. No te lee la mente: lee lo que escribes. Un pedido bueno es lo que le explicarías en la puerta de la oficina en un minuto: de qué se trata, qué necesitas, cómo lo quieres y un ejemplo de lo que ya hacen bien.

La guía oficial de Anthropic para escribir pedidos (*prompting*) insiste en lo mismo con otras palabras: ser claro y directo, dar el contexto del porqué, mostrar ejemplos y decir en qué formato se quiere la respuesta. El pedido que recibe Claude se llama *prompt*; en este curso, «pedido». El detalle de esa guía está en su [página oficial](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices), pensada para quien desarrolla, pero los principios sirven a todos.

### Prompt para la IA: Respuesta al reclamo R3, con las cuatro partes

```
Eres un agente del centro de atención de una empresa que vende un servicio por suscripción a hogares. Escribe la respuesta a este reclamo. Contexto: el cliente reclama porque su plan pasó de US$30 a US$36 al mes y nadie le avisó el nuevo precio antes del cobro. Todavía no se decidió si corresponde ajustar el cobro. Tarea: responde con empatía, reconoce que el aviso faltó, explica qué sigue y no prometas un reembolso. Formato: un correo de máximo 120 palabras, con un saludo, dos párrafos cortos y una despedida; en español neutro y de usted. Ejemplo del tono que usamos: «Entendemos su molestia y gracias por escribirnos. Vamos a revisar su caso con cuidado.»
```

Fíjate en qué trae ese pedido: las cuatro partes, una frase de restricción («no prometas un reembolso») y un dato que Claude no puede adivinar («todavía no se decidió»). No es largo; es **específico**. Y el segundo ingrediente que más rinde es el **ejemplo**: una sola frase del tono de la casa suele aportar más que una página de instrucciones.

*Diagrama: **Las cuatro partes de un buen pedido.** Cuatro tarjetas alrededor de una caja central llamada «Pedido»: contexto (qué pasó y quién es quién), tarea (qué quieres exactamente), formato (cómo lo quieres entregado) y ejemplos (cómo suena una buena respuesta). A un lado, una restricción opcional: lo que no debe hacer. Dos columnas comparan «Respóndele al cliente» (genérico, sin datos) con el pedido completo (con los US$30, los US$36 y el tono de la casa).* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html#04-diagrama-1))

Tres hábitos más, sencillos: **pide una cosa por vez** (primero el correo, luego el resumen para el supervisor); **di para qué lo quieres** («para que el cliente no vuelva a llamar»), que orienta mejor que cualquier regla; y **corrige sobre la respuesta**, en la misma conversación, en lugar de empezar de cero («más corto, y sin la última frase»). La conversación es un ir y venir, no un concurso de una sola jugada. El curso [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/) usa este mismo método para pedir herramientas, y lo desarrolla en su capítulo 2.

> **Laboratorio interactivo: El constructor de pedidos**
>
> Parte del pedido «Respóndele al cliente del reclamo R3» y marca o quita cuatro ingredientes: contexto, ejemplo, formato y restricciones. El laboratorio muestra, con respuestas escritas de antemano, cómo cambia la carta que recibe Celia y una lista de cuatro comprobaciones (¿usa los datos reales?, ¿suena a la casa?, ¿se puede enviar tal cual?, ¿evita promesas riesgosas?). Ninguna respuesta viene de una inteligencia artificial (IA) real.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html#04-lab-1

## Subir archivos e imágenes: formatos, tamaños, PDF largos y cuántos archivos por conversación

Celia también quiere que Claude lea el reclamo completo, que le llegó como PDF de tres páginas con una captura de pantalla del cobro. La ayuda oficial de subir archivos (en el botón «+» de la caja de mensaje) dice qué entra:

- **Documentos**: PDF, DOCX (Word), CSV (tablas en texto plano), TXT (texto), HTML (páginas web), ODT (documento de LibreOffice), RTF (texto con formato básico), EPUB (libros electrónicos), JSON (datos estructurados) y XLSX (Excel). Para leer un XLSX hace falta tener activada la ejecución de código y creación de archivos (capítulo [8](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html)).
- **Imágenes**: JPEG, PNG, GIF y WebP (los formatos comunes de fotos y gráficos), hasta 8.000 × 8.000 píxeles. Se recomienda 1.000 × 1.000 o más para que Claude lea bien.
- **Tamaño**: hasta **500 MB por archivo** en el chat y **30 MB por archivo** en los archivos de un proyecto. Si tu organización Enterprise revisa los archivos que se suben, el límite del chat puede ser de 30 MB o menos.
- **Cantidad**: hasta **20 archivos por chat**. En un proyecto no hay un número fijo, pero todo debe caber en la ventana de contexto (capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html)).
- **PDF largos**: hasta **100 páginas**, Claude analiza el texto y también lo visual (gráficos, tablas dibujadas). De **101 a 1.000 páginas**, solo el texto. Más de 1.000, no se puede subir y aparece «Uploaded file is too large».

Una consecuencia práctica: en los documentos que no son PDF, Claude extrae el texto y **no puede leer las imágenes incrustadas**. Si la imagen importa (un gráfico dentro de un Word), conviene subirla aparte o exportar el documento como PDF. El PPTX (PowerPoint) no figura en la lista de tipos del artículo: la sugerencia de este curso es guardarlo como PDF.

La ayuda no explica cuánto de tu uso gasta cada archivo. Por el capítulo [2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) sabemos que los archivos son texto que Claude lee en cada mensaje; un PDF largo adjunto desde el principio de una conversación de muchos mensajes es lo que más pesa.

*Diagrama: **Qué pasa con un archivo que subes.** Un árbol de decisión de izquierda a derecha. Primero, el tipo: si es de la lista (documento o imagen) sigue; si no, «no figura: conviértelo». Segundo, el tamaño: más de 500 MB en el chat o 30 MB en un proyecto, «no entra». Tercero, si es PDF, la cantidad de páginas: hasta 100, texto y visual; de 101 a 1.000, solo texto; más de 1.000, «demasiado grande». Cuarto, si no es PDF, solo se extrae el texto, sin imágenes incrustadas. Al lado, un recordatorio: 20 archivos por chat.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html#04-diagrama-2))

> **Laboratorio interactivo: ¿Lo puedo subir?**
>
> Elige un tipo de archivo, su tamaño, dónde lo subes (chat o proyecto) y, si es PDF, cuántas páginas tiene. El laboratorio dice si entra, cómo lo lee Claude y cuál de los límites aplica, con los datos de la ayuda oficial del 16-12-2026. Un control extra cuenta cuántos archivos llevas en el chat.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html#04-lab-2

### Práctica (en el navegador): Sube un archivo de ejemplo y mira cómo lo lee Claude

Usa el plan gratuito de Claude, o el plan de tu organización si lo tienes, y **datos de ejemplo del curso, nunca de tu empresa**. Guarda este texto en un archivo `reclamos.csv` en tu computadora (es sintético):

```
reclamo,asunto,monto_usd
R1,Cobro duplicado de noviembre,30
R2,Visita tecnica no realizada el 9 de diciembre,0
R3,Cambio de plan sin aviso del nuevo precio,6
```

1. Abre una conversación nueva, sube `reclamos.csv` con el botón «+» y escribe: «Resume en una tabla qué pasó en cada reclamo y cuál es la diferencia de dinero».
2. Mira qué respuesta recibes y si Claude menciona que leyó el archivo.
3. Haz la misma pregunta pegando el texto en el mensaje, sin subir el archivo, y compara.
4. Si tu plan lo permite, abre antes [Subir archivos a Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude) y compara los límites con tu cuenta.

**Qué observar:** si el resultado es el mismo subiendo el archivo o pegando el texto, y qué dice Claude de lo que leyó. Observa también si tu plan muestra otro límite que el del artículo: el de tu administrador manda.

## Instrucciones para Claude y la transición de los estilos a las skills

Si Celia le explica a Claude cada mañana «soy supervisora de atención, trato de usted a los clientes, respuestas cortas», se cansa. Para eso están las **instrucciones para Claude** (*instructions for Claude*), un texto fijo que se aplica a **todas** tus conversaciones. Se encuentran en **Settings > Your Claude** (Ajustes > Tu Claude; en el diseño anterior, «Account», cuenta), en el campo «Instructions». Si estás en un proyecto, además hay **instrucciones del proyecto**, que valen solo dentro de él (capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html)). En la experiencia unificada de Claude, las antiguas «Global instructions» de Cowork pasan a ser estas mismas instrucciones.

Un buen texto de instrucciones es corto y estable: quién eres, qué idioma y tono usas, qué evitas. Lo que cambia según la tarea va en el pedido, no aquí. Y lo que no debe llegar a una cuenta personal (datos de clientes, secretos) no va en ningún sitio: es un texto que se guarda.

**Los estilos** (*styles*: «formal», «conciso», «explicativo», o uno propio) permitían cambiar el tono y el formato de las respuestas. La página oficial vigente de personalización **ya no los menciona**: presenta las **skills** (conjuntos de instrucciones y materiales que enseñan a Claude a hacer una tarea a tu manera) como la manera de ajustar el tono, el formato o la experiencia especializada. El artículo dedicado a los estilos ya no abre en la ayuda. Con eso, lo prudente es: los estilos se están **migrando a skills**, aunque este curso no pudo confirmarlo en un artículo oficial vigente; si tenías un estilo, mira en «Customize» si apareció como skill. Las skills tienen su capítulo, el [14](https://aaramirez.github.io/funcionalidades-de-claude/14-skills-y-plugins.html).

*Diagrama: **Tres capas de personalización.** Tres tarjetas apiladas, de lo más amplio a lo más específico. Abajo, las instrucciones para Claude, de la cuenta, que se aplican a todo. En el medio, las instrucciones del proyecto, que se aplican solo en ese proyecto. Arriba, el pedido, que se aplica a esa conversación. A un lado, las skills, que agregan comportamientos o conocimientos que Claude carga cuando hacen falta. Una nota recuerda que los estilos, hoy, se están migrando a skills.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html#04-diagrama-3))

## Contenido visual e interactivo en el chat: tarjetas, preguntas de opción múltiple y gráficos hechos al vuelo (beta)

Claude no responde siempre con texto. Según la [ayuda oficial](https://support.claude.com/en/articles/13641943-visual-and-interactive-content), en el chat puede mostrar:

- **Tarjetas**: el clima actual y el pronóstico, y recetas con porciones y unidades ajustables y una vista paso a paso. Solo en la web y en el escritorio (en el móvil salen como texto), y requieren que la búsqueda web esté activada.
- **Resultados deportivos**: marcadores y posiciones, en texto en todas las plataformas.
- **Entradas interactivas**: en lugar de pedirte que escribas, Claude puede mostrar opciones para tocar (opción múltiple, selección múltiple o un orden de preferencia). También puedes escribir tu respuesta.
- **Visuales a medida** (*custom visuals*, **beta**): diagramas, flujos y gráficos interactivos para tu pregunta, incluso con una hoja que subiste en CSV. Solo en la web y en el escritorio.

No tienes que hacer nada especial para activar estos visuales: Claude decide cuándo conviene uno, y lo puedes pedir con naturalidad («muéstrame un diagrama de…»). Para conseguirlo cuando Claude te dio solo texto, cambia el pedido: «muéstrame la receta», no «¿conoces alguna receta?».

Celia lo prueba con el reclamo R2: pide «un diagrama de la secuencia de la visita que no se hizo, del aviso al cliente a la fecha». Recibe un gráfico que puede ajustar. Lo guarda en la conversación como apoyo para una reunión. Cuando un visual se vuelve una herramienta que se toca y se comparte, ya es un **artefacto** (una pieza de trabajo con vida propia, como un documento, una página o una pequeña herramienta, que Claude construye junto a la conversación; capítulo [9](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html)).

## Idioma de la interfaz, apariencia, accesibilidad, recordatorios de descanso y horas de silencio

Cinco ajustes pequeños, pero que mejoran el uso diario:

- **Idioma de la interfaz.** Once idiomas en la web y el escritorio: inglés, francés, alemán, hindi, indonesio, italiano, japonés, coreano, portugués de Brasil, español de Latinoamérica y español de España. Se cambia desde tu ícono de perfil, en la sección «Language» (Idioma). Cambiar la interfaz **no cambia el idioma de las respuestas**: Claude responde en el idioma en que le escribes. El modo voz tiene su propio ajuste de idioma, en **Settings > Capabilities > Voice** (Ajustes > Capacidades > Voz; si no aparece ahí, en Settings > General). Desde el 17 de diciembre de 2026, la voz y el dictado [funcionan en más idiomas](https://claude.com/changelog/more-voice-and-dictation-languages); en idiomas distintos del inglés están en beta en todos los planes.
- **Apariencia.** Tema claro u oscuro y otras opciones, en los ajustes de apariencia.
- **Accesibilidad.** Los artefactos se pueden usar con el teclado y con un lector de pantalla, y Claude Docs (los documentos que se crean y se editan junto a Claude) tiene atajos de teclado (capítulo [10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html)).
- **Recordatorios de descanso** (*break reminders*): después de un tiempo diario que eliges, un aviso suave que puedes cerrar, posponer o ignorar.
- **Horas de silencio** (*quiet hours*): en los días y horas que elijas, al abrir Claude aparece un recordatorio de que reservaste ese tiempo; puedes seguir o volver más tarde.

Los dos últimos están en **beta**, en Free, Pro, Max y Ultra, y se configuran en **Settings > Wellbeing** (Ajustes > Bienestar; en el diseño anterior, «Time and focus», tiempo y concentración), en la web o el escritorio, y valen también en el móvil. No bloquean nada: son autoimpuestos. Son útiles para quien usa Claude muchas horas y quiere ponerse un límite razonable.

## Lo que Claude no hace: no genera fotos, y cómo maneja las matemáticas y los cálculos

Dos límites que conviene tener claros, porque causan sorpresas.

**Claude no genera fotos ni ilustraciones** como lo hacen las herramientas de generación de imágenes. Sí puede ver y analizar las imágenes que subes, y sí puede construir **diagramas, gráficos y visuales interactivos** con HTML y SVG (*Scalable Vector Graphics*, dibujos hechos de líneas y formas que se ven nítidos a cualquier tamaño). Si Celia le pide «una foto de un técnico con uniforme», no la obtendrá; si le pide «un diagrama de la visita», sí.

**Con las matemáticas, Claude entiende ecuaciones y hace cálculos, pero se verifican los importantes.** Es lo que dice la ayuda oficial: Claude puede procesar ecuaciones y hacer cálculos, y los **cálculos complejos o críticos** conviene verificarlos con software matemático especializado o con otros métodos. La razón, que explica el curso [«IA generativa»](https://aaramirez.github.io/ia-generativa/), es que un modelo de lenguaje escribe lo más probable, y una cuenta larga se puede escribir con aire de seguridad y con un error. La salida práctica es pedirle que **muestre el cálculo** o que lo haga ejecutando código (capítulo [8](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html)), y comprobar con una hoja de cálculo.

*Diagrama: **Lo que Claude hace y lo que no.** Dos columnas. En «Sí»: ve y analiza las imágenes que subes, construye diagramas, gráficos y visuales interactivos (con HTML y SVG; en beta en la web y el escritorio) y procesa ecuaciones y cálculos. En «No»: no genera fotos ni ilustraciones como las herramientas de generación de imágenes, y no sustituye la verificación de un cálculo crítico. Debajo, tres pasos para una cifra importante: pedir el cálculo paso a paso, o con código, y comprobarlo con una hoja de cálculo u otro método.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html#04-diagrama-4))

### Prompt para la IA: Pedir una cifra con el cálculo a la vista

```
La empresa tiene 150.000 clientes con una tarifa promedio de US$30 al mes. Calcula cuánto se factura en un mes, y después cuántos clientes y cuánto dinero serían un 6 % en mora. Muéstrame cada operación paso a paso, con las unidades, y dime si alguna cifra la estás redondeando.
```

Con ese pedido, Celia (o Óscar) puede revisar: 150.000 × US$30 = US$4.500.000 de facturación; el 6 % de 150.000 son 9.000 clientes; y 9.000 × US$30 = US$270.000. Si Claude da otra cifra, el paso a paso muestra dónde se separó. «Para qué lo quieres» y «muéstrame la cuenta» son las dos frases que más errores evitan.

> **En la práctica.** Celia arma su rutina con Claude así, y el equipo de atención la copia: instrucciones de la cuenta con su rol y su tono; para cada reclamo, un pedido con las cuatro partes; el PDF del caso adjunto al principio y una conversación por reclamo; y un **segundo par de ojos humano** antes de enviar: Claude propone, Celia decide. Más adelante, el capítulo [7](https://aaramirez.github.io/funcionalidades-de-claude/07-proyectos.html) guarda las instrucciones y los manuales en un proyecto para no repetirlos en cada pedido.

## Documentación oficial: subir archivos, personalización, contenido visual e idioma

- [Subir archivos a Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude): tipos, tamaños, páginas de PDF y límites por chat y por proyecto.
- [Las funciones de personalización de Claude](https://support.claude.com/en/articles/10185728-use-claude-s-personalization-features): instrucciones de la cuenta, de proyecto y skills.
- [Contenido visual e interactivo](https://support.claude.com/en/articles/13641943-visual-and-interactive-content): tarjetas, entradas interactivas y visuales a medida.
- [Cómo usar Claude en tu idioma](https://support.claude.com/en/articles/10769299-how-to-use-claude-in-your-preferred-language): los once idiomas de la interfaz.
- [Recordatorios de descanso y horas de silencio](https://support.claude.com/en/articles/15672868-set-break-reminders-and-quiet-hours): cómo se configuran.
- [¿Puede Claude producir imágenes?](https://support.claude.com/en/articles/9002504-can-claude-produce-images): qué hace y qué no.
- [Mejores prácticas para escribir pedidos](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices): la guía oficial, en inglés.

La idea clave: **Un buen pedido dice para qué, con qué datos y en qué formato quieres la respuesta.**

### Pruébate

- **Celia escribió «respóndele al cliente» y recibió una carta genérica. ¿Qué cuatro partes le faltan al pedido?**
  Respuesta: Contexto (qué pasó y quién es quién), tarea (qué quiere exactamente), formato (cómo lo quiere entregado) y ejemplos (cómo suena una buena respuesta). Además, conviene decir lo que no debe hacer.
- **¿Cuántos archivos caben en un chat y de qué tamaño?**
  Respuesta: Hasta 20 archivos por chat y 500 MB por archivo; en los archivos de un proyecto, 30 MB por archivo. En una organización Enterprise que revisa las subidas, el límite del chat puede ser de 30 MB o menos.
- **Un PDF de 400 páginas, ¿cómo lo lee Claude?**
  Respuesta: Solo el texto: hasta 100 páginas analiza texto y elementos visuales; de 101 a 1.000, solo texto; más de 1.000 no se puede subir.
- **¿Qué diferencia hay entre las instrucciones para Claude y las instrucciones de un proyecto?**
  Respuesta: Las primeras se aplican a todas tus conversaciones; las del proyecto, solo a las conversaciones dentro de ese proyecto.
- **Claude le muestra a Celia un cálculo largo con aire de seguridad. ¿Qué haces antes de usarlo?**
  Respuesta: Pides el cálculo paso a paso o con código y lo compruebas con una hoja de cálculo u otro método: la ayuda oficial recomienda verificar los cálculos complejos o críticos.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es la **codificación de caracteres** (UTF-8) y por qué un CSV con tildes puede verse mal al abrirlo?
   Pista: busca «UTF-8 qué es CSV tildes».
2. ¿Qué es un **PDF con texto** y qué es un **PDF escaneado**? ¿Cómo se distinguen?
   Pista: busca «PDF escaneado vs PDF con texto OCR».
3. ¿Qué es el **OCR** (*Optical Character Recognition*) y para qué sirve?
   Pista: busca «OCR reconocimiento óptico de caracteres».
4. ¿Qué diferencia hay entre una imagen **vectorial** (como un SVG) y una de **píxeles** (como un JPEG), y cuándo conviene cada una?
   Pista: busca «vectorial vs mapa de bits diferencia».
5. ¿Cómo puedes comprobar que un dato que te dio un modelo de lenguaje es cierto, sin pedirle al propio modelo que lo confirme?
   Pista: busca «verificar información generada por IA» y mira el curso «IA generativa».

### Para saber más

- [Claude Academy: cursos oficiales gratuitos de Anthropic (inglés)](https://academy.claude.com/) · cursos
- [Personalizar la apariencia de Claude (inglés)](https://support.claude.com/en/articles/8887527-customizing-your-appearance-settings) · referencia
- [«Artefactos interactivos en Claude»: pedir, iterar y la galería](https://aaramirez.github.io/artefactos-en-claude/) · curso hermano
- [«IA generativa»: por qué un modelo se equivoca y cómo se le pide mejor](https://aaramirez.github.io/ia-generativa/) · curso hermano
- [«Anatomía de una página web»: los nombres para pedir cambios a un visual](https://aaramirez.github.io/anatomia-de-una-pagina-web/) · curso hermano
