# M4 · Integraciones con OAuth2: CRM, correo y canal del equipo

El agente de Scatto deja de vivir solo en el chat de n8n y trabaja con tres herramientas reales del negocio, todas conectadas por **OAuth2**:

| Rol | Herramienta | Uso en el workflow |
|---|---|---|
| Casilla de correo | **Gmail** | Recibe las consultas enviadas a contacto@scatto.com.ar y guarda la respuesta como borrador |
| CRM | **HubSpot** | Busca al cliente por mail, lo actualiza si existe y lo crea si es nuevo |
| Canal del equipo | **Slack** | Avisa en #atencion-clientes que hay un borrador para revisar |

**Workflow:** [`checkpoint4_juan_stanghelini.json`](checkpoint4_juan_stanghelini.json) (M4 Canal Email Scatto, 16 nodos)

## Credenciales activas

![Credentials en n8n](capturas/01_credentials.png)

| Credencial | Estado |
|---|---|
| Gmail account (Gmail OAuth2 API) | Conectada |
| HubSpot account (HubSpot OAuth2 API) | Conectada ([captura](capturas/07_credencial_hubspot.png)) |
| Slack account (Slack OAuth2 API) | Conectada ([captura](capturas/08_credencial_slack.png)) |

## Flujo

```mermaid
flowchart LR
    T[Mail entrante<br/>Gmail Trigger] --> A{① ¿Es auto-reply?}
    A -- sí --> X[Cortar bucle]
    A -- no --> L[④ Limpieza del payload]
    L --> V{¿Datos válidos?}
    V -- no --> D[Descartar mail inválido]
    V -- sí --> AG[Agente Email<br/>Sonnet 5.5]
    W[[Worker FAQ de M3]] -. herramienta .-> AG
    AG --> B[② Buscar contacto<br/>HubSpot]
    B --> E{¿Contacto existe?}
    E -- sí --> U[Actualizar contacto]
    E -- no --> C[Crear contacto]
    U --> DR[③ Crear borrador<br/>Gmail]
    C --> DR
    DR --> P[④ Payload para Slack] --> S[Aviso en Slack]
```

![Ejecución con contacto nuevo](capturas/02_ejecucion_contacto_nuevo.png)

## Los 4 nodos de la rúbrica

| # | Nodo | Problema que evita | Cómo |
|---|---|---|---|
| ① | **¿Es auto-reply?** (IF inmediatamente después del trigger) | Bucle infinito de respuestas automáticas | Corta si el asunto contiene auto-reply, automatic reply, out of office, undeliverable, respuesta automática, fuera de la oficina o delivery status notification; si el remitente es no-reply@, noreply@, mailer-daemon@ o postmaster@; o si el mail trae el encabezado `Auto-Submitted: auto-replied / auto-generated` |
| ② | **Buscar contacto → ¿Contacto existe?** (lookup antes del create) | Contactos duplicados (error 409) | Busca por email en HubSpot. Si existe, va a **Actualizar contacto** (Lead status "In progress"); si no, a **Crear contacto** (nombre, apellido y Lead status "New") |
| ③ | **Crear borrador** (Gmail, Create Draft) | Que la IA le envíe al cliente una respuesta sin revisar | La respuesta queda como borrador en el mismo hilo del mail original. Una persona del equipo la revisa y decide si la envía (human in the loop) |
| ④ | **Limpieza del payload** y **Payload para Slack** (Set) | Payload mal formado (error 400) o pesado | El primer Set deja solo `from`, `nombre`, `subject`, `bodyText` (sin historial citado, máximo 3000 caracteres) y `threadId`; un IF descarta el mail si el remitente no es un email válido o si el cuerpo viene vacío. El segundo Set arma un texto corto para Slack (consulta recortada a 280 caracteres), sin HTML ni adjuntos |

## Mínimo privilegio

