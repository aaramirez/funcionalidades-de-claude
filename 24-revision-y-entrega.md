---
titulo: "Revisión, seguridad y entrega del código"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 24 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Revisión, seguridad y entrega del código

*Adrián Cuéllar terminó con Claude Code el PR #128, «Descuento por pago anticipado», del repositorio portal-clientes. Las pruebas pasan, pero el cambio esconde tres errores. Este capítulo recorre las capas que lo revisan antes de que se fusione: la revisión local con /code-review y sus niveles, Ultrareview en la nube, el servicio de revisión de cada PR (Claude Ship), /ship y /steward, y las herramientas de seguridad y de medición. Harás un laboratorio con el PR #128 y dos prácticas: una que reproduce uno de sus errores y otra que compara en la documentación los tres agentes de Claude Ship.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html.

**Adrián Cuéllar**, desarrollador de backend de la empresa de servicios ficticia, pasó la tarde con Claude Code, el agente de programación de Anthropic, armando el cambio **#128 «Descuento por pago anticipado»** del repositorio `portal-clientes`, la web de autogestión de los clientes. Un cliente que paga antes de la fecha de cobro recibe un 5 % de descuento. Corrió `npm test`, las pruebas pasaron y el código se ve limpio. Sin embargo, el cambio esconde tres errores, y el capítulo trata de cómo encontrarlos antes de que lleguen a los 150.000 clientes: quién revisa un cambio que escribió un agente, con qué herramienta, a qué costo y quién tiene la última palabra. Aquí **fusionar** (*merge*) es unir el cambio a la rama principal del código. Este capítulo continúa los anteriores de Claude Code: el [20](https://aaramirez.github.io/funcionalidades-de-claude/20-claude-code-y-sus-superficies.html) explica qué es y dónde corre, el [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html) sus permisos y el [23](https://aaramirez.github.io/funcionalidades-de-claude/23-paralelo-y-automatizacion.html) el trabajo en paralelo.

