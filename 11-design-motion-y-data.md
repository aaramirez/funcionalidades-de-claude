---
titulo: "Claude Design, Motion y Claude Data"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 11 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Claude Design, Motion y Claude Data

*Óscar Lizarazo, analista de finanzas, tiene que presentar el cierre de cobros de noviembre y llega con dos tableros que dicen cosas distintas: US$4,50 millones en uno y US$4,62 millones en el otro. Este capítulo recorre tres plantillas de artefacto que pasan de la idea a algo que se muestra: Claude Design (diseños y prototipos), Claude Motion (animaciones que salen como video) y Claude Data (tableros y relatos con datos de un almacén). Explica cómo se usan, qué estado y planes tienen, qué decide la organización y por qué una cifra que va a decidir algo debe salir de una consulta certificada. Harás dos laboratorios: comparar dos tableros y exportar un diseño.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html.

**Óscar Lizarazo**, analista de finanzas de la empresa de servicios ficticia (800 empleados, 150.000 clientes, datos todos sintéticos), cierra noviembre. Los números son estos: se facturaron **US$4,50 M**, se cobraron al 30 de noviembre **US$4,23 M (94 %)** y quedaron en mora **9.000 clientes (6 %), es decir, US$270.000**. Para mostrarlo quiere una página de resumen bien diseñada, una animación de 30 segundos para la reunión mensual y un tablero que la directora de operaciones pueda abrir sola. Eso son tres plantillas de Claude. Y el tablero, además, le va a dar un susto.

Una advertencia que vale para todo el capítulo: lo que se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026. Claude cambia cada semana, así que manda la documentación vigente y el [registro de cambios](https://claude.com/changelog) dice qué se movió desde entonces. Los nombres de botones y menús van en inglés, como aparecen en la interfaz, con su traducción la primera vez. En este capítulo no se asume que sabes de diseño ni de bases de datos.

## Claude Design: diseños, prototipos interactivos y piezas de una página

Un arquitecto no construye la casa para saber si gusta: antes hace un plano y una maqueta. **Claude Design** es la maqueta. Según la ayuda de Anthropic, crea diseños, prototipos interactivos (*interactive prototypes*, versiones de una pantalla que se pueden tocar aunque no sean un producto terminado), «one-pagers» (piezas de una página) y otros trabajos visuales a partir de una conversación.

> **Imagínalo así.** Es la maqueta de la casa antes del plano final: sirve para ver, mover una pared, enseñarla y decidir. No es la obra terminada, pero te ahorra construir lo equivocado.

**Cómo se empieza.** En una conversación, pides un diseño o eliges «Output» (salida) en la caja del mensaje y después «Design». En la pestaña «Artifacts» eliges una plantilla de Design (o «New», arriba a la derecha, si no hay). En Claude Code se usa `/design`, un comando que el [capítulo 20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) presenta. En iOS y Android puedes pedir un diseño y verlo a pantalla completa en «Artifacts»; cambiar cómo se comparte exige la web o el escritorio.

**Cómo se refina.** Claude construye el diseño en un **lienzo** (*canvas*) al lado de la conversación y tienes tres maneras de cambiarlo: el **chat** para cambios amplios o de estructura, los **comentarios en el lugar** (*inline comments*) para cambios en un componente concreto, y la **edición directa**, que arrastra, cambia de tamaño y alinea elementos en el lienzo.

**Cómo sale.** Con «Export» (exportar), arriba a la derecha:

- descargar como `.zip`;
- exportar como PDF;
- exportar como PPTX (PowerPoint);
- exportar a Google Slides;
- exportar como HTML independiente (*standalone HTML*, un archivo que se abre en cualquier navegador);
- enviar a herramientas integradas como Canva y otras que lista la ayuda.

Un diseño empieza privado y con «Share» eliges quién puede ver, comentar o editar. La actividad de Design cuenta contra los límites de uso compartidos de tu plan, no contra una cuota aparte. Si lo que quieres es llevar el diseño al código de una aplicación, el menú que está bajo el nombre del diseño ofrece «Hand off to Claude Code» (pasárselo a Claude Code), y `/design-sync` mantiene las dos cosas sincronizadas.

*Diagrama: **De la idea al archivo en Claude Design.** Tres etapas de izquierda a derecha. Primera, «Pedir»: en una conversación, con Output > Design, en la pestaña Artifacts o con /design en Claude Code. Segunda, «Refinar en el lienzo», con tres caminos: el chat para cambios amplios, los comentarios en el lugar para un componente y la edición directa para arrastrar y alinear. Tercera, «Exportar», con seis salidas: .zip, PDF, PPTX, Google Slides, HTML independiente y herramientas integradas como Canva. Debajo, una nota: empieza privado; Share decide quién ve, comenta o edita.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-diagrama-1))

