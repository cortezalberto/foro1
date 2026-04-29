# Anatomía narrativa del sistema RAG + Human-in-the-Loop para foros Moodle UTN

## El problema antes que la solución

Antes de mirar un solo nodo conviene entender qué problema se está resolviendo, porque todo el sistema es básicamente una respuesta a una tensión muy concreta. En una cursada virtual de la UTN, las consultas de los alumnos llegan por los foros de Moodle y se acumulan. Responder cada una con calidad lleva tiempo, pero responder mal —o no responder— erosiona la cursada. La tentación obvia, en 2026, es delegar el trabajo a un LLM: que la IA lea el material, que la IA conteste, problema resuelto. Pero esa solución es ingenua. Un modelo que responde sin supervisión inventa, mezcla unidades, contradice al docente, y en una institución educativa eso no es un bug, es una falla de responsabilidad.

Este proyecto no automatiza la respuesta. Automatiza **todo el trabajo aburrido alrededor de la respuesta** y deja al humano la única decisión que importa: ¿esto que generó la IA está bien, hay que corregirlo, o lo tiramos? Esa decisión se toma en Telegram, en el celular, en menos de quince segundos. Eso es lo que el documento llama modelo **B1: human-in-the-loop**, y es la piedra angular conceptual del sistema. La IA propone, el humano dispone, y Moodle nunca recibe un texto que un humano no haya aprobado explícitamente.

## La forma del sistema: tres movimientos, no uno

Cuando uno mira el repo y ve tres archivos JSON, la primera tentación es leerlos como pedazos de un solo pipeline. No lo son. Son **tres workflows independientes que se comunican por el costado**, cada uno con su propio trigger, su propio estado, su propia razón de existir. La separación es deliberada y vale la pena entenderla, porque explica por qué hay que ejecutar tres cosas en lugar de una.

El primero, **Ingesta RAG**, es un ritual de preparación: levanta el material de estudio de Google Drive, lo trocea, lo embebe y lo deja indexado en Pinecone. Corre cuando uno quiere, manualmente, y deja el campo de juego listo. El segundo, **Monitor Foros v2**, es un vigía: cada media hora pregunta a Moodle qué hay nuevo, descarta lo que ya vio, y le tira un mensaje al docente por Telegram cuando aparece una consulta sin responder. El tercero, **Responder Foros**, es el único que conversa: vive escuchando el chat de Telegram y reacciona a lo que el humano hace —pedir una respuesta, publicarla, editarla, descartarla.

La elección de partir el sistema así, en lugar de hacer un workflow gigante, es una decisión arquitectónica con consecuencias. Cada workflow tiene un trigger distinto, lo que significa que los tres pueden correr en momentos distintos y por motivos distintos. La ingesta no bloquea al monitor, el monitor no bloquea al diálogo, y el diálogo no necesita re-indexar para responder. La separación también permite que cada uno mantenga su propio estado en `$getWorkflowStaticData('global')` sin pisarse — y como vamos a ver más abajo, ese estado es bastante más importante de lo que parece.

## Acto I — La ingesta como ritual

El primer workflow, [Ingesta RAG Moodle UTN.json](Ingesta%20RAG%20Moodle%20UTN.json), es el más mecánico y el más fácil de explicar. Su trabajo es transformar PDFs en vectores. Pero la implementación tiene varias decisiones que importan.

El punto de entrada es un nodo `Set` que define un único valor: el `rootFolderId` de Google Drive (`18YbblCchD7-OehJfejXnT_OjBs1z0fw_`). Es la única configuración hardcodeada del workflow, y está aislada en su propio nodo a propósito —si mañana hay que indexar otro curso, se cambia ahí y nada más. A partir de ese folder, el workflow descubre dinámicamente las subcarpetas que contienen "unidad" en el nombre, y dentro de cada una lista los PDFs. No hay un mapa estático de "Unidad 1 → tales archivos"; el workflow se adapta a lo que esté en Drive en el momento de la ejecución.

