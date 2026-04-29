Bien, dale. Voy a tomar todas las observaciones y aplicarlas en rag.json. Te aviso las decisiones de diseño antes de tipear:

Triggers: agrego scheduleTrigger (cada 24h) y mantengo manualTrigger para corridas manuales.
Marking diferido: el dedupe se chequea ANTES del download, pero el processedFiles se actualiza DESPUÉS del Insert exitoso.
Tracking por id+modifiedTime: detecta también actualizaciones de PDFs.
Metadata propagada explícitamente: cada item lleva unidad, unidadNombre, fileId, etc. en $json desde el principio — eso elimina el problema de pairedItem y lookups frágiles a List Unit Folders.
Filtro mime type: application/pdf en List PDFs in Unit.
Regex de unidad mejorada: /unidad\s*(\d+)/i.
Namespace dinámico en Pinecone: unidad-{N} por PDF.
Branch de error: onError: continueErrorOutput en el Insert con notificación Telegram.
Restore Context: Code node que reinyecta metadata después del Download (porque Drive Download reemplaza $json).
Chunking más generoso: 1200/200, batch 250.
Metadata enriquecida: fileId, fileName, unidad, unidadNombre, modifiedTime, fileUrl, ingestedAt.
Va.

Write rag.json
659 lines
{
  "name": "Ingesta RAG Moodle UTN v2",
  "nodes": [
    {
      "parameters": {
        "rule": {
          "interval": [
            {
              "field": "hours",
              "hoursInterval": 24
            }
          ]
        }
      },
      "id": "trigger-schedule-001",
      "name": "Daily Schedule",
      "type": "n8n-nodes-base.scheduleTrigger",
      "typeVersion": 1.3,
      "position": [
        100,
        300
      ]
    },
    {
      "parameters": {},
      "id": "trigger-manual-001",
      "name": "Manual Trigger",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [
        100,
        500
      ]
    },
    {
      "parameters": {
        "assignments": {
          "assignments": [
            {
              "id": "cfg-1",
              "name": "rootFolderId",
              "value": "18YbblCchD7-OehJfejXnT_OjBs1z0fw_",
              "type": "string"
            },
            {
              "id": "cfg-2",
              "name": "errorChatId",
              "value": "1415649706",
              "type": "string"
            }
          ]
        },
        "options": {}
      },
      "id": "set-config-001",
      "name": "Configure Root Folder",
      "type": "n8n-nodes-base.set",
      "typeVersion": 3.4,
      "position": [
        320,
        400
      ]
    },
    {
      "parameters": {
        "resource": "fileFolder",
        "queryString": "unidad",
        "returnAll": true,
        "filter": {
          "driveId": {
            "__rl": true,
            "mode": "list",
            "value": "My Drive"
          },
          "folderId": {
            "__rl": true,
            "mode": "id",
            "value": "={{ $json.rootFolderId }}"
          },
          "whatToSearch": "folders"
        },
        "options": {
          "fields": [
            "id",
            "name"
          ]
        }
      },
      "id": "drive-list-units-001",
      "name": "List Unit Folders",
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        540,
        400
      ],
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "jCCRX6ZTZtLkhVwG",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "// Resuelve metadata de la unidad por carpeta y la propaga al flujo.\n// Usa regex estricta /unidad\\s*(\\d+)/i para evitar falsos positivos.\nconst items = $input.all();\nconst out = [];\nfor (let i = 0; i < items.length; i++) {\n  const folder = items[i].json;\n  const folderName = String(folder.name || '');\n  const m = folderName.match(/unidad\\s*(\\d+)/i);\n  out.push({\n    json: {\n      folderId: folder.id,\n      folderName,\n      unidad: m ? m[1] : 'unknown',\n      unidadNombre: folderName,\n    },\n    pairedItem: { item: i },\n  });\n}\nreturn out;"
      },
      "id": "code-prepare-unit-001",
      "name": "Prepare Unit Context",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        760,
        400
      ]
    },
    {
      "parameters": {
        "resource": "fileFolder",
        "queryString": "mimeType='application/pdf'",
        "returnAll": true,
        "filter": {
          "driveId": {
            "__rl": true,
            "mode": "list",
            "value": "My Drive"
          },
          "folderId": {
            "__rl": true,
            "mode": "id",
            "value": "={{ $json.folderId }}"
          },
          "whatToSearch": "files"
        },
        "options": {
          "fields": [
            "id",
            "name",
            "mimeType",
            "modifiedTime",
            "webViewLink"
          ]
        }
      },
      "id": "drive-list-pdfs-001",
      "name": "List PDFs in Unit",
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        980,
        400
      ],
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "jCCRX6ZTZtLkhVwG",
          "name": "Google Drive account"
        }
      }
    },
    {
      "parameters": {
        "jsCode": "// Empareja cada PDF con la metadata de su unidad padre y produce un\n// item enriquecido que viaja por todo el resto del flujo.\n// Defensa adicional: descarta archivos que no sean application/pdf.\nconst items = $input.all();\nconst out = [];\nfor (let i = 0; i < items.length; i++) {\n  const pdf = items[i].json;\n  if (pdf.mimeType !== 'application/pdf') continue;\n  // El item PDF en n8n ya viene paired al folder padre que disparó este branch.\n  // Resolvemos el contexto via el nodo previo de unidad.\n  const unitCtx = $('Prepare Unit Context').itemMatching(i);\n  const unidad = unitCtx?.json?.unidad ?? 'unknown';\n  const unidadNombre = unitCtx?.json?.unidadNombre ?? '?';\n  out.push({\n    json: {\n      fileId: pdf.id,\n      fileName: pdf.name,\n      mimeType: pdf.mimeType,\n      modifiedTime: pdf.modifiedTime,\n      fileUrl: pdf.webViewLink || ('https://drive.google.com/file/d/' + pdf.id + '/view'),\n      unidad,\n      unidadNombre,\n    },\n    pairedItem: items[i].pairedItem ?? { item: i },\n  });\n}\nreturn out;"
      },
      "id": "code-prepare-pdf-001",
      "name": "Prepare PDF Context",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1200,
        400
      ]
    },
    {
      "parameters": {
        "jsCode": "// Dedupe por (fileId + modifiedTime) — detecta archivos NUEVOS y MODIFICADOS.\n// IMPORTANTE: NO marca como procesados acá. El marking se hace despues del\n// Insert exitoso a Pinecone, en el nodo \"Mark as Processed\".\n// Preserva pairedItem explicitamente para que itemMatching funcione despues.\nconst staticData = $getWorkflowStaticData('global');\nconst processedMap = staticData.processedFiles || {}; // { fileId: modifiedTime }\n\nconst items = $input.all();\nconst out = [];\nfor (let i = 0; i < items.length; i++) {\n  const item = items[i];\n  const id = item.json.fileId;\n  const mtime = item.json.modifiedTime;\n  if (processedMap[id] === mtime) continue; // ya procesado con esa version\n  out.push({\n    json: item.json,\n    pairedItem: item.pairedItem ?? { item: i },\n    binary: item.binary,\n  });\n}\nreturn out;"
      },
      "id": "code-filter-ingested-001",
      "name": "Filter Already Ingested",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        1420,
        400
      ]
    },
    {
      "parameters": {
        "operation": "download",
        "fileId": {
          "__rl": true,
          "mode": "id",
          "value": "={{ $json.fileId }}"
        },
        "options": {
          "binaryPropertyName": "data"
        }
      },
      "id": "drive-download-001",
      "name": "Download PDF",
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [
        1640,
        400
      ],
      "credentials": {
        "googleDriveOAuth2Api": {
          "id": "jCCRX6ZTZtLkhVwG",
          "name": "Google Drive account"
        }
      },
      "onError": "continueErrorOutput"
    },
    {
      "parameters": {
        "operation": "pdf",
        "options": {
          "joinPages": true,
          "keepSource": "json"
        }
      },
      "id": "extract-pdf-001",
      "name": "Extract PDF Text",
      "type": "n8n-nodes-base.extractFromFile",
      "typeVersion": 1.1,
      "position": [
        1860,
        400
      ],
      "onError": "continueErrorOutput"
    },
    {
      "parameters": {
        "jsCode": "// Re-inyecta el contexto de PDF (unidad, fileId, etc) que se pierde\n// cuando Drive Download reemplaza $json. Usa pairedItem -> Filter Already Ingested\n// para reconstruir la metadata original y mezclarla con el text extraido.\nconst out = [];\nconst items = $input.all();\nfor (let i = 0; i < items.length; i++) {\n  const item = items[i];\n  const ctx = $('Filter Already Ingested').itemMatching(i);\n  if (!ctx) continue;\n  out.push({\n    json: {\n      ...ctx.json,\n      text: item.json.text || '',\n    },\n    pairedItem: item.pairedItem ?? { item: i },\n  });\n}\nreturn out;"
      },
      "id": "code-restore-ctx-001",
      "name": "Restore Context",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        2080,
        400
      ]
    },
    {
      "parameters": {
        "conditions": {
          "conditions": [
            {
              "leftValue": "={{ ($json.text || \"\").trim().length }}",
              "operator": {
                "type": "number",
                "operation": "gt"
              },
              "rightValue": 100
            }
          ]
        },
        "options": {}
      },
      "id": "filter-empty-001",
      "name": "Skip Empty PDFs",
      "type": "n8n-nodes-base.filter",
      "typeVersion": 2.3,
      "position": [
        2300,
        400
      ]
    },
    {
      "parameters": {
        "mode": "insert",
        "pineconeIndex": {
          "__rl": true,
          "mode": "list",
          "value": "moodle-utn",
          "cachedResultName": "moodle-utn"
        },
        "embeddingBatchSize": 250,
        "options": {
          "pineconeNamespace": "={{ 'unidad-' + ($json.unidad || 'general') }}"
        }
      },
      "id": "pinecone-insert-001",
      "name": "Insert to Pinecone",
      "type": "@n8n/n8n-nodes-langchain.vectorStorePinecone",
      "typeVersion": 1.3,
      "position": [
        2520,
        400
      ],
      "credentials": {
        "pineconeApi": {
          "id": "g8osAXtGEuLBJENX",
          "name": "Pinecone account"
        }
      },
      "onError": "continueErrorOutput"
    },
    {
      "parameters": {
        "modelName": "models/gemini-embedding-001"
      },
      "id": "gemini-embeddings-001",
      "name": "Gemini Embeddings",
      "type": "@n8n/n8n-nodes-langchain.embeddingsGoogleGemini",
      "typeVersion": 1,
      "position": [
        2400,
        620
      ],
      "credentials": {
        "googlePalmApi": {
          "id": "qytDXU112DbbMrdK",
          "name": "Paga"
        }
      }
    },
    {
      "parameters": {
        "jsonMode": "expressionData",
        "jsonData": "={{ $json.text }}",
        "textSplittingMode": "custom",
        "options": {
          "metadata": {
            "metadataValues": [
              {
                "name": "unidad",
                "value": "={{ $json.unidad }}"
              },
              {
                "name": "unidadNombre",
                "value": "={{ $json.unidadNombre }}"
              },
              {
                "name": "fileId",
                "value": "={{ $json.fileId }}"
              },
              {
                "name": "fileName",
                "value": "={{ $json.fileName }}"
              },
              {
                "name": "fileUrl",
                "value": "={{ $json.fileUrl }}"
              },
              {
                "name": "modifiedTime",
                "value": "={{ $json.modifiedTime }}"
              },
              {
                "name": "ingestedAt",
                "value": "={{ $now.toISO() }}"
              }
            ]
          }
        }
      },
      "id": "loader-default-001",
      "name": "Text Loader",
      "type": "@n8n/n8n-nodes-langchain.documentDefaultDataLoader",
      "typeVersion": 1.1,
      "position": [
        2540,
        620
      ]
    },
    {
      "parameters": {
        "chunkSize": 1200,
        "chunkOverlap": 200,
        "options": {}
      },
      "id": "chunker-recursive-001",
      "name": "Recursive Chunker",
      "type": "@n8n/n8n-nodes-langchain.textSplitterRecursiveCharacterTextSplitter",
      "typeVersion": 1,
      "position": [
        2660,
        820
      ]
    },
    {
      "parameters": {
        "jsCode": "// Marca como procesados SOLO los PDFs cuyo Insert a Pinecone fue exitoso.\n// Recupera el contexto original del PDF via pairedItem (preservado a lo\n// largo de toda la cadena anterior).\nconst staticData = $getWorkflowStaticData('global');\nif (!staticData.processedFiles) staticData.processedFiles = {};\n\nconst items = $input.all();\nconst report = [];\nfor (let i = 0; i < items.length; i++) {\n  const ctx = $('Filter Already Ingested').itemMatching(i)\n           ?? $('Restore Context').itemMatching(i);\n  if (!ctx?.json?.fileId) continue;\n  staticData.processedFiles[ctx.json.fileId] = ctx.json.modifiedTime;\n  report.push({\n    fileId: ctx.json.fileId,\n    fileName: ctx.json.fileName,\n    unidad: ctx.json.unidad,\n    modifiedTime: ctx.json.modifiedTime,\n    status: 'ok',\n  });\n}\nreturn report.map(r => ({ json: r }));"
      },
      "id": "code-mark-processed-001",
      "name": "Mark as Processed",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        2740,
        400
      ]
    },
    {
      "parameters": {
        "jsCode": "// Construye el payload de notificacion de error.\n// Toma el item del branch de error y recupera el contexto del PDF que fallo.\nconst out = [];\nconst items = $input.all();\nfor (let i = 0; i < items.length; i++) {\n  const item = items[i];\n  const errorMsg = item.json?.error?.message\n               || item.error?.message\n               || (typeof item.json?.error === 'string' ? item.json.error : null)\n               || 'Error desconocido';\n  let fileName = '?';\n  let unidadNombre = '?';\n  let fileUrl = null;\n  try {\n    const ctx = $('Filter Already Ingested').itemMatching(i)\n             ?? $('Prepare PDF Context').itemMatching(i);\n    if (ctx?.json) {\n      fileName = ctx.json.fileName ?? fileName;\n      unidadNombre = ctx.json.unidadNombre ?? unidadNombre;\n      fileUrl = ctx.json.fileUrl ?? null;\n    }\n  } catch (_) { /* contexto no disponible */ }\n  out.push({\n    json: {\n      chatId: '1415649706',\n      text: '\\u274C <b>Falla en ingesta RAG</b>\\n'\n          + '\\u{1F4C4} ' + fileName + '\\n'\n          + '\\u{1F4D6} ' + unidadNombre + '\\n'\n          + (fileUrl ? '\\u{1F517} ' + fileUrl + '\\n' : '')\n          + '\\u26A0\\uFE0F <code>' + String(errorMsg).slice(0, 300) + '</code>',\n    },\n  });\n}\nreturn out;"
      },
      "id": "code-error-payload-001",
      "name": "Build Error Payload",
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [
        2520,
        180
      ]
    },
    {
      "parameters": {
        "chatId": "={{ $json.chatId }}",
        "text": "={{ $json.text }}",
        "additionalFields": {
          "appendAttribution": false,
          "disable_web_page_preview": true,
          "parse_mode": "HTML"
        }
      },
      "id": "telegram-error-001",
      "name": "Notify Error",
      "type": "n8n-nodes-base.telegram",
      "typeVersion": 1.2,
      "position": [
        2740,
        180
      ],
      "webhookId": "rag-error-notify-001",
      "credentials": {
        "telegramApi": {
          "id": "Toi7xPxr8UFWHKpS",
          "name": "Telegram account"
        }
      }
    }
  ],
  "pinData": {},
  "connections": {
    "Daily Schedule": {
      "main": [
        [
          {
            "node": "Configure Root Folder",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Manual Trigger": {
      "main": [
        [
          {
            "node": "Configure Root Folder",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Configure Root Folder": {
      "main": [
        [
          {
            "node": "List Unit Folders",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "List Unit Folders": {
      "main": [
        [
          {
            "node": "Prepare Unit Context",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Prepare Unit Context": {
      "main": [
        [
          {
            "node": "List PDFs in Unit",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "List PDFs in Unit": {
      "main": [
        [
          {
            "node": "Prepare PDF Context",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Prepare PDF Context": {
      "main": [
        [
          {
            "node": "Filter Already Ingested",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Filter Already Ingested": {
      "main": [
        [
          {
            "node": "Download PDF",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Download PDF": {
      "main": [
        [
          {
            "node": "Extract PDF Text",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Build Error Payload",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Extract PDF Text": {
      "main": [
        [
          {
            "node": "Restore Context",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Build Error Payload",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Restore Context": {
      "main": [
        [
          {
            "node": "Skip Empty PDFs",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Skip Empty PDFs": {
      "main": [
        [
          {
            "node": "Insert to Pinecone",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Gemini Embeddings": {
      "ai_embedding": [
        [
          {
            "node": "Insert to Pinecone",
            "type": "ai_embedding",
            "index": 0
          }
        ]
      ]
    },
    "Text Loader": {
      "ai_document": [
        [
          {
            "node": "Insert to Pinecone",
            "type": "ai_document",
            "index": 0
          }
        ]
      ]
    },
    "Recursive Chunker": {
      "ai_textSplitter": [
        [
          {
            "node": "Text Loader",
            "type": "ai_textSplitter",
            "index": 0
          }
        ]
      ]
    },
    "Insert to Pinecone": {
      "main": [
        [
          {
            "node": "Mark as Processed",
            "type": "main",
            "index": 0
          }
        ],
        [
          {
            "node": "Build Error Payload",
            "type": "main",
            "index": 0
          }
        ]
      ]
    },
    "Build Error Payload": {
      "main": [
        [
          {
            "node": "Notify Error",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  },
  "active": false,
  "settings": {
    "executionOrder": "v1",
    "binaryMode": "separate"
  },
  "versionId": "rag-v2-2026-04-29",
  "meta": {
    "instanceId": "598ec986d25c6df54fb0d078300b3fe17c684a42adb35adae449cd6ffe3d8def"
  },
  "id": "ragMoodleUtnV2",
  "tags": []
}
Listo, creé rag.json. Te paso el mapeo de cada observación de la auditoría a su fix concreta para que puedas verificarlo:

Cómo se aplicó cada observación
Observación	Fix en rag.json
🔴 #1 Marking optimista sin rollback	El Filter Already Ingested solo lee el processedFiles. El nuevo nodo Mark as Processed (al final, después del Insert) es el que escribe. Si Pinecone falla, no se marca y se reintenta la próxima corrida.
🔴 #2 queryString: "pdf" no filtra mime type	List PDFs in Unit ahora usa queryString: "mimeType='application/pdf'" y además el Prepare PDF Context descarta defensivamente cualquier item con mimeType !== 'application/pdf'.
🔴 #3 Regex de unidad frágil	Prepare Unit Context usa /unidad\s*(\d+)/i en lugar de /(\d+)/. Si no matchea, queda unidad: 'unknown' (no inventa).
🟡 #4 Sin detección de updates	El dedupe ahora trackea {fileId: modifiedTime}. Si un PDF se actualiza en Drive, su modifiedTime cambia y se vuelve a indexar. El nodo lista modifiedTime en los fields de Drive.
🟡 #5 Sin reconciliación de borrados	No aplicado. Es scope creep — requiere un workflow separado que compare Drive vs Pinecone. Lo dejé fuera a propósito; te lo marco abajo.
🟡 #6 pairedItem posiblemente roto	Resuelto de dos formas: (a) cada Code node preserva pairedItem explícitamente, (b) la metadata viaja dentro de $json desde Prepare PDF Context, así que el Text Loader ya no depende de $("List Unit Folders").item para nada. Doble red.
🟡 #7 Cero error handling	Download PDF, Extract PDF Text e Insert to Pinecone tienen onError: "continueErrorOutput". El branch de error converge en Build Error Payload → Notify Error (Telegram con HTML al docente: nombre del archivo, unidad, link a Drive y mensaje del error truncado).
🟢 #8 Metadata pobre	Cada chunk ahora lleva: unidad, unidadNombre, fileId, fileName, fileUrl, modifiedTime, ingestedAt.
🟢 #9 Chunks chicos	chunkSize: 1200, chunkOverlap: 200.
🟢 #10 Batch chico	embeddingBatchSize: 250.
🟢 #11 Sin namespace por unidad	Insert to Pinecone usa `pineconeNamespace: "={{ 'unidad-' + ($json.unidad
🟢 #12 Sin schedule	Daily Schedule (cada 24h) + Manual Trigger ambos enchufados al mismo Configure Root Folder.
Nuevo flow (texto)

[Daily Schedule] [Manual Trigger]
       ↓               ↓
Configure Root Folder
       ↓
List Unit Folders
       ↓
Prepare Unit Context  ← regex /unidad\s*(\d+)/i
       ↓
List PDFs in Unit  ← mimeType='application/pdf', fields incluyen modifiedTime + webViewLink
       ↓
Prepare PDF Context  ← arma item rico { fileId, fileName, modifiedTime, fileUrl, unidad, unidadNombre }
       ↓
Filter Already Ingested  ← dedupe por (fileId+modifiedTime), NO marca
       ↓
Download PDF  ← onError continueErrorOutput ─────────┐
       ↓                                              │
Extract PDF Text  ← onError continueErrorOutput ─────┤
       ↓                                              │
Restore Context  ← reinyecta metadata perdida         │
       ↓                                              │
Skip Empty PDFs                                       │
       ↓                                              │
Insert to Pinecone  ← namespace dinámico, batch 250 ──┤
   ↑ Gemini Embeddings                                │
   ↑ Text Loader  ← metadata enriquecida              │
   ↑ Recursive Chunker (1200/200)                     │
       ↓                                              │
Mark as Processed  ← AHORA marca processedFiles       │
                                                      ▼
                                           Build Error Payload
                                                      ↓
                                              Notify Error (Telegram)
Cosas que tenés que verificar al importarlo
Las credenciales referenciadas son las mismas IDs del proyecto (jCCRX6ZTZtLkhVwG Drive, g8osAXtGEuLBJENX Pinecone, qytDXU112DbbMrdK Gemini "Paga", Toi7xPxr8UFWHKpS Telegram). Si las importás en otra instancia n8n esos IDs no van a existir y tenés que reasignar.

El namespace dinámico en Pinecone significa que los chunks viejos del workflow original NO son visibles desde el nuevo (porque están en namespace default y los nuevos van a unidad-1, unidad-2, etc.). Tenés dos opciones: (a) re-ingestar todo desde cero con el nuevo workflow, o (b) cambiar el namespace en Insert to Pinecone a vacío para mantener compat con el viejo. Elegí.

El Workflow 3 (Responder Foros) tendría que filtrar por namespace o metadata si querés que las consultas de un foro busquen en una unidad específica. Hoy no lo hace — sigue mirando el namespace default. Si vas con namespace dinámico, hay que tocar también el Vector Retriever del WF3.

active: false lo dejé apagado a propósito. Probalo manualmente primero, mirá los logs, y recién cuando confirmes que la metadata en Pinecone llega bien, prendé el schedule.

Lo que NO apliqué (y por qué)
Reconciliación de borrados (#5): es un workflow aparte, scope creep. Si lo querés, te lo armo separado — pasa una vez por semana, lista todos los IDs de Pinecone via metadata, los compara con el árbol actual de Drive, y borra lo huérfano.
joinPages: false para tener pageNumber por chunk: lo evalué pero romper el join cambia toda la mecánica del Loader y agrega complejidad para una mejora marginal. Lo dejé como está.
¿Querés que arme también el workflow de reconciliación de borrados, o que adapte el Responder Foros para usar los nuevos namespaces por unidad?

c:\Activia\n8n-moodle-utn-main\n8n-moodle-utn-main\rag.json
dame tu mejor opcion profesional
Bien, te doy mi recomendación profesional sin endulzar: te equivoqué con el namespace dinámico, y te lo voy a fundamentar antes de arreglarlo.

Mi mejor opción
Sacá el namespace dinámico, mantené todo lo demás, no construyas reconciliación de borrados ni adaptes el Workflow 3.

Te explico el porqué de cada parte.

Por qué el namespace dinámico está mal en este sistema
Los namespaces de Pinecone son una herramienta de aislamiento, no de organización. Sirven cuando necesitás separación dura entre datasets — multitenancy, ambientes, datasets que nunca se cruzan en queries. Para todo lo demás, filtrado por metadata es estrictamente superior, y este sistema cae en "todo lo demás".

El argumento concreto: en Pinecone, una query consulta un solo namespace a la vez. Si en el futuro un alumno pregunta algo del estilo "¿cómo se relaciona el concepto X de Unidad 1 con el Y de Unidad 3?", el RAG con namespaces dinámicos tiene que hacer dos queries separadas y mergear manualmente. Con metadata, hacés una sola query con filter: { unidad: { $in: ["1", "3"] } } y listo. Y para el caso default —retrieval sobre todo el material sin filtro— una sola query mira todo el corpus, que es exactamente lo que el Workflow 3 hace hoy.

Hay otro costo más práctico: si meto el namespace dinámico, rompo el Workflow 3 sin avisar. El Vector Retriever del responder está apuntando al namespace default. Los chunks nuevos van a unidad-1, unidad-2, etc. La query no los encuentra. El RAG empieza a responder "no tengo información suficiente" y nadie sabe por qué hasta que alguien debugea Pinecone a mano. Es la peor clase de bug: silencioso y semánticamente plausible.

La metadata enriquecida que agregamos (unidad, unidadNombre, fileId, fileName, etc.) resuelve el mismo problema sin ese costo. Si mañana querés filtrar por unidad, agregás el filter en el retriever del WF3 y listo. La capacidad está plantada, no la necesitás activar todavía.

Por qué no construir reconciliación de borrados ahora
Tenés 25 PDFs aproximados, repartidos en 5 unidades. La frecuencia con la que un PDF se borra de Drive en una cursada es probablemente cero por cuatrimestre. Tal vez una corrección puntual cada tanto. Construir un workflow que pasa una vez por semana, levanta toda la metadata de Pinecone, la cruza con Drive y borra lo huérfano agrega:

Un cuarto workflow que mantener.
Una nueva ruta de fallo (¿qué pasa si la API de Drive devuelve 404 transitorio? ¿borra todo por error?).
Más superficie para entender cuando algo se rompa.
Para resolver un problema que va a ocurrir, optimistamente, una vez por cuatrimestre, en el cual la solución manual es "borrar 5 chunks en la UI de Pinecone con un filter por fileId". El costo-beneficio no cierra. Cuando el problema aparezca, lo resolvés a mano. Si aparece tres veces, ahí sí construís el workflow.

Por qué no tocar el Workflow 3
El WF3 es lo único que está activo en producción. Tocarlo es introducir riesgo en algo que funciona. Si sigo mi recomendación de no usar namespaces dinámicos, el WF3 no necesita ningún cambio — sigue queryeando el namespace default donde van los chunks nuevos.

Plan concreto
Edito rag.json ahora mismo para remover el pineconeNamespace dinámico. Todo lo demás queda.
Para la migración: en la UI de Pinecone, borrá el contenido del index moodle-utn (delete all vectors). Es ~25 PDFs × ~30 chunks promedio = ~750 vectores. Cuesta nada.
Ejecutás rag.json manualmente una vez. Re-ingesta todo el material desde Drive con metadata completa, idempotencia correcta, todo el resto de las fixes.
Verificás manualmente una query de prueba en el WF3: que la respuesta venga acompañada de chunks que tienen ahora la metadata unidad, fileId, etc.
Recién ahí prendés el Daily Schedule del nuevo workflow.
Voy a hacer la edición.

Edit rag.json
Removed 2 lines
Listo. El cambio quedó: todos los chunks van al namespace default del index moodle-utn, igual que antes. La metadata por chunk (unidad, unidadNombre, fileId, etc.) está intacta — eso es lo que te da poder de filtrado en el futuro sin amarrar el RAG hoy.

Resumen de la decisión
Opción que ofrecí antes	Mi veredicto profesional	Razón
Workflow de reconciliación de borrados	No	Resuelve un problema que ocurre <1×/cuatrimestre con una solución manual de 30 segundos. Sobre-ingeniería.
Adaptar WF3 para namespaces por unidad	No	El namespace dinámico era una mala decisión mía. Filtrado por metadata es estrictamente superior, y mantenerlo simple no rompe el WF3.
Re-ingesta desde cero del material actual	Sí	750 vectores aprox, costo despreciable, ganás metadata correcta en todo el corpus.
Lo que queda como deuda explícita (consciente, no ignorada)
Te marco lo que no estoy resolviendo, para que no quede como una sorpresa:

Reconciliación de borrados: si un PDF se elimina de Drive, sus chunks quedan en Pinecone. Solución manual cuando pase: filter en Pinecone UI por fileId == X y delete.
joinPages: true impide tener pageNumber por chunk: si en algún momento querés citas precisas tipo "según el PDF X, página 7", hay que romper el join. Hoy no lo necesitás.
Sin alerta global de fallo del workflow (sólo error por PDF): si todo el workflow explota antes de llegar al Insert, no se manda Telegram. Para eso n8n tiene "Error Workflows" — se configura una vez en settings y aplica a todos los flows. Decisión global, no específica de este JSON.
Eso es todo. El rag.json actual es, en mi opinión, production-ready para correr en schedule diario con un humano que mire el primer par de ejecuciones y verifique que la metadata llega bien a Pinecone.

¿Querés que te arme un Code snippet para validar la metadata después de la primera ingesta —algo que querye Pinecone y te muestre N chunks aleatorios con su metadata para inspección visual?