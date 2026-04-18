---
tags:
  - tipo/moc
  - estado/en-progreso
creado: 2026-04-18
---
> Mapa del cluster sobre diseño de APIs web, protocolo HTTP y estilos arquitectónicos de comunicación.

## Cómo leer este mapa

Si vienes a este tema **de cero**, lee en este orden: `[[HTTP verbs]]` → `[[HTTP status codes]]` → `[[REST]]` → resto. Los primeros dos son vocabulario, el tercero es el estilo que da sentido a los otros.

Si buscas **un concepto concreto**, ve directo por el apartado que corresponda.

## Fundamentos del protocolo

El sustrato sobre el que se construye casi todo:

- [[HTTP verbs]] — la nota paraguas de los métodos. Propiedades (safe, idempotente, cacheable).
- [[HTTP status codes]] — cómo el servidor comunica resultado. Las cinco clases y los matices importantes.
- - [[HTTP headers]] — la metainformación que acompaña a cada mensaje. Tipos, semántica, consideraciones de privacidad.

### Los verbos en detalle

- [[GET]] — leer, sin efectos.
- [[POST]] — crear o ejecutar acción no idempotente.
- [[PUT]] — sustituir recurso completo, idempotente.
- [[PATCH]] — modificar parcialmente.
- [[DELETE]] — eliminar, idempotente.
- [[HEAD]] — metadatos sin cuerpo.
- [[OPTIONS]] — capacidades y preflight CORS.

## Estilos arquitectónicos

- [[REST]] — estilo de Fielding. Las seis restricciones, el Modelo de Richardson, el debate purista vs industria.
- `[[RPC]]` — _pendiente_. Contraste clásico con REST.
- `[[gRPC]]` — _pendiente_. RPC moderno con Protobuf.
- `[[GraphQL]]` — _pendiente_. Query language + runtime, resuelve over/under-fetching.
- `[[SOAP]]` — _pendiente_. RPC basado en XML, precursor histórico.

## Conceptos transversales

Propiedades y garantías que cruzan todos los estilos:

- [[Idempotencia]] — N ejecuciones == 1 ejecución. Base de los reintentos seguros.
- `[[Stateless]]` — _pendiente_. El servidor no guarda sesión entre peticiones.
- [[Cacheabilidad HTTP]] — _pendiente_. Cómo las respuestas declaran reutilización.
- [[HATEOAS]] —  Hipermedia como motor del estado, el nivel 3 del modelo de Richardson.

## Patrones de diseño de API

- [[Response Envelope]] — estructura contenedora uniforme para las respuestas.
- [[Idempotency Keys]] — _pendiente_. Cómo hacer idempotentes operaciones que no lo son por naturaleza.
- `[[Paginación]]` — _pendiente_. Offset, cursor, keyset.
- `[[Versionado de APIs]]` — _pendiente_. Path, header, media-type.
- `[[Rate Limiting]]` — _pendiente_. Token bucket, leaky bucket, sliding window.

## Anti-patrones

- `[[200 OK con errores en el cuerpo]]` — _pendiente_. El clásico que rompe caches, métricas y reintentos.
- `[[REST-RPC híbrido]]` — _pendiente_. Verbos en la URL, nivel 1 disfrazado de nivel 2.

## Seguridad (cruza con otros dominios)

- `[[CORS]]` — _pendiente_. Política de orígenes cruzados, preflight.
- `[[Autenticación vs Autorización]]` — _pendiente_. La distinción que 401 vs 403 codifica.

## Estándares y referencias

- `[[RFC 9110]]` — _pendiente_. HTTP Semantics, la fuente canónica moderna.
- `[[Roy Fielding Dissertation]]` — _pendiente_. El origen de REST.
- `[[Richardson Maturity Model]]` — _pendiente_. Los cuatro niveles de madurez REST.
- `[[JSON API specification]]` — _pendiente_. Un estándar de envelope.
- `[[Problem Details for HTTP APIs (RFC 7807)]]` — _pendiente_. Estándar para estructura de errores.

## MOCs relacionados

- `[[MOC - Resiliencia y Fallos]]` — _pendiente_. Idempotencia y Rate Limiting también viven ahí.
- `[[MOC - Seguridad]]` — _pendiente_. Auth, CORS.
- `[[MOC - Arquitectura de Software (root)]]` — _pendiente_. El mapa general.

## Huecos detectados

Cosas que falta crear, ordenadas por prioridad según utilidad en el grafo:

1. **`Idempotency Keys`** — lo citan `[[POST]]`, `[[Idempotencia]]`, `[[Response Envelope]]`. Tres backlinks, urgente.
2. **`Cacheabilidad HTTP`** — lo citan `[[GET]]`, `[[HEAD]]`, `[[HTTP status codes]]`, `[[REST]]`. Nodo con cuatro entradas.
3. **`HATEOAS`** — central para entender `[[REST]]` nivel 3, citado desde `[[REST]]` y `[[Response Envelope]]`.
4. **`API design`** — nota paraguas, citada desde `[[REST]]` y `[[Response Envelope]]`.
5. **`200 OK con errores en el cuerpo`** — anti-patrón clásico, frecuente en entrevistas/revisiones.
6. **`Autenticación vs Autorización`** — distinción base que 401/403 codifica.

## Preguntas abiertas

- [[Cuándo usar Response Envelope y cuándo no en APIs internas]] 
- `[[¿HATEOAS aporta valor real o es purismo académico?]]` — _pendiente_.