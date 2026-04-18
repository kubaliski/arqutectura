---
tags:
  - tipo/concepto
  - nivel/basico
  - domino/fundamentos
  - estado/consolidada
aliases: []
creado: 2026-04-18
---
## Definición
Una operación es **idempotente** si al ejecutarla una vez produce el mismo resultado que al ejecutarla N veces. El estado final del sistema no depende de cuántas veces se invoque, solo de que se haya invocado al menos 1 vez.
 
## Por qué existe
En sistemas distribuidos los mensajes se pierden, las redes tienen **timeouts**, los clientes reintentan. Si no puedes garantizar "exactamente una entrega", al menos puedes diseñar tus operaciones para que **reintentar no haga daño**. La idempotencia convierte "al menos una vez" en algo operacionalmente equivalente a "exactamente una vez".

## Características clave
- El resultado observable tras 1 ejecución === resultado tras N ejecuciones.
- No se trata de que la operación no haga nada en las siguientes veces; se trata de que el **estado final ** sea el mismo.
- Es una propiedad del diseñó de la operación, no del transporte ni de la infraestructura. 
- Suele implementarse con: claves de idempotencia(`idempotency keys`), operaciones declarativas("poner el valor de X en vez de "sumar 1"), o de deduplicación por identificador único.

## Ejemplo mínimo
- `PUT /users/42 { name: "Angel" }` es idempotente: llamarlo 5 veces deja el usuario igual 
- `POST /users { name: "Angel" }` NO es idempotente: llamarlo 5 veces crea 5 usuarios.
- Para hacer idempotente la operación `POST` , el cliente manda un header `Idempotency-Key:abc-123`; el servidor guarda esa clave y si llega repetida, devuelve la respuesta anterior sin volver a crear.

## Cuándo usarlo / cuándo no
**Usa cuando:**
- Operaciones expuestas a reintentos (APIs externas, webhooks, colas con `at-least-once-delivery`como SQS)
- Pagos, cobros, side effects irreversibles: OBLIGATORIO
- Pipelines ETL donde los jobs puedan reejecutarse.
**Evita cuando:**
- Operaciones puramente de lectura (son idempotentes por naturaleza).
- Operaciones donde "N veces" es semanticamente significativo (ej. un contador de visitas, aunque en este caso sería: `exactly-once contable`).
## Trade-offs
- Coste: necesitas almacenar las claves de idempotencia y decidir cuánto tiempo. ¿Días? ¿Semanas? Afecta a la memoria/DB.
- Complejidad en el cliente: tiene que generar y persistir la clave antes del envío, por si hay que reintentar.
- Garantía no es gratis: hay ventanas donde dos peticiones concurrentes con la misma clave pueden colisionar si no usas `locking` o `upserts atómicos`.

## Relacionado
- [[Reintentos]]
- [[At-least-once delivery]]
- [[Exactly-once semantics]]
- Contrasta con [[Operación no-idempotente]]
- Véase también [[Saga]], [[Outbox Pattern]], [[HTTP verbs]]

## Fuentes
- _Designing Data-Intensive Applications_, Kleppmann — capítulo 9 sobre consistencia y _exactly-once_.
- RFC 7231 (semántica HTTP) — define qué métodos son idempotentes por contrato.
- Stripe API docs — su doc sobre _idempotency keys_ es el ejemplo canónico en la industria.
