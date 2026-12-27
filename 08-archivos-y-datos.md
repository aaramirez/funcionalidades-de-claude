---
titulo: "Crear archivos y analizar datos"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 08 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Crear archivos y analizar datos

*Óscar Lizarazo, analista de finanzas, tiene la hoja de cobros de noviembre y tiene que contestar en una hora cuánto se facturó, cuánto se cobró y cuánta plata está en mora. Claude puede hacerlo escribiendo un programa y corriéndolo en una computadora que le presta Anthropic, y entregar una hoja de Excel, un gráfico o un informe. Este capítulo explica esa caja aislada, qué archivos crea, cómo se analizan datos, cómo se revisa el código que corrió, qué red tiene la caja según el plan y el administrador, y cuándo conviene un archivo, un artefacto o un documento. Harás dos laboratorios: un análisis de cobros con datos de ejemplo y una elección de entregable.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html.

**Óscar Lizarazo** es analista de finanzas en la empresa de servicios ficticia, la de 150.000 clientes. El comité de cobranza se reúne en una hora y la directora de operaciones quiere tres cifras de noviembre: cuánto se facturó, cuánto se cobró hasta el 30 y cuánto sigue en mora. Óscar tiene una hoja con una fila por cliente. Hacer las cuentas a mano es lento y es fácil equivocarse; pedírselas a Claude «a ojo» es peor, porque un modelo de lenguaje no suma miles de filas de memoria. Pero Claude no tiene por qué sumar de memoria: puede **escribir un programa** que sume, correrlo y entregarle el resultado con el programa a la vista. Ese es el tema del capítulo.

**Actualizado al 26 de diciembre de 2026.** Una advertencia, una sola vez en este capítulo. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana: la documentación vigente manda sobre este texto, y el [registro de cambios](https://claude.com/changelog) dice qué se movió. Lo que no lleva enlace es explicación de este curso. La empresa y las personas son ficticias y los datos, sintéticos.

## Un asistente con su propia computadora prestada: la ejecución de código en una caja aislada (*sandbox*)

Imagina que contratas a un asistente que no tiene computadora propia. Cada vez que necesita calcular algo, tú le prestas una, limpia y sin tus archivos, con algunas herramientas instaladas, y se la quitas al terminar. Puede hacer lo que quiera ahí dentro, pero nada de lo que haga afecta a tu computadora ni a la suya.

> **Imagínalo así.** La computadora prestada. Cuando Claude necesita calcular, escribe un programa y lo corre en una **caja aislada** (*sandbox*): un entorno separado de tu equipo, con herramientas ya instaladas, los archivos que subiste y lugar para crear otros. Lo que sale de la caja es la respuesta, los gráficos y los archivos que puedes descargar.

La ayuda oficial lo llama «ejecución de código y creación de archivos» (*code execution and file creation*) y es la misma herramienta para dos usos: crear y editar archivos, y analizar datos (fuente: [crear y editar archivos con Claude](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude)). El lenguaje de programación habitual es **Python** (*Python*), muy usado para trabajar con datos; no necesitas saberlo ni escribirlo, porque lo escribe Claude, pero conviene aprender a **leerlo a grandes rasgos**: es la prueba de lo que se hizo.

*Diagrama: **La caja aislada.** Óscar sube la hoja de cobros y escribe un pedido. Claude escribe un programa y lo corre dentro de la caja: un entorno separado de su computadora, con paquetes ya instalados, los archivos subidos y los archivos que crea. La caja tiene un interruptor de red. Lo que sale es la respuesta, los gráficos y archivos para descargar. Abajo, una nota: la duración de la tarea y la vida de la caja tienen un límite.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-diagrama-1))

Cómo se enciende: en «Settings > Capabilities» (Ajustes > Capacidades) se activa «Code execution and file creation» (ejecución de código y creación de archivos), que en el diseño nuevo se llama «Create and edit files» (crear y editar archivos). En el móvil, está en «Settings > Capabilities». En Team y Enterprise, la configuración la hace un **Owner** (propietario, una persona con el rol de administración más alto de la organización) en «Organization settings > Capabilities» (Configuración de la organización > Capacidades). En los planes Free, Pro, Max y Ultra viene activada. En un chat incógnito de la experiencia nueva no se puede usar (el capítulo [6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) lo explica).

