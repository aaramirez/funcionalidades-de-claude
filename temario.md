---
titulo: "Tabla de contenido"
curso: "Claude de punta a punta: todas sus funcionalidades"
url: https://aaramirez.github.io/funcionalidades-de-claude/temario.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Tabla de contenido

*Los 32 capítulos con sus secciones, sus laboratorios y sus comparaciones.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/temario.html.

## Parte 1 · El mapa de Claude

Antes de usar cualquier funcionalidad conviene saber qué es Claude, por qué puertas se entra (las apps de Claude, Claude Code, la API y otras herramientas), qué plan se tiene y qué modelo responde.

### 01. El mapa: un modelo y muchas puertas

La diferencia entre el modelo, las apps de Claude (Claude apps), Claude Code y la plataforma para desarrolladores, y todas las superficies donde aparece Claude.

- Un motor y muchos vehículos: el modelo (Claude) frente a los productos que lo usan
- Las cuatro familias de productos: las apps de Claude, Claude Code, la plataforma para desarrolladores (*Claude Platform*) y Claude en otras herramientas
- Las superficies: claude.ai en la web, la app de escritorio para Windows, macOS y Linux (beta), las apps de iOS y Android, el Apple Watch, la extensión de Chrome, Office, Google Workspace, Slack y Google Meet
- La experiencia unificada: el chat y Cowork en una sola conversación, y el «look nuevo» en beta
- Estable, beta y vista previa de investigación (*research preview*): qué significa cada etiqueta y qué riesgo implica
- Cómo cambia Claude cada semana: el registro de cambios (*changelog*), las notas de versión de la API y cómo comprobar que algo sigue vigente
- Documentación oficial: claude.com/docs, support.claude.com, code.claude.com/docs y platform.claude.com/docs, y qué hay en cada sitio

**Laboratorios**

- El mapa interactivo: haz clic en una superficie (web, escritorio, móvil, Excel, Slack, terminal, API) y mira qué funcionalidades tiene y cuáles no
- Clasificador de etiquetas: arrastra funcionalidades a estable, beta o vista previa y compara con la documentación del 26 de diciembre de 2026

**La idea clave:** Claude es un modelo; lo que cambia de una puerta a otra es lo que el producto le deja hacer.

### 02. Planes, límites de uso y créditos

Free, Pro, Max, Ultra, Team, Enterprise, Educación y Gobierno: qué incluye cada uno, cómo funcionan los límites de 5 horas y semanales, y qué pasa cuando se acaban.

- Un plan de celular con minutos: por qué Claude mide el uso y no los mensajes
- Los planes individuales: Free, Pro, Max (5 veces Pro) y Ultra (el antiguo Max 20x)
- Los planes de organización: Team con asientos Standard y Premium, Enterprise con uso a tarifa de API, Claude para Educación y para Gobierno
- El límite de sesión de 5 horas, el límite semanal y el límite aparte de los modelos Fable
- Cuando se acaba: créditos de uso, paquetes de uso y la página Settings > Usage
- Qué comparten Claude, la app de escritorio y Claude Code, y qué se cobra aparte (la API, Claude Tag, Managed Agents)
- Comparación: tabla de planes con precios, funcionalidades y controles de administración
- Documentación oficial: claude.com/pricing y los artículos de cada plan y de límites de uso

**Laboratorios**

- Simulador de consumo: elige modelo, esfuerzo, largo de la conversación y archivos, y mira cuánto de tu límite de 5 horas y semanal gastas
- ¿Qué plan me conviene?: responde cinco preguntas y compara el plan recomendado con los demás

**La idea clave:** El límite se gasta según el modelo, el esfuerzo y el contexto: elegir bien rinde más que pagar más.

### 03. Los modelos: Fable, Opus, Sonnet y Haiku

La familia Claude 5, el esfuerzo y el pensamiento, la ventana de contexto y cómo elegir modelo para cada tarea.

- Cuatro cocineros con distinta experiencia y distinta velocidad: Fable 5.2, Opus 5.6, Sonnet 5.6 y Haiku 5.5
- Los modelos anteriores que siguen disponibles, los retirados, Mythos (de acceso limitado) y cómo se anuncia un retiro (*deprecation*)
- El selector de modelos y el cambio automático de modelo en una conversación
- El esfuerzo (*effort*: bajo, medio, alto, extra alto y máximo) y el pensamiento (*thinking*) que se ve en una sección desplegable
- La ventana de contexto (*context window*): hasta un millón de *tokens* y lo que pasa cuando se llena
- El enrutador automático de modelos (beta, Enterprise) y el modo rápido (*fast mode*)
- Comparación: modelo por modelo en capacidad, velocidad, costo y planes donde está
- Documentación oficial: los artículos de modelos y esfuerzo, y la página de modelos de la plataforma

**Laboratorios**

- Elige el modelo: diez tareas reales del trabajo y un selector de modelo y esfuerzo; mira la calidad, el tiempo y el consumo estimados
- La ventana de contexto se llena: agrega documentos y conversación y mira cuándo Claude resume o pierde el principio

**La idea clave:** Más modelo y más esfuerzo no siempre es mejor: se elige por la tarea.

## Parte 2 · Las apps de Claude: conversar, recordar y crear

Lo que se hace dentro de las apps de Claude (Claude apps: web, escritorio y móvil), sin conectar nada: conversar, buscar, recordar, organizar en proyectos y crear archivos, artefactos, documentos, hojas, presentaciones, diseños y tableros.

### 04. La conversación: pedir, adjuntar y personalizar

Cómo escribir un buen pedido, qué archivos e imágenes se pueden subir y cómo se personaliza Claude para que responda a tu manera.

