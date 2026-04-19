---
tags:
  - tipo/concepto
  - nivel/basico
  - estado/en-progreso
  - domino/fundamentos
aliases: []
creado: 2026-04-19
---
## Definición

Un **monolito** es una aplicación construida como **una sola unidad de despliegue**: todo el código, toda la lógica de negocio y todas las capas (presentación, negocio, acceso a datos) se empaquetan juntos, se despliegan juntos y comparten el mismo proceso en ejecución.

Importante: **monolito no es un insulto**. Es una decisión arquitectónica legítima, a menudo la correcta. El problema no es el monolito en sí, sino **el monolito mal estructurado** (el "big ball of mud") o **el monolito usado fuera de su zona de confort** (creciendo sin modularidad).

## Por qué existe

Es la forma más simple y directa de construir una aplicación. Durante décadas fue el estilo dominante por una razón poderosa: **minimiza la complejidad operativa**. Con un monolito tienes:

- Un solo repositorio.
- Un solo pipeline de build y deploy.
- Una sola base de datos en la mayoría de casos.
- Una sola instancia (o varias, escaladas horizontalmente) que ejecuta todo.
- Llamadas de función en memoria en vez de red entre componentes.

Antes de saltar a microservicios, conviene recordar que **casi todo gran sistema empezó como monolito**: Amazon, Netflix, Twitter. Monolito primero, división después cuando el dolor lo justificó.

## Características clave

- **Una sola unidad de despliegue.** Cambias una coma en un módulo y redeployas el sistema entero.
- **Proceso compartido.** Los módulos se comunican por llamadas a función, no por red.
- **Base de datos típicamente única.** Todas las partes del sistema comparten el mismo esquema.
- **Un solo lenguaje / stack tecnológico** normalmente (aunque nada lo impide estrictamente).
- **Tests de integración sencillos.** Arrancar la app entera en un test es viable.
- **Coordinación de cambios entre áreas: trivial.** Un único commit puede tocar varios módulos.

## Ejemplo mínimo

Una aplicación de e-commerce típica en su arranque:

```
ecommerce-app/
  src/
    catalog/
    orders/
    payments/
    users/
    shipping/
  database/
    schema.sql         ← todas las tablas en el mismo esquema
  Dockerfile           ← un solo contenedor
  package.json         ← una sola app
```

Un `docker run ecommerce-app` levanta todo. Un cambio en `orders/` se despliega junto con todo lo demás, aunque `users/` no haya cambiado.

## Variantes importantes

No todos los monolitos son iguales. La estructura interna determina si aguantará el crecimiento o se convertirá en pesadilla.

### Big Ball of Mud

El anti-patrón clásico: monolito sin estructura interna clara. Los módulos se llaman entre sí libremente, la base de datos es un espagueti compartido, cambiar algo rompe cosas en sitios imprevistos. No es el monolito el problema, es la **ausencia de disciplina arquitectónica**.

### Monolito en capas

Estructurado horizontalmente: presentación → lógica de negocio → acceso a datos. Cada capa solo depende de la inmediatamente inferior. Mejor que Big Ball of Mud, pero las capas acaban volviéndose **verticales invisibles** que no reflejan el dominio.

### [[Monolito Modular]]

La variante moderna que merece la pena: un monolito con **módulos internos bien delimitados**, cada uno con su API pública, sus tablas propias (en el mismo esquema pero sin que otros las toquen directamente), y disciplina estricta para no saltarse las fronteras.

Es la respuesta a "no quiero microservicios todavía, pero quiero disciplina". Muchos arquitectos modernos (DHH entre ellos) lo proponen como **el destino, no el punto de partida**.

## Cuándo usarlo / cuándo no

**Usa un monolito cuando:**

- Arrancas un producto nuevo y el dominio no está claro. **Casi siempre al principio.**
- El equipo es pequeño (1-10 desarrolladores). La coordinación no es problema.
- El tráfico es moderado y se puede escalar horizontalmente la app entera.
- La operativa de infraestructura distribuida es coste que no te puedes permitir.
- Las transacciones de negocio naturalmente viven dentro de un proceso (consistencia fuerte gratis).

**Evita un monolito cuando:**

