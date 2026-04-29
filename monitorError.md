Veredicto rápido
El workflow tiene un bug crítico ya conocido, siete issues estructurales que no son bugs pero que limitan robustez, y tres anomalías que requieren verificación empírica antes de poner esto en producción. No es trivial: este workflow nunca corrió en schedule real (está active: false), así que varias de las cosas que asumimos que funcionan, no las verificó nadie.

Te lo desgloso ordenado.

Lo que está bien
Para no ser sólo destructivo:

Auth flow correcto: usa service=moodle_mobile_app, no la REST API que está deshabilitada en este Moodle.
Schedule de 30 minutos: razonable para un foro académico — ni demasiado agresivo contra Moodle, ni tanta latencia que el alumno se desespere.
Telegram con replyMarkup/inlineKeyboard al nivel raíz: respeta el gotcha #2 documentado.
executeOnce: true en Obtener Foros del Curso: correcto, evita N llamadas redundantes.
stripHtml defensivo: maneja entidades HTML básicas y colapsa whitespace.
HTML mode + disable_web_page_preview + appendAttribution: false: el mensaje Telegram queda limpio.
OK. Ahora vamos a lo que duele.

Issues CRÍTICOS
1. El bug del reset (ya conocido)
Filtrar Ya Notificadas:154:


const staticData = $getWorkflowStaticData('global');
staticData.notifiedDiscussionIds = [];    // ← MATA EL DEDUPE
const notifiedIds = new Set(staticData.notifiedDiscussionIds || []);
Ya está documentado en CLAUDE.md como gotcha #7. Es la razón por la que el workflow está desactivado. El día que se prenda sin removerla, vas a recibir N mensajes cada 30 minutos por cada discusión sin responder del curso.

2. Marking optimista en Telegram (mismo error que cometía la ingesta v1)
Mirá la secuencia: Filtrar Ya Notificadas marca el ID como notificado antes de que Notificar por Telegram confirme la entrega. Si Telegram falla por rate limit, chat bloqueado, o caída transitoria, la notificación se pierde y nunca se reintenta.

Esto es exactamente el patrón que arreglamos en rag.json con el Mark as Processed post-Insert. Hay que mover el marking de notifiedDiscussionIds a un nodo post-Telegram.

3. callback_data con expresión inline — viola el gotcha #1 documentado
Notificar por Telegram:178:


"callback_data": "={{ \"generate:\" + $json.discussionId }}"
Según el gotcha #1 que está en Docs.md, CLAUDE.md y la documentación interna, esto no se evalúa — n8n manda el string literal ={{ "generate:" + $json.discussionId }} a Telegram. La fix conocida (que SÍ aplica el WF3) es pre-computar el string en un Code node y referenciarlo con expresión simple ={{ $json.cbGenerate }}.

¿Por qué importa? Si esta expresión no se evalúa, el botón llega a Telegram con callback_data inválido. Cuando el docente lo aprieta, el WF3 recibe el callback y Parse Event intenta parsear ={{ ... }} y devuelve action: 'ignore'. El sistema entero deja de funcionar end-to-end y no hay error visible.

¿Por qué digo "anomalía a verificar"? Porque Docs.md afirma que el WF2 funcionaba ("✅ Funciona"). Si funcionó, el gotcha es más específico de lo documentado, o este workflow nunca se probó en schedule real. Hay que verificar empíricamente: prendiéndolo una vez con datos de prueba y mirando el callback_data que llega al botón.

Issues SERIOS (limitan robustez)
4. Sincronización por índice entre Buscar Consultas Sin Respuesta y Filtrar Foros Objetivo
Buscar Consultas Sin Respuesta:141:


const items = $input.all();
const forums = $('Filtrar Foros Objetivo').all();
for (let i = 0; i < items.length; i++) {
  const forumName = forums[i] ? forums[i].json.forumName : 'Foro desconocido';
  const discussions = items[i].json.discussions || [];
  ...
}
Esto matchea items[i] (output de Obtener Discusiones) con forums[i] (output de Filtrar Foros Objetivo) por índice posicional. Es frágil. Si los items se reordenan por cualquier razón —n8n hace algo de paralelismo en HTTP requests, o un foro responde más rápido que otro— el forumName queda asociado al foro incorrecto. Vas a ver mensajes Telegram diciendo "📚 Foro de la Unidad 2" cuando la consulta es de Unidad 5.

