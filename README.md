# scatto-agente-ia

Agente de atención al cliente para **Scatto**, marca argentina de soportes magnéticos MagSafe para rejilla de auto, construido en **n8n** con **Claude (Anthropic)**.

Es el proyecto integrador de la carrera **AI Automation Avanzado** de Coderhouse. Es un solo agente que crece módulo a módulo: cada checkpoint importa el workflow anterior y le suma solo los nodos nuevos.

| Módulo | Qué se suma | Carpeta | Estado |
|---|---|---|---|
| M1 | Agente base: Chat Trigger, AI Agent con System Prompt, 1 tool y log de observabilidad | [`m1-agente-base`](m1-agente-base/) | Entregado |
| M2 | Multi agente: Manager que clasifica y delega en dos Workers como sub workflows | [`m2-multi-agente`](m2-multi-agente/) | Entregado |
| M3 | Memoria persistente en Airtable por Session_ID y resumen automático de conversaciones largas | [`m3-memoria`](m3-memoria/) | Entregado |
| M4 | Canal de mail con integraciones OAuth2: Gmail, HubSpot y Slack | [`m4-integraciones`](m4-integraciones/) | Entregado |
| M5 | RAG con base documental | `m5-rag` | Pendiente |
| M6 | Voz (STT / TTS) | `m6-voz` | Pendiente |
| M11 | Proyecto Final Integrador | `final` | Pendiente |

## Stack

| Componente | Elección |
|---|---|
| Orquestador | n8n 2.43.4 self hosted (Docker en Windows), expuesto con ngrok |
| Modelos | Claude Haiku 5.5 para clasificar (Manager) y Claude Sonnet 5.5 en los agentes que redactan y usan herramientas (M1 y Workers), vía nodo Anthropic Chat Model |
| Base de conocimiento | Google Sheets ("FAQ Scatto", columnas tema, respuesta, estado) |
| Pedidos | API de TiendaNube |
| Integraciones | Desde M4: Gmail (borradores), HubSpot (CRM) y Slack (avisos al equipo), todas por OAuth2 |
| Memoria | Desde M3: Airtable (tabla Memoria, una fila por Session_ID) y resumen con Claude Haiku 5.5 |
| Observabilidad | M1: Gmail por cada ejecución. Desde M2: pestaña Log en Google Sheets y Gmail solo para avisos al supervisor |

### Modelo

La consigna de M1 pide un modelo de OpenAI o Anthropic (GPT-4o o Claude 3.5 Sonnet). Claude 3.5 Sonnet ya no está disponible en el nodo Anthropic Chat Model de n8n, así que se usa el Sonnet actual, **Claude Sonnet 5.5**.

La primera versión entregada de M1 usaba Google Gemini. Después de la devolución del checkpoint se migró a Claude, se repitieron las pruebas y se ajustó el System Message (ver [riesgos de M1](m1-agente-base/README.md#riesgos-detectados-y-cómo-se-mitigaron)).

## Autor

Juan Carlos Stanghelini · [github.com/jcstanghelini](https://github.com/jcstanghelini)
