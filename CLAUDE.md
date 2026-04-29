# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This repo is **not** application source code — it is a snapshot of **n8n workflow exports** (JSON) plus their architectural documentation. The workflows live and run on a self-hosted n8n instance:

- **n8n host:** https://belmontelucero-n8n.326kz3.easypanel.host
- **Moodle host:** https://tup.sied.utn.edu.ar

There is no build system, no test suite, no package manager. "Editing" means modifying JSON exports here and re-importing into n8n, **or** editing nodes in the n8n UI and re-exporting. Whichever direction is used, **[Docs.md](Docs.md) is the source of truth for the production architecture and gotchas** — keep it in sync with any change to JSON that affects node names, the static-data schema, or the gotchas listed below.

## Repository Layout

The files split into four categories. Read them in this order if you are new to the repo:

| Category | File | Status |
|---|---|---|
| **Curated docs** | [Docs.md](Docs.md) | Reference, kept in sync with production |
| **Curated docs** | [naraa.md](naraa.md) | Long-form narrative analysis of the system (Spanish prose). Read this for the *why*, not the *what*. |
| **Production workflows (v1)** | [Ingesta RAG Moodle UTN.json](Ingesta%20RAG%20Moodle%20UTN.json) | The original ingest. Has known issues (see "Two ingest workflows" below). |
| **Production workflows (v1)** | [Monitor Foros Moodle UTN v2.json](Monitor%20Foros%20Moodle%20UTN%20v2.json) | Has a **latent bug** (see gotcha #7) plus other audit findings. Currently `active: false`. Replaced by `monitor.json`. |
| **Production workflows (v1)** | [Responder Foros Moodle UTN.json](Responder%20Foros%20Moodle%20UTN.json) | The only workflow currently `active: true`. Has known UX/security issues — see "Two responder workflows" below. |
| **Proposed workflows (v2/v3)** | [rag.json](rag.json) | Replacement for the v1 ingest. Audited, hardened, not yet deployed. |
| **Proposed workflows (v2/v3)** | [validate-rag.json](validate-rag.json) | Manual sanity-check tool for inspecting Pinecone metadata after ingest. |
| **Proposed workflows (v2/v3)** | [smoke-test-rag.json](smoke-test-rag.json) | Daily automated health check for the RAG, sends Telegram with 🟢/🟡/🔴 status. |
| **Proposed workflows (v2/v3)** | [monitor.json](monitor.json) | Replacement for `Monitor Foros Moodle UTN v2.json`. Audited, hardened, not yet deployed. |
| **Proposed workflows (v2/v3)** | [smoke-test-monitor.json](smoke-test-monitor.json) | Twice-daily check for stale unanswered discussions, sends Telegram with 🟢/🟡/🔴 status. |
| **Proposed workflows (v2/v3)** | [responder.json](responder.json) | Surgical replacement for `Responder Foros Moodle UTN.json` with round-1 fixes (UX + security). Migration **deferred** until `monitor.json` v3 is stable in production for ≥48h. |
| **Conversation artifacts** | `ingestaError-md`, `ingestaError2.md`, `monitorError.md`, `responderError-md` | Transcripts of audit/design conversations. Not specs — historical context only. Do not treat as authoritative. |

## The System

The production system implements a **B1 human-in-the-loop** pipeline: AI drafts a Moodle forum reply, a human approves/edits/discards it via Telegram, and only then is the reply posted to Moodle.

```
PDFs in Drive → [Ingesta] → Pinecone (moodle-utn, 3072 dims)
                                ↓
        Moodle forums → [Monitor] → Telegram notification + button
                                ↓
        Telegram callback → [Responder] → RAG → preview → human decides → Moodle post
```

All workflows share the same Pinecone index (`moodle-utn`, **3072 dims**, region `us-east-1`) and the same Gemini credential (named `Paga` in n8n for the embeddings/LLM accounts).

### Two ingest workflows currently coexist

**`Ingesta RAG Moodle UTN.json` (v1)** is the original ingest, currently the one that has populated the index. **`rag.json` (v2)** is a hardened replacement created after a formal audit. The v2 fixes (in priority order):

1. **Marking is now post-Insert.** v1 marked PDFs as processed *before* downloading them ("optimistic"); a Pinecone failure silently lost that PDF. v2 marks only after a successful Insert via the `Mark as Processed` node.
2. **Tracks `fileId + modifiedTime`**, not just `fileId`. Detects updates to PDFs in Drive.
3. **Mime-type filter** in `List PDFs in Unit` (`mimeType='application/pdf'`) plus a defensive check in `Prepare PDF Context`.
4. **Stricter unit regex** (`/unidad\s*(\d+)/i`) to avoid extracting random numbers from folder names.
5. **Metadata propagated explicitly via `$json`** through the entire pipeline. v2 does *not* depend on `$("List Unit Folders").item` lookups, which were vulnerable to broken `pairedItem` propagation.
6. **`onError: continueErrorOutput`** on Download/Extract/Insert nodes, with a Telegram error notification branch.
7. **Daily schedule trigger** plus the manual trigger.

If you are deploying v2, the migration is: clear the `moodle-utn` index, run `rag.json` once manually, validate with `validate-rag.json`, then enable the schedule. There is **no double-write or coexistence path** — pick one.

### Two monitor workflows currently coexist

**`Monitor Foros Moodle UTN v2.json` (v2)** is the original monitor — disabled because of the reset bug (gotcha #7) and several other audit findings. **`monitor.json` (v3)** is the hardened replacement. The v3 fixes (in priority order):

1. **Reset bug removed.** `Filter Already Notified` reads the dedupe set, never wipes it.
2. **Marking is post-Telegram.** A failed Telegram send no longer loses notifications — the ID is only marked when delivery succeeds.
3. **`callback_data` is pre-computed** as `cbGenerate` in `Find Unanswered`, then referenced as a simple `={{ $json.cbGenerate }}` in the Telegram node — same pattern as WF3, sidesteps gotcha #1.
4. **Cold-start protection.** First run marks all current discussions as seen *without notifying*, persisting `staticData.monitorInitialized = true`. Avoids the spam-bomb of 30+ Telegrams when first activated.
5. **Forum-discussion association by `pairedItem`**, not by positional index. Eliminates the silent label-swap bug when forums respond out of order.
6. **`onError: continueErrorOutput`** on every HTTP node + Telegram, with a unified error branch that posts to `errorChatId`.
7. **`retryOnFail` with backoff** on HTTP nodes — transient Moodle 5xx no longer kills the whole tick.
8. **`perpage: 100`** explicit on `Get Discussions` — no more silent 25-item paging cap.
9. **Bounded dedupe** — `Mark as Notified` slices `notifiedDiscussionIds` to the last `dedupeLimit` (default 1000) to prevent unbounded growth.
10. **`staticData.lastSuccessfulRun` written on every successful run** — useful for external freshness checks.

`smoke-test-monitor.json` is the companion health check — it does NOT read the monitor's static data (workflows can't share static data in n8n). Instead, it queries Moodle independently every 12h and reports back `🟢/🟡/🔴` based on how many unanswered discussions are older than `staleHours`. If the monitor is down, the responder is down, or the professor is just slow, the smoke test will catch it.

If you are deploying v3: import `monitor.json`, paste Moodle credentials in `Get Token`, run manually once (the cold start should silently mark everything as seen and return zero items), then activate the schedule. Activate `smoke-test-monitor.json` after.

### Two responder workflows currently coexist (migration deferred)

**`Responder Foros Moodle UTN.json` (v1)** is the original responder — the only workflow currently `active: true` in production. **`responder.json` (v2)** is a surgical hardening with round-1 audit fixes: UX and security only, no architecture changes. The v2 fixes:

1. **`pendingEdit` has a 30-minute TTL.** `Parse Event` now stamps `createdAt` on store and rejects stale `pendingEdit` on read. Without this, an Edit clicked Monday and forgotten meant any text the professor sent the bot Wednesday got published as a forum reply.
2. **`text_reply` HTML escapes the user's text.** `Parse Event` precomputes `textHtml: '<p>' + escapeHtml(text) + '</p>'`, and `Post to Moodle Reply` references that field. The v1 concatenated raw user text into HTML, exposing a low-grade XSS path if Moodle didn't sanitize.
3. **`pendingResponses` is cleaned up.** Three new cleanup points: `Clean After Publish` (after `Post to Moodle`), `Clean After Discard` (after `Ack Discard`), and the existing `Clear Pending` now also deletes `pendingResponses[discussionId]` after `text_reply`. Without this, the dictionary grew unbounded across semesters.
4. **`markdownToHtml` escapes special characters.** `escapeHtml()` is now applied at the start of `formatInline()`, before markdown replacements. Prevents `<`, `>`, `&` literals in LLM output from breaking the HTML for Telegram preview or Moodle.

What v2 deliberately does NOT change (round-2 deferred):
- Three separate `Get Token` nodes — duplicated auth, but functional.
- No `onError`/`retryOnFail` on HTTP nodes — failures still silent.
- `Get Stored Response` error path still ignored downstream.
- No metrics, no `/cancelar` command, no race-condition guards.

The v3 of the monitor was the precondition: a passing migration there validates the patterns we'd reuse here. **Do not migrate the responder until `monitor.json` v3 has run cleanly in production for at least 48 hours.** Once that's confirmed, the responder migration uses the same six-phase procedure but with one twist — the v1 and v2 cannot run simultaneously (both would receive the same Telegram callbacks and produce duplicate replies). The cutover window is short: pick a moment with no `pendingEdit` and no recent `pendingResponses` (i.e., no in-flight AI replies awaiting human approval), then in quick succession deactivate v1 / activate v2 / smoke-test end-to-end. If anything looks wrong in the smoke test, immediately reverse: deactivate v2 / activate v1.

The `webhookId` in `responder.json` was deliberately kept identical to the v1 (`bf6621bb-f421-4969-afef-8d65240a65f8`) to avoid having to reconfigure the Telegram bot's webhook URL during cutover. If your n8n instance refuses to import a workflow with a duplicate `webhookId`, you'll have to regenerate it and update the Telegram bot accordingly — verify this before scheduling the cutover.

## Cross-Workflow Coupling You Must Know

These are not visible from any single JSON file:

1. **Telegram callback contract.** WF2 emits `callback_data: "generate:{discussionId}"`. WF3's `Parse Event` node parses `action:discussionId` from `callback_query.data`. WF3's `Store Response` then emits three pre-computed callbacks (`publish:`, `edit:`, `discard:`) that re-enter the same Telegram trigger. Changing one side without the other silently breaks the loop.

2. **Workflow static data is the only state store.** There is no DB. Each workflow uses `$getWorkflowStaticData('global')` to persist:
   - WF1 v1: `processedFileIds: string[]`
   - WF1 v2 (`rag.json`): `processedFiles: { [fileId]: modifiedTime }`
   - WF2 v2: `notifiedDiscussionIds: number[]` (see gotcha #7 — has a reset bug)
   - WF2 v3 (`monitor.json`): `notifiedDiscussionIds: number[]`, `monitorInitialized: boolean` (cold-start flag), `lastSuccessfulRun: ISO string`, `coldStartAt: ISO string`, `lastNotifiedCount: number`
   - WF3: `pendingResponses: { [discussionId]: { text, postId, subject } }` and `pendingEdit: { discussionId, postId, chatId }`
   
   There is no "Edit Static Data" UI in this n8n version. To reset, temporarily add an assignment line to a Code node, run, and **remove the line before re-export** — see gotcha #7 for what happens when you forget.

3. **Two response formats.** The LLM emits markdown. WF3 stores an HTML version (for Moodle, `messageformat=1`) and renders an inline-only version for Telegram preview (Telegram does not render `<p>` or list HTML). Both come out of the same `Store Response` Code node.

4. **Pinecone uses the default namespace, intentionally.** Per-unit namespaces were considered and rejected: a Pinecone query hits one namespace at a time, so namespaces would cripple cross-unit retrieval. Per-chunk metadata (`unidad`, `fileId`, etc.) is the filtering mechanism. **Do not introduce dynamic namespaces** without also rewriting WF3's retriever — this is the silent-bug failure mode.

## Critical Gotchas

These were learned the hard way and are easy to regress when editing the JSON:

1. **`callback_data` does not evaluate complex expressions.** n8n sends the literal string `={{ "publish:" + $json.discussionId }}` to Telegram instead of evaluating it. Pre-compute `cbPublish`, `cbEdit`, `cbDiscard` strings in a Code node and reference them as `={{ $json.cbPublish }}`. Keep this pattern.

2. **`replyMarkup` and `inlineKeyboard` must be at the Telegram node's root level**, not nested inside `additionalFields`. If nested, buttons silently disappear.

3. **Moodle parameter is `discussionid`, not `discussid`.** `mod_forum_get_discussion_posts` returns `invalidparameter` with the wrong name even though the value is present.

4. **Moodle REST API is disabled on this server; Mobile Web Services (`service=moodle_mobile_app`) is what works.** Auth flow: `POST /login/token.php` with form-encoded `username`/`password`/`service`, then call `/webservice/rest/server.php` with `wstoken`. Do not switch endpoints.

5. **Pinecone index dim is 3072** because `gemini-embedding-001` produces 3072-dim vectors. The repo previously used Mistral Embed (1024 dims) due to Gemini rate limiting; the index was recreated when a paid Gemini key was obtained. Do not assume 1024.

6. **Do not re-add `clearNamespace: true` to the Pinecone Insert node.** It was removed deliberately so re-runs do not wipe the index — `Filter Already Ingested` provides idempotency instead.

7. **WF2 has a latent bug: `notifiedDiscussionIds` is reset on every run.** In `Filtrar Ya Notificadas`, the line `staticData.notifiedDiscussionIds = [];` was a temporary debugging line that got committed. Currently harmless because WF2 is `active: false`, but the moment the schedule is enabled, **every 30-minute tick will re-notify every unanswered discussion**. Remove the line before activating.

8. **n8n Code-node filters can break `pairedItem`.** When a Code node returns a subset of its input, downstream `$("OtherNode").item.json...` lookups can resolve to the wrong item. Two defenses: (a) preserve `pairedItem` explicitly when filtering, or (b) propagate metadata inside `$json` so downstream nodes do not need cross-node lookups. `rag.json` uses both.

## Current Production State (snapshot)

| Workflow | `active` | Notes |
|---|---|---|
| `Ingesta RAG Moodle UTN.json` (v1) | `false` | Manual on purpose. The index was populated with this. |
| `Monitor Foros Moodle UTN v2.json` | `false` | Disabled — see gotcha #7. |
| `Responder Foros Moodle UTN.json` | **`true`** | The only thing currently running. Receives Telegram callbacks. |
| `rag.json` (v2) | `false` | Not yet deployed. |
| `validate-rag.json` | `false` | Manual tool. |
| `smoke-test-rag.json` | `false` | Not yet activated. |
| `monitor.json` (v3) | `false` | Not yet deployed. |
| `smoke-test-monitor.json` | `false` | Not yet activated. |
| `responder.json` (v2) | `false` | Migration **deferred** until monitor v3 is stable for ≥48h. |

The system is in **partial operation**: forum-reply generation works end-to-end if a `callback_query` arrives, but new discussions are not being detected automatically (WF2 off). To restore full operation: deploy `monitor.json` v3 (paste Moodle credentials, manual test, activate schedule), and decide on v1/v2 ingest.

This snapshot reflects the state of the JSONs at the last export. The authoritative source for whether a given workflow is currently running is the `"active"` field at the end of each JSON file — that's what was true in n8n when someone last exported it. If you need the absolute current state (e.g., before deciding whether to activate something), check the n8n UI directly; the file may lag the live system between commits.

## Hardcoded Constants Worth Knowing

These are scattered across multiple files:

- **Drive root folder ID** (PDFs): `18YbblCchD7-OehJfejXnT_OjBs1z0fw_`
- **Moodle course ID**: `38`
- **Forum cmids monitored**: `[11156, 11201, 11226, 11181, 11248]` (in WF2's `Filtrar Foros Objetivo`)
- **Telegram chat ID** (the single human reviewer): `1415649706`
- **Pinecone index**: `moodle-utn` (3072 dims, us-east-1)
- **Gemini models**: `gemini-embedding-001` (embeddings), `gemini-3.1-flash-lite-preview` (LLM)
- **n8n credential names**: `Google Drive account`, `Pinecone account`, `Telegram account`, `Paga` (Gemini).

This is a single-tenant system: one course, one professor, one Telegram chat. Do not generalize without re-thinking auth and routing.

## Patterns for New Workflows

Every workflow added since the audit (`rag.json`, `monitor.json`, `smoke-test-*.json`) follows the same skeleton. If you're creating a new workflow in this project, mirror this structure rather than reinventing:

1. **Two triggers minimum**: a `scheduleTrigger` *and* a `manualTrigger`, both wired to the next node. The schedule covers normal operation; the manual covers ad-hoc runs and testing without waiting for the next tick.
2. **`Set Config` as the first real node.** Centralizes hardcoded values (`moodleHost`, `courseId`, `chatId`, target IDs, thresholds). One place to change for a different course, environment, or recipient.
3. **`retryOnFail: true` with `maxTries: 3` and `waitBetweenTries: 5000`** on every HTTP node hitting Moodle, Pinecone, Drive, or Gemini. Transient 5xx are common; without retry they kill the whole tick.
4. **`onError: "continueErrorOutput"`** on HTTP nodes and on the final Telegram delivery node. Errors flow into a unified `Build Error Payload` → `Notify Error` branch that posts to a configurable `errorChatId`. Failures should be loud, not silent.
5. **Idempotency via state-then-act, never act-then-state.** `Filter Already X` reads dedupe state and filters; the final `Mark as X` writes state *only after* the side effect (Pinecone insert, Telegram send) succeeded. Preserves retry semantics if anything between fails.
6. **Cold-start protection** for any workflow that emits notifications based on a backlog. First run marks all current items as seen *without acting on them*, persists a `xxxInitialized: true` flag, returns `[]`. Avoids spam-bombs when first activated against a populated source.
7. **Bounded state.** Any `processedX` / `notifiedX` array gets sliced to a `dedupeLimit` (default 1000) in the marking node. Static data has practical size limits; unbounded arrays will eventually break the workflow.
8. **Propagate `pairedItem` explicitly** when a Code node filters or transforms items. Either set `pairedItem: { item: i }` on each output, or — better — propagate the relevant metadata inside `$json` so downstream nodes do not depend on `$('OtherNode').item.json...` lookups at all. See gotcha #8.
9. **`active: false` in the exported JSON.** Exports are imported into n8n by humans; we never want a freshly imported workflow to start running on someone else's schedule.

The `monitor.json` is a clean example of all nine patterns in one file. Use it as a template.

## Validation Pattern Before Activating Any New Workflow

The 2026-04 monitor migration established a six-phase procedure. Apply the same procedure for any future workflow that runs on a schedule and emits side effects (Telegrams, Moodle posts, Pinecone writes):

1. **Import + credentials.** Import the JSON, paste any HTTP body credentials that n8n strips on export (Moodle username/password live in `Get Token` body params, not in n8n credential records). Verify Telegram/Pinecone/Drive credentials are linked, not red.
2. **Sanity check auth in isolation.** Right-click → "Execute Node" on `Get Token` (or equivalent). Confirm a token / 200 response *before* running anything downstream that would consume it.
3. **Cold-start dry run.** Execute the workflow node by node up to (but not including) the first side-effect node (Telegram send, Pinecone insert, Moodle post). Verify the filter that should suppress notifications on first run actually returns `[]`. Verify the `xxxInitialized` flag is now `true` in static data.
4. **End-to-end side-effect test.** Force one item through (create a test discussion, pin a fake item, or remove an ID from the dedupe set). Verify the side effect happens correctly. For Telegram callbacks, inspect the `Notify` node's output to confirm `callback_data` was evaluated to a literal string, *not* left as `={{ ... }}` — gotcha #1.
5. **Companion smoke test.** If the workflow has a smoke test partner, execute it manually once and confirm it reports the expected severity (🟢 if no backlog, 🟡/🔴 if there is real backlog).
6. **Activate schedule.** Only after phases 1-5 pass. Verify in n8n's executions panel that the next scheduled tick runs successfully.

Skipping phases 3 or 4 is the most common way to discover a bug after the workflow is in production. Both are cheap; do them.

## Editing Conventions

- **Keep `Docs.md` in sync with production JSONs.** It documents node names, the static-data schema, and the gotchas above. A change to a node parameter that affects any of these must be reflected in `Docs.md` in the same edit.
- **`naraa.md` is narrative, not reference.** Update it when the *philosophy* of the system changes (architecture, roles, design decisions), not on every node tweak.
- **Do not commit secrets.** The exported JSONs reference n8n credential records by name. Tokens themselves live in n8n, not in this repo.
- **Node names are stable contracts** when reading docs. If you rename a node in the n8n UI, update `Docs.md` and check `naraa.md` for references.
- **Spanish UI strings** (node labels, Telegram messages) are intentional — this is a UTN course in Spanish. Do not translate while editing.
- **Naming convention for workflow files**: legacy workflows have long Spanish filenames (`Responder Foros Moodle UTN.json`, `Monitor Foros Moodle UTN v2.json`) because they were named through the n8n UI before any convention was established. **New workflows use short English filenames** (`rag.json`, `monitor.json`, `responder.json`, `smoke-test-*.json`, `validate-rag.json`). When creating a new workflow, follow the new convention — and use a workflow `id` field in camelCase with a version suffix (e.g., `monitorForosMoodleUtnV3`, `responderForosMoodleUtnV2`) to disambiguate from legacy IDs in n8n.
- **The `ingestaError*`, `monitorError.md`, and `responderError-md` files are conversation transcripts** kept for historical context. Do not edit them as if they were docs, and do not cite them as authoritative — read `Docs.md` and the actual JSON instead.
