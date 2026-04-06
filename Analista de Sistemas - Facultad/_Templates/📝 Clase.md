<%*
const materias = {
  "Programación Web I": { profesor: "Silva", carpeta: "Programación Web I" },
  "Análisis Matemático II": { profesor: "Villalba", carpeta: "Análisis Matemático II" },
  "Internet de las Cosas": { profesor: "Pretzel", carpeta: "Internet de las Cosas" },
  "Sistemas Operativos": { profesor: "Cabrera", carpeta: "Sistemas Operativos" },
  "Análisis y Diseño de Sistemas": { profesor: "Da Silva", carpeta: "Análisis y Diseño de Sistemas" },
  "Programación II": { profesor: "Altamarano", carpeta: "Programación II" },
  "Inglés Técnico II": { profesor: "Rosenstock", carpeta: "Inglés Técnico II" },
  "Sistema de Base de Datos": { profesor: "Altamarano", carpeta: "Sistema de Base de Datos" },
  "Metodología y Desarrollo Software": { profesor: "Martinez", carpeta: "Metodología y Desarrollo Software" },
  "Filosofía de la Ciencia y la Tecnología": { profesor: "Maidana", carpeta: "Filosofía de la Ciencia y la Tecnología" }
};

const materia = await tp.system.suggester(Object.keys(materias), Object.keys(materias), false, "Elegí la materia");
const info = materias[materia];
const tema = await tp.system.prompt("Tema de la clase");
const fecha = tp.date.now("YYYY-MM-DD");
const nombreArchivo = `${fecha} ${tema}`;
const carpetaDestino = `Analista de Sistemas - Facultad/2° Año/${info.carpeta}/Clases`;

await tp.file.move(`${carpetaDestino}/${nombreArchivo}`);
-%>
---
tipo: clase
materia: <% materia %>
fecha: <% fecha %>
tema: <% tema %>
profesor: <% info.profesor %>
tags:
  - clase
---

# <% tema %>

## Conceptos Clave



## Desarrollo de la Clase



## Ejemplos



## Dudas / Preguntas
> Cosas que no entendí o quiero profundizar

- [ ] 

## Links / Referencias


---
**Próxima clase:**
