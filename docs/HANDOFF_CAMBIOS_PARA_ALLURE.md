# Handoff — Cambios aplicados en LiraBot (para auditar Allure Bot)

Contexto: LiraBot es un chatbot de WhatsApp sobre Make.com + Odoo CRM v18 + Gemini, con Make Datastore como memoria y buffer anti-colisión. Allure Bot comparte la misma arquitectura (más simple), incluido el patrón de buffer. Este documento lista cada bug encontrado y corregido en LiraBot entre el 12 y 13 de julio de 2026, con instrucciones para verificar si Allure tiene el mismo problema. Auditar TODOS los puntos; en cada uno se indica cómo reconocer el síntoma.

---

## 1. Buffer / debounce incompleto (CRÍTICO — el usuario ya sospecha que Allure lo tiene mal)

**Arquitectura esperada del patrón:** webhook → GetRecord buffer → AddRecord (append del mensaje + timestamp propio) → Sleep 10s → GetRecord buffer → [filtro debounce] → limpieza → resto del flujo.

En LiraBot el buffer acumulaba y dormía pero le faltaban TRES piezas. Verificar cada una en Allure:

**1a. Falta el filtro de descarte ("soy el último mensaje").**
- Síntoma: N mensajes rápidos → N respuestas del bot.
- Fix: tras el segundo GetRecord, filtro `{{GET2.UltimoTimestamp}}` Text: Equal to `{{timestamp_propio_de_esta_ejecución}}`. Solo la ejecución del último mensaje continúa.

**1b. El flujo procesa el mensaje individual, no el buffer consolidado.**
- Síntoma: aunque el debounce funcione, el bot responde solo al último mensaje e ignora los anteriores.
- Fix: reemplazar TODAS las referencias a `1.messages[].text.body` aguas abajo (prompt del LLM, historial, sanitizados) por `{{GET2.MensajesPendientes}}`. Ojo con variables sanitizadas calculadas ANTES del buffer (en LiraBot: `MENSAJE_CLIENTE_SANITIZADO` en el Set Variables inicial): no pueden ver el buffer; recalcular inline después del segundo GetRecord.

**1c. Nadie limpia el buffer.**
- Síntoma: los mensajes se acumulan para siempre y se reprocesan en cada turno.
- Fix: módulo Data store Add/replace (key del buffer, `MensajesPendientes` vacío) inmediatamente después del filtro debounce.
- **TRAMPA CRÍTICA (nos pasó):** el módulo de limpieza DEBE tener el filtro debounce en SU conexión de entrada. Si queda sin filtro y el filtro está más adelante, las ejecuciones viejas pisan el buffer (lo vacían y escriben su timestamp) antes de morir → la ejecución legítima también muere y se pierden mensajes. Nadie responde.

**1d. Timestamp con precisión de segundos.**
- Síntoma: 2 mensajes en el mismo segundo pasan ambos el debounce.
- Fix: usar `{{formatDate(now; "x")}}` (epoch en milisegundos, x minúscula).

---

## 2. Fórmulas de Make escritas como texto plano (error recurrente, buscarlo en TODOS los filtros y campos)

Dos variantes que encontramos:

**2a. Función fuera de las llaves en filtros:** `length({{X.body}})` en lugar de `{{length(X.body)}}`. Make lo evalúa como texto literal → la condición numérica nunca pasa → la rama muere silenciosamente.
**2b. Prefijos de texto pegados en campos mapeados:** pegar `stage_id: {{if(...)}}` (con el nombre del campo adentro del valor) → Odoo recibe texto inválido.

**Cómo auditar:** exportar el blueprint de Allure y buscar en el JSON patrones `"a": "length(` o funciones que empiecen fuera de `{{`. En el editor visual: la expresión completa debe verse como fórmula (pills/chips), sin texto plano alrededor.

---

## 3. `\n` literales en mensajes de WhatsApp

- Síntoma: el cliente recibe `\n\n` como texto visible.
- Causa: Make NO interpreta `\n` tipeado en campos de texto; solo el LLM devuelve `\n` reales dentro de su JSON (que el Parse JSON convierte).
- Fix: en los módulos WhatsApp "Send a Message", usar Enter reales o `{{newline}}`. Nunca tipear `\n`.

---

## 4. Comparaciones de fechas contra Odoo sin UTC (aparecía en 3 módulos de LiraBot)

- Odoo guarda TODAS las fechas (`calendar.event.start`, etc.) en UTC sin sufijo.
- `{{formatDate(now; "YYYY-MM-DD HH:mm:ss")}}` formatea en el huso de la organización de Make → domains tipo `["start", ">=", now]` quedan corridos por el offset (con UTC-3/-4, citas pasadas siguen apareciendo como futuras).
- Fix: SIEMPRE `{{formatDate(now; "YYYY-MM-DD HH:mm:ss"; "UTC")}}` en cualquier valor comparado contra campos datetime de Odoo. Auditar TODOS los search_read con fechas.
- Inverso al mostrar: `formatDate(parseDate(odoo_start; "YYYY-MM-DD HH:mm:ss"; "UTC"); formato; TZ_local)` para presentar horarios al cliente.

## 5. Filtro que valida contra el módulo equivocado

- En LiraBot, el filtro del envío de confirmación validaba `length(105.body) > 0` (la búsqueda de duplicados, vacía en reservas nuevas) en vez de `length(104.body) > 0` (el evento recién creado) → el bot agendaba pero nunca confirmaba.
- Auditar en Allure: cada filtro que referencia `length(X.body)`, confirmar que X es el módulo semánticamente correcto (¿qué significa que esté vacío/lleno?).