- Pedirle a Claude como a un colega nuevo: contexto, tarea, formato y ejemplos
- Subir archivos e imágenes: formatos, tamaños, PDF largos y cuántos archivos por conversación
- Instrucciones para Claude (preferencias personales) y la transición de los estilos a las skills
- Contenido visual e interactivo en el chat: tarjetas, preguntas de opción múltiple y gráficos hechos al vuelo (beta)
- Idioma de la interfaz, apariencia, accesibilidad, recordatorios de descanso y horas de silencio
- Lo que Claude no hace: no genera fotos, y cómo maneja las matemáticas y los cálculos
- Documentación oficial: subir archivos, personalización, contenido visual e idioma

**Laboratorios**

- El constructor de pedidos: marca o quita contexto, ejemplo, formato y restricciones, y mira cómo cambia la respuesta
- ¿Lo puedo subir?: elige un tipo de archivo y su tamaño y mira si entra, cómo lo lee Claude y qué límite aplica

**La idea clave:** Un buen pedido dice para qué, con qué datos y en qué formato quieres la respuesta.

### 05. Búsqueda web, Research y búsqueda en tus fuentes

Cuándo Claude busca en la web con citas, cuándo conviene una investigación profunda y cómo busca en tus propias fuentes.

- Preguntarle a un compañero, ir a la biblioteca o encargar un informe: tres formas de buscar
- La búsqueda web: respuestas con citas, páginas que Claude abre y quién puede desactivarla
- Research (`/deep-research`): búsquedas encadenadas en la web y en tus conectores, con un informe citado
- La búsqueda empresarial (*enterprise search*) en las fuentes conectadas de la organización
- Cómo verificar una cita y por qué una fuente citada puede estar mal resumida
- Comparación: búsqueda web, pensamiento extendido y Research, según la guía oficial de cuándo usar cada uno
- Documentación oficial: búsqueda web, Research y búsqueda empresarial

**Laboratorios**

- ¿Busco, pienso o investigo?: doce preguntas y tres botones; compara tu elección con la recomendación y con el costo en tiempo y uso
- Revisor de citas: un informe con cinco citas, dos mal resumidas; encuéntralas abriendo cada fuente simulada

**La idea clave:** Se pide una investigación cuando la respuesta necesita varias fuentes, y se revisa cada cita antes de usarla.

### 06. Memoria, historial y privacidad de la conversación

Qué recuerda Claude entre conversaciones, cómo se controla, y cómo se busca, se comparte, se borra o se exporta una conversación.

- La libreta del asistente: la memoria por temas, la revisión en segundo plano y el historial de 30 días
- Pausar, reiniciar o apagar la memoria; la memoria de cada proyecto y los temas sensibles que no se guardan
- Importar memoria desde otra IA y exportar la de Claude (experimental)
- La búsqueda en chats anteriores y su interruptor
- Los chats incógnito: qué no se guarda y qué no se puede hacer en ellos
- Compartir una conversación con personas o con un enlace público, renombrar, borrar y exportar tus datos; el resumen mensual (*monthly recap*)
- Comparación: memoria, búsqueda en chats, instrucciones personales y conocimiento de un proyecto
- Documentación oficial: memoria y búsqueda en chats, incógnito, compartir y exportar

**Laboratorios**

- ¿Qué recuerda Claude?: una semana de conversaciones con la memoria encendida, en pausa o en incógnito; mira qué queda guardado en cada caso
- Compartir con cuidado: elige con quién compartir una conversación en un plan individual y en uno de organización, y mira quién puede verla

**La idea clave:** La memoria ayuda, pero se decide qué recuerda: lo sensible va en incógnito o no va.

### 07. Proyectos: el espacio de trabajo de un tema

Los proyectos clásicos con conocimiento e instrucciones, la nueva versión que coordina tareas en paralelo y cómo se comparten en equipo.

- Una carpeta con instrucciones pegadas en la tapa: qué es un proyecto
- El conocimiento del proyecto, las instrucciones y la búsqueda automática en documentos grandes (*RAG*, *Retrieval-Augmented Generation*)
- Compartir un proyecto en Team y Enterprise: ver o editar
- La nueva versión de los proyectos (beta): una conversación que reparte el trabajo en hilos paralelos en la nube y reemplaza a Dispatch
- Mover tus conversaciones a un proyecto y la memoria propia de cada proyecto
- Comparación: proyecto clásico, proyecto nuevo, memoria y skill
- Documentación oficial: qué son los proyectos y la nueva versión

**Laboratorios**

- Arma el proyecto del centro de atención: elige documentos e instrucciones y mira cómo cambian las respuestas de Claude a tres reclamos
- Clásico o nuevo: describe un trabajo y mira cómo lo resuelve cada versión, en un hilo o en varios en paralelo

**La idea clave:** Lo que se repite en muchas conversaciones va al proyecto, no a cada mensaje.

### 08. Crear archivos y analizar datos

Cómo Claude crea y edita Excel, Word, PowerPoint y PDF, analiza datos ejecutando código y qué límites tiene esa caja aislada.

- Un asistente con su propia computadora prestada: la ejecución de código en una caja aislada (*sandbox*)
- Crear y editar archivos: hojas con fórmulas, documentos, presentaciones, PDF, CSV y gráficos
- Analizar datos: subir un Excel, pedir un resumen, un gráfico o una limpieza, y revisar el código que corrió
- La red de la caja aislada: abierta, solo para paquetes o cerrada, según el plan y el administrador
- Guardar en Google Drive, descargar y los límites de tamaño
- Comparación: archivo descargable, artefacto y documento de Claude Docs
- Documentación oficial: crear y editar archivos con Claude