Pero el corazón del workflow no es la descarga, es el nodo `Filter Already Ingested`. Lo importante de este nodo no es lo que hace —filtrar IDs ya procesados— sino lo que **decide no hacer**. La versión anterior de este flujo, según cuenta Docs.md, ejecutaba el insert de Pinecone con `clearNamespace: true`. Es decir: borrar todo el índice y re-indexar desde cero en cada corrida. Funcionaba, pero era brutal: pagaba embeddings de Gemini por contenido que ya estaba indexado, costaba tiempo, y por algún error de red podía dejar el índice vacío durante minutos. La solución que quedó es elegante: un `Set` con los IDs ya procesados, persistido en `staticData.processedFileIds`, y un filtro que los descarta antes de descargar siquiera el PDF. La idempotencia es local al filtro, no responsabilidad del store.

Hay un detalle interesante en cómo se marca como procesado: se hace **optimistamente**, antes de que el insert a Pinecone confirme. Si el insert falla, el ID ya está marcado como ingresado y no se va a reintentar. Es una decisión que prioriza la simplicidad de la lógica sobre la robustez frente a errores parciales — para un caso en el que el peor resultado es "este PDF nunca se indexa hasta que alguien lo note", es razonable.

Una vez que un PDF pasó el filtro, baja del Drive, se le extrae el texto con `joinPages: true` (todas las páginas concatenadas en un solo string), y se descarta si tiene menos de cien caracteres —un guardrail contra PDFs escaneados sin OCR, que son texto fantasma. El que sobrevive entra al pipeline RAG: un `Recursive Character Text Splitter` con chunks de 800 caracteres y overlap de 150, un `Default Data Loader` que adjunta metadata clave (la unidad numerada extraída con regex, el nombre completo de la carpeta, el nombre del archivo), y finalmente `embeddingsGoogleGemini` con `gemini-embedding-001`. Esa última pieza es la que define la geometría del índice: 3072 dimensiones, no las 1024 que uno asume si viene de OpenAI o Mistral. La metadata que se guarda con cada chunk es lo que permite, después, filtrar por unidad si hace falta —aunque el RAG actual no usa ese filtro, está sembrado para el día que se quiera.

En el momento de escribir esto, el workflow está en `"active": false`. Es manual a propósito: se ejecuta cuando se sube material nuevo, no en un schedule. Tiene sentido — los PDFs de una cursada no cambian solos.

## Acto II — El vigía silencioso

El segundo workflow, [Monitor Foros Moodle UTN v2.json](Monitor%20Foros%20Moodle%20UTN%20v2.json), es el más lineal de los tres pero el que tiene el bug más interesante. Su trabajo es despertar cada treinta minutos, iniciar sesión en Moodle, recorrer cinco foros específicos, encontrar las discusiones sin respuesta, y avisar al docente por Telegram con un solo botón: "🤖 Generar respuesta IA".

El primer detalle interesante es cómo se conecta a Moodle. La URL es `https://tup.sied.utn.edu.ar/login/token.php` con `service=moodle_mobile_app`. Esto no es la REST API de Moodle —que en este servidor está deshabilitada—, sino el canal de Mobile Web Services, que es un servicio paralelo, con la misma superficie pero con tokens distintos y permisos distintos. La diferencia es invisible en la documentación pero crítica en la práctica: confundir uno con el otro lleva a errores de autenticación que no dicen lo que está pasando. Es exactamente el tipo de gotcha que sólo se aprende rompiendo cosas, y que justifica que `Docs.md` lo deje escrito en mayúsculas.

El segundo detalle interesante es cómo se eligen los foros a vigilar. El nodo `Filtrar Foros Objetivo` tiene una lista hardcodeada: `TARGET_CMIDS = [11156, 11201, 11226, 11181, 11248]`. Cinco IDs de módulo de curso (cmid, no forumid — son cosas distintas en Moodle, los `cmid` identifican la instancia del módulo dentro del curso). Esa lista define el alcance del sistema. Si mañana se agrega un foro al curso 38 y no se actualiza esta lista, el sistema no lo va a ver. Es deuda contra la futura expansión, pero es deuda explícita: está en una sola línea, en un solo nodo, fácil de cambiar.

Para cada foro objetivo se hace un `mod_forum_get_forum_discussions`, se itera sobre las discusiones, y se filtran las que tienen `numreplies === 0` —es decir, las que sólo tienen el post del alumno y nadie le contestó. De cada una se extrae el cuerpo, se le saca el HTML con un `stripHtml` casero (regex sobre `<[^>]*>` y entidades comunes), se trunca a 300 caracteres, y se prepara el objeto que va a viajar al Telegram.

