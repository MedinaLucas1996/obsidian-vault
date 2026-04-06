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

| Materia | Horario |
|---|---|
| [[2° Año/Programación Web I/📌 Índice\|Programación Web I]] | Lunes |
| [[2° Año/Análisis Matemático II/📌 Índice\|Análisis Matemático II]] | Martes |
| [[2° Año/Internet de las Cosas/📌 Índice\|Internet de las Cosas]] | Jueves |
| [[2° Año/Sistemas Operativos/📌 Índice\|Sistemas Operativos]] | Viernes |
| [[2° Año/Análisis y Diseño de Sistemas/📌 Índice\|Análisis y Diseño de Sistemas]] | Lunes |
| [[2° Año/Programación II/📌 Índice\|Programación II]] | Mar a Vie |
| [[2° Año/Inglés Técnico II/📌 Índice\|Inglés Técnico II]] | Miércoles |
| [[2° Año/Sistema de Base de Datos/📌 Índice\|Sistema de Base de Datos]] | Jueves |
| [[2° Año/Metodología y Desarrollo Software/📌 Índice\|Metodología y Desarrollo Software]] | Lunes |
| [[2° Año/Filosofía de la Ciencia y la Tecnología/📌 Índice\|Filosofía de la Ciencia y la Tecnología]] | Miércoles |