- Tu equipo supera las ~30 personas y la coordinación en un único repo se vuelve un cuello de botella.
- Distintas partes del sistema **necesitan escalar independientemente** (una parte recibe 1000x más carga que otra).
- Distintas partes necesitan **tecnologías radicalmente distintas** (ej. ML en Python + API en Go).
- El tiempo de build y deploy crece hasta hacer el feedback inviable (>30 min para deployar).
- Los tests de integración tardan horas.
- Una parte crítica necesita niveles de disponibilidad muy distintos que el resto.

**No saltes a microservicios "porque es moderno".** Si cumples los criterios de uso, un monolito bien hecho sigue siendo excelente decisión en 2026.

## Trade-offs

**Lo que ganas:**

- **Simplicidad operativa**: un proceso, un deploy, una DB, unos logs.
- **Latencia interna mínima**: llamadas de función, no de red.
- **Transacciones ACID gratuitas** entre cualquier parte del sistema.
- **Refactorizar a través de módulos es trivial**: el compilador te ayuda.
- **Onboarding simple**: un repo, arrancas y corres.

**Lo que pagas:**

- **Deploys de todo o nada**: cambiar un botón redeploya el sistema entero.
- **Escalado ineficiente**: escalas toda la app aunque solo un endpoint lo necesite.
- **Acoplamiento tentador**: sin disciplina, los módulos se entrelazan en semanas.
- **Stack homogéneo**: difícil mezclar lenguajes o runtimes.
- **Fallo en cascada**: un módulo con memory leak tumba la app entera.
- **Riesgo de despliegue**: un deploy fallido afecta a todo el negocio.

La mayoría de estos costes se pueden **mitigar** con un monolito modular disciplinado. No se pueden **eliminar**; ahí es donde aparece la conversación sobre microservicios.

## Errores típicos

- **Confundir "monolito" con "mal hecho".** Existe literatura entera hablando de monolitos como si fueran el villano. No lo son. El villano es el Big Ball of Mud.
- **Saltar a microservicios por modas.** Mucha gente ha migrado a microservicios sin necesidad y ha acabado con un [[Distributed Monolito]]: los costes de los dos estilos sin los beneficios de ninguno.
- **No imponer disciplina modular desde el principio.** Si dejas que cualquier módulo llame a cualquier otro, en 6 meses tienes un espagueti. Hay que imponer fronteras con herramientas (ej. archivos `package-info` en Java, lints como `import/no-restricted-paths` en TS, capas en el build system).
- **Base de datos compartida sin ownership.** En un monolito modular serio, cada módulo tiene sus tablas y nadie más las toca directamente. Romper esto destruye la modularidad.
- **Escalar el monolito infinitamente.** Llega un momento en que el monolito no da más de sí (equipo, carga, complejidad). Reconocerlo a tiempo evita sufrimiento.

## El monolito como punto de partida correcto

Hay una idea importante en arquitectura moderna: **"monolith first"** (Martin Fowler). La tesis es:

1. Cuando empiezas un producto no sabes cuáles son los bounded contexts reales.
2. Si saltas a microservicios antes de saberlo, divides mal → acoplamientos distribuidos → dolor.
3. Construye monolito. Deja que el dominio emerja. Cuando veas dónde están las fronteras naturales, **entonces** extrae microservicios uno a uno (estrategia [[Strangler Fig Pattern]]).

Esto aplica con más fuerza a startups y productos nuevos. Para reescrituras de sistemas con dominios maduros, la discusión es distinta.

## Relacionado

- [[Monolito Modular]]
- [[Microservicio]] — contraste directo, núcleo de la conversación arquitectónica moderna
- Contrasta con `[[Distributed Monolito]]` — _pendiente_, el anti-patrón de "microservicios mal hechos"
- Véase también `[[Strangler Fig Pattern]]` — _pendiente_, `[[Bounded Context]]` — _pendiente_ (lo que debería guiar la extracción), `[[Acoplamiento]]` — _pendiente_, `[[Cohesión]]` — _pendiente_.

## Fuentes

- Fowler, Martin (2015). _MonolithFirst_ (martinfowler.com/bliki/MonolithFirst.html).
- Richardson, Chris. _Microservices Patterns_ — capítulo 1, "Escape from monolithic hell".
- Tilkov, Stefan (2015). _Don't start with a monolith... when your goal is a microservices architecture_ — contraste a Fowler.
- Hansson, David H. (DHH). Charlas y escritos sobre el monolito modular en Basecamp/HEY.
- Foote & Yoder (1997). _Big Ball of Mud_ — paper canónico sobre el anti-patrón.