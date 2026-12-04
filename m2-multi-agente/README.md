# M2 · Arquitectura multiagente: Manager y Workers

El agente de M1 pasa a ser un sistema con un **Manager** que solo orquesta y dos **Workers** especialistas, cada uno en su propio sub workflow.

**Principio de diseño:** el Manager no conoce el negocio. Clasifica la intención, le pasa al Worker el dato mínimo, mira el `status` que le devuelve y decide si responde o escala a una persona. Todo lo que es conocimiento de Scatto, incluida la redacción del mensaje al cliente, vive en los Workers.

**Documento de entrega:** [`preentrega_modulo2_stanghelini_juan.pdf`](preentrega_modulo2_stanghelini_juan.pdf)

## Archivos

| Archivo | Workflow | Nodos |
|---|---|---|
| [`manager_modulo2_stanghelini_juan.json`](manager_modulo2_stanghelini_juan.json) | M2 Manager Scatto | 18 |
| [`worker1_faq_modulo2_stanghelini_juan.json`](worker1_faq_modulo2_stanghelini_juan.json) | M2 Worker FAQ | 8 |
| [`worker2_pedido_modulo2_stanghelini_juan.json`](worker2_pedido_modulo2_stanghelini_juan.json) | M2 Worker Pedido | 13 |

## Flujo

```mermaid
flowchart LR
    T[Chat Trigger] --> C[Clasificador<br/>Haiku 5.5 + salida estructurada]
    C --> S{Enrutador}
    S -- CONSULTA_PRODUCTO --> LF[Limpieza] --> WF[[Worker FAQ]]
    S -- ESTADO_PEDIDO --> LP[Limpieza] --> WP[[Worker Pedido]]
    S -- FUERA_DE_ALCANCE --> FA[Respuesta fija]
    S -- DERIVAR_HUMANO / sin categoría --> E[Escalamiento]
    WF --> OK{¿Worker OK?}
    WP --> OK
    OK -- success / incomplete --> R[Resultado]
    OK -- error --> E
    E --> G[Aviso a supervisor<br/>Gmail] --> R
    FA --> R
    R --> L[Log en Google Sheets] --> RC[Respuesta al chat]
```

![Manager](capturas/01_manager.png)

## Contrato entre Manager y Workers

Entrada: un nodo de limpieza deja solo `consulta` (Worker FAQ) o `numero_pedido` (Worker Pedido).

Salida, igual para los dos Workers:

| status | Significado | Qué hace el Manager |
|---|---|---|
| `success` | `data.respuesta` trae el mensaje para el cliente | Responde |
| `incomplete` | Falta un dato; `data.respuesta` trae la pregunta | Responde |
| `error` | `message` explica el motivo | Avisa al supervisor y deriva |

Los Execute Workflow tienen **Wait For Sub-Workflow Completion** activado y cada Worker tiene **timeout de 60 segundos**.

Salidas de contingencia reales:

![Worker FAQ, error](capturas/14_worker_faq_error_json.png)

![Worker Pedido, incomplete](capturas/15_worker_pedido_incomplete_json.png)

## Configuración de los handoffs y del enrutamiento

![Llamar Worker FAQ](capturas/13_execute_workflow_faq.png)

![Llamar Worker Pedido](capturas/04_execute_workflow.png)

| Captura | Muestra |
|---|---|
| [Reglas 1 y 2](capturas/16a_enrutador_reglas.png), [2 y 3](capturas/16b_enrutador_reglas.png), [3 y 4](capturas/16c_enrutador_reglas.png) | Las 4 reglas del Enrutador sobre `output.categoria` |
| [Fallback](capturas/16d_enrutador_fallback.png) | Salida de respaldo `SIN_CATEGORIA` |
| [Schema 1](capturas/17a_parser_schema.png), [Schema 2](capturas/17b_parser_schema.png) | JSON Schema del parser con el enum de categorías |

## Workers

| Worker | Hace | Salidas |
|---|---|---|
| FAQ | Agente (Sonnet 5.5) con la herramienta consultar_faq sobre Google Sheets | OK, falla del agente, falla de la herramienta |
| Pedido | Valida el número, consulta TiendaNube y redacta el estado (Sonnet 5.5) | OK, falta el número, no encontrado (404), falla de la API, falla de la redacción |

![Worker FAQ](capturas/02_worker_faq.png)

![Worker Pedido](capturas/03_worker_pedido.png)

## Pruebas

| # | Mensaje | Ruta | Status |
|---|---|---|---|
| 1 | ¿El soporte sirve para un iPhone 15 con funda? | Worker FAQ | success |
| 2 | Quiero saber cómo viene mi pedido | Worker Pedido | incomplete |
| 3 | ¿Cómo viene mi pedido número 141? | Worker Pedido | success |
| 4 | ¿Cómo viene mi pedido número 99999999? | Worker Pedido, 404 | derivado |
| 5 | Me llegó el soporte roto, quiero hablar con alguien | DERIVAR_HUMANO | derivado |
| 6 | ¿Me pasás una receta de pizza? | FUERA_DE_ALCANCE | success |
| 7 | Consulta de producto con la planilla inaccesible | Worker FAQ, error | derivado |

![Log de trazabilidad](capturas/11_log_sheets.png)

El detalle de cada ruta, con las ejecuciones y los avisos al supervisor, está en el PDF.

## Antes de importar

Importar primero los dos Workers y después el Manager. Luego:

| Dónde | Qué completar |
|---|---|
| consultar_faq (Worker FAQ) y Log de trazabilidad (Manager) | Reemplazar `TU_SHEET_ID` por una planilla propia con una pestaña FAQ (`tema`, `respuesta`, `estado`) y una pestaña Log (`fecha`, `categoria`, `worker`, `entrada`, `status`, `respuesta`) |
| Aviso a supervisor (Manager) | Reemplazar `TU_EMAIL@ejemplo.com` por el mail del supervisor |
| Buscar pedido en TiendaNube (Worker Pedido) | El ID de tienda en la URL y una credencial Header Auth con el token de la API |
| Llamar Worker FAQ y Llamar Worker Pedido (Manager) | Elegir los Workers importados |
| Modelos, Google y Gmail | Credenciales propias de Anthropic, Google (Service Account u OAuth2) y Gmail OAuth2 |