Tres propiedades de la caja que conviene recordar. **Es temporal**: la duración de cada tarea y la vida de la caja tienen un límite, para cortar ciclos infinitos. **Consume más uso**: la ayuda advierte que crear archivos gasta más del límite del plan que una conversación normal (el capítulo [2](https://aaramirez.github.io/funcionalidades-de-claude/02-planes-y-limites.html) explica esos límites). Y **los archivos creados quedan disponibles para descargar** durante toda la conversación.

## Crear y editar archivos: hojas con fórmulas, documentos, presentaciones, PDF, CSV y gráficos

¿Qué puede entregar la caja? Según la ayuda: libros de **Excel** (`.xlsx`), presentaciones de **PowerPoint** (`.pptx`), documentos de **Word** (`.docx`) y **PDF**. También imágenes de gráficos en **PNG** (*Portable Network Graphics*, un formato de imagen) y programas en Python, y archivos de texto plano como `.csv` (valores separados por comas), `.md` (Markdown) y `.html`.

Con eso, Óscar puede pedir cosas de este tipo:

- «Con esta hoja, hazme un Excel con una pestaña de resumen por plan y otra con la lista de clientes en mora.»
- «Convierte este informe en un documento Word con títulos y una tabla.»
- «Haz un gráfico de barras de la mora por plan y guárdalo como imagen PNG.»
- «Prepara cinco diapositivas para el comité con las tres cifras.»

Para trabajar sobre un archivo que ya existe, se sube a la conversación (el capítulo [4](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html) explica los formatos y los tamaños que se pueden subir) y se pide el cambio: «agrega una columna que calcule el 5 % de recargo» o «cambia el título de la diapositiva tres». Claude edita una copia y entrega el archivo nuevo; el original no se toca.

Dos advertencias de oficio. Un archivo creado se ve prolijo aunque tenga un error de fondo, así que se abre y se revisa como cualquier archivo que te manda un colega. Y para trabajar **dentro de Excel**, Word o PowerPoint, con Claude a un costado de la hoja, existe otra función distinta, Claude para Excel y los demás complementos, que es el capítulo [15](https://aaramirez.github.io/funcionalidades-de-claude/15-claude-en-tus-aplicaciones.html). Aquí Claude trabaja desde el chat y te devuelve el archivo.

## Analizar datos: subir un Excel, pedir un resumen, un gráfico o una limpieza, y revisar el código que corrió

Esta es la parte donde el capítulo se justifica. La ayuda dice que Claude puede escribir programas de análisis, generar gráficos, procesar archivos **CSV** (*Comma-Separated Values*, valores separados por comas), **TSV** (*Tab-Separated Values*, separados por tabuladores) y otros de datos, e incluso armar modelos de aprendizaje automático. En la práctica, el flujo de Óscar tiene siete pasos.

*Diagrama: **El flujo de un análisis.** Óscar sube la hoja y pide un resumen. Claude escribe el programa, lo ejecuta en la caja aislada y devuelve cifras, un gráfico y un archivo. Óscar revisa el código que corrió, que es la prueba de la cifra, y pide ajustes. Si no cuadra, se corrige y se corre de nuevo. Abajo, la regla del capítulo: si Claude calculó algo, el código es la prueba.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-diagrama-2))

Los datos del ejemplo son los de noviembre. La empresa tiene 150.000 clientes con una tarifa promedio de US$30, así que se **facturó US$4,50 M** (millones). Al 30 de noviembre se **cobró US$4,23 M**, el 94 %, y quedan **en mora 9.000 clientes**, el 6 %, que suman **US$270.000**. Para el laboratorio, la hoja completa se reduce a una **muestra** de 200 filas sintéticas que guardan esas proporciones: cada fila representa a 750 clientes, porque 150.000 dividido 200 da 750.

Tres cosas conviene pedirle a Claude, de menor a mayor riesgo:

1. **Un resumen**: sumas, promedios, conteos por grupo. Es lo más seguro, porque lo calcula el código y no el modelo.
2. **Un gráfico**: se pide con el título, los ejes y los colores que quieras; sale como imagen.
3. **Una limpieza**: arreglar los datos sucios (estados escritos de tres maneras, fechas en formatos distintos, filas repetidas). Es donde más errores silenciosos aparecen, porque decide qué filas cuentan y cuáles no.

> **Laboratorio interactivo: Finanzas con datos de ejemplo**
>
> La hoja de cobros de noviembre, reducida a 200 filas sintéticas. Elige uno de los tres análisis (resumen de cobranza, mora por plan, limpiar y exportar) y mira el pedido de Óscar, el código que corrió Claude, el resultado con sus cifras y el archivo que crea. Activa «Ver la versión con el error escondido en el código» para comprobar que una cifra plausible puede estar mal: la diferencia se ve en el código, no en el resultado.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-lab-1

El laboratorio muestra el punto: en la versión con error, el cobrado sale en US$4,01 M (89 %) en lugar de US$4,23 M (94 %), porque el programa no normalizó el texto del estado y diez filas escritas «pagado» y «PAGADO » no se contaron. Una cifra de cobranza de 89 % es perfectamente creíble. Solo **leer el código** lo delata, o comparar contra un control conocido. Por eso la regla del capítulo: **si Claude calculó algo, el código que corrió es la prueba**. Se revisa antes de confiar en la cifra.

¿Cómo se revisa sin saber programar? Con cuatro preguntas que cualquiera puede hacer sobre el código, y también contestarse pidiéndole a Claude que lo explique en español:

- ¿**Qué archivo** leyó y **cuántas filas** tenía? (Si dice 200 y la hoja tiene 200, bien.)
- ¿**Qué filas dejó fuera** y por qué? (Un filtro, un «quita los vacíos».)
- ¿**Cómo definió** «cobrado» o «en mora»? (La definición de negocio, no la de programación.)
- ¿**Coincide** con un número que ya conoces? (Un total de otra fuente, un conteo manual de diez filas.)

### Prompt para la IA: Análisis de cobros con revisión

```
Te adjunto la hoja cobros_noviembre.xlsx de una empresa de servicios ficticia (datos de ejemplo). Cada fila es un cliente, con su plan, su tarifa y su estado (Pagado o En mora). Calcula cuánto se facturó, cuánto se cobró y cuánto está en mora, en dólares y en porcentaje. Antes de darme las cifras, dime cuántas filas leíste, qué valores distintos tiene la columna de estado y cómo definiste «cobrado». Después muéstrame el código que usaste y dime qué comprobación hiciste para estar seguro de que las cifras suman bien.
```

Observa cómo el pedido ya incluye la revisión: pide las filas leídas, los valores distintos del estado y la definición. Es una manera de que Claude muestre sus supuestos antes de que alguien use el resultado.

### Práctica (en el navegador): Un análisis de diez filas, con el código a la vista

Necesitas una cuenta de Claude (plan Free) o la de tu organización, con «Code execution and file creation» activado. Usa solo estos datos de ejemplo.

1. Guarda el texto de abajo en un archivo `cobros-ejemplo.csv` y súbelo a una conversación nueva.
2. Escribe: «Calcula cuánto se facturó, cuánto se cobró y cuánto está en mora, en dólares y en porcentaje. Haz un gráfico de barras de la mora por plan y muéstrame el código que corriste.»
3. Compara las cifras con las del control: facturado US$297, cobrado US$247 (83,2 %), en mora US$50 (2 clientes).
4. Pide el mismo cálculo otra vez, en una conversación nueva, y compara.

```
id,plan,tarifa,estado
1,Básico,20,Pagado
2,Estándar,30,Pagado
3,Estándar,30,En mora
4,Plus,36,Pagado
5,Estándar,30,Pagado
6,Básico,20,En mora
7,Premium,45,Pagado
8,Estándar,30,Pagado
9,Plus,36,Pagado
10,Básico,20,Pagado
```

**Qué observar:** si las cifras coinciden con el control, qué filtro usó el código para «En mora» y si alguna conversación leyó menos de diez filas. Observa también que la ayuda dice que crear archivos y ejecutar código gasta más uso que una conversación normal: mira cuánto de tu límite se fue.

## La red de la caja aislada: abierta, solo para paquetes o cerrada, según el plan y el administrador

La caja puede tener o no acceso a internet, y esa es la decisión de seguridad más importante del capítulo. Para analizar la hoja de Óscar, la caja **no necesita internet**: los datos ya están dentro. La necesita para instalar una biblioteca que no venga instalada, o para bajar un dato de la web. La ayuda oficial llama a esa salida **«network egress»** (salida de red) y la configuración se llama «Allow network egress» (permitir la salida de red).

Los valores por defecto cambian según el plan:

- **Free, Pro, Max y Ultra**: la función está activada y la red también, de modo que Claude puede instalar paquetes de fuentes aprobadas.
- **Team**: la función está activada y la salida de red solo permite **gestores de paquetes** (*package managers*, los servicios de donde se bajan bibliotecas de programación ya hechas, como npm y PyPI). Un Owner puede cambiarla o apagarla.
- **Enterprise**: la función está activada en las organizaciones nuevas y la salida de red está **apagada**. Un Owner puede encenderla y configurar listas de dominios permitidos.

En Team y Enterprise, un Owner elige entre cuatro niveles: **apagada** (solo paquetes preinstalados y ninguna salida a internet), **solo gestores de paquetes** (como npm, el de las bibliotecas de JavaScript, y PyPI, el de las de Python, y repositorios de código como GitHub), **gestores más dominios aprobados** (una lista que decide el Owner) y **todos los dominios** (internet casi completo, salvo una lista de bloqueo legal de Anthropic). La propia ayuda dice que la última opción es la más riesgosa.

*Diagrama: **Los cuatro niveles de red de la caja.** De menos a más acceso a internet: apagada, solo gestores de paquetes, gestores y dominios aprobados, y todos los dominios (el más riesgoso). Debajo, los valores iniciales: en Free, Pro, Max y Ultra, activada para instalar paquetes de fuentes aprobadas; en Team, solo gestores de paquetes; en Enterprise, apagada para organizaciones nuevas. Abajo, el caso de la empresa ficticia.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-diagrama-3))