Y acá llega el punto donde el workflow tiene un bug latente que vale la pena marcar. El nodo `Filtrar Ya Notificadas` está pensado, según `Docs.md`, para evitar que la misma discusión genere notificaciones duplicadas. Lee `staticData.notifiedDiscussionIds`, descarta lo conocido, y suma lo nuevo. Pero si uno mira el JSON real:

```js
const staticData = $getWorkflowStaticData('global');
staticData.notifiedDiscussionIds = [];   // ← esta línea está acá
const notifiedIds = new Set(staticData.notifiedDiscussionIds || []);
```

Esa línea de reset, que `Docs.md` indica como técnica temporal de testing ("agregar, ejecutar una vez, eliminar"), se quedó. Vacía la lista en cada corrida. Mientras el workflow está inactivo (como hoy: `"active": false`) no pasa nada. El día que se prenda el schedule, cada media hora se va a re-notificar al docente todas las discusiones sin respuesta del curso. Si el día del activado hay diez discusiones abiertas, se reciben diez mensajes, y treinta minutos después otros diez. Es un detalle chiquito en una línea de código, pero es el tipo de cosa que hay que limpiar **antes** de poner el workflow en producción, no después.

El último nodo del workflow es la notificación a Telegram, y vale la pena detenerse en su forma. El `chatId` está hardcodeado a `1415649706` —el Telegram del docente humano. Esto no es un sistema multitenant, es una herramienta personal de un profesor. Eso simplifica enormemente el diseño: no hay autenticación, no hay roles, no hay ACLs. El que recibe la notificación es siempre la misma persona, y eso permite que toda la lógica de aprobación viva en un solo chat. La notificación incluye el nombre del foro, el autor, el título, un extracto del cuerpo, un link a Moodle, y un único botón inline con `callback_data: "generate:{discussionId}"`. Ese string —`generate:9390`, por ejemplo— es el contrato de comunicación con el tercer workflow, y es el detalle que hace que los tres se enganchen.

## Acto III — El diálogo

El tercer workflow, [Responder Foros Moodle UTN.json](Responder%20Foros%20Moodle%20UTN.json), es el más grande, el más complejo, y el único que actualmente está en `"active": true`. Su trigger es `n8n-nodes-base.telegramTrigger` configurado para escuchar tanto `callback_query` (los botones) como `message` (los textos que el humano tipea). Todo lo que el docente hace en Telegram, este workflow lo recibe.

El nodo de entrada después del trigger se llama `Parse Event` y tiene una responsabilidad clave: traducir un evento de Telegram crudo en una intención. Mira primero si vino un `callback_query` —un botón apretado— y de su `data` extrae `action` y `discussionId` partiendo por `:`. Si vino un `message` con texto, en cambio, mira en `staticData.pendingEdit` si hay una edición pendiente; si la hay, transforma el mensaje en una acción `text_reply`. Si no, devuelve `action: 'ignore'`. Este nodo es, en la práctica, una pequeña máquina de estados implementada en seis líneas de JavaScript: traduce el caos del input humano (botones, texto, ruido) en uno de cinco caminos predecibles.

Esos cinco caminos los abre el siguiente nodo, `Route Action`, un Switch que matchea contra el campo `action`:

- `generate` arranca todo el RAG: confirma el botón con un "⏳ Generando respuesta...", autentica contra Moodle, baja los posts de la discusión, prepara la pregunta, dispara la cadena RAG y guarda el resultado.
- `publish` toma una respuesta previamente generada y guardada, la publica en Moodle, y avisa.
- `edit` arma un estado de edición pendiente y le dice al humano "escribí la respuesta corregida".
- `discard` simplemente avisa que se descartó.
- `text_reply` toma el texto que el humano acaba de mandar y lo publica directo en Moodle, cerrando el ciclo de edición.

Cada rama tiene su lógica, pero la rama de `generate` es el corazón intelectual del sistema y vale la pena diseccionarla.