El laboratorio siguiente trata justamente de eso: qué se conserva y qué se pierde cuando el diseño sale en cada formato.

## El sistema de diseño de la organización y el fin del sitio independiente de Claude Design

Un **sistema de diseño** (*design system*) es el conjunto de colores, tipografías, componentes y reglas con que una organización se ve siempre igual. Según la ayuda de Claude Design, **los proyectos heredan automáticamente el sistema de diseño de tu organización**. Para agregar uno se puede partir de GitHub, de archivos de diseño, de archivos subidos o del código local, o correr `/design-sync` en Claude Code. En Team y Enterprise, solo un propietario (*Owner*) o propietario principal (*Primary Owner*) puede compartir el sistema de diseño con toda la organización o dejarlo como predeterminado.

Para Óscar, esto significa que su resumen de una página saldrá con los colores y la tipografía de la empresa sin que él los describa: es una decisión de quien administra, no de cada analista. En la empresa del ejemplo, Design viene activado por defecto en Enterprise e Irene lo dejó así.

**El fin del sitio independiente.** Claude Design nació como un sitio aparte, `claude.ai/design`. Ese sitio **cerró el 14 de diciembre de 2026** y ahora Design está integrado en Claude como una plantilla de artefacto. En los planes de pago, los sistemas de diseño del sitio anterior se mueven a Claude desde la página de artefactos; la ayuda oficial «Move from standalone Claude Design to Claude» (mudarse del Claude Design independiente a Claude) lo explica. Si encuentras un tutorial que manda a `claude.ai/design`, es de antes del cierre.

**Estable o beta.** Aquí hay una contradicción en las fuentes oficiales, y conviene decirla con prudencia: la ayuda de Design no lleva etiqueta de beta y está disponible y activada por defecto en todos los planes; el registro de cambios de la app de escritorio llamó a Design y Slides «beta» el 24 de noviembre y la versión para nubes de terceros los marcó estables el 15 de diciembre. El curso lo trata como **estable, con cautela**: si tu organización lo necesita para algo crítico, mira la ayuda y el registro de cambios del día.

*Diagrama: **El sistema de diseño de la organización.** A la izquierda, las cinco fuentes de un sistema de diseño: GitHub, archivos de diseño, archivos subidos, el código local y el comando /design-sync. Al centro, el sistema de diseño de la organización, que un propietario puede compartir con todos o dejar como predeterminado. A la derecha, los proyectos y diseños de cada persona, que lo heredan automáticamente. Arriba, una cinta con la fecha «14-12-2026: cierra el sitio independiente claude.ai/design» y una flecha hacia «integrado en Claude».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-diagrama-2))

> **Laboratorio interactivo: Del prototipo a la presentación**
>
> Elige un diseño (un resumen de una página, un prototipo con filtro o una presentación de tres láminas) y un formato de salida (PDF, PowerPoint, Google Slides, HTML independiente o .zip), y mira qué se conserva, qué queda fijo y qué se pierde. Es el razonamiento del curso sobre la naturaleza de cada formato: la ayuda no detalla qué conserva cada conversión, así que pruébalo con tu diseño.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-lab-1

### Práctica (en el navegador): Haz un resumen de una página y expórtalo

Necesitas el plan gratuito de Claude (Design está disponible en todos los planes). Usa solo los datos del curso.

1. Pide: «Hazme un resumen de una página con el cierre de cobros de noviembre de una empresa de servicios ficticia: facturado US$4,50 M, cobrado US$4,23 M (94 %), en mora 9.000 clientes (6 %) que suman US$270.000. Con un gráfico de barras y un título claro».
2. Cambia algo de tres maneras: por el chat (el título), con un comentario en un componente (el color de una barra) y arrastrando un elemento en el lienzo.
3. Abre «Export» y mira qué opciones ofrece tu plan. Descarga el PDF.
4. Abre el PDF y compáralo con el lienzo.

