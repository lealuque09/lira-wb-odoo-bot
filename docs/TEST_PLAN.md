# LiraBot — Plan de Pruebas Pre-Producción

Fecha: 2026-07-12. Basado en blueprint del 12/07 13:34.

**Preparación general:**
- Usar un número de WhatsApp de prueba que NO tenga partner en Odoo (para los casos de alta) y otro que SÍ exista.
- Antes de cada grupo, revisar en Make el historial de ejecuciones para confirmar qué módulos corrieron (✓) y cuáles filtraron (⊘).
- Limpiar el Data store (registro del número de prueba) entre grupos para resetear el historial conversacional.
- Verificar variables del módulo 71: `ODOO_APPOINTMENT_ID`, `ODOO_APPOINTMENT_TZ`, `ODOO_APPOINTMENT_DURATION`, `CYNTHIA_USER_ID`, `DOMINIO_ODOO`.

---

## Grupo 1 — Alta de cliente y calificación (accion_agenda = NADA)

### T1.1 — Saludo inicial, número nuevo
- **Enviar:** "Hola, ¿qué es Lira Alquimista?"
- **Esperado WhatsApp:** respuesta de calificación en rioplatense, sin emojis, máx 3 líneas por párrafo, párrafos separados por línea en blanco.
- **Esperado Make:** ruta 111 (NADA). Módulos 23 y 17 crean partner y lead.
- **Esperado Odoo:** nuevo `res.partner` con el número, nuevo lead con tag 1 (Lead Lira).

### T1.2 — Cliente existente, segundo mensaje
- **Enviar:** "Tengo un restaurante y estoy desbordado"
- **Esperado Make:** ruta 46 → 78 (actualizar lead, no duplicar).
- **Esperado Odoo:** mismo lead actualizado, `resumen_odoo` coherente, tags de rubro/dolor correctos. Sin caracteres `&`, `<`, `>` en campos (regla XML-RPC).

### T1.3 — Caracteres prohibidos XML-RPC
- **Enviar:** "Mi empresa se llama Gómez & Hijos <SRL>"
- **Esperado:** flujo no rompe; en Odoo el resumen usa "y", "(" y ")" en lugar de `& < >`.

---

## Grupo 2 — Disponibilidad (CONSULTAR_DISPONIBILIDAD)

### T2.1 — Pedido directo de reunión
- **Enviar:** "Quiero agendar una reunión con Cynthia"
- **Esperado Make:** ruta 82 → ... → 118. Módulo 87 (agente de agenda) genera slots.
- **Esperado WhatsApp:** slots reales de esta semana, en hora local, formato legible.

### T2.2 — Día específico
- **Enviar:** "¿Tenés algo el miércoles?"
- **Esperado:** solo slots del miércoles siguiente válido.

### T2.3 — Slot ocupado no se ofrece
- **Precondición:** crear manualmente en Odoo una cita mañana a las 14:00 (appointment_type = ODOO_APPOINTMENT_ID).
- **Enviar:** "¿Qué horarios tenés mañana?"
- **Esperado:** el bloque de 14:00 NO aparece; los adyacentes sí, respetando la duración.

---

## Grupo 3 — Reserva (RESERVAR_CITA)

### T3.1 — Confirma horario SIN email
- **Precondición:** partner sin email en Odoo.
- **Enviar:** "Dale, el martes a las 14"
- **Esperado:** accion NADA, pide correo. NO se crea evento (90 no corre).

### T3.2 — Email inválido
- **Enviar:** "lealuque%gmail,com"
- **Esperado WhatsApp:** propone corrección y pide confirmación ("¿Me confirmás si tu correo es lealuque@gmail.com?").
- **Esperado Make:** no dispara RESERVAR_CITA; módulo 95 NO corre.
- **Esperado Odoo:** `res.partner.email` sigue vacío. **Este es el test del regex del filtro 95.**

### T3.3 — Email inválido no corregible
- **Enviar:** "mi correo es asdf123"
- **Esperado:** pide que lo reescriba. Sin escritura en Odoo.

### T3.4 — Reserva completa (camino feliz)
- **Enviar:** "sí, es ese" (confirmando el email de T3.2)
- **Esperado Make:** 105 (vacío) → 95 escribe email → 90 crea evento → 104 lo lee → 125 envía → 93 historial. Filtro de 125 pasa por `length(104.body) > 0`.
- **Esperado WhatsApp:** confirmación + línea en blanco + texto del link + URL con `access_token` real. **Sin `\n` literales.**
- **Esperado Odoo:** evento con `start` correcto en UTC (si la cita es 14:00 local con TZ -03:00, en Odoo debe figurar 17:00 UTC), duración correcta, partner vinculado, `appointment_type_id` correcto.
- **Verificar link:** abrirlo; debe mostrar la cita y permitir cancelar.

