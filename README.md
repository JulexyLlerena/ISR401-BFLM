# ISR401-BFLM
Repositorio para organizar tareas grupales

# PLAZO DE ENTREGA FORM-TL-03

## Cierre ampliado: lunes 7 de diciembre de 2026, 23:59

El cierre original era el sábado 5 de diciembre de 2026 a las 0:00. El
docente amplió el plazo de la actividad hasta el lunes 7 de diciembre de 2026
a las 23:59. Se evalúa el contenido del repositorio hasta ese momento.

## Cómo compilar FORM-TL-03

Taller de casos de uso del PFC en herramienta CASE de ISR-401 (Unidad 2).
Casos de uso de UteqFit-AI. Grupo BFLM.

- Carpeta: `PFC/FORM-TL-03/`
- Archivo principal: `PFC/FORM-TL-03/main.tex`
- Compilador: pdfLaTeX (en Overleaf, menú Compiler → pdfLaTeX)
- Bibliografía: BibTeX con estilo IEEE (`IEEEtran`), archivo
  `PFC/FORM-TL-03/referencias.bib`
- Paquetes usados: inputenc, fontenc, babel (spanish, es-tabla), helvet,
  geometry, enumitem, booktabs, tabularx, xltabular, graphicx, xcolor
  (opción table), float, url, setspace, fancyhdr, amssymb, makecell,
  seqsplit, hyperref
- Figuras: el diagrama de casos de uso se carga desde
  `PFC/FORM-TL-03/figuras/diagrama-cu.png`.

**En local (después de clonar):**

    cd PFC/FORM-TL-03
    pdflatex main.tex
    bibtex main
    pdflatex main.tex
    pdflatex main.tex

El orden es obligatorio: la primera pasada genera las citas, BibTeX arma la
bibliografía y las dos últimas resuelven referencias cruzadas, índices y
numeración de tablas y figuras. El resultado es `PFC/FORM-TL-03/main.pdf`.

**En Overleaf:** importar el repositorio o subirlo como proyecto,
seleccionar `PFC/FORM-TL-03/main.tex` como archivo principal, elegir el
compilador pdfLaTeX y pulsar Recompile.

**Dependencias en Ubuntu o Debian:**

    sudo apt install texlive-latex-base texlive-latex-recommended \
      texlive-latex-extra texlive-fonts-recommended \
      texlive-lang-spanish texlive-publishers

En Windows o macOS basta con una instalación completa de TeX Live o MiKTeX.

**Contenido de la carpeta `PFC/FORM-TL-03/`:**

- `main.tex` y `main.pdf`: informe y PDF compilado.
- `referencias.bib`: referencias en estilo IEEE.
- `modelos/`: fuente editable del modelo de casos de uso
  (`casos_de_uso.mdj`), elaborada en StarUML 8.1.0.
- `figuras/`: `diagrama-cu.png`, diagrama exportado desde StarUML y usado en
  el informe.

**Evidencias:** este taller no incluye entrevistas, audios ni consentimientos,
por lo que no hay evidencias privadas ni manifiesto. El modelo parte de los
requisitos de la práctica PE-U2 y del alcance de la entrega 1 del PFC.

**Uso de IA:** se declara en la sección de declaración de uso de IA del
informe.

# PLAZO DE ENTREGA GA-SUM-03 (PE-U2)

## Cierre ampliado: sábado 5 de diciembre de 2026, 23:59

El cierre original era el sábado 05 de diciembre de 2026 a las 00:00. La
actividad se extendió hasta el sábado 5 de diciembre de 2026 a las 23:59.
Se evalúa el contenido del repositorio hasta ese momento.

## Cómo clonar el repositorio

    git clone https://github.com/JulexyLlerena/ISR401-BFLM.git
    cd ISR401-BFLM

Todo lo necesario para regenerar cada PDF está dentro del repositorio. No se
requiere ningún archivo externo.

## Cómo compilar GA-SUM-03 (PE-U2)

Práctica experimental de elicitación y análisis de requisitos de ISR-401
(Unidad 2), caso Sistema de Gestión del Gimnasio Universitario. Grupo BFLM.

**Plazo:** cierre original el sábado 28 de noviembre de 2026 a las 23:59,
ampliado hasta el sábado 5 de diciembre de 2026 a las 23:59.

- Carpeta: `PE-U2/`
- Archivo principal: `PE-U2/main.tex`
- Compilador: pdfLaTeX (en Overleaf, menú Compiler → pdfLaTeX)
- Bibliografía: BibTeX con estilo IEEE (`IEEEtran`), archivo
  `PE-U2/referencias.bib`
- Paquetes usados: inputenc, fontenc, babel (spanish, es-tabla), helvet,
  geometry, enumitem, booktabs, tabularx, xltabular, graphicx, xcolor
  (opción table), float, url, setspace, fancyhdr, amssymb, makecell,
  seqsplit, hyperref
- Figuras: el diagrama de clases se carga desde
  `PE-U2/figuras/modelo_conceptual.pdf`.

**En local (después de clonar):**

    cd PE-U2
    pdflatex main.tex
    bibtex main
    pdflatex main.tex
    pdflatex main.tex

El orden es obligatorio: la primera pasada genera las citas, BibTeX arma la
bibliografía y las dos últimas resuelven referencias cruzadas, índices y
numeración de tablas. El resultado es `PE-U2/main.pdf`.

**En Overleaf:** importar el repositorio o subirlo como proyecto,
seleccionar `PE-U2/main.tex` como archivo principal, elegir el compilador
pdfLaTeX y pulsar Recompile.

**Dependencias en Ubuntu o Debian:**

    sudo apt install texlive-latex-base texlive-latex-recommended \
      texlive-latex-extra texlive-fonts-recommended \
      texlive-lang-spanish texlive-publishers

En Windows o macOS basta con una instalación completa de TeX Live o MiKTeX.

**Contenido de la carpeta `PE-U2/`:**

- `main.tex` y `main.pdf`: informe y PDF compilado.
- `referencias.bib`: referencias en estilo IEEE.
- `evidencias/`: transcripciones anonimizadas (`E2-UTEQFIT-P02.md` y
  `E3-UTEQFIT-P03.md`), consentimientos anonimizados
  (`cnInformado_Anonimizado_UTEQFIT-P02.pdf` y
  `cnInformado_Anonimizado_UTEQFIT-P03.pdf`), `instrumento-kano.pdf`,
  `resumen-respuestas-kano.pdf` y `MANIFIESTO.md`.
- `modelos/`: fuente editable del modelo conceptual
  (`modelo_conceptual.drawio`).
- `datos/`: respuestas crudas del cuestionario Kano
  (`respuestas_kano.csv`).
- `figuras/`: `modelo_conceptual.pdf`, usado en el informe.

**Evidencias:** los consentimientos firmados y los audios de las entrevistas
no están en este repositorio. Se guardan en una carpeta institucional privada
(cuenta @uteq.edu.ec) compartida con el docente. En el repositorio solo hay
versiones anonimizadas de los consentimientos. El manifiesto con nombre de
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
