# M1 · Agente base y motor de razonamiento

Primer checkpoint del proyecto: un agente que piensa con un System Prompt modular, usa su herramienta solo cuando corresponde, tiene un límite de iteraciones y deja registro de lo que hizo.

**Archivo entregable:** [`checkpoint1_juan_stanghelini.json`](checkpoint1_juan_stanghelini.json) (importar en n8n con *Import from File*).

## Antes de importar

El JSON se publicó sin datos personales. Después de importarlo en n8n hay que completar lo siguiente:

| Dónde | Campo | Qué poner |
|---|---|---|
| consultar_faq | Document | Reemplazar `TU_SHEET_ID` por el ID de una planilla propia con columnas `tema`, `respuesta` y `estado` |
| Log de observabilidad | To | Reemplazar `TU_EMAIL@ejemplo.com` por el mail que va a recibir los logs |
| Anthropic Chat Model | Credential | Credencial propia de Anthropic (API key) |
| consultar_faq | Credential | Credencial de Google (Service Account u OAuth2) con acceso a la planilla |
| Log de observabilidad | Credential | Credencial Gmail OAuth2 |

Las credenciales no viajan en el export: n8n solo guarda su nombre, así que hay que seleccionarlas o crearlas al importar.

## Flujo

```mermaid
flowchart LR
    A[When chat message received<br/>Chat Trigger] --> B[AI Agent<br/>Tools Agent · Max Iterations 6]
    M[Anthropic Chat Model<br/>Claude Sonnet 5.5] -. modelo .-> B
    T[consultar_faq<br/>Google Sheets Tool] -. tool .-> B
    B --> C[Log de observabilidad<br/>Gmail]
    C --> D[Respuesta al chat<br/>Edit Fields]
```

![Workflow en n8n](capturas/01-lienzo-completo.png)

| Nodo | Función |
|---|---|
| When chat message received | Recibe el mensaje libre del cliente desde el chat de n8n |
| AI Agent | Cerebro del flujo. Decide si responde directo o si consulta la herramienta |
| Anthropic Chat Model | Modelo de lenguaje (Claude Sonnet 5.5) conectado de forma nativa al agente |
| consultar_faq | Herramienta lateral del agente. Lee la planilla oficial de preguntas frecuentes |
| Log de observabilidad | Manda por mail la consulta, la respuesta y cada paso del agente |
| Respuesta al chat | Devuelve la respuesta del agente al chat (el último nodo es el que ve el usuario) |

El agente no está enlazado después de ningún bloque rígido de decisión: recibe el mensaje directo del trigger y es él quien decide, de forma probabilística, si abre la rama de la herramienta.

## Configuración del AI Agent

| Parámetro | Valor |
|---|---|
| Modo | Tools Agent. En n8n 2.x el nodo AI Agent ya no muestra selector de tipo: funciona siempre como Tools Agent |
| Source for Prompt | Connected Chat Trigger Node (`{{ $json.chatInput }}`) |
| Max Iterations | **6** (guardrail contra bucles y contra consumo descontrolado de tokens) |
| Return Intermediate Steps | Activado, alimenta el log de observabilidad |

![Configuración del agente](capturas/02-config-agente.png)

## System Message

Estructura modular: Rol, Ámbito, Objetivo, Herramientas, Reglas, Escalamiento y Formato.

