---
tags:
  - tipo/patron
  - estado/en-progreso
  - domino/api-design
  - dominio/integracion
aliases: []
categoria: integracion
creado: 2026-04-18
---
## Intención

Envolver cada respuesta de una API en una **estructura contenedora uniforme** que separa el payload de negocio de la metainformación (estado, errores, paginación, warnings, versión).

## Problema

Una API que devuelve directamente el payload "desnudo" obliga al cliente a inferir contexto de otras fuentes:

- El estado del resultado está en el **código HTTP**, el payload en el **cuerpo**, los errores en **un cuerpo con forma distinta**, la paginación en **headers**, los warnings en **ningún sitio**. Es información fragmentada en cinco lugares con convenciones distintas.
- Cada endpoint puede devolver forma distinta (`[...]` en listados, `{...}` en detalles, `null` en errores). El cliente escribe una rama para cada forma.
- Evolucionar la API añadiendo metadatos (paginación futura, deprecación, trazas) rompe clientes porque el cuerpo es el objeto directamente.

El cliente termina con código defensivo y acoplado a convenciones invisibles del servidor.

## Solución

Definir una **envoltura común** que toda respuesta respeta, con un campo fijo para el payload y el resto para metadatos. Forma canónica típica:

```json
{
  "data": { ... },           // el payload real; null si hay error
  "meta": {                  // metainformación no-error
    "requestId": "abc-123",
    "timestamp": "2026-04-18T10:00:00Z",
    "pagination": { ... }
  },
  "errors": [                // lista de errores; vacía o ausente si éxito
    {
      "code": "VALIDATION_FAILED",
      "message": "email is invalid",
      "field": "email"
    }
  ]
}
```

El cliente **siempre** recibe la misma estructura y sabe dónde mirar. Añadir un campo nuevo (`warnings`, `links`, `debug`) es una extensión no disruptiva.

## Estructura

Los campos más comunes en implementaciones reales:

- **`data`** — el payload. Objeto, array, o `null` en caso de error.
- **`errors`** — array de objetos error, cada uno con `code` (estable, para lógica), `message` (humano), y opcionalmente `field`, `source`, `traceId`.
- **`meta`** — metainformación: ids de petición, timestamps, versión de la API.
- **`pagination`** — dentro de `meta` o al mismo nivel: `page`, `pageSize`, `totalItems`, `totalPages`, cursores (`nextCursor`).
- **`links`** — en implementaciones que acercan [[HATEOAS]]: `self`, `next`, `prev`, acciones disponibles.
- **`warnings`** — no errores pero advertencias (campos deprecados usados, comportamiento legacy).

Los nombres varían entre convenciones: JSON:API usa `data`/`errors`/`meta`/`links`; algunas APIs usan `result`/`error`/`metadata`; otras usan `payload`/`status`. Elige una y sé consistente.

## Consecuencias

**Beneficios:**

- **Cliente único de parseo.** Un solo deserializador en el cliente cubre toda la API.
- **Evolución segura.** Añadir metadatos no rompe contratos existentes.
- **Contexto siempre presente.** `requestId`, `traceId` vienen por defecto — útil para soporte y debugging.
- **Errores estructurados.** El cliente diferencia "error de validación de email" de "error de validación de nombre" por `code`, no por parsear mensajes humanos.
- **Paginación y links uniformes.** Sin tener que mirar headers en unos endpoints y cuerpo en otros.

**Costes:**

- **Redundancia con HTTP.** El estado ya está en el código de estado. Tener `errors: []` además es duplicar información que `[[HTTP status codes]]` ya comunica. Puristas REST lo ven como romper la _interfaz uniforme_.
- **Payloads más grandes.** Cada respuesta lleva overhead aunque sea pequeño.
- **Fricción con herramientas genéricas.** `curl | jq .name` no funciona; necesitas `jq .data.name`. Cosa menor pero se nota.
- **Tentación de anti-patrón `200 OK + errors: [...]`.** La envoltura facilita devolver siempre 200 con el error dentro. **Esto es un anti-patrón grave** — ver abajo.

## Cuándo aplicarlo

**Aplica cuando:**

