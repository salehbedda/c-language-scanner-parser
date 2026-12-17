# C Language Scanner & Grammar Parser

Two educational compiler-design tools implemented in Python: a graphical lexical analyzer for a subset of C syntax and a command-line recursive-descent parser for restricted grammars.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-blue)

## Overview

The project demonstrates two foundational stages of compiler design. The scanner identifies tokens in source text; the parser demonstrates top-down syntax analysis with user-defined production rules. They are separate programs, not an integrated C compiler.

## Components

| Component | File | Features |
| --- | --- | --- |
| Lexical analyzer | [Scanner.py](Scanner.py) | Token classification, comment extraction, plain-text and color-coded output in a Tkinter GUI |
| Grammar parser | [prser.py](prser.py) | Grammar validation, recursive descent, rule backtracking, string acceptance/rejection and a textual parse tree |

### Architecture

```mermaid
flowchart TD
    subgraph Scanner
        A["C source text"] --> B["Comment removal"]
        B --> C["Token recognition and classification"]
        C --> D["Token list and colored output"]
    end
    subgraph Parser
        E["User-defined grammar and input string"] --> F["Grammar checks"]
        F --> G["Recursive-descent matching"]
        G --> H["Accepted / rejected"]
        G --> I["Parse tree on acceptance"]
    end
```

## Getting started

Requires Python 3 and a desktop environment with Tkinter support for the scanner. Both programs use the Python standard library; no pip dependencies are required. On systems without Tkinter, install the appropriate OS package (for example, `python3-tk` on Debian/Ubuntu).

```bash
git clone https://github.com/salehbedda/C-Language-Scanner---A-Lexical-Analyzer.git
cd C-Language-Scanner---A-Lexical-Analyzer
```

### 1. Lexical analyzer

```bash
python Scanner.py
```

Paste a C code fragment into the input area and select **Scan Code**.

Example input:

```c
int count = 10;
printf("Hello");
```

The scanner recognizes tokens such as keywords, identifiers, integers, decimal numbers, operators, separators, string and character literals, selected library function names, and selected preprocessor directives. It also extracts single-line and multiline comments.

### 2. Grammar parser

```bash
python prser.py
```

Enter two production alternatives for each of the fixed non-terminals `S` and `B`, then provide a string to check. Rules must start with a terminal; empty rules and alternatives with the same initial symbol are rejected.

Example grammar (enter only the right-hand side when prompted):

```text
S -> aB | b
B -> c  | d
```

Example strings expected to be accepted: `ac`, `ad`, `b`. Example string expected to be rejected: `ae`. On acceptance, the program displays the applied rules as a textual parse tree.

## Limitations

- The scanner supports a subset of C tokens rather than a complete C language specification.
- Comment stripping is regex-based and is not aware of quoted literals. Escaped quotes, extended numeric formats and some compound operators require further work.
- The parser handles single-character grammar symbols and two fixed non-terminals with two alternatives each; it does not parse the scanner's token stream or implement the full C grammar.
- Automated tests and end-to-end execution verification are pending. The usage examples are derived from static inspection of the original code.

## Author

Saleh Gamal Bedda · [GitHub](https://github.com/salehbedda) · [LinkedIn](https://www.linkedin.com/in/salehbedda/)