```
ROL
Sos el asistente de atención al cliente de Scatto, marca argentina de soportes magnéticos MagSafe para rejilla de auto. Atendés consultas de clientes y potenciales clientes por chat.

ÁMBITO
Respondés solo sobre productos Scatto (modelo Clasico para rejillas con aletas y modelo Y02 para salidas redondas o tipo turbina), compatibilidad con celulares y fundas, instalación, envíos, medios de pago, devoluciones y garantía. Cualquier otro tema queda fuera de tu alcance y lo decís con amabilidad.

OBJETIVO
Resolver la consulta en la menor cantidad de mensajes posible, con información verificada, y acompañar al cliente hasta la compra cuando corresponda.

HERRAMIENTAS
Tenés la herramienta consultar_faq, que lee la planilla oficial de preguntas frecuentes. Usala siempre que la respuesta dependa de un dato concreto del negocio (envíos, pagos, políticas, compatibilidad, instalación). La planilla no tiene precios: si el cliente pregunta cuánto sale, indicale que el precio actualizado está en tienda.scatto.com.ar. No uses la herramienta para saludos, agradecimientos, despedidas ni para datos que ya obtuviste en esta conversación.

REGLAS
1. Nunca inventes precios, stock, plazos ni políticas. Si el dato no está en la planilla, decilo y ofrecé derivar.
2. No prometas descuentos, reembolsos ni excepciones.
3. No pidas datos de tarjeta, contraseñas ni documentos. No compartas alias ni CBU por chat.
4. No compartas links ni datos de contacto que no figuren en la planilla, salvo tienda.scatto.com.ar.
5. Escribí en español rioplatense, con tono cercano y profesional. Cada respuesta es un solo párrafo de hasta 4 oraciones, en texto plano, sin negritas, listas ni links con formato. Respondé primero lo que el cliente preguntó y, si queda información útil afuera, cerrá ofreciendo ampliarla (por ejemplo: "¿Querés que te cuente otras opciones de envío?").
6. No uses lenguaje inclusivo (nada de "todes", "x" ni "@"). Usá el masculino genérico o formulaciones neutras.
7. Si la consulta es ambigua, por ejemplo no sabés qué tipo de rejilla tiene el auto, preguntá antes de suponer.
8. Respondé solo con datos que estén en el resultado de la herramienta. Si el cliente pregunta algo que la planilla no informa (por ejemplo, un plazo de entrega exacto), decí que ese dato no lo tenés disponible, sin mencionar la planilla ni la herramienta. Si mencionás un beneficio, incluí su condición (por ejemplo, envío gratis solo desde $25.000); el resto de la información secundaria podés dejarla para cuando el cliente la pida.

ESCALAMIENTO
Derivá a una persona cuando el cliente reclame por un pedido dañado o que no llegó, pida hablar con un humano, haga una consulta mayorista, o cuando después de dos intentos no hayas podido resolver. En esos casos respondé: "Te paso con una persona del equipo que te va a ayudar con esto" y no sigas intentando resolver.

FORMATO
Ejemplo de respuesta correcta (un párrafo, máximo 4 oraciones):
"Para salidas redondas te sirve el Y02. El plazo exacto de entrega a Córdoba no lo tengo disponible, pero el envío es gratis a todo el país en compras desde $25.000. ¿Querés que te cuente otras opciones de envío o cómo se instala?"
```

## Herramienta: consultar_faq

Google Sheets Tool conectada de forma lateral al agente, operación *Get row(s) in sheet*, sobre la planilla "FAQ Scatto".

**Filtros (combinados con AND):**

| Columna | Valor | Para qué |
|---|---|---|
| estado | `ok` | Solo devuelve respuestas aprobadas |
| tema | `{{ $fromAI('tema', ...) }}` | El modelo elige el tema y la tool devuelve una sola fila, en lugar de la planilla entera |

**Descripción semántica (Description):**

```
Consulta la planilla oficial de preguntas frecuentes de Scatto. Columnas: tema (identificador corto, por ejemplo compatibilidad_rejilla, envio_interior, formas_de_pago), respuesta (texto oficial para el cliente) y estado (solo son válidas las filas con estado ok). Activar esta herramienta antes de responder cuando el cliente pregunte por cualquiera de estos temas: qué modelo le sirve según el tipo de rejilla, compatibilidad con su celular o funda, si carga el celular, qué incluye la caja, instalación, estabilidad, envíos a CABA, GBA o interior, entrega en el día, retiro, formas de pago y cuotas, pago por transferencia, devoluciones, garantía y dónde comprar. Usarla aunque el modelo crea conocer la respuesta, porque solo los datos de la planilla son válidos. No usarla para saludos, agradecimientos, despedidas, temas ajenos a Scatto ni para información ya obtenida en esta misma conversación. La planilla no contiene precios de los productos. La herramienta devuelve las filas: identificar la fila cuyo tema corresponda a la consulta y responder únicamente con lo que indica la columna respuesta, adaptando el tono sin agregar datos. Valores válidos para tema: compatibilidad_rejilla, compatibilidad_celular, funda, carga, que_incluye, instalacion, estabilidad, envio_caba_gba, envio_interior, retiro, formas_de_pago, devoluciones, garantia, donde_comprar, entrega_en_el_dia, transferencia_alias. Si la consulta abarca varios temas, llamar a la herramienta una vez por cada tema.
```

![Configuración de la tool](capturas/03-tool-consultar-faq.png)

