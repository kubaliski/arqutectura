---
tags:
  - tipo/pregunta
  - estado/abierta
creado: 2026-04-18
---
## Contexto

El patrón [[Response Envelope]] aporta un contrato uniforme de respuesta muy valioso en **APIs públicas** o consumidas por **muchos clientes heterogéneos**. Pero en **APIs internas** — las que comunican servicios dentro de la misma organización, mismo equipo, mismo despliegue — la decisión no es obvia: el overhead podría no justificarse cuando cliente y servidor evolucionan juntos.

La pregunta real es: ¿dónde está el punto de equilibrio entre uniformidad y simplicidad? ¿Qué señales de un proyecto indican que merece la pena aplicar envelope en APIs internas, y cuáles indican lo contrario?

Esta pregunta tiene relevancia directa en el pipeline de migración GitHub→Bitbucket en NTT DATA y en la decisión de diseño del backend de [[WedPlan]].

## Hipótesis actuales

### H1 — Depende del número de consumidores

Un servicio interno con **un solo cliente** (el frontend del mismo producto, una única Lambda consumiendo otra) tiene poco que ganar con envelope: si algo cambia se cambian cliente y servidor a la vez. Envelope aquí es ceremonia.

A partir de **3-4 consumidores distintos**, empieza a pagar: cada cliente tiene su parser, sus errores estandarizados, su request-id. El coste de no tenerlo crece con cada consumidor nuevo.

**Umbral hipotético:** envelope empieza a valer la pena a partir de 2-3 consumidores distintos o cuando se anticipa que aparecerán.

### H2 — Depende del acoplamiento temporal de despliegue

Si el servicio y sus clientes se despliegan **atómicamente** (mismo pipeline, misma release), no hay evolución independiente → el contrato puede cambiar sin ceremonia → envelope es innecesario.

Si se despliegan **independientemente** (el servicio puede publicar v2 mientras hay clientes v1 vivos), cualquier cambio rompe → envelope protege al poder añadir metadatos sin romper.

**Criterio operativo:** ¿puede el servidor desplegarse sin redeployar sus clientes? Si sí → envelope. Si no → probablemente no.

### H3 — Depende de la criticidad de observabilidad

Envelope trae `requestId` y estructuras uniformes de error **gratis**, y eso se traduce en soporte, debugging y trazas. En sistemas internos con observabilidad madura (tracing distribuido, correlation IDs ya presentes en headers) ese valor ya está cubierto por otros medios.

**Corolario:** si ya tienes W3C Trace Context propagándose y structured logging con correlation IDs, envelope añade menos de lo que parece.

### H4 — Es una decisión de _política_ más que _técnica_

En una organización que ya tiene envelope en sus APIs públicas, aplicarlo también en internas **reduce carga cognitiva** del equipo: el mismo parser, las mismas convenciones, los mismos errores. La consistencia interna/externa vale más que la pureza.

## Lo que he investigado

### Argumentos pragmáticos contra envelope en interno

- **Overhead de payload** puede doler en comunicación service-to-service de alta frecuencia (caso extremo: microservicios con cientos de rps entre sí, donde cada byte cuenta).
- **HTTP ya da contrato uniforme** vía códigos de estado y headers. Duplicar estado en el cuerpo (`errors: [...]`) es violación sutil de la restricción de interfaz uniforme de [[REST]].
- **Los errores en gRPC** tienen su propio mecanismo (status codes + details). Equipos que usan gRPC internamente para lo interno y REST para lo externo resuelven esto sin envelope.

### Argumentos pragmáticos a favor

- **Los clientes internos no siempre son controlados.** Otro equipo dentro de la misma empresa puede consumir tu API y no desplegar cuando tú lo haces. En organizaciones grandes, "interno" no garantiza coupling temporal.
- **Convertir un servicio interno en semi-público** (exponerlo a un partner, a otro departamento) es un cambio frecuente. Si empezaste sin envelope, migrar después es más costoso que haber empezado con él.
- **Los SDKs auto-generados** (OpenAPI → cliente) se benefician de estructura uniforme. Sin envelope, el generador produce tipos inconsistentes.

### Convenciones que he visto en la industria

- **Stripe** usa envelope incluso internamente entre sus servicios, por coherencia.
- **Google** (según su _API Design Guide_) recomienda estructura uniforme para errores (`google.rpc.Status`), que es un envelope parcial — del error, no del éxito.
- **Muchos equipos pragmáticos** no aplican envelope en APIs internas `GET /users/42` y devuelven el objeto desnudo, reservando el envelope solo para APIs "de borde" (BFF, gateway).

### Patrón híbrido detectado

Existe una tercera vía que varios equipos usan: **envelope solo para errores**, no para éxitos.

```json
// éxito: objeto desnudo
{ "id": 42, "name": "Angel" }

// error: envelope estructurado (RFC 7807)
{
  "type": "https://api.example.com/errors/not-found",
  "title": "User not found",
  "status": 404,
  "detail": "No user with id 42",
  "traceId": "r-abc123"
}
```

Esto es lo que propone **RFC 7807 (Problem Details)**: estandariza solo los errores. Mantiene payloads limpios en éxito, estructura uniforme en fallo. Buen compromiso en muchos casos.

## Postura tentativa

A falta de más evidencia, **criterio de decisión propuesto** (sujeto a revisión):

- **API interna, un solo consumidor, deploy acoplado** → **sin envelope**. Objeto desnudo en éxito, error con RFC 7807 o estructura propia mínima.
- **API interna, múltiples consumidores o deploy desacoplado** → **envelope solo de errores** (RFC 7807). Éxito desnudo.
- **API interna que tiene posibilidad real de convertirse en pública** → **envelope completo** desde el inicio. El coste de migrar después es mayor que el overhead presente.
- **API pública o productificada** → **envelope completo**, sin dudarlo. El caso más claro.

La regla anti-patrón sigue siendo absoluta: **nunca 200 OK con `success: false`**. Eso no depende del contexto, es simplemente malo.

## Pendiente

- Buscar casos documentados de **migraciones costosas** "sin envelope → con envelope" para cuantificar cuánto duele realmente migrar tarde.
- Experimentar en [[WedPlan]] con los dos enfoques en endpoints distintos del backend y medir si hay diferencia perceptible en la experiencia de desarrollo del frontend.
- Investigar si AWS API Gateway / otros gateways facilitan añadir envelope **en el edge** sin tocar los servicios internos — eso cambiaría la ecuación: servicios desnudos internamente + envelope añadido en la frontera. Podría ser lo mejor de ambos mundos.
- Revisar la decisión a la luz de un caso real de NTT DATA: ¿las Lambdas del pipeline de migración se llaman entre sí con envelope? Si no, ¿se notan los problemas que H1-H3 predicen?
- Consultar si existe literatura académica sobre este trade-off específico — sospecho que no, es más folclore de industria.

## Relacionado

- [[Response Envelope]]
- [[REST]]
- [[HTTP status codes]]
- [[HTTP headers]]
- Véase también `[[Problem Details for HTTP APIs (RFC 7807)]]` — _pendiente_, `[[BFF Pattern]]` — _pendiente_, `[[API Gateway]]` — _pendiente_, `[[Observabilidad]]` — _pendiente_.