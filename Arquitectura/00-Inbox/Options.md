---
tags:
  - tipo/concepto
  - nivel/basico
  - dominio/protocolos
  - domino/seguridad
  - estado/en-progreso
aliases: []
creado: 2026-04-18
---
## Definición

Verbo HTTP para **consultar las capacidades de comunicación** disponibles para un recurso o servidor: qué métodos acepta, qué headers, qué orígenes permite.

## Por qué existe

Dos usos principales:

1. **Descubrimiento genérico:** preguntar al servidor qué puede hacer con un recurso (`Allow: GET, POST, DELETE`).
2. **[[CORS|CORS preflight]]:** el navegador envía automáticamente un OPTIONS antes de ciertas peticiones cross-origin para comprobar si el servidor autoriza el método, headers y origen de la petición real.

En la práctica, el 99% de los OPTIONS que verás son preflights de CORS.

## Características clave

- **Seguro.**
- **[[Idempotencia|Idempotente]].**
- **No cacheable** (salvo en preflight, que tiene cacheo propio vía `Access-Control-Max-Age`).
- Respuesta típica incluye headers `Allow`, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`, `Access-Control-Allow-Origin`.

## Ejemplo mínimo (preflight CORS)

```http
OPTIONS /api/users HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: Content-Type, Authorization

→ 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
Access-Control-Max-Age: 86400
```

## Cuándo usarlo / cuándo no

**Usa cuando:** expones una API consumida desde navegadores en otros orígenes — el servidor **debe** responder a OPTIONS o el navegador bloqueará la petición real.

**Evita implementarlo a mano si puedes:** frameworks web modernos (Express con `cors`, Spring, ASP.NET, etc.) gestionan preflights automáticamente.

## Trade-offs

- Ignorar OPTIONS es una de las causas más comunes de "mi API funciona en Postman pero falla desde el front". El preflight falla silenciosamente y el navegador no ejecuta la petición real.
- Un preflight fallido no es visible en los logs de la petición principal — hay que mirar tráfico del navegador.

## Relacionado

- [[HTTP verbs]]
- [[CORS]]
- [[Preflight request]]
- Véase también [[HTTP headers]]

## Fuentes

- RFC 9110 §9.3.7.
- MDN — _CORS preflighted requests_.