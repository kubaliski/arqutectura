<%*
// ============================================================
// PLANTILLA MAESTRA — Nueva nota
// Se dispara automáticamente al crear notas (ver config).
// Pregunta el tipo y adapta estructura, frontmatter y ubicación.
// ============================================================

const tipos = [
  "concepto",
  "patron",
  "antipatron",
  "principio",
  "tactica",
  "estilo",
  "tradeoff",
  "adr",
  "pregunta",
  "moc",
  "ejercicio"
];

const tipo = await tp.system.suggester(
  tipos,               // lo que ve el usuario
  tipos,               // el valor devuelto
  true,                // throw on cancel
  "¿Qué tipo de nota?"
);

const fecha = tp.date.now("YYYY-MM-DD");
const tituloOriginal = tp.file.title;

// --- Caso especial: ADR ---
// Auto-numera contando archivos en 30-ADRs/ y renombra el archivo.
let frontmatter = "";
let cuerpo = "";

if (tipo === "adr") {
  // Contar ADRs existentes
  const carpetaAdrs = app.vault.getAbstractFileByPath("30-ADRs");
  let siguienteNum = 1;
  if (carpetaAdrs && carpetaAdrs.children) {
    const existentes = carpetaAdrs.children
      .filter(f => f.name.startsWith("ADR-"))
      .map(f => {
        const match = f.name.match(/^ADR-(\d{3})/);
        return match ? parseInt(match[1], 10) : 0;
      });
    if (existentes.length > 0) {
      siguienteNum = Math.max(...existentes) + 1;
    }
  }
  const numPadded = String(siguienteNum).padStart(3, "0");
  const adrId = `ADR-${numPadded}`;

  // Pedir título descriptivo (el título actual suele ser "Untitled")
  const titulo = await tp.system.prompt(
    "Título del ADR (sin el ADR-XXX)",
    tituloOriginal === "Untitled" ? "" : tituloOriginal
  );

  // Renombrar archivo a "ADR-XXX - título.md" y moverlo a 30-ADRs/
  const nuevoNombre = `30-ADRs/${adrId} - ${titulo}`;
  await tp.file.move(nuevoNombre);

  frontmatter = `---
tags: [tipo/adr, estado/propuesto]
adr_id: ${adrId}
fecha: ${fecha}
estado: propuesto
reemplaza: ""
reemplazado_por: ""
---`;

  cuerpo = `# ${adrId} — ${titulo}

## Contexto
Qué situación estamos viviendo. Fuerzas en juego.

## Decisión
Qué decidimos hacer.

## Alternativas consideradas
- **Opción A:** … → descartada porque …
- **Opción B:** … → descartada porque …

## Consecuencias
**Positivas:**
-

**Negativas:**
-

**Riesgos:**
-

## Relacionado
- [[ ]]
`;

} else if (tipo === "concepto") {
  frontmatter = `---
tags: [tipo/concepto, estado/stub, nivel/basico, dominio/]
aliases: []
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Definición
Una o dos frases. Sin ejemplos aquí.

## Por qué existe
Qué problema resuelve, qué dolor motiva su aparición.

## Características clave
-
-

## Ejemplo mínimo
Un ejemplo lo más concreto y pequeño posible.

## Cuándo usarlo / cuándo no
**Usa cuando:**

**Evita cuando:**

## Trade-offs


## Relacionado
- [[ ]]
- Contrasta con [[ ]]
- Véase también [[ ]]

## Fuentes
-
`;

} else if (tipo === "patron") {
  const categoria = await tp.system.suggester(
    ["creacional", "estructural", "comportamiento", "integracion", "datos", "resiliencia", "mensajeria", "otro"],
    ["creacional", "estructural", "comportamiento", "integracion", "datos", "resiliencia", "mensajeria", "otro"],
    true,
    "Categoría del patrón"
  );
  frontmatter = `---
tags: [tipo/patron, estado/stub, dominio/]
aliases: []
categoria: ${categoria}
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Intención
Una frase: qué resuelve.

## Problema
El contexto donde aparece el dolor.

## Solución
Cómo lo resuelve el patrón, en prosa.

## Estructura
Diagrama o descripción de componentes.

## Consecuencias
**Beneficios:**
-

**Costes:**
-

## Cuándo aplicarlo


## Anti-patrones adyacentes
- [[ ]]

## Implementación (notas prácticas)


## Relacionado
- Se combina con [[ ]]
- Contrasta con [[ ]]

## Fuentes
-
`;

} else if (tipo === "antipatron") {
  frontmatter = `---
tags: [tipo/antipatron, estado/stub, dominio/]
aliases: []
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Qué es
Descripción breve del anti-patrón.

## Por qué parece buena idea
Qué lo hace tentador. Sin esto, nadie caería en él.

## Por qué es problemático
Consecuencias concretas.

## Síntomas de que lo estás sufriendo
-
-

## Alternativas
- [[ ]]

## Cómo salir de él
Pasos para refactorizar hacia algo sano.

## Relacionado
- [[ ]]

## Fuentes
-
`;

} else if (tipo === "principio") {
  frontmatter = `---
tags: [tipo/principio, estado/stub, dominio/]
aliases: []
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Enunciado
La formulación canónica del principio.

## Intuición
Explicación en tus palabras.

## Por qué importa


## Aplicación práctica
Cómo se traduce en decisiones del día a día.

## Ejemplo


## Cuándo se rompe / matices
Ningún principio es absoluto. ¿Cuándo conviene violarlo?

## Relacionado
- [[ ]]

## Fuentes
-
`;

} else if (tipo === "tactica") {
  frontmatter = `---
tags: [tipo/tactica, estado/stub, dominio/]
aliases: []
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Qué resuelve


## Mecánica
Cómo funciona la táctica.

## Cuándo aplicarla


## Coste


## Relacionado
- [[ ]]

## Fuentes
-
`;

} else if (tipo === "estilo") {
  frontmatter = `---
tags: [tipo/estilo, estado/stub, dominio/]
aliases: []
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Definición


## Principios que lo guían
-

## Cuándo encaja


## Cuándo NO encaja


## Patrones típicos asociados
- [[ ]]

## Contrastar con
- [[ ]]

## Fuentes
-
`;

} else if (tipo === "tradeoff") {
  frontmatter = `---
tags: [tipo/tradeoff, estado/stub, dominio/]
aliases: []
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## El dilema
Las dos fuerzas opuestas.

## Lado A: [concepto]


## Lado B: [concepto]


## Qué ganas / qué pierdes en cada lado


## Cómo decidir
Criterios prácticos.

## Relacionado
- [[ ]]
- [[ ]]

## Fuentes
-
`;

} else if (tipo === "pregunta") {
  frontmatter = `---
tags: [tipo/pregunta, estado/abierta]
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

## Contexto
De dónde surge la pregunta.

## Hipótesis actuales
-
-

## Lo que he investigado
-

## Pendiente
-

## Relacionado
- [[ ]]
`;

} else if (tipo === "moc") {
  frontmatter = `---
tags: [tipo/moc]
creado: ${fecha}
---`;
  cuerpo = `# ${tituloOriginal}

> Mapa de contenido: índice curado de notas sobre este tema.

## Conceptos núcleo
- [[ ]]

## Patrones
- [[ ]]

## Anti-patrones
- [[ ]]

## Principios relacionados
- [[ ]]

## Preguntas abiertas
- [[ ]]

## MOCs relacionados
- [[ ]]
`;
} else if (tipo === "ejercicio") {
  // Dominio para el tag (no determina carpeta, solo metadatos)
  const dominio = await tp.system.suggester(
    ["HTTP/REST", "Clean Code", "Patrones de diseño", "Testing", "Refactoring", "Arquitectura", "DDD (futuro)", "Otro"],
    ["http-rest", "clean-code", "patrones-diseno", "testing", "refactoring", "arquitectura", "ddd", "otro"],
    true,
    "Dominio del ejercicio (para el tag)"
  );

  const fecha = tp.date.now("YYYY-MM-DD");
  const tituloArchivo = tp.file.title;

  // Mover a 50-Ejercicios si no está ya allí
  const rutaActual = tp.file.path(true);
  if (!rutaActual.startsWith("50-Ejercicios")) {
    await tp.file.move(`50-Ejercicios/${tituloArchivo}`);
  }

  frontmatter = `---
tags: [tipo/ejercicio, estado/en-progreso, dominio/${dominio}]
creado: ${fecha}
completado: 
tiempo_estimado: 
tiempo_real: 
dificultad: [fácil/media/alta]
---`;

  cuerpo = `# ${tituloArchivo}

##  Objetivo
Qué habilidad o concepto concreto quiero practicar. Una frase clara.

##  Enunciado
Descripción del problema a resolver.

**Restricciones (si aplica):**
- 

##  Mi Solución

### Código / Diagrama
\`\`\`
(o enlace al repositorio)
\`\`\`

### Explicación de decisiones clave
- 

## Notas de la Bóveda Consultadas
- [[ ]]
- [[ ]]

## Reflexión Post-Mortem *(completar después de terminar)*

### ¿Qué ha ido bien?
- 

### ¿Qué me ha atascado?
- 

### ¿Qué haría diferente la próxima vez?
- 

### ¿Qué concepto me queda más claro ahora?
- 

## Checklist de Cierre
- [ ] Solución implementada y funcional
- [ ] He enlazado al menos una nota atómica de [[10-Notas/]]
- [ ] He completado la reflexión
- [ ] He actualizado el frontmatter (completado, tiempo_real, dificultad)

---
**Nota para el futuro:** Cuando termines, cambia el tag \`estado/en-progreso\` por \`estado/completado\` en el frontmatter.
`;
}

tR += frontmatter + "\n\n" + cuerpo;
%>