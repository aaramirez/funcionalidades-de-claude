---
titulo: "Datos, privacidad y seguridad"
curso: "Claude de punta a punta: todas sus funcionalidades"
posicion: "Capítulo 30 de 32"
url: https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html
autor: "Alexander A. Ramírez M."
licencia: "CC BY-SA 4.0 (https://creativecommons.org/licenses/by-sa/4.0/deed.es)"
---

# Datos, privacidad y seguridad

*Irene Castaño tiene que contestar la pregunta que más le hacen: «¿puedo pegar esto en Claude?». La respuesta depende de en qué cuenta estés, de qué plan tenga la empresa y de qué contrato firmó. Este capítulo explica los dos grupos de términos (consumidor y comerciales), cuándo se usa una conversación para entrenar, cuánto se retiene, qué registra la auditoría, qué certificaciones existen y qué políticas rigen a Claude. Harás un laboratorio para ver adónde va lo que escribes según el plan y la configuración, y dos prácticas de lectura de las páginas oficiales.*

> Versión en Markdown de la página, para leerla con un asistente de IA. Los laboratorios y diagramas interactivos están en https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html.

**Irene Castaño**, de seguridad y gobierno en la empresa de servicios ficticia, prepara una página de una hoja que se va a enviar a las 800 personas con Claude: «Antes de pegar un dato, pregúntate en qué cuenta estás». Detrás de esa frase hay decisiones de contrato, de configuración y de política que este capítulo desarma. No necesitas saber de seguridad informática para seguirlo; si quieres la teoría de fondo, está en los cursos hermanos «Protección de datos» y «Seguridad informática».

