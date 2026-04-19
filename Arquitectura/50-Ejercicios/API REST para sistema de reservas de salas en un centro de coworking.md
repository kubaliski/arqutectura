---
tags:
  - tipo/ejercicio
  - estado/en-progreso
  - dominio/http-rest
creado: 2026-04-19
completado:
tiempo_estimado:
tiempo_real:
dificultad:
  - fácil/media/alta
---
**Objetivo:** Aplicar los mismos principios REST (verbos, códigos de estado, caché, idempotencia, envelope, HATEOAS) en un dominio diferente pero con complejidad equivalente: estados, roles y concurrencia.

**Sin escribir código.** Solo decisiones de diseño justificadas.

---

### Contexto del dominio

- El centro de coworking tiene varias **salas** (cada una con capacidad, equipamiento, precio por hora).
- Los **miembros** (plan básico o premium) pueden **reservar** una sala por un rango horario.
- Una reserva pasa por estados: `solicitada` → `confirmada` (si el pago se procesa) → `en curso` → `finalizada`. También puede ir a `cancelada` (por el miembro) o `rechazada` (por el administrador si hay conflicto).
- Los miembros **premium** tienen prioridad sobre los básicos para reservar la misma sala en el mismo horario (si la reserva está en estado `solicitada`, el premium puede "desplazar" al básico).
- El catálogo de salas es público y se consulta mucho.
- Las reservas son privadas (cada miembro ve solo las suyas, salvo el administrador que las ve todas).

### Requisitos funcionales

1. **Consultar el catálogo de salas** (listado, con filtros por capacidad, equipamiento, precio).
2. **Ver el detalle de una sala** incluyendo su disponibilidad horaria para un día concreto.
3. **Crear una reserva** sobre una sala y un rango horario.
4. **Ver las reservas propias** del miembro autenticado (futuras y pasadas).
5. **Cancelar una reserva propia** (solo si está `solicitada` o `confirmada`; con penalización si es muy próxima).
6. **Confirmar el inicio de una reserva** (acción del administrador o automática por hora de inicio).
7. **Consultar el historial de reservas** de cualquier miembro (solo administrador).

### Requisitos no funcionales / restricciones

- **Caché agresiva** en el catálogo de salas (cambia poco).
- **Caché privada y corta** en las reservas propias (nunca en caches compartidas).
- **Idempotencia** en la creación de reservas (reintentos no deben duplicar).
- **Control de concurrencia** al crear reserva: dos miembros no pueden reservar la misma sala en horario solapado. El que pierde debe recibir un código de conflicto claro.
- **Envelope uniforme** en todas las respuestas (`data`, `meta`, `_links`).
- **HATEOAS parcial** al menos en el detalle de reserva: enlaces a las acciones disponibles según estado (ej: `cancel` si está `solicitada` o `confirmada`, no si está `finalizada`).
- **Autenticación** vía `Authorization: Bearer <token>`. Distingue roles: `member_basic`, `member_premium`, `admin`.

---

## Lo que tienes que entregar

Para **cada uno de los 7 endpoints**, define la siguiente tabla (igual que en el ejercicio anterior):

| Elemento                         | Solución |
| -------------------------------- | -------- |
| Verbo HTTP                       |          |
| URL                              |          |
| Headers de petición relevantes   |          |
| Cuerpo de petición (si aplica)   |          |
| Códigos de respuesta esperados   |          |
| Headers de respuesta relevantes  |          |
| Cuerpo de respuesta (estructura) |          |
| Query params (si aplica)         |          |

Además, explica brevemente las decisiones clave por endpoint.

---

## Preguntas de reflexión (responde brevemente)

- **A.** ¿Por qué la creación de reserva necesita ser idempotente aunque ya tengamos control de concurrencia? ¿Qué problemas resuelve cada uno?
- **B.** Para cancelar una reserva, ¿usarías `DELETE /reservas/{id}` o `PATCH /reservas/{id} {"status":"cancelled"}`? Justifica en términos de semántica, auditoría y posibles requisitos legales (reembolsos).
- **C.** Un miembro básico intenta reservar una sala en un horario donde ya hay una reserva solicitada de otro básico. ¿Qué código de estado devuelves? ¿Y si el que ya tiene la reserva es premium? Razona.
- **D.** ¿Cachearías la disponibilidad horaria de una sala (ej: para hoy)? ¿Qué `Cache-Control` usarías y por qué?
- **E.** ¿Dónde pondrías el enlace HATEOAS `cancel` en la respuesta de una reserva y cómo indicarías al cliente qué método HTTP usar? Da un ejemplo concreto del objeto `_links`.

---


