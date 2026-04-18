---
tags:
  - tipo/patron
  - domino/api-design
  - dominio/integracion
aliases: []
categoria: integracion
creado: 2026-04-18
---
## Intención

Hacer **idempotentes operaciones que no lo son por naturaleza** (típicamente [[POST]]) mediante un identificador único que el cliente adjunta a cada petición, permitiendo al servidor detectar y deduplicar reintentos.

## Problema

Algunas operaciones son inherentemente no idempotentes: crear un pago, enviar un email, insertar un pedido. Si la red falla entre cliente y servidor, el cliente no sabe si la petición llegó:

- **Si no llegó** → reintentar es correcto.
- **Si llegó pero la respuesta se perdió** → reintentar **duplica la operación**.

Sin un mecanismo de deduplicación, el cliente tiene que elegir entre dos males: reintentar y arriesgarse a duplicar, o no reintentar y arriesgarse a perder operaciones. En dominios como pagos, ninguna de las dos es aceptable.

## Solución

El cliente genera un **identificador único** antes de la primera petición y lo envía en cada reintento con el mismo valor. El servidor:

1. Recibe la petición con `Idempotency-Key: abc-123`.
2. Comprueba si ya procesó esa clave.
3. Si **no** → ejecuta la operación, guarda `(clave, respuesta)` en un store, responde.
4. Si **sí** → devuelve la respuesta almacenada sin reejecutar.

El cliente puede reintentar sin miedo: ejecuciones N devuelven la respuesta de la ejecución 1.
La operación, desde fuera, se comporta como [[Idempotencia|idempotente]].

## Estructura

Flujo típico:

```
Cliente                          Servidor                    Store claves
  │                                  │                             │
  │  POST /payments                  │                             │
  │  Idempotency-Key: pay-abc-123    │                             │
  │  { amount: 100 }                 │                             │
  │ ───────────────────────────────► │                             │
  │                                  │  ¿existe pay-abc-123?       │
  │                                  │ ──────────────────────────► │
  │                                  │                             │
  │                                  │ ◄──────── NO ───────────────│
  │                                  │                             │
  │                                  │  procesa pago               │
  │                                  │  guarda (clave, respuesta)  │
  │                                  │ ──────────────────────────► │
  │                                  │                             │
  │  201 Created                     │                             │
  │  { paymentId: "pay-42" }         │                             │
  │ ◄─────────────────────────────── │                             │
  │                                  │                             │
  │  [RED FALLA, cliente reintenta]  │                             │
  │                                  │                             │
  │  POST /payments                  │                             │
  │  Idempotency-Key: pay-abc-123    │                             │
  │ ───────────────────────────────► │                             │
  │                                  │  ¿existe pay-abc-123?       │
  │                                  │ ──────────────────────────► │
  │                                  │ ◄─── SÍ: respuesta stored ──│
  │                                  │                             │
  │  201 Created (la misma)          │                             │
  │ ◄─────────────────────────────── │                             │
```

**Componentes:**

- **Header/campo de clave.** Convención de industria: `Idempotency-Key` como HTTP header. Stripe, PayPal, IETF (draft) lo usan así.
- **Store de claves.** DB, Redis, DynamoDB — donde persistes `(clave → respuesta, fecha)`.
- **TTL.** Las claves no se guardan para siempre. 24h a 7 días es típico; Stripe usa 24h.
- **Scope.** Normalmente la clave es única por endpoint o por cliente, no global.

## Consecuencias

**Beneficios:**

- Operaciones **seguras de reintentar**, esencial para clientes móviles, colas con _at-least-once_, integraciones B2B.
- Convierte la garantía de transporte "al menos una vez" en comportamiento observable "exactamente una vez".
- **Contrato explícito** entre cliente y servidor — ambos saben qué esperar.
- Permite **gateways y load balancers** reenviar sin miedo.

**Costes:**

- **Infraestructura adicional.** Store de claves con su TTL, su tamaño, su disponibilidad.
- **Complejidad en el cliente.** Tiene que **persistir la clave antes de enviarla** (si se regenera en el reintento, pierdes toda la garantía).
- **Race conditions.** Dos peticiones concurrentes con la misma clave llegan a la vez → necesitas locking o upsert atómico.
- **Decisión de TTL**. Demasiado corto y pierdes la protección; demasiado largo y el store crece sin freno.
- **Límite del tamaño de respuesta almacenada.** No puedes guardar respuestas gigantes asociadas a cada clave.

## Cuándo aplicarlo

**Aplica cuando:**

- La operación es **no idempotente por naturaleza** (`[[POST]]`, acciones como _enviar_, _cobrar_, _reservar_).
- Es **crítico que no se duplique** (pagos, emails, pedidos).
- El cliente opera en entorno **propenso a fallos de red** (móvil, IoT, integraciones sobre Internet).
- Consumes una **cola con _at-least-once delivery_** (SQS, Kafka con reintentos) que garantiza entrega pero no unicidad.

**Evita cuando:**

- La operación **ya es idempotente** ([[PUT]], [[DELETE]]) — el verbo ya te da la garantía.
- La operación es **de lectura** ([[GET]]) — no hay nada que deduplicar.
- El coste de duplicación es **despreciable** (logs, métricas, eventos analíticos tolerantes).