**Laboratorios**

- Finanzas con datos de ejemplo: sube la hoja de cobros de la empresa ficticia, pide tres análisis y mira el código, el resultado y el archivo que se descarga
- ¿Archivo, artefacto o documento?: elige el entregable y mira cuál conviene según quién lo usa y si se va a editar en equipo

**La idea clave:** Si Claude calculó algo, el código que corrió es la prueba: se revisa antes de confiar en la cifra.

### 09. Artefactos: páginas y aplicaciones que se tocan

Qué es un artefacto, cómo se comparte, cómo guarda datos, cómo llama a Claude y a tus conectores, y cómo se instala como app de escritorio con permisos.

- La conversación y lo que queda servido en la mesa: qué es un artefacto y dónde se guardan
- Compartir: ver, comentar y editar; dentro y fuera de la organización; y el enlace público
- Artefactos que guardan datos (persistencia) y que usan Claude y tus conectores sin claves de API
- Explore (beta) y los perfiles públicos de Claude (beta, Max y Ultra)
- Instalar un artefacto como app de escritorio (beta): los cinco permisos (acceso completo, notificaciones, atajos, ventana flotante y barra de menú o bandeja) y por qué la organización puede bloquear el acceso completo
- Actualizar, dejar de compartir o eliminar un artefacto, también si alguien ya lo instaló
- Cómo pedirlos, iterarlos y una galería de ejemplos: en el curso «Artefactos interactivos en Claude»
- Documentación oficial: qué son los artefactos, compartirlos, Explore e instalarlos como app

**Laboratorios**

- La matriz de permisos: elige qué hace la app (leer archivos, avisar, flotar, ejecutar programas), el plan y la política de la organización, y mira qué permiso pide y si se puede dar
- ¿Quién lo ve?: cambia cómo está compartido un artefacto y en qué versión, y mira qué ve cada persona

**La idea clave:** Un artefacto es software: se comparte con intención, se revisa lo que pide y se puede retirar.

### 10. Claude Docs, Sheets, Slides y Whiteboards

Los documentos vivos, las hojas de cálculo, las presentaciones y las pizarras que se trabajan con Claude y con el equipo en tiempo real.

- Escribir a cuatro manos con un colega que nunca se cansa: las plantillas de artefacto
- Claude Docs: documentos vivos con pestañas, comentarios, colaboración en tiempo real y exportación a Word, PDF, Markdown y Google Docs
- Claude Sheets: fórmulas, gráficos, historial, importar y exportar
- Claude Slides: presentaciones que se editan, se presentan y se exportan a PowerPoint y PDF
- Claude Whiteboards: hablar, escribir y dibujar mientras Claude arma el diagrama
- Comparación: Claude Docs frente a Word o Google Docs, Sheets frente a Excel y Slides frente a PowerPoint con Claude
- Documentación oficial: Claude Docs, Sheets, Whiteboards y Slides

**Laboratorios**

- ¿Qué plantilla uso?: elige qué necesitas entregar, a quién y cómo se va a editar, y mira la plantilla recomendada y la alternativa
- Un documento que se escribe solo y en equipo: simula a tres personas y a Claude editando el mismo documento y mira cómo se resuelven los cambios

**La idea clave:** Cuando el trabajo es de varios, se hace en un documento vivo y no en archivos que van y vienen.

### 11. Claude Design, Motion, 3D Builds y Claude Data

Diseños y prototipos con el sistema de diseño de tu organización, animaciones cortas, objetos en 3D para imprimir y tableros y relatos con datos, con consultas certificadas.

- Claude Design: diseños, prototipos interactivos y piezas de una página, con edición en lienzo y exportación a PDF, PowerPoint, HTML, Canva y Google Slides
- El sistema de diseño de la organización y el fin del sitio independiente de Claude Design
- Claude Motion: explicadores y gráficos animados que salen como video MP4
- Claude 3D Builds (beta): describir un objeto y obtener un modelo para probar e imprimir
- Claude Data: preguntas en lenguaje natural sobre un almacén de datos, tableros y relatos con datos
- Las consultas certificadas y el compartir en vivo: cuando el equipo de datos garantiza la cifra
- Comparación: un tablero en Claude Data, un artefacto hecho a mano y un tablero en una herramienta de inteligencia de negocios
- Documentación oficial: Claude Design, Motion, 3D Builds y Claude Data

**Laboratorios**

- Cifra certificada o no: dos tableros con la misma pregunta, uno con consulta certificada; mira de dónde sale cada número y por qué difieren
- Del prototipo a la presentación: elige un diseño, su formato de salida y mira qué se conserva y qué se pierde al exportar

**La idea clave:** Un número que va a decidir algo tiene que salir de una consulta que alguien responsable aprobó.

### 12. Las apps de Claude: voz, móvil y escritorio

Las apps de Claude (Claude apps) fuera del navegador: el modo voz, el dictado, la escritura rápida, los atajos, los widgets y el reloj, y lo que solo hace la app de escritorio.

- Hablarle a Claude mientras manejas o caminas: el modo voz, sus voces, sus conectores y sus idiomas
- Dictado en el móvil, entrada rápida en Mac (*Quick entry*) y escritura rápida en cualquier aplicación (*Quick write*, beta)
- Atajos, Siri, widgets de iOS y Android, y los widgets que Claude te fabrica (beta)
- Claude en el Apple Watch y los enlaces que abren Claude con un pedido listo
- La app de escritorio: instalación, canales de actualización estable y reciente, extensiones y lo que no tiene la web
- Finanzas personales (beta, solo Estados Unidos) y otras funcionalidades por región
- Comparación: qué se puede hacer en la web, en el escritorio, en el móvil y en el reloj
- Documentación oficial: modo voz, apps móviles, app de escritorio, Quick entry, Quick write, widgets y Apple Watch

