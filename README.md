# Plantilla LaTeX — Tesis de Grado FACITE (UAS)

Plantilla modular en LaTeX para la elaboración de tesis de licenciatura y maestría de la **Facultad de Ciencias de la Tierra y el Espacio (FACITE)** de la **Universidad Autónoma de Sinaloa (UAS)**, configurada conforme a los lineamientos de la *Guía para la Elaboración de Tesis de Grado* (Anexos 1, 2 y 3).

---

## Contexto y por qué existe esta plantilla

No existe una plantilla única institucional de la UAS en Word, GitHub ni en la galería de Overleaf, ya que además del *Reglamento General de Titulación*, cada unidad académica define sus propios lineamientos de portada, márgenes, tipografía y estilo de citas.

- **Referencia oficial de tesis aprobadas:** El [Repositorio Institucional Buelna](https://tesis.uas.edu.mx) permite consultar y descargar tesis recientes filtradas por facultad o licenciatura para verificar su estructura real, hojas preliminares y numeración.
- **Criterios base compartidos en la UAS:** El *Reglamento General de Titulación* establece un mínimo de **80 cuartillas** para tesis individuales de licenciatura; en formato suele pedirse hoja carta, Arial o Times New Roman de 12 pt, interlineado de 1.5 o doble, texto justificado, margen izquierdo amplio (≥ 3 cm para empastado) y anexos administrativos (hojas de aprobación, dictamen y carta de cesión de derechos).
- **Recomendación práctica:** Antes de maquetar la versión final, confirma directamente con la Coordinación de Titulación de tu facultad o con tu director(a) de tesis la guía de estilo vigente y los formatos administrativos internos (como el oficio de aprobación y la carta de cesión de derechos).

---

## Especificaciones de formato implementadas

- **Tamaño de hoja:** Carta (`21.59 cm × 27.94 cm`).
- **Márgenes (Anexo 2):** Superior `2.54 cm`, inferior `2.54 cm`, derecho `2.54 cm`, izquierdo `3.0 cm`.
- **Tipografía e interlineado:** **Arial 12 pt** (mediante `fontspec` con `XeLaTeX`), interlineado **1.5**, texto justificado, y notas al pie de página en **Arial 9 pt**.
- **Títulos:** Título del proyecto centrado en MAYÚSCULAS (`Arial 12 pt` negritas); títulos de capítulos y apartados en forma de oración, alineados a la izquierda y en negritas.
- **Numeración de páginas:** En el extremo inferior exterior (abajo a la derecha), omitida en la portada.
- **Tablas y figuras:** Numeración secuencial e independiente en todo el documento (`Tabla 1`, `Tabla 2`... y `Figura 1`, `Figura 2`...). Título de tabla centrado arriba y título de figura centrado abajo, en `Arial 12 pt` con negritas únicamente en `Tabla N.` / `Figura N.`. Incluye la macro `\fuentetabla{...}`.
- **Ecuaciones:** Centradas y numeradas consecutivamente `(1)`, `(2)`, `(3)`...
- **Citas y bibliografía:** Sistema **Harvard** (`biblatex` + `biber`, con `\parencite` y `\textcite`) e interlineado **1.0** en la lista de referencias.

---

## Estructura del proyecto

```text
Tesis-FACITE-UAS/
├── tesis_facite.tex                     # Documento maestro (editar datos generales aquí)
├── referencias.bib                      # Base de datos bibliográfica (sistema Harvard)
├── preliminares/
│   ├── 00_portada.tex                   # Portada oficial (Anexo 3), Hoja de título y Oficio
│   ├── 01_agradecimientos_dedicatorias.tex
│   ├── 02_abreviaturas_simbolos.tex
│   └── 03_resumen_abstract.tex          # Resumen en español y Abstract en inglés
├── capitulos/
│   ├── 01_introduccion.tex              # Introducción, justificación, objetivos e hipótesis
│   ├── 02_antecedentes.tex              # Marco teórico y estado del arte
│   ├── 03_metodologia.tex               # Área de estudio, material, equipo y formulación
│   ├── 04_resultados.tex                # Resultados y análisis (tablas, figuras y ecuaciones)
│   ├── 05_conclusiones.tex              # Conclusiones, recomendaciones y propuestas
│   └── anexos.tex                       # Material complementario
└── figuras/                             # Escudo UAS, gráficas, mapas y oficio PDF
```

---

## Cómo usar y compilar

### Requisitos
- Distribución LaTeX (**MiKTeX** o **TeX Live**) con soporte para **`XeLaTeX`** y **`Biber`** (necesarios para la fuente Arial del sistema y las citas Harvard).
- En **Overleaf**: ve a *Menu → Compiler* y selecciona **XeLaTeX**.

### Compilación desde terminal
```bash
xelatex tesis_facite.tex
biber tesis_facite
xelatex tesis_facite.tex
xelatex tesis_facite.tex
```

### Personalización rápida
1. Abre `tesis_facite.tex` y edita el bloque **1. DATOS GENERALES DE LA TESIS** (título, grado académico, nombre del alumno, director(es) y fecha).
2. Guarda el escudo oficial de la UAS en `figuras/escudo_uas.png` (se inserta automáticamente en la portada).
3. Si cuentas con el PDF del oficio de aprobación, guárdalo en `figuras/oficio_aprobacion.pdf` y descomenta `\includepdf` en `preliminares/00_portada.tex`.
4. Redacta cada sección en `capitulos/` y agrega tus fuentes en `referencias.bib`.
