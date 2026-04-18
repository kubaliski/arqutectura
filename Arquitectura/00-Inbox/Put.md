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

Verbo HTTP para **sustituir completamente** la representación de un recurso en una URL conocida.

## Por qué existe

Cubre el caso "el cliente sabe dónde debe ir el recurso y qué estado final debe tener". Garantiza **idempotencia** para que clientes y proxies puedan reintentar sin miedo.

## Características clave

- **No seguro** (modifica estado).
- **[[Idempotencia|Idempotente]]:** hacer `PUT /users/42 {name: "Angel"}` 5 veces deja el recurso igual que hacerlo una.
- **No cacheable.**
- Semántica de **reemplazo total**: lo que mandes es lo que queda. Si omites un campo, se borra. Para actualizaciones parciales usa [[PATCH]].
- Si el recurso no existe, `PUT` **crea** en esa URL (upsert).

## Ejemplo mínimo

```http
PUT /users/42 HTTP/1.1
Content-Type: application/json

{ "name": "Angel", "email": "ange@example.com" }

→ 200 OK  (o 201 Created si no existía)
```

## PUT vs POST

La pregunta clásica. Regla simple:

- **PUT** si el cliente decide la URL del recurso y la operación es idempotente.
- **POST** si el servidor decide la URL o la operación no es idempotente.

Ejemplos:

- `PUT /users/42` ✅ — sé la URL, reemplazo el estado.
- `POST /users` ✅ — el servidor asigna `/users/43`.
- `PUT /users` ❌ — ambigua, no se usa.
- `POST /users/42` — válido si "POST" significa "ejecutar una acción sobre 42", ej. `POST /users/42/send-email`.

## Cuándo usarlo / cuándo no

**Usa cuando:** tienes la URL completa del recurso y quieres dejarlo en un estado conocido.

**Evita cuando:** solo quieres modificar un campo → usa `PATCH`. Si no conoces la URL → usa `POST`.

## Trade-offs

- **Reemplazo total** es un arma de doble filo. Si el cliente manda un payload incompleto por error, borra campos. Hay que diseñar las APIs con cuidado o documentar bien.
- La idempotencia hace los reintentos seguros — gran ventaja operacional frente a POST.

## Relacionado

- [[HTTP verbs]]
- [[POST]] — contraste.
- [[PATCH]] — modificación parcial.
- [[Idempotencia]]
- Véase también [[REST]]

## Fuentes

- RFC 9110 §9.3.4.