**Qué observar:** cuál de las tres maneras de cambiar fue más rápida para cada cambio; qué formatos de exportación aparecen en tu plan; y qué se perdió al pasar al PDF (por ejemplo, que ya no se puede editar y que un filtro, si lo hubiera, ya no funciona).

## Claude Motion (beta): explicadores y gráficos animados que salen como video MP4

**Claude Motion** convierte tu contenido en animaciones cortas: explicadores, gráficos animados o recorridos de un producto. Está **en beta, en Team y Enterprise**. En Team viene activada; en Enterprise está **apagada hasta que un propietario la encienda** en «Organization settings > Artifacts» (ajustes de la organización > artefactos), y puede limitarse a grupos concretos con roles personalizados.

Dos cosas que conviene entender bien. **Primera:** cada animación es un artefacto hecho con la plantilla de Motion y Claude **escribe código que anima** textos, gráficos, formas e imágenes. **No usa un modelo que genere video**, así que no puede crear imágenes realistas ni personas. **Segunda:** como es código, se puede cambiar un detalle y dejar el resto intacto, sin volver a generarlo todo.

Se empieza pidiendo una animación en cualquier conversación, o con «Output > Motion», o en la pestaña «Artifacts» con la plantilla de Motion. La ayuda aconseja decir la audiencia, dónde se va a reproducir y cuánto debe durar, y adjuntar el material de origen. Se edita pidiendo cambios en el chat o ajustando en el editor. Se exporta con «Export» a **MP4** (un formato de video que se reproduce casi en cualquier equipo), el único formato que lista la ayuda. Empieza privada, y «Share» la comparte. La ayuda no dice cuál es la duración máxima, pero avisa de que una animación larga o compleja gasta más del límite de uso que un mensaje común.

En la empresa del ejemplo, Motion no figura entre lo que Irene Castaño activó: viene apagado en Enterprise y se queda así. Óscar la conoce por la documentación y, para su reunión mensual, usará una presentación. Es un caso útil: no todo lo que existe se enciende, y lo que sí se enciende lo decide quien administra.

*Diagrama: **Cómo nace una animación en Motion.** Cuatro pasos en fila. Uno, tu contenido (texto, cifras, imágenes) más la audiencia, el lugar donde se reproduce y la duración. Dos, Claude escribe código que anima texto, gráficos, formas e imágenes: no es un modelo de video. Tres, tú ajustas pidiendo cambios en el chat o en el editor; como es código, se cambia un detalle y el resto queda igual. Cuatro, Export, MP4. Debajo, una nota: beta, Team y Enterprise; en Enterprise la enciende un propietario.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-diagrama-3))

## Claude Data: preguntas en lenguaje natural sobre un almacén de datos, tableros y relatos con datos

**Claude Data** (antes llamado Claude Dashboards, según la documentación oficial y el registro de cambios) convierte preguntas en lenguaje natural sobre los datos de tu empresa en **tableros** (*dashboards*), relatos con datos (*data stories*), videos cortos con narración y resúmenes escritos. **Claude escribe las consultas y arma el resultado.** Cada gráfico muestra su consulta y cuándo se actualizó el dato por última vez, y todo lo que haces queda en la pestaña «Artifacts».

**De dónde saca los datos.** De cinco **almacenes de datos** (*data warehouses*, bases pensadas para analizar grandes volúmenes): Amazon Redshift, BigQuery, ClickHouse, Databricks y Snowflake, y de aplicaciones que conectaste a Claude, como Salesforce. El [capítulo 13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) explica los conectores. Una **consulta** (*query*) es la instrucción con que se piden datos a una base: no necesitas escribirlas, pero sí saber que existen, porque son lo que se certifica.

**Qué produce**, con los nombres de la ayuda:

| Salida | Qué es |
|---|---|
| Dashboards | Tableros para preguntas rápidas y exploratorias |
| Scrollyteller | Un relato que se lee desplazándose, hecho con tus cifras |
| Visual short | Un video corto que recorre tus cifras |
| Visual analysis | Un resumen escrito de tus cifras |

