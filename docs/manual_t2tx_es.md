# Manual Completo de Usuario — t2tx (txt2tags eXtended)

**Versión:** 1.0 (Basado en `txt2tags` 3.9)  
**Licencia:** GNU General Public License v2 o posterior (GPLv2+)  
**Lenguaje:** Python 3 (sin dependencias externas obligatorias)

---

## 1. Introducción

`t2tx` (*txt2tags eXtended*) es una distribución extendida de `txt2tags` 3.9 diseñada para la redacción de documentación técnica, normas industriales (normas de 1 y 2 columnas) y manuales editoriales de taller, manteniendo retrocompatibilidad completa con la sintaxis clásica `.t2t` y con herramientas existentes como **RedNotebook**.

### Novedades principales respecto a `txt2tags` 3.9
* **Notas al pie nativas (`((...))`):** Soporte integrado en el cuerpo del documento y dentro de los títulos, con renderizado nativo en LaTeX, ConTeXt, DocBook, Lout, AsciiDoc, DokuWiki, MoinMoin y MediaWiki, y bloque numerado automático al pie en HTML, Markdown, Groff (`man`), PmWiki, SGML y texto plano.
* **Superíndices y subíndices (`^^...^^` y `,,...,,`):** Soporte nativo para unidades técnicas ($	ext{g/m}^2$), fórmulas químicas ($	ext{H}_2	ext{O}$) y referencias.
* **Saltos de página forzados (`[pagebreak]`, `!!pagebreak!!`, `<<<`):** Control explícito de paginación para salida HTML/CSS (WeasyPrint), LaTeX, ConTeXt, DocBook, Lout, Groff y Markdown.
* **Inyección dinámica de idioma (`--lang` y `%!lang:`):** Configuración del idioma del documento en HTML (`<html lang="es">`), DocBook (`<article lang="es">`), ConTeXt (`\mainlanguage[es]`) y Lout (`@InitialLanguage { Spanish }`), corrigiendo la separación en sílabas en PDF.
* **Macros dinámicas nativas (`MacroMaster`):** Restaura `%%date`, `%%mtime`, `%%infile`, `%%outfile` y `%%toc` tanto en encabezados como en el cuerpo del documento.

---

## 2. Instalación de `t2tx` y Compatibilidad mediante Symlinks

### 2.1. Instalación en Linux / macOS / BSD

1. Copia el ejecutable `t2tx.py` a un directorio incluido en tu variable `PATH`:
   ```bash
   sudo install -m 755 t2tx.py /usr/local/bin/t2tx
   ```
   *(O en tu directorio de usuario sin permisos de administrador)*:
   ```bash
   mkdir -p ~/.local/bin
   install -m 755 t2tx.py ~/.local/bin/t2tx
   ```
2. Verifica la instalación:
   ```bash
   t2tx --version
   ```

### 2.2. Compatibilidad con programas existentes mediante enlaces simbólicos (*Symlinks*)

Aplicaciones como **RedNotebook** invocan el comando `txt2tags` (o importan el módulo Python `txt2tags`) para exportar diarios a HTML, LaTeX o texto plano. Para que puedan aprovechar `t2tx` sin romper su funcionamiento ni entrar en conflicto con paquetes del sistema:

* **Si no tienes `txt2tags` instalado desde los repositorios:**
  ```bash
  sudo ln -s /usr/local/bin/t2tx /usr/local/bin/txt2tags
  ```
* **Si ya tienes instalado el paquete oficial `/usr/bin/txt2tags`:**
  Al crear el enlace en `/usr/local/bin/txt2tags`, este tendrá prioridad sobre `/usr/bin/txt2tags` en la mayoría de las distribuciones Linux sin sobrescribir los archivos gestionados por `apt` o `pacman`. Para revertirlo en cualquier momento basta con ejecutar `sudo rm /usr/local/bin/txt2tags`.