Fix: usar pairedItem o, más simple, asociar por forumId que está disponible en ambos lados.

5. Sin paginación en Obtener Discusiones
Obtener Discusiones:104-138 no especifica perpage ni page. Por default, Moodle devuelve las primeras N discusiones (típicamente 25). Si un foro acumula >25 discusiones a lo largo del cuatrimestre, las viejas sin respuesta nunca se van a detectar.

Fix: agregar perpage: 100 (o más) explícitamente. Si en algún momento un foro tiene más, paginar.

6. Heurística numreplies === 0 da falsos positivos
Buscar Consultas Sin Respuesta:152: if (d.numreplies === 0).

El problema: Moodle cuenta como "reply" cualquier post hijo, incluyendo posts del propio autor aclarando o ampliando su pregunta. Si el alumno hace una consulta y dos minutos después agrega un comentario propio, numreplies pasa a 1 — y el sistema deja de notificarla, aunque ningún docente haya contestado.

Fix: cuando numreplies > 0, hacer una llamada a mod_forum_get_discussion_posts y verificar si el último post es del mismo userid que el primer post. Es un API call extra por discusión, pero solo se hace en el subset que tiene replies. La heurística mejora notablemente.

7. Cero error handling, cero observabilidad
Si Moodle está caído, el HTTP request falla y el workflow muere silenciosamente.
Si Telegram falla, idem.
No hay timestamp de última corrida exitosa, no hay contador de cuántas se notificaron, no hay alert si pasaron N corridas sin éxito.
Para un workflow que se supone corre cada 30 min sin supervisión, esto es deuda crítica. La forma de enterarte de que se rompió es notar que dejaste de recibir Telegrams, lo cual puede pasar tarde.

Fix: onError: continueErrorOutput en los HTTP nodes + branch de error que mande Telegram al docente. Y un nodo final que persista en staticData.lastSuccessfulRun = new Date().toISOString() para que un agente externo (o un smoke test) pueda chequear staleness.

8. Sin retry en HTTP
Un 500 transitorio de Moodle mata la corrida entera. La próxima vez son 30 minutos después.

Fix: en cada HTTP node, activar retryOnFail: true con backoff razonable.

Issues ESTRUCTURALES (decisiones de diseño)
9. Crecimiento sin tope de notifiedDiscussionIds
Es un array que solo crece. Después de varios cuatrimestres puede ser miles de IDs. El static data de n8n tiene límites prácticos (depende del backend, pero típicamente unos pocos MB). Ratón muerto eventual.

Fix: limitar a últimas N entradas (ej: 1000), o más elegante — borrar IDs cuya discusión ya tiene respuesta (pero requiere otro API call para chequear).

10. El primer arranque es spam-bomb
Si activás el workflow por primera vez y el curso ya tiene N discusiones sin responder, vas a recibir N mensajes Telegram en 30 segundos. Para un docente que activa el sistema a mitad del cuatrimestre, esto puede ser 30+ mensajes simultáneos.

Fix opciones:

Cold start: en la primera corrida (cuando notifiedDiscussionIds está vacío), llenarlo con los IDs actuales SIN notificar (modo "marca todo como visto").
O: filtro temporal — sólo notificar discusiones de los últimos N días (d.created > Date.now() - 7*86400).
11. Forum discovery rígido
TARGET_CMIDS = [11156, 11201, 11226, 11181, 11248] está hardcodeado. Si el docente crea un foro nuevo en el curso 38, no se monitorea. Si elimina uno, queda IDs muertos en el array.

Fix: en lugar de filtrar por cmids hardcodeados, monitorear todos los foros del curso 38, o filtrar por algún criterio del nombre (ej: foros que contengan "Consultas" o "Dudas"). El workflow ya lista todos los foros con mod_forum_get_forums_by_courses — el filtro está agregando rigidez innecesaria.