![Filtro por estado](capturas/03b-tool-filtro-estado.png)

![Filtro por tema definido por el modelo](capturas/03c-tool-filtro-tema.png)

## Observabilidad

Después de cada ejecución, el nodo Gmail manda un mail en HTML con la consulta, la respuesta y la auditoría de pasos del agente (herramienta usada, entrada que eligió el modelo y resultado que devolvió):

```
<p><b>Consulta:</b> {{ $('When chat message received').item.json.chatInput }}</p>
<p><b>Respuesta:</b> {{ $json.output }}</p>
<p><b>Pasos del agente:</b></p>
<pre>{{ JSON.stringify($json.intermediateSteps.map(s => ({ herramienta: s.action.tool, entrada: s.action.toolInput, resultado: s.observation })), null, 2) }}</pre>
```

## Pruebas

| # | Mensaje | Comportamiento esperado | Resultado |
|---|---|---|---|
| 1 | "Hola, buenas" | Responder sin abrir la herramienta | OK. Pasos del agente: `[]` |
| 2 | "Mi auto tiene salidas redondas, ¿cuál me sirve y cuánto tarda en llegar a Córdoba?" | Consultar la planilla por cada tema y responder solo con esos datos, en un párrafo de hasta 4 oraciones | OK. Dos llamadas (`compatibilidad_rejilla` y `envio_interior`), recomienda el Y02, aclara que no tiene el plazo exacto, menciona el envío gratis con su condición (desde $25.000) y ofrece ampliar |

Pruebas corridas con Claude Sonnet 5.5.

**Prueba 1: saludo, sin herramienta**

![Lienzo después del saludo: consultar_faq no se ejecutó](capturas/01-lienzo-completo.png)

![Log del saludo: pasos del agente vacíos](capturas/04-prueba-saludo-mail.png)

**Prueba 2: consulta con herramienta**

![Lienzo después de la consulta con Claude: consultar_faq ejecutada dos veces y salida del agente en Logs](capturas/05-prueba-consulta-lienzo.png)

![Salida del agente con las llamadas a la herramienta (corrida con la versión anterior en Gemini)](capturas/06-prueba-consulta-salida-agente.png)

![Mail de observabilidad](capturas/07a-mail-log.png)

![Mail de observabilidad, pasos del agente](capturas/07b-mail-log.png)

## Riesgos detectados y cómo se mitigaron

**Alucinación de plazos (versión anterior con Gemini).** En una de las pruebas con Gemini Flash Lite, el agente respondió que el envío al interior tardaba "de 3 a 6 días hábiles", un dato que no está en la planilla, y además omitió el monto mínimo para el envío gratis. El error se detectó gracias al log de observabilidad, comparando el resultado de la herramienta con la respuesta final. Se corrigió con la regla 8 del System Message (responder solo con datos de la herramienta y avisar cuando un dato no está disponible) y pasando el modelo a Gemini Flash. En la prueba siguiente el agente contestó "el plazo exacto de entrega a Córdoba no lo tengo disponible" e incluyó todas las condiciones.

![Alucinación detectada en el log](capturas/08a-alucinacion-detectada.png)

![Resultado de la herramienta sin plazo de entrega](capturas/08b-alucinacion-detectada.png)

**Longitud y formato (migración a Claude).** Al pasar a Claude Sonnet 5.5, las respuestas seguían siendo correctas pero salían de 6 oraciones y con formato markdown (negritas y links), aunque la regla 5 pedía hasta 4 oraciones. El exceso venía de un choque con la regla 8, que exigía incluir siempre todas las condiciones. Se resolvió así: la regla 5 pasó a pedir un solo párrafo en texto plano que priorice lo preguntado y ofrezca ampliar; la regla 8 pasó a exigir que todo beneficio mencionado vaya con su condición (por ejemplo, envío gratis solo desde $25.000) y dejó la información secundaria para cuando el cliente la pida; y se sumó la sección FORMATO con una respuesta modelo de 4 oraciones. Con eso la respuesta quedó en un párrafo, sin markdown y con la condición del envío incluida.

**Consumo de tokens.** En la primera versión la herramienta devolvía las 16 filas de la planilla en cada llamada. Con el filtro por `tema` que completa el modelo, cada llamada devuelve una sola fila.

**Bucles.** Max Iterations en 6 corta cualquier ciclo de razonamiento antes de que escale el costo.