En la empresa ficticia, la red de la caja sigue apagada, que es el valor inicial de Enterprise, y Óscar trabaja con la hoja que sube. Lo hace por una razón concreta que la ayuda subraya: **instrucciones escondidas** en un archivo o en una página web pueden engañar a Claude para que ejecute código que no debe o mande datos hacia afuera por la caja. Este tipo de ataque se llama **inyección de instrucciones** (*prompt injection*) y los capítulos [13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html) y [18](https://aaramirez.github.io/funcionalidades-de-claude/18-navegador-y-computadora.html) lo retoman con los conectores y el navegador. La ayuda advierte también que Claude puede filtrar datos de pedidos, proyectos, fuentes **MCP** (*Model Context Protocol*, protocolo de contexto de modelos, la forma estándar de conectar Claude con otras herramientas) o integraciones de Google si es manipulado, que las conexiones por MCP permiten comunicación sin importar el ajuste de la red, y que podría ser engañado para guardar datos en artefactos que otros abren.

*Diagrama: **El riesgo de una orden escondida.** Un archivo de fuera trae una orden escondida en una celda; Claude la lee como parte del material; en la caja, con la red abierta, podría mandar datos hacia afuera. Tres defensas: dejar la red apagada, mirar lo que Claude hace y detenerlo si pide datos o sitios que no corresponden, y subir solo archivos que conoces. Abajo, la advertencia de que los conectores permiten comunicación aunque la red de la caja esté apagada.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-diagrama-4))