**Actualizado al 21 de diciembre de 2026.** Una advertencia, una sola vez. Lo que aquí se dice del producto se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 21 de diciembre de 2026. Claude cambia cada semana, y la documentación vigente manda sobre este texto: el [registro de cambios](https://claude.com/changelog) dice qué es nuevo.

## El segundo par de ojos que no se cansa: por qué revisar el código que escribe un agente

Un autor lee su propio texto y ve lo que quiso escribir, no lo que escribió. Por eso las editoriales tienen un corrector: otra persona, con ojos frescos, que no sabe lo que el autor «quería decir» y por eso ve lo que de verdad dice la página.

> **Imagínalo así.** El corrector. Un agente es un autor muy veloz, y la velocidad agranda el problema: escribe en una tarde lo que a una persona le tomaría días, pero también se le escapa lo que a cualquier autor. La revisión es el corrector. Y la persona que aprueba el cambio es la editora: el corrector señala, la editora decide qué se publica.

Que el autor sea un agente no cambia la regla de oro: **quien escribe no es quien aprueba**. La documentación oficial es honesta sobre el límite de los revisores automáticos: usan inteligencia artificial y pueden dejar pasar errores, y una revisión sin hallazgos no prueba que el código esté libre de errores ni que sea seguro. Por eso las revisiones se apilan en capas, cada una en un momento distinto.

*Diagrama: **Las capas de revisión.** De izquierda a derecha, cuatro momentos de la vida de un cambio. Mientras Claude escribe: el plugin de seguridad (*security-guidance*) y `/simplify`. Antes de subir: `/code-review`, `/security-review` y, para cambios grandes, Ultrareview. En el PR: el servicio Claude Ship, con Code Review, PR Steward y Claude Approvals. Al final: la persona fusiona el cambio, siempre. Debajo, una barra marca cuánto cuesta cada capa: la local cuenta en tu uso, las de la nube se cobran como créditos de uso.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html#24-diagrama-1))

Estos son los tres errores escondidos del PR #128. Los fragmentos son de ejemplo (TypeScript, el lenguaje de `portal-clientes`), con datos inventados:

```
// src/facturacion/descuentos.ts
export function aplicarDescuento(factura: Factura, porcentaje: number): number {
  return factura.total * (1 - porcentaje / 100); // error 3: coma flotante
}

export function totalConDescuento(facturas: Factura[]): number {
  const suma = facturas.reduce((s, f) => s + aplicarDescuento(f, 5), 0);
  return facturas.length > 1 ? aplicarDescuento({ total: suma }, 5) : suma; // error 1: dos veces
}
```

```
// config/pagos.ts
export const CLAVE_PASARELA = "sk_prueba_EJEMPLO_1234"; // error 2: clave escrita en el código
```

El **error 1** aplica el descuento dos veces cuando el cliente tiene dos facturas abiertas: con dos facturas de US$36, el total correcto es US$68,40 y el código da US$64,98. El **error 2** deja una clave de API de prueba escrita en el código: quien lea el repositorio la ve. El **error 3** usa **coma flotante** (*floating point*, la forma en que las computadoras guardan los decimales, con pequeñas aproximaciones): una factura de US$36 con 5 % de descuento da US$34,199999… en vez de US$34,20. Las pruebas pasan porque ninguna cubre estos casos. Un agente que escribió el código y las pruebas comparte los mismos puntos ciegos.

*Diagrama: **Los tres errores del PR #128.** Tres tarjetas con un fragmento de código cada una. La 1, «Descuento doble», muestra dos facturas de US$36 que deberían dar US$68,40 y dan US$64,98. La 2, «Clave a la vista», señala la línea de `config/pagos.ts` con la clave de prueba. La 3, «Redondeo con coma flotante», muestra 36 × 0,95 = 34,199999999999996. Debajo de cada tarjeta, quién suele encontrarla: la 1 un revisor de lógica, la 2 una revisión de seguridad y la 3 un revisor con mucho cuidado o una regla escrita.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html#24-diagrama-2))

## La revisión local: /code-review y sus niveles, /simplify y /security-review

La primera capa corre en tu propia sesión de Claude Code, sin subir nada. El comando es `/code-review` (con `/review` como alias): revisa los cambios de tu rama, busca errores de **corrección** (*correctness*, es decir, código que no hace lo que debe) y entrega el informe en la conversación. Funciona en cualquier plan y cuenta en el uso de tu plan o en la facturación de la API, como el resto de la sesión.

Se le puede apuntar a otra cosa que la rama actual. Esto dice la documentación:

| Para revisar | Escribes |
|---|---|
| Tu rama y los cambios sin confirmar | `/code-review` |
| Una rama contra otra | `/code-review main...mejora-descuento` |
| Una solicitud de cambios (*pull request*, PR) por número | `/code-review 128` |
| Una carpeta o un archivo | `/code-review src/facturacion` |
| Los últimos 15 *commits* (confirmaciones de cambios en Git) | `/code-review HEAD~15..HEAD` |
| Tu rama y las ramas sobre las que está apilada | `/code-review --stack` |

Desde el 19 de diciembre de 2026, `--stack` sirve para las **ramas apiladas** (*stacked branches*, ramas que parten una de otra, como una torre de cambios pequeños): revisa tu rama y las de abajo en una sola corrida, agrupa los hallazgos por rama y, con `--comment`, publica cada uno en el PR de su propia rama (fuente: [novedades de la semana](https://claude.com/changelog/also-shipped-december-14-2026)).

Después del nivel y de las banderas va el objetivo. Las banderas más usadas son `--fix`, que además le pide a Claude aplicar los arreglos (sus ediciones pasan por tu [modo de permiso](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html)), y `--comment`, que publica los hallazgos en el PR como comentarios en las líneas afectadas. En una sesión de terminal, la revisión corre como un **subagente** (*subagent*, un ayudante con su propia ventana de contexto) en segundo plano, así que no llena tu conversación y puedes seguir trabajando; los hallazgos llegan cuando termina.

El **nivel de esfuerzo** (*effort level*) cambia la forma de la revisión: `low`, `medium`, `high`, `xhigh`, `max` y `ultra`. La documentación lo resume así: en `low`, la revisión informa solo lo que más confianza le da, con menos falsos positivos; de `medium` a `max` amplía la cobertura. Un **falso positivo** (*false positive*) es una alarma sobre algo que en realidad está bien: con muchos, la gente deja de leer el informe. Si no escribes nivel, repite el último que escribiste, incluso de una sesión anterior.

Cada hallazgo trae una **severidad**: *Important* (un error que conviene arreglar antes del fusionado, porque el cambio lo agrega o lo empeora), *Pre-existing* (un error que ya estaba y el cambio no toca) y *Nit* (un detalle menor, como una regla de `CLAUDE.md` rota). Por defecto, por debajo de `max` y con los modelos Fable y Opus 5.5 o posteriores, `/code-review` oculta los preexistentes y los detalles menores; `--include-nits --include-pre-existing` los muestra.

Hay tres cosas que conviene saber antes de usar `--fix`. Primero, la revisión respeta tu `CLAUDE.md` (el de `portal-clientes` dice «no tocar `src/legado/`»). Segundo, también respeta un archivo `REVIEW.md` en la raíz del repositorio con reglas solo para revisiones, leído de la rama principal tal como estaba en tu último `git fetch`. Tercero, cuando la revisión corre en segundo plano, los arreglos que aplica quedan fuera de los puntos de control de la sesión: `/rewind` solo restaura los archivos que Claude ya había editado en tu conversación, y para el resto hay que usar Git.

Dos comandos vecinos completan la capa local. `/simplify` lanza cuatro agentes que revisan reutilización de código, limpieza y eficiencia, y aplican los arreglos; **no busca errores**, solo mejora el código. `/security-review` hace una revisión de seguridad de los cambios de la rama. Para el PR #128, el segundo es el que debería notar la clave a la vista.

El error 3 es el más fácil de ver con tus propios ojos, sin esperar a ningún revisor. Esta práctica lo reproduce.

### Práctica (en la terminal): Reproduce el error de redondeo del PR #128

Vas a ver con tus ojos el error 3 y su arreglo, en tu computadora. Necesitas Node.js, que es lo que usa `portal-clientes`. No se envía nada a ningún sitio, y no hace falta cuenta de Claude. Ejecuta una línea a la vez.

```
node -e "console.log(36 * 0.95)"
node -e "console.log((3600 - 3600 * 5 / 100) / 100)"
```

Si no tienes Node.js, `python -c "print(36 * 0.95)"` da lo mismo (en macOS y Linux, `python3`).

1. Con la primera línea, anota el número que sale: es lo que calcularía el código con coma flotante.
2. Con la segunda línea, el mismo cálculo se hace en **centavos** (3.600 centavos, un descuento de 180) y se divide por cien al final. Compara los dos resultados.
3. Cambia el 36 por otros valores (por ejemplo 29.99 o 41) y repite la primera línea. Anota si algún resultado sale con muchos decimales.

**Qué observar:** la primera línea imprime `34.199999999999996` y la segunda `34.2`. El error no es de Claude: es de cómo las computadoras guardan los decimales, y por eso se evita calculando el dinero en centavos (números enteros). Observa también que una prueba que compare con una tolerancia dejaría pasar el error, y que un revisor lo marca solo si sabe buscarlo: por eso existe el archivo `REVIEW.md`, donde puedes escribir una regla como «el dinero se maneja en centavos enteros».

## Ultrareview (vista previa): una flota de agentes en la nube que reproduce cada error

Cuando el cambio es grande, la revisión local no basta. **Ultrareview** es una revisión profunda que corre en la nube de Anthropic: `/code-review ultra` (o `claude ultrareview` desde un script) lanza una **flota** de agentes revisores en un entorno aislado (*sandbox*). Dos cosas la distinguen: cada hallazgo se **reproduce y se verifica** de forma independiente, así que el informe se concentra en errores reales y no en sugerencias de estilo; y no usa tu computadora, de modo que tu terminal queda libre. Está en **vista previa** (*research preview*): la función, el precio y la disponibilidad pueden cambiar.

Los requisitos importan. Pide iniciar sesión con una cuenta de claude.ai (no con una clave de API). En Team y Enterprise hace falta Claude Code 2.1.321 o posterior, acceso a las sesiones en la nube y créditos de uso activados en la organización. No está disponible con Amazon Bedrock, Google Cloud ni Microsoft Foundry (ahí `/code-review ultra` corre una revisión local), ni en organizaciones con retención cero de datos (*ZDR*, *Zero Data Retention*), con la configuración de HIPAA (la ley estadounidense que protege los datos de salud) o con claves de cifrado propias (*CMEK*). El capítulo [30](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html) explica qué significan.

El precio es parte del diseño. Cada revisión suele tardar de 5 a 15 minutos y costar entre US$5 y US$25 según el tamaño del cambio. Los planes Pro, Max y Ultra incluyen tres corridas gratis, una sola vez por cuenta; Team y Enterprise no incluyen ninguna y se factura a la organización con los créditos de uso. Antes de lanzar, una ventana de confirmación muestra el alcance y el costo estimado. Hay un límite de tamaño: por defecto, una revisión de rama admite hasta 500 archivos cambiados y 8.000 líneas.

*Diagrama: **Ultrareview: de tu terminal a la nube y de vuelta.** Cinco pasos. 1: escribes `/code-review ultra` (o `ultra 128` para revisar un PR). 2: una ventana muestra alcance y costo y confirmas. 3: en la nube, una flota de agentes explora el cambio en paralelo (si es un PR, se clona de GitHub; si es una rama, se sube tu repositorio). 4: cada hallazgo se reproduce y se verifica de forma independiente. 5: los hallazgos verificados llegan como aviso a tu sesión, y si quieres, como un solo comentario en el PR. Mientras tanto tu terminal sigue libre; con `/tasks` ves la revisión.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html#24-diagrama-3))

Desde un script o un sistema de **integración continua** (*Continuous Integration*, CI, el servidor que corre pruebas en cada cambio), `claude ultrareview` espera a que termine, imprime los hallazgos y sale con un código: 0 si la revisión terminó (con o sin hallazgos) y 1 si falló o se detuvo. Con `--post` publica el resultado en el PR como un comentario simple, no como aprobación.

Ahora, a probar. El laboratorio pone el PR #128 delante de seis niveles de revisión. Los resultados de cada nivel en este PR son una **simulación del curso** para entender la diferencia: lo que la documentación afirma (menos falsos positivos en `low`, mayor cobertura de `medium` a `max`, hallazgos verificados en `ultra`, de 5 a 15 minutos y de US$5 a 25) está en la lectura, y lo que depende del código real no se puede prometer.

> **Laboratorio interactivo: Un PR con tres errores escondidos**
>
> Mueve el control de nivel, de `low` a `ultra`, y mira cuáles de los tres errores del PR #128 marca cada revisión, cuántos hallazgos dudosos deja, cuánto tarda y cuánto cuesta. Activa la regla de `REVIEW.md` «el dinero se maneja en centavos enteros» y mira qué cambia con el error 3. En `ultra`, cada hallazgo trae la prueba de que se reprodujo. La lectura te dice, en cada nivel, qué hallazgos aparecen y cuándo conviene ese nivel.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html#24-lab-1

Fíjate en lo que muestra el laboratorio: ningún nivel es «el correcto». Un nivel bajo sirve para avanzar rápido mientras escribes, uno alto sirve antes de pedir una aprobación, y Ultrareview vale la pena antes de fusionar un cambio grande o delicado, como uno que toca cobros. Y una regla escrita en `REVIEW.md` cierra el hueco que ningún nivel cierra solo.

## Claude Ship: la revisión de cada PR, PR Steward (beta) y Claude Approvals (beta)

Hasta aquí la revisión la pide cada persona. **Claude Ship** es el conjunto de tres agentes que trabajan sobre las solicitudes de cambios de GitHub de toda la organización, sin que cada desarrollador tenga que acordarse. Está disponible en los planes **Team y Enterprise**, y lo enciende un **Owner** (el rol de propietario de la organización de Claude) en `Organization settings > Claude Ship` (Ajustes de la organización > Claude Ship). Se factura por tokens con los créditos de uso de la organización, aparte del uso incluido del plan. No está disponible para organizaciones con retención cero, con la configuración de HIPAA ni con claves de cifrado propias.

- **Code Review** (disponible en general, *GA*) lee cada PR junto con el código que lo rodea, con varios agentes en paralelo, verifica los hallazgos para descartar falsas alarmas y los publica como comentarios en las líneas afectadas, ordenados por severidad, más un resumen y un *check* (la marca verde o roja que GitHub muestra en el PR) llamado «Claude Code Review». Por sí solo no aprueba ni bloquea el PR. Trabaja leyendo: no construye ni ejecuta tu código, y su acceso al repositorio es de solo lectura. El Owner elige un nivel para toda la organización (Quick, Standard o Deep, de menos a más minucioso y costoso) y puede cambiarlo por repositorio. Sus reglas salen de `REVIEW.md` y `CLAUDE.md`, leídos de la rama principal y nunca de los cambios del propio PR: así un PR no puede reescribir las reglas que lo juzgan.
- **PR Steward** (beta pública) trabaja sobre las fallas de los *checks*, los conflictos de fusión y los comentarios de revisión: empuja *commits* con arreglos y responde comentarios. Está diseñado para **no aprobar ni fusionar**. Se detiene quitando la etiqueta `claude-pr-steward-watching` o comentando `@claude stop`. No trae un límite de gasto propio hasta que un Owner lo fija.
- **Claude Approvals** (beta pública) es un *check* que informa **quién todavía tiene que aprobar**, según una política que tú escribes en un archivo del repositorio, `.claude/approvals.yml`. La política dice cuántas personas deben aprobar los cambios a cada ruta, y dónde puede Claude dejar una revisión aprobatoria.

Irene Castaño, de Seguridad y TI, y Adrián escriben para `portal-clientes` una política que arranca en **modo de observación** (*observe mode*), donde el *check* muestra qué decidiría la política sin hacerla cumplir:

```
# .claude/approvals.yml
version: 1
mode: observe
rules:
  - purpose: "Facturación y pagos: dos personas, Claude solo comenta."
    paths: ["src/facturacion/**", "config/pagos.ts"]
    verdict: { claude: comments, seats: 2 }
    advisory: [claude/code_review]
  - purpose: "Pruebas y documentación: una persona."
    paths: ["**/*.test.ts", "docs/**"]
    verdict: { claude: comments, seats: 1 }
```

Cada regla dice por qué existe (`purpose`), a qué archivos aplica (`paths`) y cuántos asientos de aprobación humana pide (`seats`); `claude: comments` significa que Claude comenta pero no aprueba. Cuando varias reglas aplican al mismo PR, se toma la más estricta: un PR que toca `config/pagos.ts` y una prueba necesita dos personas. El PR #128 toca facturación y pagos, así que pediría dos aprobaciones. Ojo con los números: con dos asientos, uno puede ser el propio autor, y con `seats: 1` el autor lo cumple solo, salvo que agregues una regla que lo excluya.

*Diagrama: **Claude Ship en un PR.** Al centro, la solicitud de cambios en GitHub. A la izquierda, Code Review: encuentra problemas y los comenta. Arriba, PR Steward: empuja arreglos a los *checks* que fallan, a los conflictos y a los comentarios, y un arreglo puede volver a disparar una revisión. A la derecha, Claude Approvals: aplica la política por ruta y dice cuántas personas faltan. Abajo, lo que nunca hace ninguno: aprobar solo ni fusionar. La fusión sigue las reglas de tu rama protegida y la hace una persona.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html#24-diagrama-4))

Hay una advertencia que la documentación pone en primera fila. Si usas la fusión automática de GitHub o una cola de fusión con una política que no exige a una persona, un cambio puede fusionarse sin que nadie actúe. Pasa, por ejemplo, con `seats: 0`, con un *check* que dejaste opcional en vez de **requerido** en GitHub, o con `claude: approves` en una regla. Los *checks* solo bloquean un fusionado donde los marcas como requeridos.

### Práctica (en el navegador): Compara los tres agentes de Claude Ship en la documentación

No necesitas cuenta para leer. Abre en el navegador la página oficial [Claude Ship](https://code.claude.com/docs/en/claude-ship) y, en otra pestaña, la de [Claude Approvals](https://code.claude.com/docs/en/approvals).

1. En la página de Claude Ship, anota para cada agente (Code Review, PR Steward y Claude Approvals) si es estable o beta pública.
2. Anota quién puede encenderlo (qué rol) y en qué planes está.
3. Busca en qué casos una organización no puede usar los agentes (por ejemplo, con retención cero de datos).
4. En la página de Approvals, busca la sección «Merges without human review» y copia dos situaciones en que un PR puede fusionarse sin aprobación humana.

**Qué observar:** que el estado (GA o beta) no es el mismo para los tres agentes y que la documentación avisa de los casos de fusionado sin revisión humana. Observa también la fecha de la página: si cambió algo desde el 16 de diciembre de 2026, manda la página.

## /ship y /steward: subir el cambio, abrir el PR y vigilarlo sin fusionarlo nunca

Claude Ship trabaja para la organización y a su nombre. Hay una versión que trabaja para ti y en tu sesión: `/ship`. Cuando tu cambio está terminado, `/ship` hace cuatro cosas en orden. Primero, hace el *commit* de tu trabajo, empuja la rama y **abre el PR** como tú. Segundo, lo revisa con `/code-review`. Tercero, **vigila** el PR: mientras tu sesión de Claude Code siga abierta, atiende los *checks* que fallan, los conflictos, los comentarios de quienes revisan y sus propios hallazgos, y empuja arreglos. Cuarto, cuando el PR está listo, **lo fusionas tú**: Claude nunca lo fusiona. La vigilancia termina cuando el PR se fusiona o se cierra, o a más tardar a los siete días. `/steward` es lo mismo sin el paso de la revisión, para un PR que ya está abierto.

*Diagrama: **Qué pasa después de escribir /ship.** Cuatro pasos de izquierda a derecha. 1, Pull request: Claude Code confirma los cambios, empuja la rama y abre el PR como tú. 2, Revisión: `/code-review` revisa el cambio. 3, Vigilancia: un bucle que atiende checks que fallan, conflictos y comentarios, empuja arreglos y vuelve a mirar, hasta siete días. 4, Fusión: la haces tú. Debajo, la diferencia con Claude Ship: `/ship` corre en tu sesión, actúa como tú y cuenta en tu uso; Claude Ship corre en la nube de Anthropic, actúa como una aplicación de GitHub y se factura a la organización.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/24-revision-y-entrega.html#24-diagrama-5))

Los requisitos son pocos. `/ship` funciona con GitHub, GitLab, Bitbucket y Azure DevOps (GitLab llama *merge request* al PR). Pide Claude Code 2.1.333 o posterior para GitHub, Git 2.38 o posterior, y haber iniciado sesión en tu servidor de código; en GitHub, con la herramienta `gh` (versión 2.63 o posterior) y `gh auth login`. Si quieres que trabaje sin que le preguntes, usa el **modo automático** de permisos (capítulo [21](https://aaramirez.github.io/funcionalidades-de-claude/21-contexto-permisos-y-seguridad.html)); en el modo manual, Claude espera tu respuesta en cada paso.

Hay dos advertencias que Adrián se toma en serio. La primera: `/ship` hace *commit* de todo lo que tengas sin confirmar, **archivos nuevos incluidos**, y solo mira los nombres de archivo (por ejemplo, `.env`), no su contenido. Una clave escrita en `config/pagos.ts`, como el error 2, pasaría. Antes de escribirlo, se mira con `git status`, se aparta lo que no va en el PR y se revisan los archivos en busca de secretos. La segunda: la vigilancia ejecuta programas en tu computadora con tus credenciales, así que solo conviene en repositorios donde confías en todas las personas que pueden fusionar en la rama base o empujar a la tuya.

> **En la práctica.** El equipo de Desarrollo de la empresa ficticia lo resolvió en capas, y la decisión de cuáles encender fue de Irene y de Adrián, no del producto. Mientras escriben: `/code-review high` antes de cada *commit* importante. Antes de abrir el PR: `/security-review`, porque tocan cobros. Antes de fusionar un cambio grande, como el #128: una corrida de Ultrareview, cuyo costo va a los créditos de uso de la organización. En el repositorio: Code Review en nivel Standard y Claude Approvals en modo de observación durante unas semanas, antes de exigirlo. La regla que no cambia: la fusión, con rama protegida, es de una persona distinta de quien escribió el cambio.

## Claude Security, /eval-builder, /skill-doctor, /insights y la guía de incorporación

Alrededor de la revisión hay herramientas que cuidan la seguridad y miden si la revisión funciona.

- **El plugin `security-guidance`** hace que Claude revise sus propios cambios en busca de vulnerabilidades comunes (inyecciones, deserialización insegura, interfaces peligrosas del navegador) mientras escribe, y las arregle en la misma sesión. Se instala desde el marketplace oficial de plugins (capítulo [22](https://aaramirez.github.io/funcionalidades-de-claude/22-extender-claude-code.html)) con `/plugin install security-guidance@claude-plugins-official`. Es la compañera de Code Review: el plugin reduce lo que llega al PR, y Code Review atrapa lo que aun así llega.
- **El plugin Claude Security** ejecuta un escaneo de vulnerabilidades del repositorio entero, o solo de los cambios de una rama, con varios agentes que revisan cada hallazgo antes de escribir el informe; después convierte los hallazgos que elijas en parches que tú revisas y aplicas. Hay además un producto administrado, [Claude Security](https://claude.com/product/claude-security), en el plan Enterprise, que vigila los repositorios y permite escanear con el modelo Claude Mythos (de acceso limitado, capítulo [3](https://aaramirez.github.io/funcionalidades-de-claude/03-los-modelos.html)). Se escanea solo código propio o del que tienes permiso.
- **`/eval-builder`** (beta pública) responde la pregunta incómoda: «¿mi revisión habría encontrado los errores que ya tuvimos?». Busca en tu historial de Git los PR que introdujeron un error que luego se arregló, los guarda como un conjunto de prueba, corre `/code-review` sobre cada uno tal como estaba al fusionarse y te muestra cuáles errores encontró. Para los que se le escaparon, te ayuda a escribir reglas en `REVIEW.md` y repite la prueba. Pide una suscripción de Claude (no clave de API), Claude Code 2.1.346 o posterior, la **telemetría** (*telemetry*, el envío de datos de uso a Anthropic) encendida y un clon completo del repositorio. En Windows nativo, Git Bash.
- **`/skill-doctor`** mide cuánto ocupa cada *skill* en tu contexto y con qué frecuencia la usas, para retirar las que no usas.
- **`/insights`** genera un informe en HTML con el uso de tus sesiones.
- **`/team-onboarding`** (la guía de incorporación) lee tus últimos 30 días de uso y genera una guía en Markdown (un formato de texto plano con marcas simples para títulos y listas) para quien se suma al equipo; en Team y Enterprise devuelve un enlace para compartirla.

Para el PR #128, esto cierra el círculo: Adrián escribe en `REVIEW.md` la regla del dinero en centavos y otra sobre claves en `config/`, corre `/eval-builder` y comprueba que la próxima revisión de un PR parecido ya no deja pasar los errores 2 y 3.

## Comparación: revisión local, Ultrareview y el servicio de revisión de PR

Todas las opciones buscan lo mismo y se diferencian en quién las inicia, dónde corren y quién las paga:

|  | `/code-review` | `/code-review ultra` | Code Review (Claude Ship) | Claude en tu CI |
|---|---|---|---|---|
| Qué la inicia | Tú, en tu rama | Tú, o un script con `claude ultrareview` | La actividad del PR o un comentario `@claude review` | Los eventos de tu *pipeline* |
| Dónde corre | Tu sesión de Claude Code | Un entorno en la nube de Anthropic | Infraestructura de Anthropic | Tus servidores de CI |
| Quién puede usarla | Cualquiera, en cualquier plan | Cuenta de claude.ai; no con Bedrock, Vertex ni Foundry | Organizaciones Team y Enterprise con GitHub, si un Owner la enciende | Quien tenga clave de API o credenciales de nube |
| Tiempo | De segundos a unos pocos minutos | De 5 a 15 minutos | Según el nivel (Quick, Standard, Deep) | Según tu *pipeline* |
| Costo | Cuenta en el uso normal | De US$5 a 25 por revisión, tras las corridas gratis | Créditos de uso de la organización, por tokens | Tu clave de API |
| Estado | Estable (GA) | Vista previa | Code Review estable; PR Steward y Approvals en beta | Estable (GitHub Actions); GitLab en beta |
| Mejor para | Retroalimentación rápida mientras escribes | Confianza antes de fusionar un cambio grande | Que ningún PR de la organización quede sin revisar | Revisión dentro de tu propia infraestructura |

Una cuarta fila de la documentación completa el cuadro: puedes escribir tu propio revisor como **subagente** o como **skill** y usarlo donde corras Claude Code. Y `/ship` y `/steward` no compiten con estas opciones: ocupan el hueco entre «terminé» y «se fusionó».

## Documentación oficial

- [Revisar localmente con /code-review](https://code.claude.com/docs/en/code-review-local): niveles, banderas, objetivos, severidades y `REVIEW.md`.
- [Ultrareview](https://code.claude.com/docs/en/ultrareview): requisitos, precios, corridas gratis y `claude ultrareview` para scripts.
- [Claude Ship](https://code.claude.com/docs/en/claude-ship): los tres agentes de GitHub, cómo se encienden y cómo se facturan.
- [Code Review](https://code.claude.com/docs/en/code-review): el servicio que revisa cada PR, sus etapas y sus niveles.
- [PR Steward](https://code.claude.com/docs/en/pr-steward): qué arregla, cómo se detiene y qué cuesta.
- [Claude Approvals](https://code.claude.com/docs/en/approvals): el archivo de política, el modo de observación y los casos de fusionado sin revisión humana.
- [/ship y /steward](https://code.claude.com/docs/en/ship-command): requisitos, qué sube y qué vigila.
- [El plugin Claude Security](https://code.claude.com/docs/en/claude-security) y el [plugin security-guidance](https://code.claude.com/docs/en/security-guidance): escaneo de vulnerabilidades y revisión mientras Claude escribe.
- [/eval-builder](https://code.claude.com/docs/en/eval-builder): medir y afinar la revisión con tus propios errores pasados.
- [Comandos de Claude Code](https://code.claude.com/docs/en/commands): referencia de `/simplify`, `/security-review`, `/skill-doctor`, `/insights` y `/team-onboarding`.

La idea clave: **Ningún cambio de un agente se fusiona sin revisión; el agente prepara, la persona decide.**

### Pruébate

- **¿Por qué un agente que escribió el código y las pruebas no basta para revisarse a sí mismo?**
  Respuesta: Porque comparte sus propios puntos ciegos: las pruebas que escribió cubren lo que imaginó, no lo que se le escapó. Por eso se agrega un revisor distinto, y la decisión final queda en una persona que no escribió el cambio.
- **¿Qué diferencia hay entre `/code-review low` y `/code-review max`?**
  Respuesta: En `low` la revisión informa solo lo que más confianza le da, con menos falsos positivos; de `medium` a `max` amplía la cobertura. `/code-review ultra` es otra cosa: corre en la nube, con una flota de agentes que reproduce y verifica cada hallazgo.
- **¿Cuánto tarda y cuánto cuesta una corrida de Ultrareview, y quién la paga en Enterprise?**
  Respuesta: Suele tardar de 5 a 15 minutos y costar de US$5 a 25 según el tamaño del cambio. Pro, Max y Ultra incluyen tres corridas gratis una sola vez; en Team y Enterprise no hay corridas gratis y se factura a la organización con créditos de uso.
- **¿Qué hace cada agente de Claude Ship y cuál no puede aprobar ni fusionar?**
  Respuesta: Code Review encuentra problemas y los comenta; PR Steward empuja arreglos a checks, conflictos y comentarios; Claude Approvals informa quién falta por aprobar según una política. PR Steward está diseñado para no aprobar ni fusionar, y los checks solo bloquean la fusión donde los marcas como requeridos en GitHub.
- **¿Por qué hay que mirar `git status` y buscar secretos antes de escribir `/ship`?**
  Respuesta: Porque `/ship` hace commit de todo lo que no está confirmado, archivos nuevos incluidos, y solo mira los nombres de archivo (por ejemplo `.env`), no su contenido. Una clave escrita dentro de `config/pagos.ts` pasaría.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es el estándar IEEE 754 (del *Institute of Electrical and Electronics Engineers*, que fija cómo se guardan los decimales) y por qué 0,5 se guarda exacto en una computadora y 0,1 no?
   Pista: busca «IEEE 754 binary fraction 0.1 0.5 exact».
2. ¿Qué es la protección de ramas (*branch protection*) de GitHub y qué hace el archivo `CODEOWNERS`?
   Pista: busca «GitHub branch protection rules required reviews».
3. ¿Cómo se guarda un secreto, como la clave de una pasarela de pagos, sin escribirlo en el código?
   Pista: busca «variables de entorno gestor de secretos buenas prácticas».
4. ¿Qué es un falso negativo en una revisión automática y por qué es más peligroso que un falso positivo?
   Pista: busca «falso positivo falso negativo explicación».
5. ¿Qué es una cola de fusión (*merge queue*) y en qué se diferencia de la fusión automática?
   Pista: busca «GitHub merge queue auto-merge diferencias».

### Para saber más

- [«Cómo construir un arnés»: qué hay alrededor de un modelo para que trabaje como agente](https://aaramirez.github.io/arneses/) · curso hermano
- [«DevOps»: integración continua, ramas y entrega](https://aaramirez.github.io/devops/) · curso hermano
- [«Seguridad informática»: vulnerabilidades y buenas prácticas](https://aaramirez.github.io/seguridad-informatica/) · curso hermano
- [Capítulo 29: administrar Claude en la organización (quién es Owner y qué enciende)](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html) · en este curso
