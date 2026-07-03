# JACTA — Just Another Compiler Tutorial for Anyone

A step-by-step guide to implementing a complete C11 compiler in plain C.

## About this project

This project is a didactic document that walks the reader through building a fully functional C11 compiler from scratch, written entirely in plain C. It covers every phase of the compilation pipeline, from reading source text to generating machine code.

The target audience is C programmers who understand what a compiler does at a high level but have never built one. Every internal concept (ASTs, grammars, symbol tables, parser strategies, and code generation trade-offs) is introduced and explained as it becomes relevant.

The first code generation backend targets **ARM64**. The backend layer is target-independent so future targets (x86_64, riscv64, etc.) can be added without redesigning the full pipeline.

## Sections

### 1. Utility Libraries
Before implementing the compiler itself, we build a small set of internal tools used across all stages. These utilities are optional and replaceable, so readers can skip this section if they already have alternatives.

- **Dynamic Array**: Dynamic arrays for storing generic data.
- **File I/O**: Utilities to read and write files.
- **Logger**: Diagnostics and error reporting helpers.
- Document: [`01-utility-libraries.md`](01-utility-libraries.md)

### 2. Tokenizer
The tokenizer converts raw source text into a sequence of tokens with clear type classification. This is the first stage where source code becomes structured compiler input.

- Token data structures and token types.
- Reading source files into token streams.
- Handling whitespace, comments, and lexical errors.
- Document: [`02-tokenizer.md`](02-tokenizer.md)

### 3. Preprocessor
This stage processes preprocessor directives and generates translation units ready for parsing.

- `#include` handling and file expansion.
- Macro definition and expansion (`#define`).
- Conditional compilation (`#if`, `#ifdef`, `#ifndef`, etc.).
- Document: [`03-preprocessor.md`](03-preprocessor.md)

### 4. Information Structures
Before parsing and code generation, we need clear internal representations for semantic information.

- Type representation.
- Symbol tables.
- Scope tracking.
- Function and variable metadata.
- Document: [`04-information-structures.md`](04-information-structures.md)

### 5. Parser
This stage defines how C11 grammar rules are recognized and transformed into a usable internal representation.

- Grammar mapping strategy.
- AST node model.
- Parsing declarations, statements, and expressions.
- Syntax error reporting and recovery strategy.
- Document: [`05-parser.md`](05-parser.md)

### 6. Code Generation
Here we transform parsed and validated program structures into target architecture output.

- Instruction selection.
- Register and stack usage strategy.
- Assembly emission.
- First backend: ARM64, with a target-independent backend interface.
- Document: [`06-codegen.md`](06-codegen.md)

### 7. Linker
This section explains how compilation outputs are combined into a final executable.

- Object files and symbol resolution.
- Relocation basics.
- Final binary creation workflow.
- Practical strategy: generate `.s` in our compiler, then delegate assemble+link to `cc`/`clang`.
- Document: [`07-linker.md`](07-linker.md)

### 8. Pipeline Walkthrough
This section runs one complete source example through all implemented stages so readers can verify end-to-end coherence.

- Input program using macro-generated functions via token pasting (`##`).
- Tokenizer view of raw lexical stream before macro expansion.
- Preprocessor expansion result and generated function names.
- Information structures snapshot (types, symbols, scopes).
- AST excerpt after parsing.
- ARM64 codegen notes (`int` path implemented, `float` path as explicit extension).
- Link command flow and symbol verification.
- Document: [`08-pipeline-walkthrough.md`](08-pipeline-walkthrough.md)

## References
- [C11 Standard Draft (N1570)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf)
- [C99 Standard Draft (N1256)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1256.pdf)
- [ANSI C Yacc Grammar](https://www.quut.com/c/ANSI-C-grammar-y.html)