12. Token re-pedido en cada corrida
El token de Moodle MWS típicamente vive horas. Pedir uno nuevo cada 30 minutos es desperdicio (y, si tiene rate limit en login, riesgo). En 24 horas son 48 tokens generados.

Fix menor: cachear el token en staticData.moodleToken = { value, expiresAt } y reutilizarlo si todavía es válido. Para 30 min de schedule no es urgente.

13. Sin alertas de freshness
El workflow puede dejar de funcionar (Moodle bloqueó al usuario, token expiró sin renovarse, n8n quedó pausado) y nadie se entera hasta que llega la próxima consulta no notificada. No hay self-monitoring.

Fix: el smoke-test-rag.json que ya hicimos te avisa si el RAG se rompió. Falta uno equivalente para el monitor — algo que cada 6 horas chequee si hubo al menos una corrida exitosa del WF2 reciente.

Anomalías que requieren VERIFICACIÓN empírica
Estas no son bugs confirmados pero son señales que vale la pena chequear antes de prender el schedule:

Anomalía	Cómo verificar
callback_data con expresión inline (issue #3)	Prender el workflow una vez con un foro de prueba con discusión sin respuesta. Tocar el botón "🤖 Generar respuesta IA" en Telegram. Si el WF3 NO arranca el RAG, el callback_data llegó como string literal.
Comportamiento del HTTP node con response array (issue #4 indirectamente)	En la UI de n8n, ejecutar Obtener Foros del Curso aislado y mirar el output: ¿es un solo item con json siendo el array, o múltiples items? El Code asume múltiples.
Cantidad real de discusiones devueltas (issue #5)	Mirar el output de Obtener Discusiones en un foro real de la cursada. Si devuelve exactamente 25, es la paginación default.
numreplies cuando el alumno responde a sí mismo (issue #6)	Crear discusión de prueba, agregar un comentario del mismo usuario, ver si numreplies pasa a 1.
Si tuviera que priorizar, esta sería la lista
Prioridad	Acción	Por qué
🔴 Antes de activar	Borrar la línea de reset en Filtrar Ya Notificadas (gotcha #7)	Sin esto el workflow es spam-bomb
🔴 Antes de activar	Verificar que callback_data se evalúa (issue #3)	Si no se evalúa, el sistema entero está roto
🔴 Antes de activar	Mover marking a post-Telegram (issue #2)	Para que fallos de Telegram no pierdan notificaciones
🟡 Antes de activar	Agregar cold start protection (issue #10)	Para evitar la spam-bomb del primer arranque
🟡 Pronto	Asociar por forumId en lugar de índice (issue #4)	Bug latente que se manifiesta cuando hay tráfico
🟡 Pronto	onError: continueErrorOutput + Telegram alert (issue #7)	Sin esto, las fallas son silenciosas
🟡 Pronto	perpage: 100 en discusiones (issue #5)	Para no perder consultas viejas
🟢 Cuando se pueda	Mejorar heurística de "sin respuesta" (issue #6)	Reduce falsos negativos
🟢 Cuando se pueda	Forum discovery dinámico (issue #11)	Más robusto a cambios del curso
🟢 Cuando se pueda	Cold cache del token (issue #12)	Pequeña optimización
Mi recomendación profesional
Este workflow está más cerca de "broken by design" que el de ingesta original. Tiene un bug crítico activo, marking optimista que pierde notificaciones, sincronización frágil por índice, y una violación documentada del gotcha #1 que probablemente nunca se verificó. El hecho de que esté active: false es lo único que evita que el sistema sea ruidoso o silencioso de la peor manera.

Mi propuesta: aplicar el mismo enfoque que con rag.json — crear un monitor.json v2 que aplique todas las fixes de las prioridades 🔴 y 🟡, dejar el Monitor Foros Moodle UTN v2.json original como referencia histórica (igual que dejamos el Ingesta RAG Moodle UTN.json v1), y migrar cuando el v2 esté validado.

¿Querés que arme el monitor.json v2 con esas fixes? Si decís que sí, también te armo un smoke-test-monitor.json paralelo al de RAG para detectar staleness automáticamente.