Para un análisis más profundo, la ayuda sugiere enviar el tablero a otra herramienta. **Ojo con la actualización:** un tablero se actualiza cuando alguien lo abre y los datos ya tocan actualizarse, **no según un horario**; «Refresh data» (actualizar datos) vuelve a consultar cuando tú quieres. Hay historial de versiones para ver y restaurar versiones anteriores, pero quien solo puede ver no puede restaurar. Todo cuenta contra los límites de uso del plan.

**Quién lo tiene.** Pro, Max, Ultra, Team y Enterprise. En Team viene activado con las dos funciones beta (consultas certificadas y compartir en vivo). En Enterprise, Claude Data se activa por defecto el 20-11-2026 salvo que un propietario haya guardado otra configuración, y **las dos funciones beta vienen apagadas**. Los propietarios lo manejan en «Organization settings > Artifacts», sección «Templates» (plantillas); las consultas certificadas y el compartir en vivo están en «Data». En Enterprise se puede limitar a grupos con roles personalizados.

En la empresa de Irene, **solo Finanzas** (12 personas, Óscar entre ellas) tiene Claude Data, con consultas certificadas por el equipo de datos y sin compartir en vivo. Es un ejemplo de buena práctica: el que maneja cifras de la empresa las ve, y el equipo responsable las aprueba. El indicador con el que trabaja Óscar es el **ingreso mensual recurrente** (*MRR*, *Monthly Recurring Revenue*: lo que entra cada mes por las suscripciones).

### Prompt para la IA: Pedir un tablero a Claude Data con la pregunta clara

```
Con la consulta certificada «ingreso mensual recurrente», arma un tablero del cierre de noviembre con tres tarjetas (facturado, cobrado y en mora) y un gráfico de barras por semana. Muestra al lado de cada cifra de dónde sale y cuándo se actualizó. Si una cifra no viene de una consulta certificada, márcala con un aviso. No cambies las definiciones.
```

## Las consultas certificadas y el compartir en vivo (beta): cuando el equipo de datos garantiza la cifra

Aquí está el susto de Óscar. Armó un tablero con Claude Data y le dio **US$4,62 M** de ingreso mensual recurrente para noviembre. El equipo de datos, en cambio, publicó **US$4,50 M**. Revisando, descubren que el tablero de Óscar sumó **4.000 facturas reemitidas de US$30 (US$120.000)** que ya estaban contadas en las originales. Su pregunta era correcta; su definición de «ingreso» no era la de la empresa. Y nadie lo notó porque el número se ve plausible.

**Las consultas certificadas** (*certified queries*, beta) existen para esto. El equipo de datos aprueba consultas oficiales y Claude puede reutilizarlas cuando arma tableros nuevos, y los gráficos hechos sobre ellas muestran una **insignia**. Quien certifica necesita permiso de escritura sobre el artefacto de Data y permiso para gestionar el repositorio de plugins donde se guardan las consultas; por defecto lo tienen los propietarios, y en Enterprise, quien tenga un rol personalizado con «Can manage» (puede gestionar) sobre «Libraries». También se pueden importar definiciones de dbt, Looker o Cube (herramientas que modelan los datos y definen cada indicador de negocio) por conectores existentes. El paso a paso, según la ayuda: se abre la consulta de un gráfico, se activa «Certify query» (certificar consulta), se agrega contexto opcional, se pulsa «Test» (probar) y después «Publish» (publicar); la insignia aparece cuando termina la comprobación.

*Diagrama: **De una consulta a una cifra certificada.** Cuatro participantes de izquierda a derecha con su línea de vida: Óscar (analista de Finanzas), Claude Data, el equipo de datos y la directora de operaciones. Flechas numeradas: ① Óscar pregunta «ingreso de noviembre»; ② Claude Data escribe una consulta y muestra US$4,62 M sin insignia; ③ el equipo de datos revisa la consulta y descubre las 4.000 facturas reemitidas (US$120.000) contadas dos veces; ④ el equipo corrige la definición, la prueba con Test y la publica con Certify query; ⑤ Claude Data reutiliza la consulta certificada y muestra US$4,50 M con insignia; ⑥ Óscar comparte el tablero como artefacto de la organización con permiso de ver y la directora lo abre: ve la foto del día en que se compartió, con la cifra y su sello; para ver cifras en vivo, Irene tendría que activar el compartir en vivo (beta). Abajo, una nota: sin insignia, nadie responsable la aprobó.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-diagrama-4))

