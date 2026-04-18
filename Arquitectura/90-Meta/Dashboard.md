---

## tags: [meta] creado: 2026-04-18
---
---
> Panel de control de la bóveda. Queries Dataview para navegar, detectar huecos y mantener el flujo. Las queries avanzadas al final están comentadas — actívalas quitando `%%` cuando las necesites.

---

## Resumen por estado

```dataview
TABLE WITHOUT ID
    split(T, "/")[1] AS "Estado",
    length(rows.file.link) AS "Cantidad"
FROM ""
FLATTEN file.tags AS T
WHERE startswith(T, "#estado/")
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
GROUP BY T
SORT length(rows.file.link) DESC
```

## Resumen por tipo

```dataview
TABLE WITHOUT ID
    split(T, "/")[1] AS "Tipo",
    length(rows.file.link) AS "Cantidad"
FROM ""
FLATTEN file.tags AS T
WHERE startswith(T, "#tipo/")
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
GROUP BY T
SORT length(rows.file.link) DESC
```

## Resumen por dominio

```dataview
TABLE WITHOUT ID
    split(T, "/")[1] AS "Dominio",
    length(rows.file.link) AS "Cantidad"
FROM ""
FLATTEN file.tags AS T
WHERE startswith(T, "#dominio/")
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
GROUP BY T
SORT length(rows.file.link) DESC
```

---

## Inbox pendiente de procesar

Notas capturadas que aún no has formalizado en su carpeta final.

```dataview
TABLE
    file.ctime AS "Capturada",
    (date(today) - file.ctime).days AS "Días"
FROM "00-Inbox"
SORT file.ctime ASC
```

## Notas en stub

Están creadas pero esperan madurar. Ritual quincenal: escoge 2-3 y llévalas a `en-progreso` o `consolidada`.

```dataview
TABLE
    filter(file.tags, (t) => startswith(t, "#tipo/"))[0] AS "Tipo",
    filter(file.tags, (t) => startswith(t, "#dominio/"))[0] AS "Dominio",
    file.mtime AS "Última edición"
FROM #estado/stub
SORT file.mtime DESC
```

## Notas en progreso

Las que tienes activamente entre manos.

```dataview
TABLE
    filter(file.tags, (t) => startswith(t, "#tipo/"))[0] AS "Tipo",
    file.mtime AS "Última edición"
FROM #estado/en-progreso
SORT file.mtime DESC
```

---

## Ejercicios

### Resumen de ejercicios

```dataview
TABLE WITHOUT ID
    split(T, "/")[1] AS "Progreso",
    length(rows.file.link) AS "Cantidad"
FROM #tipo/ejercicio
FLATTEN file.tags AS T
WHERE startswith(T, "#progreso/")
GROUP BY T
SORT length(rows.file.link) DESC
```

### Ejercicios en curso

```dataview
TABLE
    filter(file.tags, (t) => startswith(t, "#dominio/"))[0] AS "Dominio",
    dificultad AS "Dificultad",
    file.ctime AS "Empezado",
    (date(today) - file.ctime).days AS "Días"
FROM #tipo/ejercicio AND #progreso/en-curso
SORT file.ctime ASC
```

### Ejercicios terminados (últimos 10)

```dataview
TABLE
    filter(file.tags, (t) => startswith(t, "#dominio/"))[0] AS "Dominio",
    dificultad AS "Dificultad",
    tiempo_real AS "Tiempo",
    completado AS "Terminado"
FROM #tipo/ejercicio AND #progreso/terminado
SORT completado DESC
LIMIT 10
```

### Ejercicios por dominio

Para ver dónde has practicado más y dónde tienes huecos.

```dataview
TABLE WITHOUT ID
    split(T, "/")[1] AS "Dominio",
    length(rows.file.link) AS "Total",
    length(filter(rows, (r) => contains(r.file.tags, "#progreso/terminado"))) AS "Terminados",
    length(filter(rows, (r) => contains(r.file.tags, "#progreso/en-curso"))) AS "En curso"
FROM #tipo/ejercicio
FLATTEN file.tags AS T
WHERE startswith(T, "#dominio/")
GROUP BY T
SORT length(rows.file.link) DESC
```

### Ejercicios por dificultad

Detectar si estás variando dificultad o siempre haces lo mismo.

```dataview
TABLE WITHOUT ID
    dificultad AS "Dificultad",
    length(rows.file.link) AS "Cantidad"
FROM #tipo/ejercicio
WHERE dificultad
GROUP BY dificultad
SORT length(rows.file.link) DESC
```

### Estimación vs realidad

Para calibrar tu sentido del tiempo. Útil después de varios ejercicios.

```dataview
TABLE
    tiempo_estimado AS "Estimado",
    tiempo_real AS "Real",
    dificultad AS "Dificultad"
FROM #tipo/ejercicio AND #progreso/terminado
WHERE tiempo_estimado AND tiempo_real
SORT completado DESC
LIMIT 10
```

---

