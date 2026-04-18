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

Verbo HTTP para **eliminar** el recurso identificado por una URL.

## Por qué existe

Completa el cuadrante CRUD a nivel protocolo y le da semántica clara a la operación de borrado para que intermediarios puedan tratarla adecuadamente (p. ej. invalidar cachés).

## Características clave

- **No seguro** (modifica estado).
- **[[Idempotencia|Idempotente]]:** borrar algo ya borrado no cambia el estado — sigue sin existir.
- **No cacheable.**
- Respuestas típicas: `200 OK` (con cuerpo que describe el borrado), `204 No Content` (sin cuerpo), `404 Not Found` si el recurso no existía.
- El cuerpo de la petición no tiene semántica definida — no mandes payload salvo que sea imprescindible.

## Ejemplo mínimo

```http
DELETE /users/42 HTTP/1.1

→ 204 No Content
```

## Sobre la idempotencia del DELETE

Este punto confunde a mucha gente:

> "Si llamo DELETE una vez devuelve 200, la segunda vez devuelve 404. Los códigos son distintos, ¿no es idempotente?"

**Sí es idempotente.** La idempotencia habla del **estado del servidor**, no del código de respuesta. Tras la primera llamada el recurso ya no existe, y ninguna llamada posterior cambia eso. Que la respuesta HTTP sea distinta no rompe el contrato.

Diseño defensivo: algunos equipos devuelven `204` también en la segunda llamada para simplificar los clientes, aunque el recurso ya no exista. Es un compromiso pragmático.

## Cuándo usarlo / cuándo no

**Usa cuando:** eliminas recursos.

**Evita cuando:** el "borrado" es realmente un cambio de estado lógico (ej. archivar, desactivar, soft-delete). Eso semánticamente es un `PATCH` con `{"status": "archived"}`, no un DELETE. Borrar y archivar son cosas distintas.

## Trade-offs

- **Soft delete vs hard delete** es una decisión de diseño. Muchas APIs que exponen DELETE internamente hacen soft delete — es válido, pero documéntalo o usa explícitamente `PATCH /x {status:deleted}`.
- El DELETE en cascada es peligroso si no es explícito. `DELETE /users/42` que borra también sus 10.000 pedidos puede ser una bomba silenciosa.

## Relacionado

- [[HTTP verbs]]
- [[Idempotencia]]
- [[Soft delete vs hard delete]]
- Véase también [[HTTP status codes]], [[REST]]

## Fuentes

- RFC 9110 §9.3.5.