Después del ack, el workflow se autentica contra Moodle con un `Get Token Generate` —y vale la pena notar que cada rama se autentica por separado, en lugar de compartir un token. Esto es ineficiente en términos de llamadas HTTP, pero es robusto frente a expiración del token y mantiene cada rama independiente. Después del token viene `Fetch Discussion Posts`, que llama a `mod_forum_get_discussion_posts` con el parámetro `discussionid` (no `discussid` —ese error de letra silenciosa es uno de los gotchas más caros del proyecto, porque el error de Moodle es `invalidparameter` sin más detalle). La respuesta es un array de posts donde el primero, `posts[0]`, es la pregunta original; los demás son respuestas (que en este caso no hay, porque el monitor sólo notifica las discusiones con `numreplies === 0`).

`Prepare Question` extrae de ese primer post la pregunta del alumno —pasada por el mismo `stripHtml` regex que en el workflow 2— junto con el `postId` (que se va a necesitar después para postear la respuesta como hijo del post original), el `subject`, el `discussionId` y el `chatId`. Ese paquete es lo que entra al `RAG Chain`.

El `RAG Chain` es un `chainRetrievalQa` de LangChain con tres entradas: el modelo (Gemini Flash 3.1, en su variante `gemini-3.1-flash-lite-preview`), el retriever (un `retrieverVectorStore` con `topK: 5` apoyado en el mismo Pinecone y los mismos embeddings que la ingesta), y un system prompt que define el carácter de la respuesta:

> Sos un asistente académico de la UTN. Respondé la consulta del estudiante usando el contexto del material de estudio. Sé claro, didáctico y conciso. Si el contexto no es suficiente para responder con certeza, indicalo explícitamente en vez de inventar.

Esa última frase es lo más importante del workflow entero. El sistema le da al modelo permiso explícito para decir "no sé". En un contexto académico esa instrucción evita el peor failure mode posible: que la IA invente una respuesta plausible pero incorrecta sobre material que el alumno va a estudiar. La instrucción no es decorativa, es defensiva.

El output de la cadena —respuesta en markdown, porque eso es lo que generan los LLM por default— entra al nodo `Store Response`. Y este nodo hace tres cosas a la vez. Primero, convierte el markdown a HTML con un parser casero —no usa ninguna librería, hace `<b>` para bold, `<code>` para inline code, `<ol>`/`<ul>` para listas, `<p>` para párrafos, `<br>` para líneas vacías. Segundo, guarda esa versión HTML en `staticData.pendingResponses[discussionId]` con el `postId` y el `subject`, para que la rama `publish` pueda recuperarla más tarde. Tercero, prepara una versión "telegramPreview" que solo aplica formato inline (`<b>`, `<code>`) — porque Telegram no renderiza HTML estructurado bien, y poner `<p>` o `<ol>` en un mensaje rompe el preview.

Y en este nodo se asoma uno de los gotchas más raros y más reveladores del proyecto. Mirá las últimas líneas:

```js
return [{ json: {
  preview,
  discussionId,
  chatId,
  cbPublish: 'publish:' + discussionId,
  cbEdit: 'edit:' + discussionId,
  cbDiscard: 'discard:' + discussionId
} }];
```

¿Por qué pre-computar los strings de callback acá, en lugar de armarlos en el nodo Telegram con una expresión `={{ "publish:" + $json.discussionId }}`? Porque **n8n no evalúa esas expresiones cuando están dentro del campo `callback_data` de un botón inline keyboard**. Manda el string literal, con las llaves dobles incluidas. Es un bug de n8n, o una limitación, o una elección de diseño —pero el efecto es el mismo: el sistema deja de funcionar en silencio. La solución que terminó adoptándose es esta: armar los strings en un Code node, exponerlos como propiedades de `$json`, y referenciarlos en el botón con una expresión simple. Lo que parece una redundancia es en realidad un workaround para una limitación del runtime.

El nodo siguiente, `Send Preview`, manda el mensaje con tres botones —Publicar, Editar, Descartar—, cada uno con su `callback_data` referenciando los `cbPublish`, `cbEdit`, `cbDiscard` que vienen del nodo anterior. Acá hay que notar otro detalle: `replyMarkup` e `inlineKeyboard` están al **nivel raíz** del nodo, no adentro de `additionalFields`. Si se ponen en `additionalFields`, los botones desaparecen del mensaje sin error. Otro gotcha de n8n, otra cicatriz que terminó documentada.

