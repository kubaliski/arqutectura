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

Verbo HTTP para **recuperar la representación de un recurso** identificado por una URL, sin modificar su estado.

## Por qué existe

Es la operación más común de la web: **leer**. HTTP lo define como **seguro** y **cacheable** precisamente para que la infraestructura (navegadores, proxies, CDNs) pueda optimizarlo agresivamente.

## Características clave

- **Seguro:** no cambia estado en el servidor.
- **[[Idempotencia|Idempotente]]:** repetirlo no altera nada.
- **Cacheable por defecto** (salvo cabeceras que lo impidan).
- No debe tener cuerpo de petición (el estándar lo permite pero su semántica no está definida y muchas implementaciones lo ignoran).
- Los parámetros viajan en la URL (query string) o en cabeceras.

## Ejemplo mínimo

```http
GET /users/42 HTTP/1.1
Host: api.example.com
Accept: application/json

→ 200 OK
{ "id": 42, "name": "Ange" }
```

## Cuándo usarlo / cuándo no

**Usa cuando:** lees datos, consultas, filtras, buscas. Cualquier operación sin efectos secundarios observables.

**Evita cuando:** necesitas enviar cuerpos grandes o sensibles (las URLs quedan en logs de proxies, historial de navegador). Para búsquedas complejas hay quien usa `POST /search` por esta razón — compromiso pragmático aunque rompa pureza REST.

## Trade-offs

- La semántica _safe_ es un **contrato**: si tu `GET` modifica estado, rompes caches, prefetchers, reintentos automáticos. Es un error que no da síntomas inmediatos pero corrompe todo a largo plazo.
- Límite práctico de longitud de URL (~2 KB en la práctica por compatibilidad). Para más, `POST`.

## Relacionado

- [[HTTP verbs]]
- [[POST]] — contraste: POST modifica, GET no.
- [[HEAD]] — GET sin cuerpo de respuesta.
- [[Cacheabilidad HTTP]]
- [[Idempotencia]]
- Véase también [[REST]]

## Fuentes

- RFC 9110 §9.3.1.