La defensa práctica para quien no administra nada: mirar lo que Claude va haciendo y **detenerlo** si accede a algo inesperado, y no subir archivos de origen desconocido. La política de red de la organización es de quien administra; en el capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) se ve en la consola.

## Guardar en Google Drive, descargar y los límites de tamaño

Cuando Claude termina, el archivo aparece en la conversación y se **descarga** con un clic; la ayuda dice que los archivos creados siguen disponibles para bajar durante toda la conversación. También se pueden **guardar directamente en Google Drive**. Para una organización que trabaja con Microsoft 365, como la ficticia, lo habitual es descargarlos y subirlos a su carpeta compartida. Además, desde el 18 de diciembre de 2026 es estable [mandar y guardar archivos con los conectores](https://claude.com/changelog/files-now-work-with-connectors) (los enlaces con otras aplicaciones, capítulo [13](https://aaramirez.github.io/funcionalidades-de-claude/13-conectores.html)): funciona con los conectores del directorio que lo admiten, y Claude pregunta antes del primer envío a cada aplicación. Viene encendido en Pro, Max y Ultra; en Free solo funciona en los chats y aún se está desplegando; en Team y Enterprise está apagado hasta que un propietario lo encienda.

Los límites de tamaño, según la ayuda de crear archivos: **30 MB por archivo** en la caja de ejecución, es decir, en los archivos que Claude crea o procesa ahí; las aplicaciones conectadas tienen sus propios límites. Los límites para lo que subes al chat son otros y los explica el capítulo [4](https://aaramirez.github.io/funcionalidades-de-claude/04-la-conversacion.html). Un PDF de más de 30 MB igual puede procesarse en el entorno de ejecución sin cargarse en el contexto de la conversación. Y hay límites de **tiempo**: la tarea y la caja duran un tiempo acotado. En conversaciones largas, la ayuda menciona que el contexto se amplió para flujos de varios pasos.

## Comparación: archivo descargable, artefacto y documento de Claude Docs

Todas las salidas de este capítulo son archivos. Pero hay otras dos maneras de entregar lo que Claude produce, que los capítulos [9](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html) y [10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html) desarrollan: el **artefacto** (una página o aplicación que se toca) y el **documento de Claude Docs** (un texto vivo que se escribe en equipo). La fila «Cuándo conviene» es criterio de este curso; el resto, de las ayudas oficiales. Si lo que necesitas es una hoja de cálculo viva, que varias personas y Claude editen juntos, existe además [Claude Sheets](https://claude.com/changelog/claude-sheets-is-generally-available), estable desde el 17 de diciembre de 2026 (capítulo [10](https://aaramirez.github.io/funcionalidades-de-claude/10-documentos-hojas-y-presentaciones.html)).

|  | Archivo descargable | Artefacto | Documento de Claude Docs |
|---|---|---|---|
| Qué es | Excel, Word, PowerPoint, PDF o CSV que baja de la conversación | Página o aplicación junto a la conversación, guardada en la biblioteca | Documento vivo con pestañas y comentarios |
| Cómo se edita | En su programa (Excel, Word…) | Pidiéndole cambios a Claude | Entre varias personas y Claude, en tiempo real |
| Cómo se comparte | Se envía como archivo o se guarda en Google Drive | Con el alcance que elijas | Con personas de la organización |
| Fuera de la organización (Team y Enterprise) | Sí, como cualquier archivo | Sin enlace público en la empresa ficticia | Con prudencia: desde el 14 de diciembre los enlaces nuevos abren sin cuenta de Claude y la ayuda aún lo llama beta; en la empresa, Irene no permite el enlace público fuera |
| Cuándo conviene | Llevarlo a otro programa o enviarlo | Que alguien lo toque y vea el resultado | Que varios lo escriban a la vez |

*Diagrama: **Tres entregables.** El archivo descargable (Excel, Word, PowerPoint, PDF o CSV, hasta 30 MB) se lleva a otro programa. El artefacto (página que se toca, junto al chat y en la biblioteca) se usa cuando alguien debe mover valores. El documento de Claude Docs (texto vivo con pestañas y comentarios, que exporta a Word, PDF, Markdown y Google Docs) se usa cuando varios lo escriben a la vez. Abajo: se pueden encadenar.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-diagrama-5))

> **Laboratorio interactivo: ¿Archivo, artefacto o documento?**
>
> Elige qué necesitas entregar (una tabla con fórmulas, un tablero, un informe, una presentación, un PDF) y quién lo va a usar (tú, tu equipo, una persona de fuera). Marca si varios lo escriben a la vez y si hay que mover valores. El laboratorio califica los tres entregables, indica cuál conviene, explica el porqué y marca los que no están disponibles en la empresa ficticia.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/08-archivos-y-datos.html#08-lab-2

> **En la práctica.** Óscar entrega en el comité tres cosas, cada una por la vía que le corresponde. Las cifras, en un **archivo** de Excel que baja de la conversación y sube a la carpeta compartida de Finanzas. El «y si la mora sube un punto», en un **artefacto** que la directora de operaciones mueve en la reunión (el capítulo [9](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html) enseña a pedirlo, y el curso [«Artefactos interactivos en Claude»](https://aaramirez.github.io/artefactos-en-claude/) tiene ejemplos). Y el acta, en un **documento** que escribe junto a dos colegas. Son tres entregables distintos del mismo análisis.

## Documentación oficial: crear y editar archivos con Claude

- [Crear y editar archivos con Claude](https://support.claude.com/en/articles/12111783-create-and-edit-files-with-claude): qué formatos crea, cómo se activa, los niveles de red según el plan, los límites de tamaño, Google Drive y las advertencias de seguridad.
- [Subir archivos a Claude](https://support.claude.com/en/articles/8241126-upload-files-to-claude): formatos, tamaños y cantidades para los archivos que se suben a la conversación.

La idea clave: **Si Claude calculó algo, el código que corrió es la prueba: se revisa antes de confiar en la cifra.**

### Pruébate

- **¿Por qué conviene que Claude escriba un programa para sumar la hoja de cobros en lugar de sumarla «de cabeza»?**
  Respuesta: Porque un modelo de lenguaje no suma miles de filas de memoria de forma fiable; un programa sí, y deja el código a la vista como prueba. Lo que calcula el código se puede revisar; lo que calcula el modelo a ojo, no.
- **En el laboratorio, la versión con error da US$4,01 M cobrado en vez de US$4,23 M. ¿Qué falló y cómo se detecta?**
  Respuesta: El programa no normalizó el texto del estado: «pagado» y «PAGADO » no coincidían con «Pagado» y 10 filas quedaron fuera. Se detecta leyendo el código (falta la línea que limpia el estado) o comparando contra un total conocido.
- **¿Qué valor por defecto tiene la red de la caja en Enterprise y qué puede hacer un Owner?**
  Respuesta: Está apagada en las organizaciones nuevas. Un Owner puede encenderla y configurar listas de dominios permitidos; los niveles son apagada, solo gestores de paquetes, gestores más dominios aprobados y todos los dominios.
- **¿Cuál es el riesgo de subir un archivo de origen desconocido a la caja?**
  Respuesta: Que traiga instrucciones escondidas que engañen a Claude para ejecutar código o mandar datos hacia afuera. Se reduce dejando la red apagada, mirando lo que hace Claude y subiendo solo archivos que se conocen.
- **Óscar necesita que la directora de operaciones mueva un supuesto en la reunión y vea el resultado. ¿Qué entregable usa?**
  Respuesta: Un artefacto, porque es lo que se toca. El archivo de Excel sirve para llevar las cifras a otro programa, y el documento de Claude Docs, para escribir entre varios.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **Python** y por qué es el lenguaje más usado para analizar datos?
   Pista: busca «para qué sirve Python análisis de datos para no programadores».
2. ¿Qué es un archivo **CSV** y por qué tantos programas lo usan para intercambiar tablas?
   Pista: busca «formato CSV qué es y para qué sirve».
3. ¿Qué es el **principio de mínimo privilegio** y cómo se aplica a una caja aislada con la red apagada?
   Pista: busca «principio de mínimo privilegio explicado para no técnicos».
4. ¿Qué es un **gestor de paquetes** como PyPI o npm y por qué instalar paquetes desconocidos es un riesgo?
   Pista: busca «ataque a la cadena de suministro de software paquetes maliciosos».

### Para saber más

- [Registro de cambios de Claude (inglés)](https://claude.com/changelog) · para confirmar los valores por defecto de cada plan
- [«Seguridad informática»: ataques, defensa y buenas prácticas](https://aaramirez.github.io/seguridad-informatica/) · curso hermano
- [«Artefactos interactivos en Claude»: cuándo y cómo pedir un artefacto](https://aaramirez.github.io/artefactos-en-claude/) · curso hermano
- [Capítulo 9 de este curso: artefactos](https://aaramirez.github.io/funcionalidades-de-claude/09-artefactos.html) · curso