* **Como módulo de Python (opcional):**
  ```bash
  sudo ln -s /usr/local/bin/t2tx /usr/local/lib/python3/dist-packages/txt2tags.py
  ```

### 2.3. Instalación en Windows

1. Copia `t2tx.py` en una carpeta fija, por ejemplo `C:\Tools\t2tx\t2tx.py`.
2. Añade `C:\Tools\t2tx` a la variable de entorno `PATH` del sistema.
3. Opcionalmente, crea un lanzador `t2tx.bat` en la misma carpeta:
   ```bat
   @echo off
   python "%~dp0t2tx.py" %*
   ```

---

## 3. Instalación de Software Complementario

`t2tx` funciona únicamente con la biblioteca estándar de **Python 3**, pero para convertir los archivos generados (HTML, Markdown, Groff o LaTeX) a **PDF profesional** se recomienda instalar las siguientes herramientas según tu flujo de trabajo:

### 3.1. Debian / Ubuntu / antiX / Linux Mint
```bash
# Python 3 (requisito base)
sudo apt update && sudo apt install -y python3

# Flujo recomendado ligero: HTML + CSS -> PDF con WeasyPrint
sudo apt install -y weasyprint fonts-liberation

# Alternativa ultraligera sin navegador ni LaTeX: Groff (pdfroff) y Pandoc
sudo apt install -y pandoc groff

# Flujo académico tradicional con LaTeX (opcional, mayor consumo de disco)
sudo apt install -y texlive-latex-base texlive-latex-recommended texlive-lang-spanish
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
* **Python 3:** Descargar desde [python.org](https://www.python.org/downloads/) marcando *"Add Python to PATH"*.
* **WeasyPrint:** Instalar mediante `pip install weasyprint` (requiere las bibliotecas GTK3 runtime en Windows; ver documentación oficial de WeasyPrint).
* **Pandoc:** Instalar mediante `winget install JohnMacFarlane.Pandoc`.

---

## 4. Estructura de un Documento `.t2t`

Todo documento `t2tx` se divide en tres áreas secuenciales:

1. **Área de Encabezado (líneas 1 a 3):**
   * Línea 1: Título del documento (`%(HEADER1)s`).
   * Línea 2: Subtítulo o autor (`%(HEADER2)s`).
   * Línea 3: Fecha o código de revisión (`%(HEADER3)s`).
   *(Si la línea 1 está en blanco, el documento se procesa sin encabezado).*
2. **Área de Configuración (opcional):** Líneas que comienzan con `%!clave: valor` inmediatamente debajo del encabezado.
3. **Área de Cuerpo:** El contenido del documento a partir de la primera línea válida que no sea directiva de configuración.

---

## 5. Opciones de Línea de Comandos y Directivas

```bash
t2tx [OPCIONES] archivo.t2t
```

| Opción CLI | Directiva equivalente | Descripción |
| :--- | :--- | :--- |
| `-t, --target=TIPO` | `%!target: html` | Formato de salida (`html`, `tex`, `md`, `man`, `ctx`, `dbk`, `lout`, `adoc`, `doku`, `wiki`, `txt`, etc.). |
| `-i, --infile=ARCH` | — | Archivo de entrada (`-` para `STDIN`). |
| `-o, --outfile=ARCH` | — | Archivo de salida (`-` para `STDOUT`). |
| `--style=ARCH` | `%!style: estilo.css` | Hoja de estilo CSS (en HTML) o paquete `.sty` (en LaTeX). Admite múltiples hojas. |
| `--lang=IDIOMA` | `%!lang: es` | Código de idioma ISO (`es`, `en`, `fr`, `pt-BR`, etc.). |
| `--toc` | `%!options: --toc` | Genera automáticamente la tabla de contenidos. |
| `-n, --enum-title` | `%!options: -n` | Numera automáticamente todos los títulos (`1.`, `1.1.`, `1.1.1.`). |
| `-H, --no-headers` | `%!options: -H` | Omite la cabecera y el pie de plantilla (ideal para fragmentos). |
| `-C, --config-file=F` | `%!includeconf: f.t2t` | Carga directivas desde un archivo de configuración externo. |
| `--no-rc` | — | Ignora el archivo de configuración global `~/.txt2tagsrc`. |

---

## 6. Sintaxis de Marcado y Extensiones

### 6.1. Títulos y Secciones
* **No numerados:** `= Nivel 1 =` hasta `===== Nivel 5 =====`
* **Numerados:** `+ Nivel 1 +` hasta `+++++ Nivel 5 +++++`
* **Anclas explícitas:** `= Introducción =[intro]`
* **Notas al pie en títulos:** `= Alcance =((Aplicable a ensayos de laboratorio.))`

### 6.2. Formato en Línea
* **Negrita:** `**texto**`
* **Cursiva:** `//texto//`
* **Subrayado:** `__texto__`
* **Tachado:** `--texto--`
* **Monoespaciado (código):** `` ``código`` ``
* **Superíndice (extensión):** `m^^2^^` → m<sup>2</sup>
* **Subíndice (extensión):** `H,,2,,O` → H<sub>2</sub>O
* **Nota al pie (extensión):** `Texto principal((Texto de la nota al pie)).`