- Tienes **muchos clientes heterogéneos** consumiendo la API (web, móvil, terceros) y quieres un contrato uniforme.
- Esperas que la API **evolucione** añadiendo metadatos (tracing, deprecación, feature flags).
- Tu API es **pública o productificada** — la consistencia vale más que la pureza protocolar.
- Usas **GraphQL o gRPC**, donde el envelope es casi obligado (en GraphQL es parte del estándar).

**Evita cuando:**

- API **interna simple** entre servicios controlados por el mismo equipo — el overhead no compensa.
- Priorizas **pureza REST** y aprovechas intermediarios HTTP agresivamente (caches, proxies) que operan sobre códigos y headers.
- Necesitas **payloads mínimos** (IoT, alta frecuencia, ancho de banda crítico).

## Anti-patrones adyacentes

- **[[200 OK con errores en el cuerpo]]** — el caso más dañino. `HTTP 200 {success: false, error: "..."}` rompe caches, métricas, reintentos automáticos. Si usas envelope, mantén los códigos HTTP correctos: `200`/`201` para éxito, `4xx`/`5xx` para fallos, **y además** estructura el cuerpo con el envelope.
- **Envelope inconsistente.** Algunos endpoints envuelven, otros no. Lo peor de ambos mundos: el cliente tiene que parsear con ramificación.
- **Envelope infinitamente anidado.** `data.data.result.payload.items`. Suele ser señal de que cada capa interna añadió su propia envoltura. Una sola capa.
- **Mezclar éxito y error en la misma estructura.** Usar `data: null, errors: [...]` está bien. Usar `data: {...}, errors: [...]` ambos con contenido es ambiguo y los clientes no saben qué priorizar.

## Implementación (notas prácticas)

- **Decide una convención y documéntala.** JSON:API es un estándar si quieres algo prescripto. Si no, documenta tu forma propia.
- **Serializa la envoltura en un único lugar** (middleware, interceptor). Si cada handler construye su propio envelope, acabarán divergiendo.
- **Haz que los errores tengan `code` estable.** Los `message` cambian (i18n, mejoras de UX); los `code` no deben cambiar — los clientes los usan para lógica.
- **Incluye `requestId` siempre.** Cuesta nada y vale oro para soporte: "mándame el requestId" resuelve investigaciones en minutos.
- **En errores de validación, usa array.** Un único campo con múltiples errores se queda corto: el cliente quiere ver todos los campos inválidos a la vez.
- **En GraphQL el envelope es nativo** (`{data, errors, extensions}`). No lo reinventes.

## Ejemplo comparativo

**Sin envelope:**

```
GET /users/42 → 200 OK
{ "id": 42, "name": "Ange" }

GET /users/999 → 404 Not Found
{ "error": "user not found" }

GET /users → 200 OK
[ {...}, {...} ]
```

**Con envelope:**

```
GET /users/42 → 200 OK
{
  "data": { "id": 42, "name": "Ange" },
  "meta": { "requestId": "r-abc123" }
}

GET /users/999 → 404 Not Found
{
  "data": null,
  "errors": [{ "code": "NOT_FOUND", "message": "user not found" }],
  "meta": { "requestId": "r-def456" }
}

GET /users → 200 OK
{
  "data": [ {...}, {...} ],
  "meta": {
    "requestId": "r-ghi789",
    "pagination": { "page": 1, "pageSize": 20, "totalItems": 143 }
  }
}
```

## Relacionado

- [[REST]]
- [[HTTP status codes]]
- [[API design]]
- [[HATEOAS]]
- [[Versionado de APIs]]
- [[Paginación]]
- Contrasta con [[Respuesta desnuda]] (payload directo sin envoltura)
- Véase también [[Problem Details for HTTP APIs (RFC 7807)]], [[JSON API specification]]

## Fuentes

- _JSON:API Specification_ — jsonapi.org (especificación completa de envelope).
- RFC 7807 — _Problem Details for HTTP APIs_ (convención para la parte de errores).
- GraphQL Specification §7 — Response format (envelope canónico `{data, errors, extensions}`).
- Google Cloud API Design Guide — _Errors_ (convención de Google).