**Laboratorios**

- El día de Germán, jefe de técnicos: elige en cada momento del día la superficie y el modo (voz, dictado, widget, reloj) y mira qué puede hacer y qué no

**La idea clave:** La mejor superficie es la que tienes a mano en ese momento, siempre que tenga la funcionalidad que necesitas.

## Parte 3 · Conectar Claude con tu trabajo

Claude rinde más cuando ve tus aplicaciones y sabe cómo trabaja tu equipo: conectores, skills, plugins y Claude dentro de las herramientas que ya usas.

### 13. Conectores y MCP: Claude con tus aplicaciones

El directorio de conectores, los permisos por herramienta, los conectores propios y locales, los interactivos y cómo la organización los controla.

- Un enchufe universal: qué es el protocolo de contexto de modelos (*MCP*, *Model Context Protocol*) sin tecnicismos
- El directorio: Google Workspace, Microsoft 365, Slack, Salesforce, GitHub y cientos más, y los permisos que hereda Claude de ti
- Permisos por herramienta: siempre permitir, pedir aprobación, preguntar siempre o bloquear
- Conectores personalizados por URL, extensiones de escritorio y servidores locales
- Conectores interactivos (*MCP Apps*), enviar y guardar archivos en apps conectadas (beta) e iniciar sesión con Claude en otras apps (beta)
- Lo que controla la organización: conectores aprobados, autoconexión, túneles MCP hacia la red privada (Enterprise)
- Comparación: conector, extensión de escritorio, conector interactivo y búsqueda web
- Documentación oficial: conectores, directorio, conectores personalizados, locales e interactivos

**Laboratorios**

- Los permisos de un conector: conecta un correo simulado y decide qué herramientas se permiten; mira qué hace Claude ante cinco pedidos y cuándo te pregunta
- Inyección de instrucciones: un correo trae una orden escondida; mira qué pasa con cada nivel de permiso

**La idea clave:** Un conector le presta tus permisos a Claude: se da solo lo necesario y lo que cambia cosas pide aprobación.

### 14. Skills y plugins: enseñarle a Claude cómo trabaja tu equipo

Las skills integradas, propias, de la organización y de socios; los plugins que las empaquetan con conectores; y cómo se crean, comparten y revisan.

- El manual de procedimientos que el asistente lee solo cuando lo necesita: qué es una skill
- Las skills integradas (Excel, Word, PowerPoint, PDF), las de socios y las que creas tú
- Crear una skill con Claude: instrucciones, ejemplos y archivos de apoyo
- Las skills de la organización: subirlas, publicarlas, revisarlas y el escaneo de seguridad (Enterprise)
- Plugins: skills y conectores en un solo paquete para el chat, Cowork y Claude Code; la biblioteca de la organización
- Comparación: instrucciones personales, proyecto, skill y plugin
- Documentación oficial: qué son las skills, cómo usarlas y crearlas, y los plugins

**Laboratorios**

- Escribe la skill de respuesta a reclamos: arma sus partes y mira cuándo Claude la carga y cómo cambia la respuesta
- ¿Instrucción, proyecto, skill o plugin?: ocho situaciones de trabajo; elige dónde va cada cosa y compara con la recomendación

**La idea clave:** Lo que tu equipo sabe hacer bien se escribe una vez como skill y lo usa todo el mundo.

### 15. Claude dentro de Excel, Word, PowerPoint, Outlook, Google y Chrome

Los complementos de Microsoft 365, la barra lateral de Google Docs, Sheets y Slides, y la extensión Claude en Chrome con sus riesgos.

- Llevar al asistente a tu escritorio en vez de llevarle los papeles: Claude dentro de cada aplicación
- Claude para Excel: preguntas con citas de celda, supuestos que conservan las fórmulas, modelos y tablas dinámicas
- Claude para Word, PowerPoint y Outlook, y el contexto compartido entre las aplicaciones de Microsoft 365
- Claude en Google Docs, Sheets y Slides (beta): ediciones en el lugar y cuándo pide permiso
- Claude en Chrome: el panel lateral, varias pestañas, flujos grabados, tareas programadas y cómo usarlo con seguridad
- Comparación: el complemento de Office, el conector de Microsoft 365 y subir el archivo al chat
- Documentación oficial: Claude para Excel, PowerPoint, Word y Outlook, Google Workspace y Claude en Chrome

**Laboratorios**

- Óscar ajusta un supuesto: una hoja de presupuesto simulada; cambia una hipótesis con Claude y mira qué celdas cambian, cuáles cita y qué fórmulas se conservan
- ¿Complemento, conector o archivo?: elige la tarea y mira cuál de los tres caminos conviene y por qué

**La idea clave:** Claude dentro de la aplicación ve lo que ves tú y edita en el lugar: se revisa cada cambio antes de aceptarlo.

### 16. Claude en el equipo: Meetings y Claude Tag en Slack

Claude como participante de una reunión de Google Meet y como compañero en los canales de Slack, con su memoria, sus límites y su costo.

- Un integrante más del equipo, visible para todos: lo que cambia cuando Claude trabaja en grupo
- Claude Meetings (beta): se une a Google Meet, toma notas, responde y crea documentos, pizarras y presentaciones; qué guarda y qué no
- Claude Tag: se le escribe a @Claude en un canal o mensaje directo y trabaja en una caja aislada; memoria por canal
- Rutinas programadas en Slack y cómo se cobra Tag (por uso, con límite de gasto de la organización)
- Quién lo activa y quién lo puede usar en Team y Enterprise
- Comparación: Meetings, Tag, una conversación compartida y un proyecto de equipo
- Documentación oficial: Claude Meetings y Claude Tag

