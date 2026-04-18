---
tags:
  - tipo/concepto
  - nivel/basico
  - dominio/protocolos
  - estado/en-progreso
aliases: []
creado: 2026-04-18
---
## Definición

Verbo HTTP para **enviar datos al servidor** con la intención de crear un recurso, lanzar una acción, o procesar una entidad cuya semántica la decide el servidor.

## Por qué existe

Es el verbo "*abierto*": cubre todo lo que no encaja limpiamente en `GET`/`PUT`/`PATCH`/`DELETE`. Crear recursos con URL decidida por el servidor, ejecutar operaciones que no mapean a CRUD, formularios web clásicos, endpoints RPC-style dentro de APIs REST.

## Características clave

- **No seguro:** modifica estado.
- **NO [[Idempotencia|idempotente]] por defecto:** llamarlo N veces puede crear N recursos. Esto es la diferencia fundamental con PUT.
- **No cacheable** en la práctica.
- Cuerpo libre (JSON, form-urlencoded, multipart...).
- El servidor decide la URL del recurso creado y la devuelve en `Location` header + `201 Created`

## Ejemplo mínimo

```http
POST /users HTTP/1.1
Content-Type: application/json

{ "name": "Angel" }

→ 201 Created
Location: /users/42
{ "id": 42, "name": "Angel" }
```

## Cuándo usarlo / cuándo no

**Usa cuando:**

- Creas un recurso y el servidor asigna el ID.
- Lanzas acciones que no son CRUD (`POST /invoices/42/send`).
- Búsquedas complejas con payloads grandes (`POST /search`).
- Cualquier operación que no sea semánticamente PUT/PATCH/DELETE.

**Evita cuando:** la operación sí es idempotente y tiene una URL conocida de antemano — entonces es `PUT`.

## Trade-offs

- Al no ser idempotente, **los reintentos son peligrosos**. Si el cliente manda un POST, la red falla, y reintenta, puedes acabar con dos recursos creados. Solución estándar: [[Idempotency Keys]] (ej. `Idempotency-Key: abc-123` header).
- Es tentador usarlo para todo ("POST siempre funciona"). Resistir esa tentación — pierdes garantías que la infraestructura da gratis con los otros verbos.

## Relacionado

- [[HTTP verbs]]
- [[PUT]] — contraste clave: PUT idempotente + URL conocida vs POST no idempotente + URL asignada por servidor.
- [[Idempotencia]]
- [[Idempotency Keys]]
- Véase también [[REST]], [[HTTP status codes]]

## Fuentes

- RFC 9110 §9.3.3.
- Stripe API docs — referencia canónica sobre _idempotency keys_ en POSTs.****