El **compartir en vivo** (*live sharing*, beta) resuelve otro problema: que tus compañeros vean resultados sin tener su propia conexión al almacén de datos. Se activa en el menú «Sources» (fuentes) de un artefacto, eligiendo «Your access» (tu acceso) junto a cada conector. Queda limitado a las consultas exactas que el tablero necesita, y esas no pueden cambiar sin la aprobación de un editor. La contrapartida es seria: **quienes lo ven obtienen resultados con tu acceso, aunque ellos no puedan acceder a la fuente**. Por eso la ayuda dice que se revise lo que muestra un tablero antes de compartirlo así, y un propietario puede apagarlo para toda la organización.

En la empresa de Irene el compartir en vivo no está activado, y Óscar no lo necesita. Le comparte el tablero a la directora de operaciones como artefacto dentro de la organización, con permiso de ver: ella lo abre y ve la foto del día en que se compartió, con la cifra y su insignia tal como estaban. Para que viera cifras en vivo, Irene tendría que activar el compartir en vivo (beta), con el riesgo que acaba de leerse.

El laboratorio siguiente reproduce el susto de Óscar.

> **Laboratorio interactivo: Cifra certificada o no**
>
> Dos tableros con la misma pregunta (el ingreso mensual recurrente de noviembre): uno hecho a mano y otro con la consulta certificada. Mueve cuántas facturas reemitidas suma de más el tablero hecho a mano, abre cómo se calcula cada cifra y mira por qué difieren: US$4,62 M frente a US$4,50 M. Cambia qué vas a hacer con la cifra y mira qué recomienda el curso.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-lab-2

### Práctica (en el navegador): Encuentra quién puede certificar una consulta

