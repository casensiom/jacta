# Pipeline Walkthrough (Tokenizer → Preprocessor → Structures → Parser → Codegen → Link)

This section connects all previous sections with one small, realistic input program.

Why this matters:

- each previous section explained one compiler stage in isolation,
- now we verify the full end-to-end flow,
- we can check if stage outputs are coherent with each other.

---

## 8.1 Input program

We use macro-based function generation so the preprocessor has meaningful work to do.

```c
#define MAKE_ADD(TYPE)            \
TYPE add_##TYPE(TYPE a, TYPE b) { \
    return (a + b);               \
}

MAKE_ADD(int)
MAKE_ADD(float)

int main(void) {
    int   x = add_int(3, 4);
    float y = add_float(1.5f, 2.5f);
    return x;
}
```

### Important preprocessor note

`##` is the **token-pasting operator**: it merges two preprocessing tokens into one token (C11 N1570, §6.10.3.3).

- `add_##TYPE` with `TYPE=int` becomes `add_int`
- `add_##TYPE` with `TYPE=float` becomes `add_float`

---

## 8.2 Tokenizer output (high-level)

Before preprocessing, the tokenizer emits a plain token stream.

Concept reminder:

- a **token** is one lexical unit (`identifier`, `number`, punctuator, etc.),
- numbers like `1.5f` are still `pp-number` at this stage (C11 N1570, §6.4.8).

Selected tokens (shortened):

| # | Kind | Spelling |
|---|---|---|
| 1 | `TKN_ID` | `define` |
| 2 | `TKN_ID` | `MAKE_ADD` |
| 3 | `TKN_PUNCT` | `(` |
| 4 | `TKN_ID` | `TYPE` |
| 5 | `TKN_PUNCT` | `)` |
| 6 | `TKN_ID` | `TYPE` |
| 7 | `TKN_ID` | `add_` |
| 8 | `TKN_PUNCT` | `##` |
| 9 | `TKN_ID` | `TYPE` |
| … | … | … |
| n | `TKN_NUM` | `1.5f` |
| n+1 | `TKN_NUM` | `2.5f` |

The list is **NULL-terminated**: consumers iterate while `tok != NULL`. No sentinel EOF token is emitted.

Why this is correct:

- macro syntax is still visible,
- no expansion has happened yet,
- all later stages consume this normalized token representation.

---

## 8.3 Preprocessor expansion

Concept reminder:

- the **preprocessor** rewrites tokens before grammar parsing,
- function-like macro calls substitute parameters,
- `##` pastes adjacent tokens and then the result is rescanned.

Macro definition:

```c
#define MAKE_ADD(TYPE)            \
TYPE add_##TYPE(TYPE a, TYPE b) { \
    return (a + b);               \
}
```

Expansion examples:

```c
MAKE_ADD(int)
```

becomes

```c
int add_int(int a, int b) {
    return (a + b);
}
```

and

```c
MAKE_ADD(float)
```

becomes

```c
float add_float(float a, float b) {
    return (a + b);
}
```

Final preprocessed translation unit (relevant part):

```c
int add_int(int a, int b) {
    return (a + b);
}

float add_float(float a, float b) {
    return (a + b);
}

int main(void) {
    int   x = add_int(3, 4);
    float y = add_float(1.5f, 2.5f);
    return x;
}
```

---

## 8.4 Information structures snapshot

Concept reminder:

- the **symbol table** tracks names and scope,
- the **type model** describes function signatures and variable types,
- this data is used by parser side-effects and later semantic/codegen logic.

After parsing declarations, a simplified symbol snapshot looks like:

```text
Scope depth 0 (file scope)
  add_int   : function(int, int) -> int
  add_float : function(float, float) -> float
  main      : function(void) -> int

Scope depth 1 (inside main)
  x         : int
  y         : float
```

This confirms coherence between macro-generated declarations and type structures.

---

## 8.5 Parser output (AST excerpt)

Concept reminder:

- the **AST (Abstract Syntax Tree)** captures structure, not source formatting,
- parser rules come from C grammar (C11 N1570 Annex A; practical ANSI Yacc grammar reference).

One possible AST rendering:

```text
TRANSLATION_UNIT
  FUNCTION_DEFINITION name=add_int ret=int
    PARAM a:int
    PARAM b:int
    COMPOUND_STMT
      RETURN_STMT
        BINARY_EXPR '+'
          IDENT a
          IDENT b

  FUNCTION_DEFINITION name=add_float ret=float
    PARAM a:float
    PARAM b:float
    COMPOUND_STMT
      RETURN_STMT
        BINARY_EXPR '+'
          IDENT a
          IDENT b

  FUNCTION_DEFINITION name=main ret=int
    PARAM_LIST (void)
    COMPOUND_STMT
      DECL_STMT x:int
        CALL add_int
          INT_LITERAL 3
          INT_LITERAL 4
      DECL_STMT y:float
        CALL add_float
          FLOAT_LITERAL 1.5f
          FLOAT_LITERAL 2.5f
      RETURN_STMT
        IDENT x
```

The key teaching point: macro-generated functions are now indistinguishable from handwritten functions.

---

## 8.6 Code generation notes (ARM64)

`add_int` can be lowered with integer argument/return registers (`w0`, `w1`, return in `w0`) under AAPCS64 assumptions.

Illustrative output:

```asm
    .text
    .global _add_int
_add_int:
    add w0, w0, w1
    ret
```

For `add_float`, a complete backend would use floating-point argument/return registers (`s0`, `s1`) and FP arithmetic (`fadd`).

Illustrative target form:

```asm
    .text
    .global _add_float
_add_float:
    fadd s0, s0, s1
    ret
```

If your current backend only supports integer arithmetic, keep `add_float` as a planned extension and emit a clear diagnostic when unsupported FP lowering is encountered.

---

## 8.7 Link step and symbol check

Practical flow (same strategy as section 7):

```bash
clang -c out.s -o out.o
clang out.o -o out
nm out | grep 'add_\|main'
```

Expected symbols include:

- `add_int`
- `add_float`
- `main`

This validates that preprocessing-generated names survive all the way to the linked binary.

---

## 8.8 Coherence checklist for this walkthrough

- Tokenizer kept macro tokens intact before preprocessing.
- Preprocessor correctly expanded function-like macro and applied `##`.
- Information structures captured both generated function signatures.
- Parser produced normal function-definition AST nodes.
- Codegen mapping is straightforward for `int`; `float` is clearly identified as backend capability-dependent.
- Linker stage observes final symbols exactly as generated by macro expansion.

That is the core goal of this section: demonstrate one consistent story across the complete pipeline.
