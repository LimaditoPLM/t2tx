# Complete User Manual — `t2tx` (txt2tags eXtended)

**Version:** 3.9-t2tx (Based on `txt2tags` 3.9)  
**License:** GNU General Public License v2 or later (GPLv2+)  
**Language:** Python 3 (zero mandatory third-party dependencies)

---

## 1. Introduction

`t2tx` (*txt2tags eXtended*) is an extended fork of `txt2tags` 3.9 tailored for technical documentation, industrial standards (1-column and 2-column technical standards), and workshop manuals, while preserving full backward compatibility with classic `.t2t` files and existing tools such as **RedNotebook**.

### Key Additions over `txt2tags` 3.9
* **Native Footnotes (`((...))`):** Supported both inline in body text and inside section headings, exporting natively to LaTeX, ConTeXt, DocBook, Lout, AsciiDoc, DokuWiki, MoinMoin, and MediaWiki, and generating an automatic numbered footnote section in HTML, Markdown, Groff (`man`), PmWiki, SGML, and plain text.
* **Superscript and Subscript (`^^...^^` and `,,...,,`):** Native markup for engineering units ($	ext{g/m}^2$), chemical formulas ($	ext{H}_2	ext{O}$), and citations.
* **Forced Page Breaks (`[pagebreak]`, `!!pagebreak!!`, `<<<`):** Explicit pagination control across HTML/CSS (WeasyPrint), LaTeX, ConTeXt, DocBook, Lout, Groff, and Markdown.
* **Dynamic Language Injection (`--lang` and `%!lang:`):** Sets the document language attribute in HTML (`<html lang="en">`), DocBook (`<article lang="en">`), ConTeXt (`\mainlanguage[en]`), and Lout (`@InitialLanguage { English }`), ensuring accurate dictionary-based hyphenation in PDFs.
* **Built-in Dynamic Macros (`MacroMaster`):** Restores native `%%date`, `%%mtime`, `%%infile`, `%%outfile`, and `%%toc` expansion in both headers and body text.

---

## 2. Installing `t2tx` and Symlink Compatibility

### 2.1. Installation on Linux / macOS / BSD

1. Install `t2tx.py` into a directory in your `PATH`:
   ```bash
   sudo install -m 755 t2tx.py /usr/local/bin/t2tx
   ```
   *(Or for a single user without root privileges)*:
   ```bash
   mkdir -p ~/.local/bin
   install -m 755 t2tx.py ~/.local/bin/t2tx
   ```
2. Verify the installation:
   ```bash
   t2tx --version
   ```

### 2.2. Preserving Compatibility via Symbolic Links (*Symlinks*)

Applications such as **RedNotebook** invoke the `txt2tags` command (or import the `txt2tags` Python module) to export journals to HTML, LaTeX, or plain text. You can safely route those calls to `t2tx` without breaking existing packages:

* **If `txt2tags` is not installed from distribution repositories:**
  ```bash
  sudo ln -s /usr/local/bin/t2tx /usr/local/bin/txt2tags
  ```
* **If `/usr/bin/txt2tags` is already installed via your package manager:**
  Placing the symlink in `/usr/local/bin/txt2tags` gives it higher `PATH` precedence over `/usr/bin/txt2tags` on most Linux distributions without touching package-managed files. To revert, simply run `sudo rm /usr/local/bin/txt2tags`.
* **As a Python module (optional):**
  ```bash
  sudo ln -s /usr/local/bin/t2tx /usr/local/lib/python3/dist-packages/txt2tags.py
  ```

### 2.3. Installation on Windows

1. Copy `t2tx.py` to a permanent directory such as `C:\Tools\t2tx\t2tx.py`.
2. Add `C:\Tools\t2tx` to your system `PATH` environment variable.
3. Optionally, create a wrapper batch file `t2tx.bat` in the same folder:
   ```bat
   @echo off
   python "%~dp0t2tx.py" %*
   ```

---

## 3. Installing Complementary Software

`t2tx` requires only the **Python 3** standard library. To convert the generated markup (HTML, Markdown, Groff, or LaTeX) into **publication-grade PDFs**, install the recommended backend tools for your operating system:

### 3.1. Debian / Ubuntu / antiX / Linux Mint
```bash
# Python 3 (core requirement)
sudo apt update && sudo apt install -y python3

# Recommended lightweight workflow: HTML + CSS -> PDF via WeasyPrint
sudo apt install -y weasyprint fonts-liberation

# Ultra-lightweight alternative (no browser or LaTeX required): Groff & Pandoc
sudo apt install -y pandoc groff

# Traditional LaTeX workflow (optional, larger disk footprint)
sudo apt install -y texlive-latex-base texlive-latex-recommended
```

### 3.2. Fedora / RHEL / Rocky Linux
```bash
sudo dnf install -y python3 weasyprint liberation-sans-fonts pandoc groff
```

### 3.3. Arch Linux
```bash
sudo pacman -S python python-weasyprint ttf-liberation pandoc groff
```

### 3.4. macOS (Homebrew)
```bash
brew install python weasyprint pandoc groff
```

