---
tags:
  - tipo/concepto
  - nivel/basico
  - dominio/protocolos
  - estado/consolidada
aliases: []
creado: 2026-04-18
---
## Definición

Los **verbos HTTP** (o _métodos_) son la parte de una petición HTTP que declara **qué acción** quiere ejecutar el cliente sobre un recurso identificado por una URL. Son el vocabulario semántico de HTTP.

## Por qué existen

HTTP separa deliberadamente **identidad del recurso** (la URL) de **intención de la operación** (el verbo). Esto permite que la misma URL admita múltiples acciones con semántica distinta (`GET /users/42` vs `DELETE /users/42`) y da a intermediarios (caches, proxies, gateways) información suficiente para tratar cada petición de forma adecuada sin conocer el negocio.

## Los verbos principales

- [[GET]] — leer un recurso.
- [[POST]] — crear un recurso o lanzar una acción no idempotente.
- [[PUT]] — sustituir un recurso completo en una URL conocida.
- [[PATCH]] — modificar parcialmente un recurso.
- [[DELETE]] — eliminar un recurso.
- [[HEAD]] — como GET pero sin cuerpo de respuesta (metadatos).
- [[OPTIONS]] — consultar qué métodos acepta un recurso (uso típico: CORS).

Existen otros (`TRACE`, `CONNECT`) con uso mucho más limitado.

## Propiedades semánticas

Cada verbo tiene un contrato definido por RFC 9110 en tres dimensiones:

- **Seguro (_safe_):** no modifica estado del servidor. `GET`, `HEAD`, `OPTIONS`.
- **[[Idempotencia|Idempotente]]:** N ejecuciones == 1 ejecución, en términos de estado. `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS`. `POST` y `PATCH` **no** lo son por defecto.
- **Cacheable:** el resultado puede ser almacenado por intermediarios. `GET` y `HEAD` principalmente.

|Verbo|Safe|Idempotente|Cacheable|
|---|---|---|---|
|GET|✅|✅|✅|
|HEAD|✅|✅|✅|
|OPTIONS|✅|✅|❌|
|PUT|❌|✅|❌|
|DELETE|❌|✅|❌|
|POST|❌|❌|⚠️ raro|
|PATCH|❌|❌ (¹)|❌|
(¹) Un `PATCH` **puede** diseñarse idempotente (ej. usando JSON Merge Patch declarativo), pero el contrato del verbo no lo garantiza.

## Por qué importan las propiedades

Las garantías no son etiquetas decorativas: son **contratos operacionales**.

- Un proxy puede **reintentar automáticamente** peticiones idempotentes tras un timeout. Con `POST` no puede: reintentarlo podría crear dos recursos.
- Un CDN puede **cachear** la respuesta de un `GET`, pero cachear un `POST` sería desastroso.
- Un navegador puede **pre-fetchar** un `GET` porque es seguro; no haría eso con `DELETE`.

Romper estos contratos (ej. hacer que un `GET` modifique estado) rompe todos estos sistemas silenciosamente.

## Errores típicos

- Usar `POST` para todo ("POST sirve, no me compliques"). Pierdes cacheabilidad, idempotencia, legibilidad.
- Exponer un `GET /users/delete/42` — es seguro según la URL pero **no** según el verbo. Cualquier _crawler_ o _prefetcher_ te puede vaciar la base de datos.
- Asumir que `PATCH` es idempotente. Depende de cómo lo implementes.

## Relacionado

- [[REST]]
- [[Idempotencia]]
- [[HTTP status codes]]
- [[Cacheabilidad HTTP]]
- Contrasta con [[RPC]], [[GraphQL]]
- Véase también [[RFC 9110]]

## Fuentes

- RFC 9110 — HTTP Semantics (el documento canónico).
- MDN Web Docs — _HTTP request methods_.