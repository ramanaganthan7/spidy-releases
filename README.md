<p align="center">
  <img src="spidy-logo.svg" alt="Spidy Logo" width="160"/>
</p>

<h1 align="center">Spidy Language</h1>

<p align="center">
  <b>A compiled programming language. Easy like Python. Fast like C. Built for everyone.</b>
</p>

<p align="center">
  <a href="https://spidy-lang.vercel.app">Website</a> •
  <a href="https://spidy-lang.vercel.app/docs">Docs</a> •
  <a href="https://github.com/ramanaganthan7/spidy-releases/releases/latest">Download</a> •
  <a href="https://linkedin.com/in/ramanaganthans">Author</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.0-E62429?style=flat-square"/>
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11-1A3A6E?style=flat-square"/>
  <img src="https://img.shields.io/badge/no%20setup%20needed-just%20install-4CAF50?style=flat-square"/>
</p>

---

## Download

| Version | File | Platform |
|---------|------|----------|
| v1.0.0 | [spidy-setup-v1.0.0.exe](https://github.com/ramanaganthan7/spidy-releases/releases/latest) | Windows 10/11 (64-bit) |

> **No extra software needed.** Just download, install, and start coding.

---

## What is Spidy?

Spidy is a compiled programming language with clean, web-inspired keywords and English-like syntax. It compiles to native machine code via Rust and Clang/LLVM — giving it near-C performance with Python-level readability.

```spidy
## Hello World
web name = "World"
spidy says "Hello, {name}!"

## For loop
swing i in 0..5:
    spidy says i

## Function
shoot greet(person):
    spidy says "Hey, welcome to Spidy!"
    spin 0

greet(name)

## If / Elif / Else
web age = 20
sense age >= 18:
    spidy says "Adult coder"
orsense age >= 13:
    spidy says "Teen coder"
nosense:
    spidy says "Young coder"
```

---

## Architecture

<p align="center">
  <img src="architecture.svg" alt="Spidy Architecture" width="700"/>
</p>

---

## What's Included in the Installer

| Component | Description |
|-----------|-------------|
| **Spidy Compiler** | Compiles `.spidy` files to native binaries via Rust + Clang/LLVM |
| **Spidy IDE** | Desktop code editor powered by Monaco (same engine as VS Code) |
| **Built-in Interpreter** | Runs `.spidy` files instantly — no extra tools needed |
| **PATH setup** | Use `spidy` from any terminal automatically |
| **File association** | Double-click any `.spidy` file to open it in the IDE |

---

## Installation

1. Download **spidy-setup-v1.0.0.exe** from the [Releases](https://github.com/ramanaganthan7/spidy-releases/releases/latest) page
2. Run the installer (choose your install directory)
3. Launch **Spidy IDE** from your Desktop or Start Menu
4. Or open any terminal and type:

```bash
spidy run hello.spidy
```

---

## IDE Features

- **Monaco Editor** — VS Code-quality editing experience
- **Spidy syntax highlighting** — full keyword and string coloring
- **Autocomplete & snippets** — all keywords, loops, functions
- **One-click Run (F5)** — execute `.spidy` files and see output instantly
- **File operations** — New, Open, Save, Save As from menu or keyboard shortcuts
- **Spider-Man themed dark UI**

---

## Language Syntax Reference

| Keyword | Meaning | Example |
|---------|---------|---------|
| `spidy says` | Print output | `spidy says "Hello!"` |
| `spidy shouts` | Print uppercase | `spidy shouts "LOUD"` |
| `spidy whispers` | Debug print | `spidy whispers myVar` |
| `web` | Declare variable | `web x = 10` |
| `shoot` | Define function | `shoot add(a, b):` |
| `spin` | Return value | `spin a + b` |
| `swing` | For loop | `swing i in 0..10:` |
| `crawl` | While loop | `crawl x > 0:` |
| `sense` | If statement | `sense x > 5:` |
| `orsense` | Elif | `orsense x == 5:` |
| `nosense` | Else | `nosense:` |
| `trap` | Try block | `trap:` |
| `catch` | Catch errors | `catch:` |
| `villain` | Define class | `villain Animal:` |
| `symbiote` | Inherit class | `villain Dog symbiote Animal:` |

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (64-bit)
- **Storage:** ~150 MB
- **RAM:** 256 MB minimum
- **Clang/LLVM** *(optional)* — only needed for `spidy build` (native binary compilation). `spidy run` works without it.

---

## CLI Commands

```bash
spidy run   hello.spidy     # Run a Spidy file
spidy build hello.spidy     # Compile to native .exe (requires Clang)
spidy check hello.spidy     # Check for syntax errors
spidy version               # Show version info
```

---

## Links

- **Website:** [spidy-lang.vercel.app](https://spidy-lang.vercel.app)
- **Documentation:** [spidy-lang.vercel.app/docs](https://spidy-lang.vercel.app/docs)
- **Source code:** Private (contact author)

---

## Author

**Ramana Ganthan S**
[linkedin.com/in/ramanaganthans](https://linkedin.com/in/ramanaganthans)

---

<p align="center">
  Made with ❤️ by Ramana Ganthan S
</p>