### 3.5. Windows
* **Python 3:** Download from [python.org](https://www.python.org/downloads/) and check *"Add Python to PATH"*.
* **WeasyPrint:** Install via `pip install weasyprint` (requires the GTK3 runtime libraries on Windows; see the official WeasyPrint documentation).
* **Pandoc:** Install via `winget install JohnMacFarlane.Pandoc`.

---

## 4. Document Structure (`.t2t`)

Every `t2tx` source file consists of three sequential areas:

1. **Header Area (lines 1 to 3):**
   * Line 1: Document Title (`%(HEADER1)s`).
   * Line 2: Subtitle or Author (`%(HEADER2)s`).
   * Line 3: Date or Revision Code (`%(HEADER3)s`).
   *(Leave line 1 blank to omit the document header).*
2. **Configuration Area (optional):** Lines starting with `%!key: value` immediately following the header.
3. **Body Area:** Document content starting at the first non-configuration line.

---

## 5. Command-Line Options & Directives

```bash
t2tx [OPTIONS] file.t2t
```

| CLI Option | Config Directive | Description |
| :--- | :--- | :--- |
| `-t, --target=TYPE` | `%!target: html` | Output format (`html`, `tex`, `md`, `man`, `ctx`, `dbk`, `lout`, `adoc`, `doku`, `wiki`, `txt`, etc.). |
| `-i, --infile=FILE` | — | Input file (`-` for `STDIN`). |
| `-o, --outfile=FILE` | — | Output file (`-` for `STDOUT`). |
| `--style=FILE` | `%!style: style.css` | CSS stylesheet (HTML) or `.sty` package (LaTeX). Supports multiple stylesheets. |
| `--lang=LANG` | `%!lang: en` | ISO language code (`en`, `es`, `fr`, `pt-BR`, etc.). |
| `--toc` | `%!options: --toc` | Automatically generate a Table of Contents. |
| `-n, --enum-title` | `%!options: -n` | Automatically number all section headings (`1.`, `1.1.`, `1.1.1.`). |
| `-H, --no-headers` | `%!options: -H` | Suppress header and footer templates (useful for embeddable snippets). |
| `-C, --config-file=F` | `%!includeconf: f.t2t` | Load directives from an external configuration file. |
| `--no-rc` | — | Ignore the global user configuration file (`~/.txt2tagsrc`). |

---

## 6. Markup Syntax & Extensions

### 6.1. Headings
* **Unnumbered:** `= Level 1 =` through `===== Level 5 =====`
* **Numbered:** `+ Level 1 +` through `+++++ Level 5 +++++`
* **Explicit Anchors:** `= Introduction =[intro]`
* **Footnotes in Headings:** `= Scope =((Applicable to laboratory test procedures.))`

### 6.2. Inline Formatting
* **Bold:** `**text**`
* **Italic:** `//text//`
* **Underline:** `__text__`
* **Strikethrough:** `--text--`
* **Monospace (Code):** `` ``code`` ``
* **Superscript (extension):** `m^^2^^` → m<sup>2</sup>
* **Subscript (extension):** `H,,2,,O` → H<sub>2</sub>O
* **Footnote (extension):** `Main text((Footnote text)).`

### 6.3. Blocks, Lists & Tables
* **Paragraphs:** Separated by one or more blank lines.
* **Blockquotes:** Lines indented with a tab character (`	`).
* **Verbatim Blocks:** Fenced by `` ``` `` on its own line at start and end.
* **Bulleted Lists:** `- Item` (close lists with **two consecutive blank lines**).
* **Numbered Lists:** `+ Item`
* **Definition Lists:** `: Term` followed by the definition on the next line.
* **Tables:**
  * Borderless: `| Cell 1 | Cell 2`
  * Full border: `| Cell 1 | Cell 2 |`
  * Header row: `|| Column 1 | Column 2 |`
  * Cell alignment: padding spaces (`|  centered  |`, `|  right |`).
* **Horizontal Rules:** `--------------------` (thin) and `====================` (thick).
* **Forced Page Breaks (extension):** `[pagebreak]`, `!!pagebreak!!`, or `<<<` on a standalone line.

---

## 7. Built-in Dynamic Macros

Macros expand automatically in headers and body text (while remaining untouched inside literal code spans `` ``...`` `` or verbatim blocks `` ``` ``):

| Macro | Description | Sample Output |
| :--- | :--- | :--- |
| `%%date` | Current date in `YYYYMMDD` format. | `20261208` |
| `%%date(%Y-%m-%d)` | Current date formatted with `strftime`. | `2026-12-08` |
| `%%mtime(%Y-%m-%d)` | Last modification date of the source file. | `2026-12-08` |
| `%%infile` | Source filename (`%f`). | `manual.t2t` |
| `%%infile(%n)` | Source filename without extension. | `manual` |
| `%%infile(%p)` | Full absolute path of the source file. | `/home/user/docs/manual.t2t` |
| `%%outfile` | Output filename (`%f`). | `manual.html` |
| `%%toc` | Places the Table of Contents at the macro location. | *(Structured TOC)* |

---

## 8. Recommended HTML + WeasyPrint PDF Workflow

```bash
# 1. Convert .t2t to HTML5 with language metadata and CSS stylesheet
t2tx -t html --lang en --style manual-2col.css -i plantilla_manual_2col.t2t -o output.html

# 2. Render HTML/CSS to publication-grade PDF
weasyprint output.html output.pdf
```