**Laboratorios**

- La reunión de seguimiento: una reunión simulada con Claude presente; elige qué le pides durante y después y mira las notas, las tareas y el documento que deja

**La idea clave:** Cuando Claude trabaja para un grupo, todo el grupo sabe que está ahí y qué guarda.

## Parte 4 · Delegar: Claude que trabaja solo

De pedir respuestas a encargar trabajo: tareas largas que Claude hace solo, con tu navegador o tu computadora, y un agente que se adelanta y te escribe primero.

### 17. Cowork: delegar una tarea completa

Cómo se encarga una tarea de varios pasos, dónde corre, qué carpetas ve, cómo se aprueba lo que hace y cómo se programa para que se repita.

- Encargar en vez de preguntar: de la respuesta al entregable terminado
- La tarea en la nube y la tarea en tu computadora: qué corre dónde y cuándo hace falta la app de escritorio abierta
- Las carpetas de confianza y la protección contra borrados
- Los modos de permiso: automático y manual, y las aprobaciones desde el móvil
- Tareas programadas: «cada lunes a las 9», la página de tareas programadas y cuándo corren aunque la computadora esté apagada
- Proyectos en Cowork, seguir una tarea desde el móvil, el retiro de Dispatch y cómo pasar una tarea a Claude Code
- Comparación: chat, Cowork y una tarea programada
- Documentación oficial: Cowork, superficies, seguridad y tareas programadas

**Laboratorios**

- Encarga el informe semanal de Celia: escribe el pedido, elige carpetas y modo de permiso, y mira los pasos, las aprobaciones y el entregable
- ¿Nube o computadora?: elige qué necesita la tarea (archivos locales, navegador, código) y mira dónde corre y qué pasa si cierras la tapa

**La idea clave:** Se delega una meta con su entregable y sus límites, y se revisa el resultado, no cada paso.

### 18. El navegador integrado, el navegador en la nube y el uso de la computadora

Cómo Claude navega sitios con tus sesiones, usa un navegador propio en la nube o maneja tu pantalla, y cómo se limita lo que puede tocar.

- Prestar el teclado: de usar conectores a usar el navegador y, como último recurso, la pantalla
- El navegador integrado de la app de escritorio: sesiones guardadas, importar cookies y sitios permitidos
- El navegador en la nube (beta): un navegador en servidores de Anthropic del que puedes tomar el control
- El uso de la computadora (*computer use*): ver la pantalla, hacer clic y escribir; permisos por aplicación y niveles de acceso
- Los riesgos: instrucciones escondidas en páginas, acciones irreversibles y datos a la vista
- Comparación: conector, navegador integrado, navegador en la nube, Claude en Chrome y uso de la computadora
- Documentación oficial: navegador integrado, navegador en la nube y uso de la computadora

**Laboratorios**

- La escalera de acceso: una tarea y cinco caminos posibles; mira cuál elige Claude primero, qué permiso pide y qué puede salir mal en cada uno

**La idea clave:** Cuanto más se parece a una persona usando la pantalla, más lento y más riesgoso: se prefiere el conector.

### 19. Duet: el agente que se adelanta

El agente proactivo con su propia computadora en la nube: el resumen de la mañana, los canales, las tareas y lo que pregunta antes de actuar.

- El asistente que llega antes que tú y te dice qué necesita tu atención
- El resumen de la mañana (*morning brief*) y la revisión de tus apps cada pocas horas
- El hilo principal, los canales por tema y las pestañas de tareas y de trabajos terminados
- Su computadora y su navegador en la nube, las reglas permanentes y lo que siempre pregunta antes (enviar, pagar, borrar)
- Duet en iOS, Android, la web y la app de Mac; pagos con tarjeta de un solo uso (en algunos países)
- Disponibilidad: planes, países y Enterprise en beta privada; lo que todavía no hace
- Comparación: Duet frente a Cowork y a las tareas programadas
- Documentación oficial: Claude Duet y Duet para Mac

**Laboratorios**

- Una semana con Duet: tu correo y tu calendario simulados; mira qué te propone cada mañana, qué hace solo y qué te pregunta, y cambia sus reglas

**La idea clave:** Un agente proactivo se configura con reglas claras de qué puede hacer solo y qué tiene que preguntar.

## Parte 5 · Claude Code: construir software con agentes

La herramienta de Claude para programar: dónde corre, cómo se le da contexto y límites, cómo se extiende, cómo trabaja en paralelo y cómo revisa y entrega código. Para quien desarrolla software.

### 20. Claude Code: qué es y dónde corre

El bucle del agente que lee, edita y ejecuta, y todas sus superficies: terminal, IDE, escritorio, web, móvil, control remoto, Chrome y uso de la computadora.

- Un programador que lee el proyecto, propone, ejecuta y corrige: el bucle del agente (*agentic loop*)
- La terminal (CLI, *Command Line Interface*), las extensiones de VS Code y JetBrains, y la pestaña Code de la app de escritorio con SSH y WSL
- Claude Code en la web y las sesiones en la nube, los entornos en la nube y los autoalojados
- El móvil, el control remoto (*Remote Control*), compartir sesiones y los enlaces que abren una sesión lista
- Projects en Claude Code (beta), Claude en Chrome para probar aplicaciones y el uso de la computadora
- Instalación, primer uso, voz y accesibilidad en la terminal
- Comparación: terminal, IDE, escritorio, web y móvil
- Documentación oficial: code.claude.com/docs (visión general, plataformas, disponibilidad por plan)

