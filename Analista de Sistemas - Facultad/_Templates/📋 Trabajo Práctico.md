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
const numero = await tp.system.prompt("Número de TP");
const titulo = await tp.system.prompt("Título del TP");
const fechaEntrega = await tp.system.prompt("Fecha de entrega (YYYY-MM-DD)");
const nombreArchivo = `TP${numero} - ${titulo}`;
const carpetaDestino = `Analista de Sistemas - Facultad/2° Año/${info.carpeta}/Trabajos Prácticos`;

await tp.file.move(`${carpetaDestino}/${nombreArchivo}`);
-%>
---
tipo: tp
materia: <% materia %>
fecha_entrega: <% fechaEntrega %>
estado: pendiente
tags:
  - tp
---

# TP <% numero %> — <% titulo %>

## Consigna


## Resolución


## Conclusión


## Notas
