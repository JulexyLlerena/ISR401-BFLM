# ISR401-BFLM
Repositorio para organizar tareas grupales

## Cómo compilar GA-SUM-03 (PE-U2)

Práctica experimental de elicitación y análisis de requisitos de ISR-401
(Unidad 2), caso Sistema de Gestión del Gimnasio Universitario. Grupo BFLM.

**Plazo:** el cierre original era el sábado 28 de noviembre de 2026 a las
23:59. La actividad se extendió hasta el sábado 5 de diciembre de 2026 a las
23:59. Se evalúa el contenido del repositorio hasta ese momento.

- Carpeta: `PE-U2/`
- Archivo principal: `PE-U2/main.tex`
- Compilador: pdfLaTeX (en Overleaf, menú Compiler → pdfLaTeX)
- Bibliografía: BibTeX con estilo IEEE (`IEEEtran`), archivo
  `PE-U2/referencias.bib`
- Paquetes usados: inputenc, fontenc, babel (spanish, es-tabla), helvet,
  geometry, enumitem, booktabs, tabularx, xltabular, graphicx, xcolor,
  float, url, setspace, fancyhdr, amssymb, makecell, seqsplit, hyperref
- Figuras: el diagrama de clases se carga desde
  `PE-U2/figuras/modelo-conceptual.pdf`.

**En Overleaf:** abrir el proyecto, seleccionar `PE-U2/main.tex` como archivo
principal y pulsar Recompile.

**En local:**

    cd PE-U2
    pdflatex main.tex
    bibtex main
    pdflatex main.tex
    pdflatex main.tex

El orden es obligatorio: la primera pasada genera las citas, BibTeX arma la
bibliografía y las dos últimas resuelven referencias cruzadas, índices y
numeración de tablas. El resultado es `main.pdf`.

**Contenido de la carpeta `PE-U2/`:**

- `main.tex` y `main.pdf`: informe y PDF compilado.
- `referencias.bib`: referencias en estilo IEEE.
- `evidencias/`: transcripciones anonimizadas, `instrumento-kano.pdf`,
  `resumen-respuestas-kano.pdf` y `MANIFIESTO.md`.
- `evidencias/guiones/`: guiones de las tres entrevistas.
- `modelos/`: fuente editable del modelo conceptual.
- `datos/`: respuestas crudas del cuestionario Kano
  (`respuestas_kano.csv`).
- `figuras/`: `modelo-conceptual.pdf`, usado en el informe.

**Evidencias:** los consentimientos firmados y los audios de las entrevistas
no están en este repositorio. Se guardan en una carpeta institucional privada
(cuenta @uteq.edu.ec) compartida con el docente. El manifiesto con nombre de
archivo, fecha, duración y huella SHA-256 está en
`PE-U2/evidencias/MANIFIESTO.md`. El cuestionario es anónimo y no recoge
nombre, correo ni teléfono, por lo que sus archivos sí se publican.

**Uso de IA:** se declara en la sección «Declaración de uso de inteligencia
artificial» del informe.

## Cómo compilar FORM-PC-01

Informe grupal de ISR-401 (comparación de modelos de proceso de requisitos).

- Carpeta: `FORM_PC_01/`
- Archivo principal: `FORM_PC_01/main.tex`
- Compilador: pdfLaTeX (en Overleaf, menú Compiler → pdfLaTeX)
- Paquetes usados: babel (spanish), geometry, array, tabularx, booktabs,
  enumitem, float, longtable, hyperref, placeins
- No usa bibliografía externa ni figuras.

**En Overleaf:** abrir el proyecto, seleccionar `main.tex` y pulsar Recompile.

**En local:**

    cd FORM_PC_01
    pdflatex main.tex
    pdflatex main.tex

Se compila dos veces para que las tablas largas y la numeración queden
correctas. El resultado es `main.pdf`.

## Cómo compilar GA-TL-02 - FORM

Taller de entrevista estructurada y design thinking aplicados al PFC (ISR-401).

- Carpeta: `GA/TL-02/`
- Archivo principal: `GA/TL-02/main.tex`
- Compilador: pdfLaTeX (en Overleaf, menú Compiler → pdfLaTeX)
- Paquetes usados: babel (spanish), geometry, array, tabularx, booktabs,
  longtable, enumitem, float, placeins, xcolor, hyperref
- No usa bibliografía externa ni figuras.

**En Overleaf:** abrir el proyecto, seleccionar `main.tex` y pulsar Recompile.

**En local:**

    cd GA/TL-02
    pdflatex main.tex
    pdflatex main.tex

Se compila dos veces para que las tablas largas queden correctas.
El resultado es `main.pdf`.

**Evidencias:** el audio del ensayo y el consentimiento firmado no están en
este repositorio. Se guardan en una carpeta institucional privada compartida
con el docente; el manifiesto con nombre, fecha, duración y huella SHA-256
está en la sección «Consentimiento informado y registro de evidencias» del
documento.