A partir de este punto el flujo se queda en pausa. El workflow termina su ejecución cuando manda el preview. La continuación depende de qué haga el humano: si aprieta Publicar, viene un `callback_query` con `data: "publish:9390"`, y arranca otra ejecución del workflow desde el trigger, que va a entrar por el case `publish` del Route Action. Esa rama lee `staticData.pendingResponses[discussionId]` (lo que `Store Response` guardó), autentica contra Moodle de nuevo, y llama a `mod_forum_add_discussion_post` con el `postid` del post original como padre, el HTML como mensaje, `messageformat: 1` (HTML) y el subject. Si Moodle responde OK, manda un "✅ Respuesta publicada en Moodle." al Telegram.

Si en cambio el humano aprieta Editar, la rama `edit` guarda en `staticData.pendingEdit` el `discussionId`, el `postId` y el `chatId`, y le manda un mensaje al humano: "✏️ Escribí la respuesta corregida." Y se queda esperando. El próximo `message` con texto que llegue al trigger va a hacer que `Parse Event` mire `pendingEdit`, vea que hay algo pendiente, y emita una acción `text_reply` con el texto del mensaje. La rama `text_reply` toma ese texto, lo envuelve en `<p>...</p>` (sin markdown→HTML, porque se asume que el humano tipea texto plano), lo postea en Moodle y borra el `pendingEdit` para que los próximos mensajes ya no se interpreten como edición. Si el humano aprieta Descartar, simplemente se confirma.

Lo elegante de este diseño es que el estado de la conversación —"hay una respuesta pendiente para esta discusión", "estoy esperando que el humano me dicte un texto"— vive entero en `staticData`. No hay sesión, no hay autenticación, no hay base de datos. La identidad del humano se asume porque hay un solo usuario, y la continuidad de la conversación se da por las claves del diccionario.

## El estado: la base de datos que no es

Vale la pena detenerse en `staticData` porque es la pieza más subestimada del sistema. Los tres workflows, juntos, manejan estado en cuatro estructuras:

- **WF1**: `processedFileIds: string[]` — los IDs de Drive ya indexados.
- **WF2**: `notifiedDiscussionIds: number[]` — las discusiones ya notificadas (con el bug de reset que mencionamos).
- **WF3**: `pendingResponses: { [discussionId]: { text, postId, subject } }` — las respuestas de IA generadas pero todavía no publicadas.
- **WF3**: `pendingEdit: { discussionId, postId, chatId }` — la "intención de editar" más reciente, una sola, no un diccionario.

Eso es todo el estado del sistema. No hay Postgres, no hay Redis, no hay ni siquiera un archivo. Todo se persiste en el almacenamiento interno de n8n vinculado al workflow. Y esa elección tiene tradeoffs explícitos:

A favor: cero infraestructura. Todo el sistema depende sólo de n8n, Moodle, Pinecone, Gemini y Telegram. No hay un servicio adicional que mantener vivo.

En contra: el estado vive y muere con el workflow. Si se borra el workflow, se borra todo. Si se exporta el JSON e se importa en otra instancia, el estado no viaja —los `processedFileIds` se reinician, las `notifiedDiscussionIds` se vacían, las `pendingResponses` desaparecen. Por eso el `staticData` no aparece en este repo: lo único que está versionado es la lógica, no el estado.

Otro tradeoff menos obvio: `pendingEdit` es **un único objeto, no un diccionario**. Eso significa que si el humano aprieta Editar en una discusión, sale del foro, vuelve más tarde y empieza otra edición sobre otra discusión, la primera se pierde. En la práctica, con un solo usuario, no es un problema —pero es una restricción que está incrustada en el modelo de datos y conviene tener clara.

## Las cicatrices del proyecto

Algunos detalles del sistema sólo se entienden si uno los lee como cicatrices: rastros de problemas que aparecieron en algún momento y se resolvieron a costa de una decisión que ahora parece arbitraria.

La más visible es la elección de embeddings. El sistema usa `gemini-embedding-001` con índice de **3072 dimensiones**. No es la dimensión por default de la mayoría de los proveedores. Y `Docs.md` cuenta el porqué: el proyecto usó un tiempo Mistral Embed (1024 dims) cuando Gemini estaba pegando rate limits con la API gratis. Cuando se obtuvo una key paga (la credencial se llama "Paga", literal, en n8n), se volvió a Gemini y el índice se recreó. Por eso la dimensión 3072 está hardcodeada en la definición del índice Pinecone y reaparece en los dos workflows que tocan embeddings.