**Laboratorios**

- El bucle del agente paso a paso: un error en un proyecto de ejemplo; avanza turno por turno y mira qué lee, qué propone, qué ejecuta y qué corrige
- ¿Dónde abro la sesión?: elige dónde está el código, cuánto dura la tarea y desde dónde la sigues, y mira la superficie recomendada

**La idea clave:** Claude Code es el mismo agente en todas partes; la superficie decide dónde corre y desde dónde lo diriges.

### 21. Contexto, permisos y seguridad en Claude Code

CLAUDE.md, la memoria automática, la configuración por niveles, las sesiones, la compactación, los puntos de control y los modos de permiso con el sandbox.

- El manual del proyecto: CLAUDE.md, las reglas por carpeta y la memoria automática
- La configuración por niveles (administrada, de usuario, de proyecto y local) y la precedencia
- Sesiones, compactación del contexto, puntos de control (*checkpoints*) para deshacer y *worktrees* para trabajar aislado
- Modelos, esfuerzo, modo rápido, asesor (*advisor*, experimental) y *Code Mode* (experimental)
- Los modos de permiso: manual, aceptar ediciones, modo plan, modo automático con su clasificador y omitir permisos
- El sandbox de Bash, los contenedores de desarrollo y la seguridad de los datos
- Comparación: los modos de permiso según el riesgo de la tarea
- Documentación oficial: memoria, configuración, sesiones, puntos de control, modelos y permisos

**Laboratorios**

- Elige el modo de permiso: diez acciones de Claude (leer, editar, instalar, borrar, hacer push) con cada modo; mira qué pasa solo, qué pregunta y qué se bloquea
- La precedencia de la configuración: cambia una regla en cada nivel y mira cuál gana

**La idea clave:** El contexto dice qué saber; los permisos dicen qué se puede hacer sin preguntar.

### 22. Extender Claude Code: skills, plugins, hooks, subagentes, MCP y mods

Todas las formas de agregarle capacidades a Claude Code y cuándo usar cada una.

- Una caja de herramientas con piezas de distinto tamaño: el mapa de extensiones
- Skills y las skills incluidas (`/run`, `/verify`, `/batch`, `/loop`, `/simplify` y más)
- Plugins y marketplaces, plugins de inteligencia de código y la evaluación de plugins (`claude plugin eval`)
- Hooks: automatizaciones fijas en cada evento (antes y después de una herramienta, al terminar, al compactar)
- Subagentes con contexto propio y servidores MCP; los eventos MCP y los canales (vista previa)
- Mods: paneles y comandos que cambian la interfaz; estilos de salida, barra de estado y atajos
- Comparación: CLAUDE.md, skill, hook, subagente, MCP, plugin y mod
- Documentación oficial: extensiones, skills, plugins, hooks, subagentes, MCP y mods

**Laboratorios**

- ¿Con qué lo resuelvo?: diez necesidades de un equipo de desarrollo; elige la extensión y compara con la recomendación oficial

**La idea clave:** Lo que debe pasar siempre va en un hook; lo que Claude decide cuándo usar va en una skill.

### 23. Trabajo en paralelo y automatización

Subagentes, la vista de agentes, los equipos de agentes, los workflows y ultracode, los mensajes entre sesiones y la automatización con /loop, /schedule, modo sin interfaz y CI.

- De un programador a un equipo: cuándo conviene repartir el trabajo
- Tareas en segundo plano, la vista de agentes (vista previa) y los equipos de agentes (experimental)
- Los workflows dinámicos, `/deep-research` y ultracode
- Mensajes entre sesiones, `/batch` para cambios masivos y `/goal` para trabajar hasta cumplir una condición
- `/loop`, `/schedule` (tareas programadas en la nube, vista previa) y las tareas programadas del escritorio
- El modo sin interfaz (`claude -p`), GitHub Actions, GitLab CI/CD y Claude Tag
- Comparación: subagentes, vista de agentes, equipos, workflows y proyectos, según la página oficial
- Documentación oficial: agentes en paralelo, workflows, tareas programadas, modo sin interfaz y CI

**Laboratorios**

- Reparte la migración: un cambio en 30 módulos; elige subagentes, workflow o `/batch` y mira el tiempo, el consumo y cuántos errores se escapan

**La idea clave:** El paralelismo ahorra tiempo pero gasta uso: se reparte lo independiente y se verifica cada resultado.

### 24. Revisión, seguridad y entrega del código

La revisión local y en la nube, el servicio de revisión de cada PR, PR Steward, Claude Approvals, /ship y la seguridad del código.

- El segundo par de ojos que no se cansa: por qué revisar el código que escribe un agente
- `/code-review` y sus niveles, `/simplify` y `/security-review`
- Ultrareview (vista previa): una flota de agentes en la nube que reproduce cada error
- Claude Ship: la revisión de cada PR, PR Steward (beta) y Claude Approvals (beta) con sus políticas por ruta
- `/ship` y `/steward`: subir el cambio, abrir el PR y vigilarlo sin fusionarlo nunca
- Claude Security, `/eval-builder`, `/skill-doctor`, `/insights` y la guía de incorporación del equipo
- Comparación: revisión local, Ultrareview y el servicio de revisión de PR
- Documentación oficial: revisión de código, Ultrareview, Claude Ship, Approvals y Claude Security

**Laboratorios**

- Un PR con tres errores escondidos: corre la revisión en distintos niveles y mira cuáles encuentra cada uno, cuánto tarda y cuánto cuesta

**La idea clave:** Ningún cambio de un agente se fusiona sin revisión; el agente prepara, la persona decide.

