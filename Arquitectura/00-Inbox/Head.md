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

Verbo HTTP **idéntico a GET pero sin cuerpo de respuesta**: el servidor devuelve solo los headers que devolvería para un GET.

## Por qué existe

Permite obtener **metadatos** de un recurso (existencia, tipo, tamaño, fecha de modificación, ETag) sin pagar el coste de transferir el cuerpo. Muy útil para caches, comprobaciones de integridad y validadores condicionales.

## Características clave

- **Seguro.**
- **[[Idempotencia|Idempotente]].**
- **Cacheable.**
- Devuelve los mismos headers que GET, pero el cuerpo de respuesta está siempre vacío.

## Ejemplo mínimo

```http
HEAD /files/report.pdf HTTP/1.1

→ 200 OK
Content-Length: 2458392
Content-Type: application/pdf
Last-Modified: Wed, 10 Apr 2026 14:20:00 GMT
ETag: "abc123"
```

## Cuándo usarlo / cuándo no

**Usa cuando:**

- Quieres saber si un recurso existe (`200` vs `404`) sin descargarlo.
- Consultas el tamaño antes de decidir si descargas (ej. móvil con datos limitados).
- Validas cache con `If-None-Match` o `If-Modified-Since`.
- Monitorizas un endpoint (healthcheck ligero).

**Evita cuando:** necesitas el cuerpo de todas formas — usa GET directamente.

## Trade-offs

- Muchas APIs REST mal diseñadas **no implementan HEAD** aunque el estándar lo recomienda. Quedas dependiendo de que el servidor lo soporte.
- Algunos servidores implementan HEAD devolviendo un GET completo y luego descartando el cuerpo — pierdes la optimización pero la semántica se mantiene.

## Relacionado

- [[HTTP verbs]]
- [[GET]]
- Véase también [[Cacheabilidad HTTP]], [[ETag]]

## Fuentes

- RFC 9110 §9.3.2.