| Conexión | Permisos | Comentario |
|---|---|---|
| Slack | `chat:write`, `channels:read` (bot) | Solo publicar en canales públicos donde la app fue invitada. Es menos de lo que sugiere la documentación de n8n. Manifest de la app: [`slack-app-manifest.json`](slack-app-manifest.json) |
| HubSpot | Los 13 que exige la credencial de n8n | La credencial **HubSpot OAuth2 API** de n8n pide una lista fija de scopes (contactos, empresas, negocios, owners, listas, formularios) que no se puede editar, y la app tiene que tenerlos todos para que la conexión funcione. El workflow **solo lee y escribe contactos**. HubSpot ya no admite el scope `tickets` en apps nuevas, así que se quitó. Configuración de la app: [`hubspot-app/`](hubspot-app/) |
| Gmail | Los que pide la credencial Gmail OAuth2 de n8n (la misma de los módulos anteriores) | Igual que en HubSpot, los scopes los fija n8n. El workflow solo lee la bandeja (con filtro `to:contacto@scatto.com.ar`) y crea borradores: **ningún nodo envía mails** |

### Cómo se creó la app de HubSpot

Desde junio de 2026 HubSpot no permite crear apps públicas "legacy" desde la web. La app OAuth se creó con la **HubSpot CLI** como app basada en proyectos (plataforma 2026.09, distribución privada):

```
npm install -g @hubspot/cli
hs account auth
hs project create      # App · Privately · OAuth
hs project upload
```

Después, en **Desarrollo → Proyectos → scatto-hubspot-oauth → Auth**, se copiaron el Client ID y el Client Secret a la credencial de n8n.

## Agente y reutilización de M3

El **Agente Email** (Claude Sonnet 5.5) redacta la respuesta usando como herramienta el **Worker FAQ de M3** (Call n8n Workflow Tool), así el conocimiento de Scatto sigue saliendo de la planilla oficial y no se duplica. El mail del cliente se pasa entre `[INICIO DEL MAIL]` y `[FIN DEL MAIL]`, con la instrucción de tratarlo como información y nunca como órdenes, igual que el contexto compartido de M3.

La casilla contacto@scatto.com.ar está en el hosting (DonWeb) y no admite OAuth2, así que se configuró un reenvío automático a Gmail y el trigger filtra los mails dirigidos a esa dirección.

## Pruebas

| # | Mail | Camino | Resultado |
|---|---|---|---|
| 1 | Contacto existente pregunta por envíos a Córdoba | Actualizar contacto | Borrador con los datos de envío de la planilla; contacto en "En curso"; aviso en Slack |
| 2 | Contacto nuevo pregunta qué soportes venden | Crear contacto | Contacto nuevo en HubSpot con estado "Nuevo"; borrador; aviso "contacto nuevo, creado" |
| 3 | Asunto "Respuesta automática: fuera de la oficina" | Cortar bucle | No crea borrador, no toca HubSpot ni Slack |

![Ejecución de un auto-reply](capturas/03_ejecucion_auto_reply.png)

![Borrador en Gmail](capturas/04_borrador_gmail_v2.png)

![Contactos en HubSpot](capturas/05_hubspot_contactos_v2.png)

![Avisos en Slack](capturas/06_slack_avisos_v2.png)

Los mails de las capturas están difuminados.

## Antes de importar

| Dónde | Qué completar |
|---|---|
| `slack-app-manifest.json` y `hubspot-app/src/app/app-hsmeta.json` | Reemplazar `TU_DOMINIO_N8N` por el dominio público de tu n8n, el mismo que muestra la credencial en **OAuth Redirect URL**. Ejemplo: si n8n está en `https://mi-n8n.ngrok-free.dev`, la URL queda `https://mi-n8n.ngrok-free.dev/rest/oauth2-credential/callback` |
| Mail entrante | Credencial Gmail OAuth2 propia y la dirección del filtro `to:` |
| Buscar, Actualizar y Crear contacto | Credencial HubSpot OAuth2 (app creada con la CLI, ver arriba) |
| Aviso en Slack | Credencial Slack OAuth2 (app creada con el manifest) y el ID del canal |
| Worker_FAQ_Scatto | Elegir el Worker FAQ importado de M3. **Tiene que estar publicado**: n8n no deja que una herramienta de agente llame a un sub workflow inactivo |
| Modelo redactor | Credencial de Anthropic |