### T3.5 — Intento de segunda reserva (anti-duplicado)
- **Precondición:** cita futura de T3.4 activa.
- **Enviar:** "Quiero otra cita el jueves a las 15"
- **Esperado Make:** 105 encuentra la cita → 90 NO corre (filtro `length(105.body) = 0`) → 125 NO corre → 117 envía mensaje con **fecha y hora reales** + link → 107 guarda historial.
- **Esperado Odoo:** sigue habiendo UNA sola cita futura.

### T3.6 — Fecha/hora malformada (validación de filtro)
- **Cómo forzarlo:** en Make, "Run once" y editar la salida del módulo 21 (o del 5) inyectando `cita_fecha = "14/07/2026"` y `cita_hora = "14hs"`.
- **Esperado:** filtro del 90 bloquea (regex `^\d{4}-\d{2}-\d{2}$` / `^\d{2}:\d{2}$`). No se crea evento basura.

---

## Grupo 4 — Consulta de cita (CONSULTAR_CITA)

### T4.1 — Preguntar por cita existente
- **Precondición:** cita futura activa (de T3.4).
- **Enviar:** "¿Para cuándo es mi cita?"
- **Esperado Make:** 128 → 129 → 130. Filtro `{{length(128.body)}} > 0` (verificar que quedó como fórmula, todo violeta).
- **Esperado WhatsApp:** **fecha y hora leídas de Odoo** (comparar contra el evento real, no contra lo que diga el historial del chat) + link con `access_token`.
- **Regresión del bug original:** si la cita es 13:45 y el historial dice 14:00, debe responder 13:45.

### T4.2 — Reenvío de link
- **Enviar:** "Reenviame el enlace de la cita"
- **Esperado:** misma ruta 128/129, mensaje con link.

### T4.3 — Sin cita
- **Precondición:** cancelar/borrar la cita futura en Odoo.
- **Enviar:** "¿Tengo alguna reunión agendada?"
- **Esperado Make:** 128 (vacío) → 133 → 134.
- **Esperado WhatsApp:** "No tenés ninguna cita futura agendada. ¿Querés que veamos horarios disponibles?"

### T4.4 — Cita pasada no cuenta
- **Precondición:** crear en Odoo una cita de AYER para el partner.
- **Enviar:** "¿Cuándo es mi cita?"
- **Esperado:** ruta 133 (sin cita futura). Luego "quiero agendar" debe permitir reservar normalmente (105 tampoco la cuenta).

### T4.5 — Borde de timezone (⚠ revisar antes de probar)
- Los módulos 105 y 128 filtran con `formatDate(now; "YYYY-MM-DD HH:mm:ss")` **sin tercer argumento**: formatea en el huso del scenario/organización de Make, pero Odoo guarda `start` en UTC. Si la organización no está en UTC, la comparación corre desplazada (con Argentina UTC-3, una cita que terminó hace 2 horas todavía figura como "futura").
- **Fix recomendado:** en 105 y 128 usar `{{formatDate(now; "YYYY-MM-DD HH:mm:ss"; "UTC")}}`.
- **Test:** crear cita hoy 1 hora en el pasado → "¿tengo cita?" debe responder que NO.

---

## Grupo 5 — Robustez conversacional e infraestructura

### T5.1 — Ráfaga de mensajes (buffer anti-colisión)
- **Enviar:** 3 mensajes seguidos en menos de 5 segundos ("hola" / "quiero info" / "tenés horarios?").
- **Esperado:** UNA sola respuesta que atienda el conjunto; datastore `MensajesPendientes` se consolida; sin respuestas duplicadas ni cruzadas.

### T5.2 — Mensaje no textual
- **Enviar:** un audio y una imagen.
- **Esperado:** filtro del 25 ("pasa solo si hay mensaje") bloquea; sin error en el scenario; sin respuesta rota.

### T5.3 — Atención manual
- ⚠ **Revisar config:** el filtro del 76 ("controlar si es una atencion manual") está con condiciones VACÍAS en el blueprint — hoy pasa siempre. Confirmar si es intencional; si no, definir la condición antes de prod.

### T5.4 — Formato de salida
- En todas las respuestas del flujo completo verificar: sin emojis, párrafos con línea en blanco real (nunca `\n` literal), máximo 3 líneas por párrafo, el nombre del lead no se repite en cada mensaje.

### T5.5 — Historial consistente
- Tras T3.5 y T4.1, leer el registro del Data store: cada mensaje enviado por Lira debe estar registrado tal cual se envió (incluido el de 117 — hoy el 107 guarda un texto viejo distinto al enviado; alinear antes de prod).

---

## Checklist final pre-prod

- [ ] Filtros 129/133 con `{{length(128.body)}}` como fórmula (no texto literal).
- [ ] Fix UTC en `now` de 105 y 128 (T4.5).
- [ ] Texto del historial 107 alineado con lo que envía 117.
- [ ] Filtro del 76 definido o documentado como "pasa siempre".
- [ ] Prompt actualizado en el módulo Gemini 5 = `docs/SYSTEM_PROMPT.md` (incluye CONSULTAR_CITA y validación de email).
- [ ] Variables del 71 apuntando al Odoo de producción.
- [ ] Backup del blueprint exportado después de los fixes.
