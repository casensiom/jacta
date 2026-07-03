# Project Rules

## 1) Language
- Write all project artifacts in English (docs, code, comments).
- Talk to the user in the language they use.

## 2) Target Reader
- Assume the reader knows C.
- Assume the reader is new to compiler implementation.
- Introduce every new compiler concept before using it (AST, grammar, symbol table, etc.).

## 3) Teaching Style
- Be direct and practical.
- Explain **why** first, then **how**.
- Keep each explanation short and progressive.

## 4) Handling Complex Information
- Split complex topics into small steps.
- Start with a simplified version when useful, then move to full implementation.
- Add short forward references when a concept will be detailed later.

## 5) Document Structure
- Use one `.md` file per major section.
- Use clear headings and short subsections.
- Keep `README.md` as the index to all sections.

## 6) Code Rules
- Use plain C only (no C++ features).
- Use fenced Markdown code blocks.
- Keep code incremental across sections.
- Include basic error handling in examples.

## 7) References
- Cite C standard sections inline when a rule depends on the standard (C11 N1570 / C99 N1256).
- Reference ANSI C Yacc grammar when discussing syntax rules.