## Parte 6 · La plataforma para desarrolladores

Construir productos propios sobre Claude: la API, sus herramientas, los agentes alojados o en tu proceso, las nubes donde se contrata y el protocolo MCP.

### 25. La Claude API: mensajes, modelos y costos

La consola, las claves y los espacios de trabajo, la Messages API con todas sus funciones, los precios, el caché, los lotes y los límites de tasa.

- Pedir por ventanilla en vez de entrar a la tienda: qué es una API (*Application Programming Interface*)
- La consola en platform.claude.com, las claves, los espacios de trabajo (*workspaces*) y el Playground
- La Messages API: mensajes, sistema, streaming, imágenes, PDF, pensamiento adaptativo, esfuerzo, salidas estructuradas y citas
- Contexto largo: un millón de *tokens*, compactación, edición de contexto e hilos de mensajes (beta)
- Costos: precio por millón de *tokens*, caché de *prompts*, Batch API, Files API, modo rápido y residencia de datos
- Límites de tasa, niveles de uso, límites de gasto, rechazos y respaldo (*fallback*), y la versión de la API vigente
- Comparación: tiempo real o por lotes, con o sin caché, y modelo por modelo en costo
- Documentación oficial: platform.claude.com/docs (visión general de funciones, precios y límites)

**Laboratorios**

- Calculadora de costo de la API: elige modelo, *tokens* de entrada y salida, caché y lote, y mira el costo de mil pedidos
- La anatomía de un pedido: arma un pedido a la Messages API campo por campo y mira la respuesta, los *tokens* y la razón de parada

**La idea clave:** En la API se paga por *token*: el caché y los lotes son la forma más simple de bajar el costo.

### 26. Herramientas, MCP y Skills en la API

Cómo Claude llama a tus funciones, las herramientas que ejecuta Anthropic, el conector MCP y las Agent Skills.

- Darle a Claude un teléfono con números guardados: el uso de herramientas (*tool use*)
- Herramientas propias, uso en paralelo, el ejecutor de herramientas (*tool runner*), herramientas asíncronas y llamadas desde código
- La búsqueda de herramientas en catálogos grandes y la herramienta asesora (beta)
- Las herramientas del servidor: búsqueda web, lectura de páginas, ejecución de código y memoria
- Uso de la computadora y del navegador, editor de texto y Bash
- El conector MCP (beta), los túneles MCP y las Agent Skills con su API
- Comparación: herramienta propia, herramienta del servidor, servidor MCP y skill
- Documentación oficial: uso de herramientas, referencia de herramientas, conector MCP y Agent Skills

**Laboratorios**

- El ciclo de una herramienta: Claude pide el clima de tres ciudades; mira el pedido, la llamada, el resultado y la respuesta final, en serie y en paralelo

**La idea clave:** Claude decide qué herramienta usar; tu código decide qué hace la herramienta y qué devuelve.

### 27. Agentes: el Agent SDK y Managed Agents

Las cuatro formas oficiales de construir con Claude y los agentes alojados por Anthropic, con sus entornos, sesiones, memoria, credenciales y despliegues.

- Armar el auto, comprar uno o alquilarlo con chofer: cliente de la API, Agent SDK, Claude Code y Managed Agents
- El Claude Agent SDK en Python y TypeScript: el mismo agente de Claude Code dentro de tu programa
- Managed Agents (beta): el agente, el entorno en la nube, las sesiones y los eventos
- Orquestación de varios agentes, flujos de trabajo y resultados con rúbrica
- Memoria, *dreams* (vista previa), credenciales en bóvedas (*vaults*), políticas de permisos y presupuestos
- Despliegues programados, *webhooks*, acceso a GitHub, sandboxes autoalojados y el servicio completo autoalojado
- Comparación: la tabla oficial de las cuatro opciones
- Documentación oficial: Agent SDK y Managed Agents

**Laboratorios**

- ¿Cliente, SDK, Claude Code o Managed Agents?: describe tu producto y mira la opción recomendada, quién opera qué y cómo se cobra

**La idea clave:** Cuanto más opera Anthropic por ti, menos controlas y menos mantienes: se elige según quién debe tener el control.

### 28. Claude en tu nube, los SDKs y el protocolo MCP

Contratar Claude en AWS, Google Cloud o Microsoft Foundry, las bibliotecas oficiales y cómo se construye un servidor MCP.

- Comprar en la tienda de la marca o en el supermercado donde ya tienes cuenta: las nubes
- Amazon Bedrock (la versión nueva y la heredada) y Claude Platform on AWS
- Claude Models on Google Cloud: la oferta operada por Anthropic y la operada por Google (antes Vertex AI)
- Claude en Microsoft Foundry y qué funcionalidades no están en cada nube
- Los SDKs oficiales por lenguaje, la CLI `ant`, el proveedor de Terraform, la compatibilidad con el SDK de OpenAI e iniciar sesión con Claude en tu app
- El protocolo MCP: servidores, clientes, la especificación vigente, los SDKs y las MCP Apps
- Comparación: la API directa frente a cada nube en funcionalidades, facturación y datos
- Documentación oficial: las páginas de cada nube, los SDKs y modelcontextprotocol.io

**Laboratorios**

- ¿Qué nube?: marca las funcionalidades que necesitas y dónde está tu empresa, y mira qué ofertas las tienen y cuáles no

**La idea clave:** La misma familia de modelos llega por varias nubes, pero no todas las funcionalidades llegan a todas.

## Parte 7 · Administrar, gobernar y decidir

Lo que necesita quien administra Claude en una organización, lo que todos deben saber de sus datos, y la gran comparación para decidir qué usar en cada caso.