### 6.3. Bloques, Listas y Tablas
* **Párrafos:** Separados por una o más líneas en blanco.
* **Citas textuales:** Líneas indentadas con tabulador (`	`).
* **Bloques literales (Verbatim):** Delimitados por `` ``` `` al inicio y al final de línea.
* **Listas con viñetas:** `- Elemento` (cerrar lista con **dos líneas en blanco**).
* **Listas numeradas:** `+ Elemento`
* **Listas de definición:** `: Término` seguido de la definición en la línea siguiente.
* **Tablas:**
  * Sin borde: `| Celda 1 | Celda 2`
  * Con borde completo: `| Celda 1 | Celda 2 |`
  * Fila de cabecera: `|| Columna 1 | Columna 2 |`
  * Alineación por celda: espacios alrededor (`|  centrado  |`, `|  derecha |`).
* **Líneas horizontales:** `--------------------` (fina) y `====================` (gruesa).
* **Saltos de página forzados (extensión):** `[pagebreak]`, `!!pagebreak!!` o `<<<` en una línea independiente.

---

## 7. Macros Dinámicas Integradas

Las macros se expanden automáticamente en el encabezado y en el cuerpo (excepto dentro de bloques literales `` ``...`` `` o `` ``` ``):

| Macro | Descripción | Ejemplo de salida |
| :--- | :--- | :--- |
| `%%date` | Fecha actual en formato `YYYYMMDD`. | `20261208` |
| `%%date(%d/%m/%Y)` | Fecha actual con formato `strftime`. | `08/12/2026` |
| `%%mtime(%Y-%m-%d)` | Fecha de última modificación del archivo fuente. | `2026-12-08` |
| `%%infile` | Nombre del archivo fuente (`%f`). | `manual.t2t` |
| `%%infile(%n)` | Nombre del archivo fuente sin extensión. | `manual` |
| `%%infile(%p)` | Ruta absoluta del archivo fuente. | `/home/usuario/docs/manual.t2t` |
| `%%outfile` | Nombre del archivo de salida (`%f`). | `manual.html` |
| `%%toc` | Inserta la tabla de contenidos en la posición deseada. | *(Índice estructurado)* |

---

## 8. Flujo Recomendado para PDF con WeasyPrint

```bash
# 1. Convertir .t2t a HTML5 con idioma español y hoja de estilos CSS
t2tx -t html --lang es --style manual-2col.css -i plantilla_manual_2col.t2t -o salida.html

# 2. Renderizar el HTML/CSS a PDF editorial de alta calidad
weasyprint salida.html salida.pdf
```