**Actualizado al 26 de diciembre de 2026.** Una advertencia que vale para todo el capítulo: lo que se dice del producto y de las políticas se verificó en la documentación oficial de Anthropic el 16 de diciembre de 2026 y se actualizó con las novedades publicadas hasta el 26 de diciembre de 2026. Claude cambia cada semana y las políticas se actualizan (por ejemplo, la política de uso cambió el 8 de diciembre de 2026). Manda la documentación vigente sobre este texto, y el [registro de cambios](https://claude.com/changelog) etiqueta las novedades de seguridad y cumplimiento. Este capítulo explica, no da asesoría legal: las decisiones de cumplimiento se toman con quien corresponda en tu empresa.

## Términos de consumidor y términos comerciales: por qué tu cuenta personal y la de la empresa no son lo mismo

Alquilar un departamento para vivir y firmar el contrato de una oficina de la empresa son dos contratos distintos, aunque ambos sean «un lugar con llave». Las reglas de lo que se puede guardar, quién entra y qué pasa si algo se rompe no son las mismas.

> **Imagínalo así.** Dos contratos. Los planes **Free, Pro, Max y Ultra** se rigen por los **términos de consumidor** (*consumer terms*): son para uso personal, y la persona decide ciertos ajustes por sí misma. Los planes **Team y Enterprise**, y la **API**, se rigen por los **términos comerciales** (*commercial terms*): hay una organización que firma, un contrato y, en Enterprise, un administrador que decide por todos.

La diferencia práctica más importante la dice la propia documentación: las **certificaciones** de seguridad de Anthropic cubren los productos comerciales y **no cubren las cuentas de consumidor**. Si una persona usa su cuenta personal para trabajar con datos de clientes, esos datos quedan fuera del contrato, de las certificaciones y de todo lo que Irene administra en su consola (capítulo [29](https://aaramirez.github.io/funcionalidades-de-claude/29-administrar-la-organizacion.html)). Por eso la regla de la empresa ficticia es corta: **los datos de la empresa solo van en la cuenta de la empresa**.

*Diagrama: **Dos contratos, dos reglas.** Dos columnas. A la izquierda, los términos de consumidor: Free, Pro, Max y Ultra, uso personal, la persona decide el ajuste de mejora del modelo, sin las certificaciones de la empresa. A la derecha, los términos comerciales: Team, Enterprise y la API, contrato de la organización, sin entrenamiento por defecto, controles de administración y certificaciones. Un candado resalta que los datos de la empresa solo van en la columna de la derecha.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html#30-diagrama-1))

Si alguien ya usaba una cuenta personal y la empresa pasa a un plan de organización, existen procedimientos oficiales para mover la cuenta personal a Team o Enterprise y para **reclamar y migrar las cuentas del dominio** de la empresa (*domain claim*). Es un asunto de Irene, y quien recibe el aviso de que su cuenta fue reclamada tiene su propia página de ayuda.

## El entrenamiento con tus conversaciones: la opción del usuario y la regla de los planes comerciales

**Entrenar** (*training*) un modelo es usar texto para que la próxima versión aprenda de él. Es la pregunta que casi todos hacen, y la documentación oficial la contesta por plan:

- **Planes individuales (Free, Pro, Max y Ultra).** Las conversaciones pueden usarse para mejorar los modelos solo en tres casos: si la persona activó el ajuste de mejora del modelo (*Model Improvement*), si la conversación se marcó para revisión de seguridad o si participa en un programa de prueba. El contenido en bruto de los conectores queda excluido. Y los **chats incógnito** no se usan para mejorar el modelo aunque el ajuste esté activo. Además, la valoración de una respuesta (el pulgar hacia arriba o hacia abajo) se guarda hasta cinco años, desvinculada de la persona.
- **Team, Enterprise y la API.** Por defecto, **no se entrena** con sus datos.
- **Educación.** Los datos de entrenamiento se usan solo con permiso de la institución.

*Diagrama: **Qué decide si una conversación sirve para entrenar.** Un árbol de arriba hacia abajo. Primera pregunta: ¿es un plan comercial (Team, Enterprise o API)? Si sí, no se entrena por defecto. Si no (plan individual), segunda pregunta: ¿es un chat incógnito? Si sí, no se usa para mejorar el modelo. Si no, tercera: ¿activaste el ajuste de mejora del modelo, se marcó para revisión de seguridad o estás en un programa de prueba? Si alguna es sí, puede usarse; si todas son no, no se usa.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html#30-diagrama-2))

El ajuste de mejora del modelo de una cuenta personal se cambia en los ajustes de privacidad de la propia cuenta, y la página de ayuda correspondiente explica el camino. El capítulo [6](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) es el dueño de la memoria y de los chats incógnito; aquí interesa lo que cambia con el plan.

### Práctica (en el navegador): Compara las dos reglas de entrenamiento

Abre dos páginas públicas del centro de privacidad de Anthropic, en inglés: [¿Se usan mis datos para entrenar el modelo?](https://privacy.claude.com/en/articles/10023580-is-my-data-used-for-model-training) (cuentas de consumidor) y [la versión para clientes comerciales](https://privacy.claude.com/en/articles/7996868-is-my-data-used-for-model-training). No hace falta una cuenta.

1. En la primera, anota los tres casos en que una conversación puede usarse y qué dice de los chats incógnito.
2. En la segunda, anota qué dice de Team, Enterprise y la API.
3. Escribe una línea con tu plan y cuál de las dos reglas te toca.

**Qué observar:** que la regla cambia según el contrato y no según lo que escribas: la misma frase tiene una regla en una cuenta personal y otra en la cuenta de la empresa. Observa también la fecha de cada página.

## Retención, retención personalizada, retención cero, claves propias e inferencia solo en Estados Unidos

La **retención** (*retention*) es cuánto tiempo se guardan los datos en los sistemas de Anthropic. En los planes de organización hay una escalera de controles que se contratan y se configuran, de menos a más estricta. Las cifras son de la documentación oficial.

- **Retención estándar.** Hay una política de retención para los clientes comerciales, que la documentación explica en un artículo propio de privacidad. En Enterprise, la retención por defecto es **indefinida** (hasta que se borre).
- **Retención personalizada** (*custom data retention*, solo Enterprise). Se fija un mínimo de **30 días**, con períodos separados para los chats, los proyectos y los artefactos, o uno solo. **Acortar el período borra los datos de forma permanente.** No cubre Claude Design independiente, Claude Tag, Managed Agents ni las rutinas de Claude Code.
- **Retención cero** (*ZDR*, *Zero Data Retention*). Es un acuerdo por contrato. Deja fuera algunas funciones: la experiencia unificada de chat y Cowork, el enrutador de modelos y Claude Meetings no están disponibles con ella. Algunos modelos piden guardar los datos 30 días: Fable 5.x (con la retención cero clásica solo si Anthropic lo autoriza) y Opus 5.6 (salvo que la organización califique, apartado siguiente). Managed Agents no es elegible.
- **Claves propias** (*CMEK*, *Customer-Managed Encryption Keys*, claves de cifrado gestionadas por el cliente). La empresa guarda la llave que cifra sus chats, proyectos y archivos, en el servicio de claves de Amazon Web Services (AWS, *KMS*), de Google Cloud o de Azure (*Key Vault*). Es para clientes Enterprise elegibles.
- **Inferencia solo en Estados Unidos** (*US-only inference*). El modelo procesa los pedidos solo en Estados Unidos. Cuesta 1,1 veces la tarifa de la API en los modelos Opus 4.6 y Sonnet 4.6 y posteriores, y **no** cubre dónde se almacenan los datos (son cosas distintas: procesar y guardar).

Hay una lección de ingeniería escondida: estos controles **se estorban entre sí**. Quien elige retención cero pierde la experiencia unificada y Meetings; quien elige claves propias pierde el enrutador y también Meetings, según la documentación de cada función. Cada interruptor de seguridad que se enciende puede apagar una funcionalidad, y Irene lo anota antes de prometerle a nadie una combinación.

**Opus 5.6 y la retención.** Desde su lanzamiento, el 21 de diciembre de 2026, los clientes que contratan la Claude Platform por su cuenta usan Opus 5.6 con datos guardados **30 días** por Anthropic o por su proveedor de nube; después se borran, salvo en casos limitados. Los clientes empresariales que califiquen pueden usarlo con retención cero, en la Claude Platform o en las nubes; quien no tiene un equipo de cuentas puede pedirlo en el [portal de verificación](https://portal.anthropic.com/programs/efs-application), y no todas las solicitudes se aprueban. Si la configuración no cumple, la API responde con un error. Para los planes Free, Pro, Max y Ultra, también en Claude Code, **no cambia nada** ([requisitos por modelo](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention#model-specific-data-retention-requirements)).

**Enterprise Frontier Safeguards** (*EFS*, salvaguardas empresariales para los modelos de frontera, **beta**) es la forma de tener retención cero con los modelos más capaces. Anthropic no conserva los pedidos ni las respuestas: unos datos de seguridad sellados (cifrados) se escriben en un *bucket* (un contenedor de almacenamiento) de la nube del propio cliente, y cuando el monitoreo automático señala un posible abuso, **lo revisa el equipo del cliente**, no personal de Anthropic. Anthropic no cobra por EFS, pero el almacenamiento sí se paga a la nube. Hay que calificar, se aplica a un espacio de trabajo entero, no sirve para datos de salud protegidos y no cubre lo que otras funciones guardan por su cuenta (archivos subidos, resultados de lotes, contenedores de código, sesiones de Managed Agents). Desde el 17 de diciembre de 2026, las empresas aprobadas que venden productos sobre Claude también pueden ofrecerlo a sus clientes elegibles (beta), en la Claude Platform, en AWS y en Google Cloud; en Microsoft Foundry llegará después ([EFS](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview)).

*Diagrama: **Las capas de control de Enterprise.** Cinco capas concéntricas, de afuera hacia adentro: la lista de IP (direcciones de red) permitidas (quién entra a Claude), el inicio de sesión único y los registros de auditoría (quién hizo qué), la retención (cuánto se guarda: indefinida, personalizada o cero), las claves propias de cifrado (quién tiene la llave) y la inferencia solo en Estados Unidos (dónde se procesa). Una nota indica que cada capa que se enciende puede apagar funciones, como Meetings o el enrutador de modelos.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html#30-diagrama-3))

## Registros de auditoría, API de cumplimiento, listas de IP permitidas y HIPAA

Para «saber qué pasó» hay tres herramientas, solo en Enterprise salvo que se diga otra cosa:

- Los **registros de auditoría** (*audit logs*) anotan quién inició sesión, los cambios de proyectos, las invitaciones, la configuración del inicio de sesión único (*SSO*) y de dominios, las exportaciones y las conversaciones y archivos **por identificador, no por contenido**. Se exportan de los últimos 30, 90 o 180 días o por un rango, y el enlace de descarga vence a las 24 horas.
- La **API de cumplimiento** (*Compliance API*) sí da el contenido: eventos de actividad, chats y contenido de archivos, sesiones remotas de Cowork y sesiones locales de hasta 30 días. Es la que se conecta a las herramientas de retención legal y de seguridad de la empresa.
- La **lista de IP permitidas** (*IP allowlist*) restringe desde qué direcciones de red se puede entrar a Claude, y las [**restricciones de tenant**](https://support.claude.com/en/articles/13198485-enforce-network-level-access-control-with-tenant-restrictions) (*tenant* es la organización de Claude de una empresa) hacen que la red corporativa solo deje entrar a las organizaciones autorizadas, por ejemplo para bloquear las cuentas personales desde esa red.

La **HIPAA** es la ley estadounidense de privacidad de datos de salud. La documentación describe un Enterprise «listo para HIPAA» (*HIPAA-ready*) y un **acuerdo de socio comercial** (*BAA*, *Business Associate Agreement*) para clientes comerciales. Con HIPAA, ciertas funciones se apagan por defecto (por ejemplo, Cowork, el navegador integrado de Cowork y las skills), y algunas solo quedan cubiertas después de una configuración que hace el propietario principal. La empresa del ejemplo no maneja datos de salud: lo menciona como ejemplo de cómo un requisito legal cambia lo que se puede activar.

## El Trust Center, las certificaciones y los subprocesadores

El **Trust Center** (centro de confianza, `trust.anthropic.com`) es el sitio donde Anthropic publica los informes y certificados que piden las áreas de seguridad, de compras y de abogados. Según el artículo oficial de certificaciones, Anthropic cuenta con **SOC 2 Tipo I y Tipo II** (informes de auditoría de controles de seguridad), **ISO 27001:2022** (gestión de seguridad de la información) e **ISO/IEC 42001:2023** (gestión de sistemas de inteligencia artificial), además de la disposición para HIPAA con BAA. El Trust Center puede listar, según el producto, otros marcos de cumplimiento (por ejemplo, para el sector público); se consultan allí y no se asumen. Los documentos sensibles se piden con una solicitud de acceso, y las certificaciones **no cubren** las cuentas de consumidor.

Los **subprocesadores** (*subprocessors*) son los proveedores que Anthropic usa para operar el servicio (por ejemplo, de nube); la lista está en el Trust Center. Cuando una auditoría pregunta «¿quién más toca nuestros datos?», se responde con esa lista y no con una suposición.

### Práctica (en el navegador): Busca una certificación y la lista de subprocesadores

Abre el [Trust Center](https://trust.anthropic.com) y el artículo [qué certificaciones tiene Anthropic](https://support.claude.com/en/articles/10015870-what-certifications-has-anthropic-obtained). Son páginas públicas; los documentos sensibles piden solicitar acceso y tú no lo vas a hacer.

1. Anota las certificaciones que enumera el artículo.
2. En el Trust Center, busca la sección de subprocesadores y anota tres nombres.
3. Anota qué documentos se pueden ver sin solicitar acceso y cuáles piden solicitarlo.

**Qué observar:** que una certificación tiene un nombre, un alcance y un año de versión, y que el artículo aclara qué productos cubre y cuáles no. Observa también cuál de los documentos pediría tu área de compras.

## La política de uso, la política de escalado responsable, la constitución de Claude y el centro de transparencia

Además de los contratos hay documentos públicos que dicen **cómo debe comportarse** Claude y cómo trabaja Anthropic. Los cuatro principales, según la documentación oficial:

- **La política de uso** (*Usage Policy*, antes «política de uso aceptable»), vigente desde el 8 de diciembre de 2026. Fija estándares universales, los requisitos para casos de alto riesgo (supervisión humana y avisos a las personas) y guías por caso de uso, como los *chatbots*, los menores y los agentes. Es lo que la empresa acepta al contratar.
- **La política de escalado responsable** (*Responsible Scaling Policy*, RSP): su versión 3.4 rige desde el 8 de julio de 2026. Describe cómo Anthropic evalúa los riesgos de cada modelo y qué medidas exige antes de lanzarlo.
- **La constitución de Claude** (*Claude's constitution*): el texto que describe los valores y el comportamiento que se busca (seguridad, ética, pautas de Anthropic y utilidad). Se publica con licencia CC0, es decir, de dominio público.
- **El centro de transparencia** (*Transparency Hub*): informes de cada modelo, reportes de confianza del sistema y compromisos voluntarios.

También existe la colección de **Salvaguardas** (*Safeguards*) del centro de ayuda, con artículos sobre el enfoque de seguridad, las advertencias y apelaciones, y los reportes de vulnerabilidades. Para una persona de negocio, la lección es otra: nadie tiene que leer todo esto, pero quien responde por la IA en la empresa debería saber que existen, y citar la versión con fecha cuando alguien pregunta «¿qué dice la política?».

## Comparación: qué cambia en privacidad entre Free, Pro, Team, Enterprise y la API

| Pregunta | Free, Pro, Max y Ultra | Team | Enterprise | API |
|---|---|---|---|---|
| Términos | De consumidor | Comerciales | Comerciales | Comerciales |
| ¿Se entrena con tus datos? | Solo si activas el ajuste, si se marca para revisión de seguridad o si estás en un programa de prueba | No, por defecto | No, por defecto | No, por defecto |
| ¿Chats incógnito? | Sí; no se usan para mejorar el modelo | No documentado | No documentado | No aplica |
| Retención | La del consumidor (confirma las cifras en el centro de privacidad) | Estándar de la organización | Indefinida por defecto; personalizable desde 30 días; retención cero por contrato | Estándar comercial; retención cero por contrato o EFS (beta); Opus 5.6 pide 30 días salvo que califiques |
| Quién ve el contenido | Tú | Tú; el propietario principal puede pedir la exportación de datos de la organización | Tú; la organización mediante la API de cumplimiento; auditoría por identificadores | Tu propia aplicación |
| Auditoría y cumplimiento | No | No | Registros de auditoría, API de cumplimiento, IP permitidas | La API de administración y de cumplimiento (Enterprise y Platform) |
| Certificaciones | No cubren estas cuentas | Sí (comercial) | Sí (comercial) | Sí (comercial) |
| Claves propias, inferencia en EE. UU., HIPAA | No | No | Sí, según elegibilidad | Residencia de datos configurable con `inference_geo` |

*Diagrama: **Privacidad por plan.** Una tabla de cuatro columnas (Free y Pro, Team, Enterprise y API) y cinco filas: tipo de términos, entrenamiento por defecto, retención, quién ve el contenido y controles de auditoría. Las celdas de Enterprise están resaltadas porque tienen más controles; una marca en la columna de consumidor dice «certificaciones: no cubren».* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html#30-diagrama-4))

*Diagrama: **¿Puedo pegar este dato?** Un árbol de tres preguntas. Uno: ¿en qué cuenta estás? Si es personal, no pegues datos de la empresa. Dos: ¿la política de datos de tu organización permite este tipo de dato? Si no, no lo pegues y pregunta a Seguridad. Tres: ¿necesitas todos esos datos? Si no, reduce lo que sobre. Si sí, pégalo en la cuenta de la empresa y revisa lo que Claude responde.* ([ver el diagrama](https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html#30-diagrama-5))

> **Laboratorio interactivo: ¿Adónde va lo que escribo?**
>
> Elige el plan, el tipo de conversación y, donde corresponda, el ajuste o el acuerdo de retención, y mira cuatro respuestas: si se guarda y por cuánto tiempo, quién puede verla, si puede usarse para entrenar y cuál es la regla de la empresa ficticia para pegar un dato de un cliente. Solo se muestran las opciones que existen en el plan elegido. Los datos son los de la documentación oficial del 26-12-2026 y no incluyen cifras de retención del consumidor, que no se pudieron confirmar.
>
> Se usa en la página: https://aaramirez.github.io/funcionalidades-de-claude/30-datos-privacidad-y-seguridad.html#30-lab-1

> **En la práctica.** La página de una hoja de Irene tiene tres líneas. Una: «los datos de la empresa y de los clientes solo van en tu cuenta de la empresa, la que entra con tu usuario corporativo». Dos: «si dudas de un dato, pregúntale a tu jefa o a Seguridad y TI antes de pegarlo». Tres: «los chats incógnito y el ajuste de mejora del modelo existen solo en las cuentas personales, y no son una excusa para usarlas con datos de la empresa». A los tres meses revisa con la consola cuántas personas entraron con su cuenta de la empresa, y si alguien sigue usando la personal, conversa con esa persona y busca qué necesitaba que la cuenta de la empresa no le daba.

## Documentación oficial: privacy.claude.com, trust.anthropic.com y las políticas de Anthropic

- [Centro de privacidad: consumidores](https://privacy.claude.com/en/collections/10663362-consumers): 28 artículos sobre los datos de las cuentas individuales.
- [Centro de privacidad: clientes comerciales](https://privacy.claude.com/en/collections/10663361-commercial-customers): 30 artículos sobre Team, Enterprise y la API.
- [Cuánto tiempo se guardan los datos de una organización](https://privacy.claude.com/en/articles/7996866-how-long-do-you-store-my-organization-s-data): la política de retención comercial.
- [Retención personalizada en Enterprise](https://support.claude.com/en/articles/10440198-configure-custom-data-retention-controls-for-enterprise-plans): períodos, qué cubre y qué no.
- [Enterprise Frontier Safeguards](https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/overview): retención cero con los modelos más capaces, en beta.
- [Claves de cifrado gestionadas por el cliente](https://support.claude.com/en/articles/15505325-what-are-customer-managed-encryption-keys-cmek): CMEK en AWS, Google Cloud y Azure.
- [Registros de auditoría](https://support.claude.com/en/articles/9970975-access-audit-logs): qué se registra y cómo se exporta.
- [API de cumplimiento](https://support.claude.com/en/articles/13015708-access-the-compliance-api): eventos, chats y archivos.
- [Trust Center](https://trust.anthropic.com): informes, certificados y subprocesadores.
- [Términos de consumidor](https://www.anthropic.com/legal/consumer-terms) y [términos comerciales](https://www.anthropic.com/legal/commercial-terms): los dos contratos.
- [Política de uso](https://www.anthropic.com/legal/aup), [política de escalado responsable](https://www.anthropic.com/responsible-scaling-policy), [la constitución de Claude](https://www.anthropic.com/constitution) y [el centro de transparencia](https://www.anthropic.com/transparency).

La idea clave: **Antes de pegar un dato en Claude se pregunta en qué cuenta estás y qué dicen los términos de esa cuenta.**

### Pruébate

- **Óscar pegó una hoja de cobros de clientes en su cuenta personal gratuita. ¿Qué regla se rompió y por qué importa?**
  Respuesta: La de que los datos de la empresa solo van en la cuenta de la empresa. Esa cuenta se rige por los términos de consumidor, las certificaciones de Anthropic no la cubren y la consola de la empresa no la administra.
- **¿En qué tres casos puede usarse una conversación de un plan individual para mejorar el modelo?**
  Respuesta: Si la persona activó el ajuste de mejora del modelo, si la conversación se marcó para revisión de seguridad o si participa en un programa de prueba. Los chats incógnito no se usan aunque el ajuste esté activo.
- **La empresa recorta la retención personalizada de 12 meses a 3 meses. ¿Qué advertencia da la documentación?**
  Respuesta: Que acortar el período borra los datos de forma permanente, y que el mínimo es de 30 días.
- **¿Qué diferencia hay entre los registros de auditoría y la API de cumplimiento?**
  Respuesta: Los registros de auditoría anotan eventos y conversaciones por identificador, no por contenido; la API de cumplimiento sí da el contenido de chats y archivos.
- **La inferencia solo en Estados Unidos, ¿garantiza que los datos se almacenan allá?**
  Respuesta: No. Cubre dónde se procesa el pedido, no dónde se almacenan los datos, y cuesta 1,1 veces la tarifa de la API en los modelos que la documentación lista.

### Para investigar

*Estas preguntas no se responden en el capítulo: búscalas por tu cuenta.*

1. ¿Qué es **SOC 2** y en qué se diferencia el informe de Tipo I del de Tipo II?
   Pista: busca «SOC 2 Type I vs Type II».
2. ¿Qué diferencia hay entre cifrar datos **en tránsito** y **en reposo**, y por qué una empresa querría guardar ella misma la llave?
   Pista: busca «encryption at rest vs in transit».
3. ¿Qué es un **acuerdo de procesamiento de datos** (*DPA*) y cuándo se firma?
   Pista: busca «data processing agreement qué es».
4. ¿Qué es el **GDPR** y qué significa que una empresa sea «encargada» o «responsable» del tratamiento?
   Pista: busca «data processor vs data controller».
5. ¿Qué es una **evaluación de riesgos de proveedores** (*vendor risk assessment*) y qué documentos del Trust Center pediría compras para hacerla?
   Pista: busca «vendor risk assessment checklist».

### Para saber más

- [Curso «Protección de datos»](https://aaramirez.github.io/proteccion-de-datos/) · curso hermano
- [Curso «Seguridad informática»](https://aaramirez.github.io/seguridad-informatica/) · curso hermano
- [Curso «IA en la empresa»: gobierno de la IA](https://aaramirez.github.io/adopcion-de-ia/) · curso hermano
- [Capítulo 6 de este curso: memoria, historial y chats incógnito](https://aaramirez.github.io/funcionalidades-de-claude/06-memoria-e-historial.html) · en este curso
- [Centro de ayuda: Salvaguardas (inglés)](https://support.claude.com/en/collections/4078535-safeguards) · referencia oficial
