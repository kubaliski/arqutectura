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

Verbo HTTP para **modificar parcialmente** un recurso existente, aplicando solo los cambios indicados en vez de reemplazar el recurso completo.

## Por qué existe

`PUT` exige enviar el recurso entero, lo cual es ineficiente y propenso a errores cuando solo quieres cambiar un campo. `PATCH` se añadió (RFC 5789) para cubrir ese caso sin obligar a usar `POST`.

## Características clave

- **No seguro.**
- **No idempotente por defecto** — depende del formato del patch:
    - `JSON Merge Patch` (RFC 7396): suele ser idempotente.
    - `JSON Patch` (RFC 6902): operaciones secuenciales, puede no serlo (ej. `"op": "add"` a un array añade en cada llamada).
- **No cacheable.**
- Requiere que el servidor y el cliente acuerden el formato del patch.

## Ejemplo mínimo

**JSON Merge Patch:**

```http
PATCH /users/42 HTTP/1.1
Content-Type: application/merge-patch+json

{ "email": "nueva@example.com" }
```

Solo cambia `email`, el resto del recurso intacto.

**JSON Patch (operaciones explícitas):**

```http
PATCH /users/42 HTTP/1.1
Content-Type: application/json-patch+json

[
  { "op": "replace", "path": "/email", "value": "nueva@example.com" },
  { "op": "add",     "path": "/tags/-", "value": "vip" }
]
```

## PATCH vs PUT

- `PUT`: "así debe quedar el recurso completo".
- `PATCH`: "aplica este cambio sobre el estado actual".

En la práctica muchos equipos usan `PATCH` con payloads tipo `{ "email": "x" }` sin especificar formato — funciona pero no es estrictamente conforme al estándar.

## Cuándo usarlo / cuándo no

**Usa cuando:** actualizas campos específicos, sobre todo si el recurso es grande.

**Evita cuando:** el recurso es pequeño y reemplazarlo con `PUT` es más sencillo (menos ceremonia, idempotencia garantizada).

## Trade-offs

- La falta de idempotencia implícita complica los reintentos. Diseña tus PATCHes para que sean idempotentes si es posible (usa Merge Patch y evita operaciones posicionales en arrays).
- El formato del patch es un contrato adicional que documentar.

## Relacionado

- [[HTTP verbs]]
- [[PUT]] — contraste con reemplazo total.
- [[Idempotencia]]
- Véase también [[JSON Patch]], [[JSON Merge Patch]], [[REST]]

## Fuentes

- RFC 5789 — HTTP PATCH.
- RFC 6902 — JSON Patch.
- RFC 7396 — JSON Merge Patch.