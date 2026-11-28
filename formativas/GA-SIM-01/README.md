# GA-SIM-01 · Simulación: priorización y negociación entre roles

Ingeniería de Requerimientos (ISR-401) · UTEQ · Grupo BFLM

## Integrantes y responsables

| Integrante | Archivo |
|---|---|
| Monserrate Ochoa Erick Ariel | `main.tex`, `secciones/fundamento.tex`, `referencias.bib`, `README.md` |
| Basurto Anchaguano Jordan Steven | `secciones/moscow.tex` |
| Fuertes Calvo Landy Lorena | `secciones/votacion.tex` |
| Llerena Abril Angelina Julexy | `secciones/conflictos.tex` |

## Estructura

```
formativas/GA-SIM-01/
├── main.tex            # archivo principal
├── referencias.bib     # referencias en estilo IEEE
├── README.md
├── main.pdf            # PDF compilado
└── secciones/
    ├── fundamento.tex
    ├── moscow.tex
    ├── votacion.tex
    └── conflictos.tex
```

## Compilación

- **Compilador:** `pdflatex` con `bibtex`
- **Archivo principal:** `main.tex`
- **Distribución:** TeX Live 2023 o superior, o MiKTeX

Desde la carpeta `formativas/GA-SIM-01/`, en este orden:

```
pdflatex main.tex
bibtex main
pdflatex main.tex
pdflatex main.tex
```

También se puede compilar con un solo comando:

```
latexmk -pdf main.tex
```

## Dependencias

Paquetes LaTeX: `inputenc`, `fontenc`, `babel` (idioma `spanish`), `lmodern`, `geometry`, `array`, `tabularx`, `longtable`, `booktabs`, `xcolor`, `fancyhdr`, `xurl`, `hyperref`.
Estilo bibliográfico: `IEEEtran.bst`.

En TeX Live se instalan con los paquetes `texlive-latex-extra`, `texlive-lang-spanish` y `texlive-publishers`. MiKTeX los descarga automáticamente en la primera compilación.