## Anti-patrones adyacentes

- [[Clave generada por el servidor]] — Si el servidor genera la clave, no protege contra el reintento del cliente: cada petición recibe clave nueva y todas se procesan. La clave **tiene que venir del cliente**.
- **Hash del payload como clave.** Tentador: "uso SHA256 del cuerpo, así no necesito que el cliente haga nada". Problema: peticiones legítimamente idénticas cercanas en el tiempo (dos pagos al mismo proveedor por el mismo importe) se tratan como duplicados y se pierden.
- **Clave sin TTL.** El store crece hasta morir. Siempre con TTL.
- **No persistir la clave en el cliente antes de enviar.** Si el cliente genera la clave, envía, se cae, al reiniciar genera otra nueva y reintenta → duplica. La clave debe grabarse **antes** del primer envío.

## Implementación (notas prácticas)

### Generación de claves

- **UUID v4** es suficiente: 122 bits de aleatoriedad, colisión astronómicamente improbable.
- Stripe acepta "cualquier string hasta 255 chars". En la práctica, UUIDs.
- **Prefíjalas con contexto** si ayuda al debugging: `pay-<uuid>`, `email-<uuid>`.

### Persistencia en el cliente

Patrón correcto (pseudocódigo):

```
key = uuid()
storage.save("pending-payment", key)    # ANTES del envío
response = http.post("/payments", headers={"Idempotency-Key": key}, body=...)
storage.delete("pending-payment")       # DESPUÉS del éxito confirmado
```

Si el cliente cae entre `save` y `post` → al reiniciar, lee la clave persistida, reintenta con la misma. Si cae después del `post` pero antes del `delete` → lo mismo, reintenta con la misma. Solo se pierde la garantía si el cliente pierde todo su estado (reinstalación, pérdida del dispositivo).

### Almacenamiento en el servidor

- **DynamoDB** es el favorito por el TTL nativo y los condition expressions: `PutItem` con `attribute_not_exists(key)` te da atomicidad gratis.
- **Redis** con `SET key value NX EX ttl` — atómico, simple, TTL automático.
- **DB relacional** con UNIQUE constraint + INSERT con manejo de duplicate-key exception.

Lo crítico: **insert atómico con detección de duplicado**. Evita la carrera `SELECT → si no existe → INSERT`.

### Qué guardar junto a la clave

- La **respuesta completa** (status, headers, cuerpo). Así el reintento devuelve byte-por-byte lo mismo.
- Un **hash del request body**, para detectar abuso: si alguien reusa la misma clave con payload distinto, rechazas con `422 Unprocessable Entity` en vez de devolver respuesta cacheada de otra operación.
- Timestamp de creación, para el TTL.

### Qué hacer con peticiones concurrentes

Si llegan dos peticiones con la misma clave **a la vez**:

- **Opción A — locking:** la primera adquiere un lock, la segunda espera y al liberar ve la respuesta cacheada.
- **Opción B — rechazar la segunda:** devolver `409 Conflict` o `425 Too Early`, el cliente reintenta y ya ve la respuesta procesada.

Stripe usa B para simplicidad. Es aceptable porque la segunda petición concurrente es casi siempre un bug del cliente, no un caso legítimo.

## Ejemplo comparativo

**Sin idempotency key (peligroso):**

```http
POST /payments HTTP/1.1
{ "amount": 100, "to": "vendor" }

→ [red falla, cliente reintenta]

POST /payments HTTP/1.1
{ "amount": 100, "to": "vendor" }

→ DOS PAGOS EJECUTADOS
```

**Con idempotency key:**

```http
POST /payments HTTP/1.1
Idempotency-Key: 7f3e9a2b-4c5d-6e7f-8a9b-0c1d2e3f4a5b
{ "amount": 100, "to": "vendor" }

→ 201 Created { "paymentId": "pay-42" }
[red falla, cliente reintenta]

POST /payments HTTP/1.1
Idempotency-Key: 7f3e9a2b-4c5d-6e7f-8a9b-0c1d2e3f4a5b
{ "amount": 100, "to": "vendor" }

→ 201 Created { "paymentId": "pay-42" }  (la misma respuesta)

UN SOLO PAGO EJECUTADO
```

## Relacionado

- [[Idempotencia]]
- [[POST]]
- [[REST]]
- [[HTTP status codes]]
- [[Response Envelope]]
- Contrasta con `[[Exactly-once delivery]]` — _pendiente_. La idempotencia a nivel aplicación es la forma pragmática de conseguir lo que _exactly-once_ promete a nivel transporte.
- Véase también `[[At-least-once delivery]]` — _pendiente_, `[[Outbox Pattern]]` — _pendiente_, `[[Reintentos]]` — _pendiente_.

## Fuentes

- Stripe API documentation — _Idempotent Requests_ (referencia canónica de industria).
- PayPal Developer — _Idempotency_.
- IETF draft — _The Idempotency-Key HTTP Header Field_ (draft-ietf-httpapi-idempotency-key-header).
- Brandur Leach, _Designing robust and predictable APIs with idempotency_ (stripe.com/blog).