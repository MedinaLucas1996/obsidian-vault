<%*
const materias = {
  "Programación Web I": { carpeta: "Programación Web I" },
  "Análisis Matemático II": { carpeta: "Análisis Matemático II" },
  "Internet de las Cosas": { carpeta: "Internet de las Cosas" },
  "Sistemas Operativos": { carpeta: "Sistemas Operativos" },
  "Análisis y Diseño de Sistemas": { carpeta: "Análisis y Diseño de Sistemas" },
  "Programación II": { carpeta: "Programación II" },
  "Inglés Técnico II": { carpeta: "Inglés Técnico II" },
  "Sistema de Base de Datos": { carpeta: "Sistema de Base de Datos" },
  "Metodología y Desarrollo Software": { carpeta: "Metodología y Desarrollo Software" },
  "Filosofía de la Ciencia y la Tecnología": { carpeta: "Filosofía de la Ciencia y la Tecnología" }
};

const materia = await tp.system.suggester(Object.keys(materias), Object.keys(materias), false, "Elegí la materia");
const info = materias[materia];
const numero = await tp.system.prompt("Número de parcial (1 o 2)");
const fecha = await tp.system.prompt("Fecha del parcial (YYYY-MM-DD)");
const nombreArchivo = `${numero}° Parcial ${materia}`;
const carpetaDestino = `Analista de Sistemas - Facultad/2° Año/${info.carpeta}/Parciales`;

await tp.file.move(`${carpetaDestino}/${nombreArchivo}`);
-%>
---
tipo: parcial
materia: <% materia %>
fecha: <% fecha %>
numero: <% numero %>
nota: 
estado: pendiente
tags: [parcial]
---

# <% numero %>° Parcial — <% materia %>

## Temas que Entran

- [ ] 
- [ ] 
- [ ] 

## Resumen por Tema

### Tema 1


### Tema 2


## Ejercicios de Práctica


## Fórmulas / Conceptos Clave a Recordar


## Post-Parcial
> Completar después de rendir

**Nota obtenida:**
**Temas que fallé:**
**Para el recuperatorio / final:**