Otra cicatriz es el `clearNamespace: true` que ya no está en el insert de Pinecone. Esa bandera, históricamente, vaciaba el namespace antes de insertar nada nuevo. La idempotencia "barata" que daba era engañosa: pagaba todos los embeddings cada vez, y dejaba el índice vacío durante la corrida. La decisión de eliminarla y reemplazarla por filtrado por ID es la diferencia entre un sistema que se sostiene y uno que cuesta más cada día.

La conversión markdown→HTML hecha a mano, sin librería, es otra cicatriz. Existe porque Telegram y Moodle hablan lenguajes parecidos pero distintos: Moodle entiende `messageformat=1` que es HTML completo, Telegram entiende un subset muy chiquito de HTML para el `parse_mode: HTML`. El LLM por default genera markdown. Hubo que escribir el conversor —porque mezclar `<p>` en un mensaje de Telegram rompe el preview, y mandar markdown a Moodle muestra `**negrita**` literal. La decisión de hacerlo en JavaScript inline en lugar de meter una librería es razonable: son seis funciones de regex, fácilmente auditables, y no agrega dependencias.

Y la última cicatriz, la más sutil: la duplicación de `stripHtml` en varios Code nodes (Workflow 2 y Workflow 3). Es código copiado, no DRY. Pero n8n no tiene un buen mecanismo de funciones compartidas entre nodos —se podría meter en un módulo externo o en una credencial, pero todo eso suma complejidad. Para una utility de cinco líneas, copiar gana sobre abstraer.

## El estado actual: qué está vivo y qué duerme

Si uno lee los tres archivos JSON con atención, el dato más informativo es el campo `"active"` al final de cada uno. Hoy:

- **Ingesta RAG**: `active: false` — manual, esperando.
- **Monitor Foros v2**: `active: false` — desactivado, probablemente porque tiene el bug de reset que comentamos.
- **Responder Foros**: `active: true` — escuchando Telegram.

Es decir: el único workflow vivo es el del diálogo. El monitor no está corriendo (lo cual significa que las notificaciones de nuevas discusiones no están llegando automáticamente). La ingesta no corre (lo cual significa que el material indexado en Pinecone es lo que estaba la última vez que alguien la disparó a mano).

Eso quiere decir que el sistema no está en producción plena: está en operación parcial. Si una discusión nueva apareciera en un foro objetivo, el docente no se enteraría hasta que Workflow 2 se prenda. Pero si manualmente alguien le manda un `callback_query` con `generate:{discussionId}` al bot, el sistema entero responde —porque Workflow 3 está activo y no depende de Workflow 2 para nada más que recibir el botón inicial.

## Lo que enseña este sistema

Si uno se aleja un poco y mira el conjunto, este proyecto enseña varias cosas que valen para cualquiera que esté armando algo parecido.

Primero: **partir el sistema en piezas independientes con triggers distintos** es casi siempre mejor que armar un workflow monolítico. La separación entre ingesta, monitor y respuesta no es estética, es funcional. Cada uno se puede activar, desactivar, depurar y modificar sin tocar a los demás.

Segundo: **el human-in-the-loop no es una concesión, es la única forma responsable** de meter LLMs en flujos donde el output va a otro humano. La latencia que agrega el aprobado humano es ridícula —quince segundos en Telegram— comparada con el costo de publicar una respuesta inventada en una cursada universitaria.

Tercero: **el estado mínimo gana**. No hay base de datos en este sistema, no porque no se pueda agregar, sino porque no hace falta. Cuatro estructuras en `staticData` cubren todo. Cada vez que uno está por agregar un Postgres a un sistema chico, vale la pena preguntarse qué se gana realmente.

Cuarto: **los gotchas de la herramienta son parte del diseño**. n8n no evalúa expresiones complejas en `callback_data`. n8n esconde botones si `replyMarkup` está mal anidado. Moodle requiere `discussionid` no `discussid`. Estos detalles son banales y son críticos al mismo tiempo, y la única forma de no volver a tropezar con ellos es escribirlos. Por eso `Docs.md` existe, y por eso es tan valioso.

Y quinto, el más importante: **un sistema chico, claro y resolutivo es mejor que uno grande, ambicioso y permanentemente en desarrollo**. Tres workflows. Un docente. Un curso. Una API de Moodle. Una IA. Suficiente.