### 29. Administrar Claude en una organización

Roles, identidad, las políticas que activan o apagan cada funcionalidad, el despliegue en equipos y celulares, Claude Code administrado, la pasarela Claude apps gateway y las analíticas de uso.

- El tablero de interruptores de un edificio: la consola de administración de Team y Enterprise
- Miembros, roles y grupos; inicio de sesión único (*SSO*, *Single Sign-On*), aprovisionamiento automático (*SCIM*) y dominios verificados
- Las políticas por funcionalidad: modelos, búsqueda web, memoria, conectores, skills, plugins, artefactos y Explore, la experiencia unificada, Cowork, Duet, Tag, Meetings, Chrome, navegador, uso de la computadora y el acceso completo de las apps de escritorio
- Desplegar la app de escritorio, Claude para Intune, restringir las apps móviles y el centro de seguridad
- Claude Code en la organización: configuración administrada, MCP y plugins permitidos, pasarelas y proveedores de nube
- Claude apps gateway: la pasarela propia de Anthropic para Claude Code, con inicio de sesión único, modelos por grupo y límites de gasto
- Analíticas de uso, informes inteligentes, etiquetas de proyecto, centros de costo y OpenTelemetry
- Comparación: qué controla un administrador en Team y qué solo en Enterprise
- Documentación oficial: la colección de Team y Enterprise, la guía de despliegue y la administración de Claude Code

**Laboratorios**

- La consola de Irene: activa y apaga funcionalidades por rol y mira qué ve y qué no ve cada empleado de la empresa ficticia, y qué error le aparece
- ¿Qué tope de gasto se aplica?: cambia los topes de la persona, de sus grupos y de la organización en Claude apps gateway y mira cuál manda y si el siguiente pedido pasa

**La idea clave:** Se activa por grupos y con propósito: cada interruptor encendido es una capacidad y también un riesgo.

### 30. Datos, privacidad y seguridad

Qué pasa con lo que le escribes a Claude según el plan, la retención, el cifrado, la auditoría, las certificaciones y las políticas que rigen a Claude.

- Términos de consumidor y términos comerciales: por qué tu cuenta personal y la de la empresa no son lo mismo
- El entrenamiento con tus conversaciones: la opción del usuario en planes individuales y la regla en Team, Enterprise y la API
- Retención, retención personalizada, retención cero (*ZDR*, *Zero Data Retention*), claves propias (*CMEK*) e inferencia solo en Estados Unidos
- Registros de auditoría, la API de cumplimiento (*Compliance API*), listas de IP permitidas y HIPAA
- El Trust Center, las certificaciones (SOC 2, ISO 27001, ISO 42001) y los subprocesadores
- La política de uso, la política de escalado responsable, la constitución de Claude y el centro de transparencia
- Comparación: qué cambia en privacidad entre Free, Pro, Team, Enterprise y la API
- Documentación oficial: privacy.claude.com, trust.anthropic.com y las políticas de Anthropic

**Laboratorios**

- ¿Adónde va lo que escribo?: elige el plan, la configuración y el tipo de conversación, y mira si se guarda, cuánto tiempo, quién la puede ver y si puede usarse para entrenar

**La idea clave:** Antes de pegar un dato en Claude se pregunta en qué cuenta estás y qué dicen los términos de esa cuenta.

### 31. Aprender, pedir ayuda y seguir los cambios

Claude Academy, el centro de ayuda, las cuatro documentaciones, el registro de cambios, la página de estado y la comunidad.

- Un producto que cambia cada semana: cómo no quedarse con información vieja
- Claude Academy: los cursos oficiales y el asistente dentro de los cursos
- El centro de ayuda, la documentación de las apps, de Claude Code y de la plataforma, y cómo buscar en ellas
- El registro de cambios, las notas de versión de la API, la página de estado del servicio y el blog
- La comunidad, los embajadores y cómo reportar un problema o una vulnerabilidad
- Cómo verificar que una funcionalidad de este curso sigue vigente
- Documentación oficial: academy.claude.com, support.claude.com, claude.com/changelog y status.claude.com

**Laboratorios**

- Detective de novedades: cinco afirmaciones sobre Claude; decide en qué fuente oficial se comprueba cada una y si sigue vigente

**La idea clave:** Ante la duda, la fuente es la documentación oficial con fecha, no un video ni una publicación de terceros.

### 32. ¿Qué uso para qué? La gran comparación

Todas las funcionalidades lado a lado: superficies, formas de guardar contexto, formas de crear, formas de conectar, agentes y caminos para desarrolladores, con un árbol de decisión.

- El mapa completo: cada funcionalidad del curso en una sola tabla con su plan, su estado y su documentación
- Guardar contexto: instrucciones, memoria, proyecto, skill y plugin
- Crear: respuesta, archivo, artefacto, Docs, Sheets, Slides, Whiteboards, Design, Motion y Data
- Conectar: conector, extensión, complemento de Office, Google, Chrome, navegador y uso de la computadora
- Delegar: chat, Cowork, tarea programada, Duet, Tag, Meetings y Claude Code
- Construir: Claude Code, la API, el Agent SDK, Managed Agents y las nubes
- Diez casos de la empresa ficticia resueltos de punta a punta, de un área a otra

**Laboratorios**

- El árbol de decisión: responde qué quieres lograr, con qué datos, para quién y con qué plan, y mira la funcionalidad recomendada, la alternativa y el enlace a su documentación
- La tabla completa filtrable: filtra por plan, superficie, estado o área y mira qué funcionalidades tienes a tu alcance

**La idea clave:** Para cada tarea hay una funcionalidad que encaja mejor; conocerlas todas es saber elegir.