No necesitas cuenta. Abre la ayuda [Get started with Claude Data](https://support.claude.com/en/articles/17454700-get-started-with-claude-data) y busca la sección sobre consultas certificadas.

1. Anota qué permisos necesita quien certifica y quién los tiene por defecto.
2. Anota los cuatro pasos para certificar una consulta, con el nombre exacto de cada botón.
3. Busca qué ocurre con el compartir en vivo si el que comparte tiene más acceso que quien mira.
4. Escribe en una línea qué cifra de un tablero tuyo (de cualquier trabajo) te gustaría que tuviera insignia, y quién debería aprobarla.

**Qué observar:** que certificar es una decisión de quien responde por el dato y no del analista que arma el tablero, y que la insignia garantiza la consulta, no el tablero entero: un gráfico sin insignia en el mismo tablero sigue sin respaldo.

## Comparación: un tablero en Claude Data, un artefacto hecho a mano y un tablero en una herramienta de inteligencia de negocios

Los tres sirven para mostrar cifras y son útiles en situaciones distintas. Las dos primeras columnas salen de la documentación; la tercera es un perfil típico de las herramientas de inteligencia de negocios (*Business Intelligence*, BI, como Power BI, Tableau o Looker, que se nombran solo como ejemplos del mercado) y es criterio del curso, no de Anthropic.

|  | Tablero en Claude Data | Artefacto hecho a mano | Tablero en una herramienta de BI |
|---|---|---|---|
| De dónde salen los datos | Almacén de datos conectado, o aplicaciones conectadas | Lo que pegas o subes, o conectores personales | Fuentes que configura el equipo de datos |
| Quién garantiza la cifra | El equipo de datos, si la consulta está certificada (beta) | Nadie, salvo que tú compruebes | Normalmente el equipo de datos |
| Cómo se actualiza | Al abrirlo si toca, y con «Refresh data»; no por horario | Solo lo que cargues de nuevo | Suele haber actualizaciones programadas |
| Cómo se pide | En lenguaje natural | En lenguaje natural, de a un cambio | Armado por analistas con la herramienta |
| Estado | Estable; consultas certificadas y compartir en vivo, beta | Estable | Producto del mercado |
| Cuándo elegirlo | Preguntas nuevas sobre datos de la empresa | Una herramienta chica con datos propios | Reportes que toda la empresa usa de forma permanente |

La regla práctica de Óscar es una pregunta: ¿esta cifra va a decidir algo? Si no, un artefacto o un tablero de exploración sirve. Si sí, que salga de una consulta certificada, y si la empresa ya tiene un tablero permanente en su herramienta de BI, no se duplica en Claude.

*Diagrama: **Tres maneras de mostrar una cifra.** Tres columnas: Claude Data, artefacto a mano y herramienta de BI. Cada una tiene tres filas: de dónde salen los datos, quién garantiza la cifra y cómo se actualiza. Debajo, la regla del curso: si la cifra va a decidir algo, tiene que salir de una consulta que alguien responsable aprobó.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/11-design-motion-y-data.html#11-diagrama-5))

> **En la práctica.** Un equipo financiero, hipotético y sin cifras, fija una regla de dos líneas: ninguna cifra sale en una reunión de dirección si no tiene detrás una consulta certificada o una nota que diga de dónde sale y quién la revisó. Lo que cambia con Claude Data es que el equipo ya no discute el número en la reunión, sino la definición antes de la reunión: qué entra en «ingreso», qué se excluye y quién lo aprueba.

La idea clave: **Un número que va a decidir algo tiene que salir de una consulta que alguien responsable aprobó.**

### Pruébate

- **El tablero de Óscar muestra US$4,62 M y el equipo de datos publicó US$4,50 M. ¿Dónde está la diferencia y cuánto vale?**
  Respuesta: En 4.000 facturas reemitidas de US$30 que ya estaban contadas: son US$120.000, que sumados a US$4,50 M dan US$4,62 M.
- **¿Qué garantiza la insignia de un gráfico en Claude Data?**
  Respuesta: Que la consulta que lo produce la aprobó el equipo de datos. No garantiza el resto del tablero: un gráfico sin insignia sigue sin respaldo.
- **¿Qué cambia con el compartir en vivo y qué riesgo trae?**
  Respuesta: Los colegas ven resultados sin tener su propia conexión al almacén de datos, pero los ven con el acceso de quien comparte, aunque ellos no podrían verlos solos. Hay que revisar lo que muestra el tablero antes de compartirlo así.
- **¿Por qué una animación de Motion no es un video generado?**
  Respuesta: Porque Claude escribe código que anima el texto, los gráficos y las formas, y no usa un modelo de video. Por eso no hace personas ni imágenes realistas y se puede cambiar un detalle sin rehacer todo.
- **El sitio claude.ai/design cerró el 14 de diciembre de 2026. ¿Dónde está Claude Design ahora?**
  Respuesta: Integrado en Claude, como una plantilla de artefacto: se pide en una conversación (Output > Design), en la pestaña «Artifacts» o con /design en Claude Code.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es un archivo **.zip** y por qué sirve para llevar muchos archivos juntos?
   Pista: busca «qué es un archivo zip y cómo funciona la compresión».
2. ¿Qué es **dbt** y cómo ayuda a que todos calculen igual un indicador como el ingreso?
   Pista: busca «qué es dbt data build tool explicado».
3. ¿Qué es el **linaje** (*data lineage*) de una cifra y cómo habría mostrado las facturas reemitidas de Óscar?
   Pista: busca «data lineage qué es».
4. ¿Qué es un **códec de video** y por qué el MP4 se reproduce en casi todos los equipos?
   Pista: busca «qué es un códec y qué es un contenedor de video».

## Documentación oficial

- [Get started with Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design): cómo empezar, el lienzo, los formatos de exportación y el cierre del sitio independiente.
- [Set up your design system in Claude Design](https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design): fuentes del sistema de diseño y quién lo comparte.
- [Move from standalone Claude Design to Claude](https://support.claude.com/en/articles/17440474-move-from-standalone-claude-design-to-claude): la mudanza al Claude integrado.
- [Claude Design is built into Claude](https://claude.com/changelog/claude-design-built-into-claude): la entrada del registro de cambios.
- [Claude Motion](https://support.claude.com/en/articles/17454997): qué es, cómo se pide, MP4 y disponibilidad.
- [Get started with Claude Data](https://support.claude.com/en/articles/17454700-get-started-with-claude-data): consultas certificadas, compartir en vivo, fuentes y administración.

### Para saber más

- [Available beta and research preview features](https://support.claude.com/en/articles/14503520-available-beta-and-research-preview-features) · la lista oficial de funciones en beta
- [«IA en la empresa»](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano sobre adopción y gobierno de la IA