## 6. Acción de consulta de cita inexistente → el LLM alucina desde el historial

- Síntoma: cliente pregunta "¿cuándo es mi cita?" y el bot responde una hora incorrecta sacada del historial de chat (en LiraBot dijo 14:00 cuando la cita real era 13:45).
- Fix: nueva `accion_agenda = "CONSULTAR_CITA"` en el system prompt (con regla: NUNCA responder fecha/hora de cita existente desde historial; dejar `mensaje_whatsapp` vacío) + ruta en Make que hace search_read del `calendar.event` real y arma la respuesta con datos de Odoo.
- Complemento: el mensaje de "ya tenés una cita" (rama de duplicados) debe incluir fecha/hora reales + link de gestión leídos de Odoo, no un texto estático.

## 7. Validación de datos de entrada

- Email: doble capa. (a) Reglas en el system prompt: formato válido, corregir typos obvios solo con confirmación del cliente, nunca disparar la reserva con email inválido o sin confirmar. (b) Guarda dura en Make: en el filtro del write a `res.partner`, condición Text: Matches pattern `^[A-Za-z0-9._+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`.
- Fecha/hora generadas por el LLM: en el filtro del create del evento, `^\d{4}-\d{2}-\d{2}$` y `^\d{2}:\d{2}$` (evita que un formato raro rompa el parseDate).
- Teléfono: NUNCA pedirlo ni validarlo — viene verificado del webhook de WhatsApp.

## 8. Deduplicación de leads en CRM

- Síntoma: leads duplicados para el mismo partner.
- Causas encontradas: (a) la carrera del buffer (punto 1) ejecutaba el search de leads en paralelo; (b) el search no filtraba por etapa.
- Regla de negocio implementada: buscar lead del partner con `["stage_id", "!=", ETAPA_GANADA]`, `limit 1`, `order id desc`. Si existe → update; si no (ninguno, o todos ganados) → create.
- Bugs de mapeo asociados (auditar campos del create/update lead de Allure):
  - Etapa mapeada al campo equivocado: `state_id` (provincia) en lugar de `stage_id`.
  - Acceso a many2one de Odoo: search_read devuelve `[id, nombre]`; en Make se accede `stage_id[1]`, NO `stage_id.id` (resuelve vacío en silencio y rompe lógicas tipo `max()` de no-retroceso de etapa).
- Ojo además: si el appointment type de Odoo tiene "Crear oportunidad" tildado, las reservas por la web crean leads propios, fuera del bot.

## 9. Agente de agenda: grilla de slots

- Síntoma: el bot ofrece horarios inventados (13:45, 15:45) que no coinciden con la página pública de Odoo.
- Causa: el prompt generaba slots cada `appointment_duration` (15 min) y no conocía el "Crear espacio cada X horas" del appointment type.
- Fix: leer `slot_creation_interval` de `appointment.type` (agregarlo a los fields del search_read) y regla en el prompt: grilla fija cada X horas desde el inicio de la ventana; slot válido solo si inicio+duración cabe en la ventana; prohibido ofrecer horarios fuera de la grilla; si hay menos de 3 slots, mostrar solo los reales.

## 10. Historial (memoria del datastore) — formato canónico

- Un solo formato en TODOS los datastores que graban historial (LiraBot tenía 6 con formatos mezclados):
  `[{{formatDate(now; "YYYY-MM-DD HH:mm")}}] Cliente: ... \n [misma fecha] Lira: ...` — una línea por turno, sin líneas en blanco extra ni `{{newline}}` final.
- El mensaje del cliente se registra desde el buffer, aplanado y sanitizado:
  `{{replace(replace(replace(replace(trim(GET2.MensajesPendientes); newline; " | "); "&"; "y"); "<"; "("); ">"; ")")}}`
- Registrar lo que REALMENTE se envió (si la rama agrega link o texto fijo, que el historial lo refleje, ej. "(se envió el link de gestión de la cita)") — es la única memoria que el LLM tiene de sus propios envíos.
- Sanitización XML-RPC (`& < >` → "y", "(", ")"): obligatoria en los campos que viajan a Odoo (resumen del lead, etc.); en historial es consistencia opcional.

## 11. Takeover manual

- LiraBot terminó SIN control de atención manual (filtro eliminado; antes existía con condiciones vacías = pasaba siempre, que es peor porque aparenta proteger). Si Allure tiene un filtro con `"conditions": []`, es un no-op engañoso: implementarlo de verdad (ej. tag en el partner que el bot chequea tras leer `res.partner`) o eliminarlo.

---

## Cómo auditar Allure (orden sugerido)

1. Exportar el blueprint y revisar en frío: buffer (punto 1 completo, en especial 1c), fórmulas-como-texto (2), fechas sin UTC (4), filtros contra módulo equivocado (5), campos de lead (8).
2. Revisar los módulos WhatsApp por `\n` literales (3).
3. Revisar el system prompt: ¿existe acción de consulta de cita (6)? ¿validación de email (7)? ¿regla de grilla de slots si Allure agenda (9)?
4. Unificar formato de historial (10) y decidir takeover manual (11).
5. Correr el equivalente del test T5.1: 3 mensajes en <10 segundos → deben morir N-1 ejecuciones en el filtro debounce y salir UNA respuesta consolidada.

Nota final: no todo aplica 1:1 — Allure es más simple. Para cada punto, el agente debe confirmar primero si el patrón existe en el flujo de Allure antes de tocar nada, y documentar los cambios en el equivalente de su SYSTEM_PROMPT/repo según las reglas de ese proyecto.
