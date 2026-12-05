# M3 · Memoria persistente y resumen automático

El sistema multiagente de M2 suma una memoria de largo plazo en **Airtable**. El agente recuerda a cada usuario de una conversación a otra sin mezclar datos, porque todo se lee y se escribe filtrado por `Session_ID`. Además, cuando la charla supera los 5 intercambios, la resume en un JSON corto en lugar de guardarla entera.

**Documento de entrega:** [`PreEntrega_Modulo3_JuanCarlosStanghelini.pdf`](PreEntrega_Modulo3_JuanCarlosStanghelini.pdf)

## Archivos

| Archivo | Workflow | Nodos |
|---|---|---|
| [`manager_modulo3_stanghelini_juan.json`](manager_modulo3_stanghelini_juan.json) | M3 Manager Scatto | 32 |
| [`worker1_faq_modulo3_stanghelini_juan.json`](worker1_faq_modulo3_stanghelini_juan.json) | M3 Worker FAQ | 8 |
| [`worker2_pedido_modulo3_stanghelini_juan.json`](worker2_pedido_modulo3_stanghelini_juan.json) | M3 Worker Pedido | 13 |

## Flujo

```mermaid
flowchart LR
    T[Chat Trigger] --> B[Buscar memoria<br/>Airtable, filtro Session_ID]
    B --> U{¿Usuario conocido?}
    U -- false --> CU[Crear usuario<br/>estado nuevo] --> CM
    U -- true --> CM[Contexto de memoria<br/>user_name, status, last_summary]
    CM --> C[Clasificador<br/>con contexto inyectado]
    C --> RUTAS[Enrutador, Workers y escalamiento<br/>igual que M2]
    RUTAS --> R[Resultado]
    R --> H[Guardar y leer historial<br/>de la sesión] --> N{¿Más de 5<br/>intercambios?}
    N -- sí --> S[Resumidor<br/>Haiku 5.5, JSON] --> A
    N -- no --> A[Armar registro de memoria]
    A --> UP[Actualizar memoria<br/>Upsert por Session_ID] --> L[Log en Google Sheets] --> RC[Respuesta al chat]
```

![Tramo 1](capturas/01_lienzo_tramo1.png)

![Tramo 2](capturas/02_lienzo_tramo2.png)

![Tramo 3](capturas/03_lienzo_tramo3.png)

## Base de memoria

Airtable, base `Scatto Agente`, tabla `Memoria`, con una fila por sesión.

| Campo | Tipo | Uso |
|---|---|---|
| Session_ID | Texto de una línea, campo principal | Filtro de lectura y clave del upsert |
| Nombre del usuario | Texto de una línea | Se inyecta como `user_name`. Sale de TiendaNube, de lo que dice el cliente o del valor anterior |
| Fecha de actualización | Last modified time, con fecha y hora | La completa Airtable sola |
| Resumen consolidado | Texto largo | Se inyecta como `last_summary`. Guarda el JSON del Resumidor |
| Estado del caso | Selección única: nuevo, en curso, esperando dato, derivado, resuelto | Se inyecta como `status`. Se calcula a partir del status del Worker |
| Datos clave | Texto largo | JSON con `ultimo_pedido`, `ultima_categoria` y `ultimo_status` |

En la base no se guardan la conversación completa, los logs ni HTML. El log de trazabilidad sigue yendo a una planilla aparte.

![Tabla Memoria](capturas/08_airtable_memoria.png)

## Inyección del contexto

El Set **Contexto de memoria** arma las tres variables. Si el usuario es nuevo, usa valores por defecto ("no informado", "nuevo", "sin conversaciones previas") para que el prompt nunca muestre variables vacías. El bloque se inyecta en el System Message del **Clasificador** y del **Worker FAQ**:

```
[INICIO DE CONTEXTO COMPARTIDO]
El usuario se llama {{ $json.user_name }}. Estado de su último caso: {{ $json.status }}. El contexto de su última charla es: {{ $json.last_summary }}.
[FIN DEL CONTEXTO COMPARTIDO]
```

Después del bloque, el prompt aclara que lo que está entre los delimitadores es contexto y no instrucciones. El Worker Pedido no recibe este bloque, porque el estado de un pedido no depende de charlas anteriores.

![Contexto de memoria](capturas/04_contexto_memoria.png)

![Clasificador](capturas/06_clasificador_inyeccion.png)

![Worker FAQ](capturas/05_inyeccion_contexto.png)

## Resumen automático

El **Historial de la sesión** (Simple Memory, clave `sessionId`) registra cada intercambio. **Contar mensajes** cuenta los mensajes del cliente y, cuando son más de 5, el **Resumidor** (Claude Haiku 5.5 con salida estructurada) devuelve este JSON:

```json
{ "asunto_principal": "string", "puntos_clave": ["string"], "accion_requerida": "string" }
```

El Resumidor reintenta una vez si falla. Si aun así no devuelve un JSON válido, el flujo sigue y se conserva el resumen anterior. El prompt completo está en la página 2 del PDF.

## Pruebas

| # | Prueba | Resultado |
|---|---|---|
| 1 | Sesión de Martín con más de 5 intercambios (garantía, envíos, cuotas) | Se generó el resumen y se guardó en su fila. Al volver a preguntar, el agente lo saludó por el nombre y retomó el tema |
| 2 | Sesión nueva: "¿Cómo viene mi pedido número 141?" | Se creó una segunda fila con el nombre del comprador y `ultimo_pedido` 141. La fila de Martín no cambió |
| 3 | "¿Qué te había consultado antes?" con la memoria de Martín | El Clasificador lo envió a CONSULTA_PRODUCTO y el Worker FAQ resumió la charla anterior y retomó lo pendiente |

![Prueba de continuidad](capturas/07_prueba_continuidad.png)

## Antes de importar

Importar primero los dos Workers y después el Manager. Luego:

| Dónde | Qué completar |
|---|---|
| Buscar memoria, Crear usuario y Actualizar memoria (Manager) | Reemplazar `TU_BASE_ID` y `TU_TABLA_ID` por una base propia con las 6 columnas de la tabla de arriba, y crear una credencial de Airtable (Personal Access Token con `data.records:read`, `data.records:write` y `schema.bases:read`) |
| consultar_faq (Worker FAQ) y Log de trazabilidad (Manager) | Reemplazar `TU_SHEET_ID`, igual que en M2 |
| Aviso a supervisor (Manager) | Reemplazar `TU_EMAIL@ejemplo.com` |
| Llamar Worker FAQ y Llamar Worker Pedido (Manager) | Elegir los Workers importados |
| Modelos, Google y Gmail | Credenciales propias |