## Conceptos-ancla (top 10 más enlazados)

Las notas más citadas desde otras. Estas merecen especial cuidado: si son confusas, contaminan muchas otras notas.

```dataview
TABLE WITHOUT ID
    file.link AS "Nota",
    length(file.inlinks) AS "Enlaces entrantes"
FROM ""
WHERE length(file.inlinks) > 0
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
    AND !contains(file.path, "20-MOCs")
SORT length(file.inlinks) DESC
LIMIT 10
```

## Notas huérfanas (sin enlaces salientes)

Señal de alarma: una nota sin enlaces rompe la filosofía Zettelkasten. O añade enlaces o plantéate si merece existir.

```dataview
TABLE file.mtime AS "Última edición"
FROM ""
WHERE length(file.outlinks) = 0
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
SORT file.mtime DESC
```

---

## Preguntas abiertas

```dataview
TABLE file.mtime AS "Última edición"
FROM #tipo/pregunta AND #estado/abierta
SORT file.mtime DESC
```

## ADRs activos

```dataview
TABLE
    estado AS "Estado",
    fecha AS "Fecha"
FROM #tipo/adr
WHERE estado != "reemplazado" AND estado != "rechazado"
SORT adr_id DESC
```

---

## Actividad reciente (últimos 7 días)

```dataview
TABLE
    filter(file.tags, (t) => startswith(t, "#tipo/"))[0] AS "Tipo",
    file.ctime AS "Creada"
FROM ""
WHERE file.ctime >= date(today) - dur(7 days)
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
SORT file.ctime DESC
```

---

## Queries avanzadas (inactivas)

> Quita las etiquetas `%%` de alrededor para activarlas cuando las necesites.

### Notas consolidadas que merecen re-revisión (>4 meses)

Requiere que al consolidar añadas `fecha_consolidada: YYYY-MM-DD` al frontmatter.

%%

```dataview
TABLE
    fecha_consolidada AS "Consolidada",
    (date(today) - date(fecha_consolidada)).months AS "Meses"
FROM #estado/consolidada
WHERE fecha_consolidada AND (date(today) - date(fecha_consolidada)).months >= 4
SORT fecha_consolidada ASC
```

%%

### Matriz tipo × dominio

Vista de balance del aprendizaje. Añade o quita columnas según tus dominios.

%%

```dataview
TABLE WITHOUT ID
    split(T, "/")[1] AS "Tipo",
    length(filter(rows.file.tags, (tags) => contains(tags, "#dominio/protocolos"))) AS "Protocolos",
    length(filter(rows.file.tags, (tags) => contains(tags, "#dominio/api-design"))) AS "API Design",
    length(filter(rows.file.tags, (tags) => contains(tags, "#dominio/microservicios"))) AS "Microservicios",
    length(filter(rows.file.tags, (tags) => contains(tags, "#dominio/datos"))) AS "Datos",
    length(filter(rows.file.tags, (tags) => contains(tags, "#dominio/resiliencia"))) AS "Resiliencia"
FROM ""
FLATTEN file.tags AS T
WHERE startswith(T, "#tipo/")
    AND !contains(file.path, "90-Meta")
GROUP BY T
```

%%

### Ejercicios que enlazan a una nota concreta

Útil cuando quieres ver cuántos ejercicios aplican un concepto. Reemplaza `"Idempotencia"` por la nota que quieras.

%%

```dataview
TABLE file.ctime AS "Fecha"
FROM #tipo/ejercicio
WHERE contains(file.outlinks, [[Idempotencia]])
SORT file.ctime DESC
```

%%

### Notas conceptuales nunca aplicadas en ejercicios

Conceptos aprendidos pero no practicados. Candidatos a crear ejercicio sobre ellos.

%%

```dataview
TABLE length(file.inlinks) AS "Backlinks"
FROM #tipo/concepto OR #tipo/patron
WHERE length(filter(file.inlinks, (l) => contains(l.file.tags, "#tipo/ejercicio"))) = 0
    AND length(file.inlinks) > 0
SORT length(file.inlinks) DESC
LIMIT 15
```

%%

### Notas sin dominio asignado

Detecta las que te olvidaste de etiquetar.

%%

```dataview
TABLE file.mtime AS "Última edición"
FROM ""
WHERE !any(file.tags, (t) => startswith(t, "#dominio/"))
    AND !contains(file.path, "90-Meta")
    AND !contains(file.path, "99-Archive")
    AND !contains(file.path, "00-Inbox")
SORT file.mtime DESC
```

%%

### Enlaces rotos más demandados

Muestra qué notas inexistentes están más citadas. Tu lista de prioridades de creación.

%%

```dataview
TABLE WITHOUT ID
    T AS "Nota pendiente",
    length(rows) AS "Citas"
FROM ""
FLATTEN file.outlinks AS T
WHERE !(T.file)
    AND !contains(file.path, "90-Meta")
GROUP BY T
SORT length(rows) DESC
LIMIT 15
```

%%