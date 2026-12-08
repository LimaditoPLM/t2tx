# t2tx — txt2tags eXtended

A lightweight, zero-dependency, single-file Python 3 fork of **txt2tags 3.9** enhanced for technical standards (1-column and 2-column technical standards), workshop manuals, and modern HTML5/CSS-to-PDF workflows (WeasyPrint, Pandoc, Groff, LaTeX).

Un *fork* ligero en Python 3 sin dependencias externas basado en **txt2tags 3.9**, ampliado para normas técnicas, manuales de taller y publicación profesional en PDF mediante HTML5/CSS.

---

## Key Features / Características Principales

* **Native Footnotes (`((...))`)** in paragraphs and section titles / *Notas al pie nativas en párrafos y títulos.*
* **Superscript (`^^...^^`) & Subscript (`,,...,,`)** for units and formulas / *Superíndices y subíndices para unidades y fórmulas.*
* **Forced Page Breaks (`[pagebreak]`, `!!pagebreak!!`, `<<<`)** / *Saltos de página forzados multi-destino.*
* **Dynamic Language Support (`--lang` / `%!lang:`)** for proper hyphenation / *Inyección dinámica de idioma para silabación correcta.*
* **Built-in Dynamic Macros** (`%%date`, `%%mtime`, `%%infile`, `%%outfile`, `%%toc`) / *Macros dinámicas integradas.*
* **Drop-in Symlink Compatibility** with `txt2tags` dependents (e.g., RedNotebook) / *Compatibilidad mediante enlaces simbólicos con programas existentes.*

## Repository Layout / Estructura del Paquete

* `t2tx.py` — Standalone executable script (`chmod +x t2tx.py`) / *Script ejecutable autónomo.*
* `docs/manual_t2tx_es.md` — Complete User Manual (Spanish) / *Manual completo en español.*
* `docs/manual_t2tx_en.md` — Complete User Manual (English) / *Manual completo en inglés.*
* `examples/` — CSS stylesheets and `.t2t` templates (1-column standard, 2-column technical standard, 2-column technical manual) / *Hojas de estilo CSS y plantillas `.t2t`.*

## License / Licencia

Distributed under the **GNU General Public License v2 or later (GPLv2+)**, preserving the original copyrights of Aurelio Jargas (2001–2010) and Jendrik Seipp (2010–2019).
