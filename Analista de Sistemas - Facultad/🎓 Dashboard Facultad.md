# 🎓 Dashboard — Analista de Sistemas

## Materias Cursando

```dataview
TABLE materia AS "Materia", profesor AS "Profesor"
FROM "Analista de Sistemas - Facultad/2° Año"
WHERE tipo != "clase" AND tipo != "tp" AND tipo != "parcial"
WHERE materia != null
SORT materia ASC
```

## TPs Pendientes

```dataview
TABLE materia AS "Materia", fecha_entrega AS "Fecha Entrega"
FROM "Analista de Sistemas - Facultad"
WHERE tipo = "tp" AND estado = "pendiente"
SORT fecha_entrega ASC
```

## Próximos Parciales

```dataview
TABLE materia AS "Materia", fecha AS "Fecha", numero AS "Nro"
FROM "Analista de Sistemas - Facultad"
WHERE tipo = "parcial" AND estado = "pendiente"
SORT fecha ASC
```

## Últimas Clases

```dataview
TABLE materia AS "Materia", tema AS "Tema"
FROM "Analista de Sistemas - Facultad"
WHERE tipo = "clase"
SORT file.mtime DESC
LIMIT 10
```

---

## Navegación Rápida

```dataview
TABLE materia AS "Materia", horario AS "Horario", profesor AS "Profesor"
FROM "Analista de Sistemas - Facultad/2° Año"
WHERE materia != null AND horario != null
SORT materia ASC
```
