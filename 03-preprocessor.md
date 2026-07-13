# Preprocessor

The preprocessor is the stage between tokenization and parsing.

Input: a token stream produced by the tokenizer.
Output: a new token stream where directives and macros have already been applied.

Why this matters:

- the parser should read normal C tokens, not preprocessing directives,
- include expansion must happen before grammar parsing,
- conditional compilation decides which code exists for later stages.

As a reference point, this stage mainly corresponds to C11 translation phases around preprocessing behavior (C11 N1570, §5.1.1.2) and preprocessing directives (C11 N1570, §6.10).

## Scope for this project

This section will support the full directive set requested for the tutorial:

- `#include`
- `#define`
- `#undef`
- `#if`
- `#ifdef`
- `#ifndef`
- `#elif`
- `#else`
- `#endif`
- `#line`
- `#warning`
- `#error`
- `#pragma` (with explicit support for `#pragma once`)

### Practical simplifications (first implementation)

To keep implementation incremental and teachable:

- conditional `#if` expression evaluation starts with a simplified evaluator,
- macro lookup storage uses dynamic arrays (already implemented in section 1),
- non-`once` pragmas are accepted but treated as implementation-defined warnings,
- macro lookup optimization beyond array-based storage is deferred,
- full parser-level expression evaluator for all `#if` operators is deferred,
- full portability behavior for every vendor-specific pragma is deferred.

Later sections can extend behavior without changing the public model.

## Preprocessor concepts introduced now

Before implementing details, we define the core concepts used in upcoming sections.

### Directive

A directive is a preprocessing command that appears in a logical source line beginning with `#`.

Examples:

- `#define MAX 128`
- `#include "file.h"`
- `#ifdef DEBUG`

### Macro

A macro is a named token replacement rule.

- object-like: `#define MAX 128`
- function-like: `#define ADD(a,b) ((a) + (b))`

Macro expansion runs before parsing, so parser code never sees unexpanded macro identifiers in normal paths.

### Conditional scope

Conditional directives (`#if` / `#ifdef` / `#ifndef` and related `#elif` / `#else` / `#endif`) create nested decision blocks.

The preprocessor must track nesting state to know whether each token line is active or skipped.

### Include expansion

`#include` injects tokens from another file into the current translation unit.

This requires:

- include file search paths,
- tracking of already processed files for guard-like behavior,
- location updates so diagnostics still reference correct file/line.

## Preprocessor data model (first concrete design)

Why define this before the traversal model:

- every directive needs shared mutable state,
- macro expansion and conditional branches must see the same context,
- include handling needs global tracking across nested files,
- the main loop (shown next) references `Macro`, `PreprocessorState`, and helper functions — defining these first makes the loop immediately understandable.

In this tutorial version we use **dynamic arrays** from section 1 (`AC_ARRAY_DEFINE`) instead of hash maps.

### Core aliases and array types

```c
typedef File *FilePtr;
AC_ARRAY_DEFINE(FilePtr);

typedef const char *ConstCharPtr;
AC_ARRAY_DEFINE(ConstCharPtr);

typedef struct Macro Macro;
typedef Macro *MacroPtr;
AC_ARRAY_DEFINE(MacroPtr);

typedef struct ConditionScope ConditionScope;
AC_ARRAY_DEFINE(ConditionScope);
```

This keeps storage simple and fully consistent with the utility layer already introduced.

### `CompilerInfo`

`CompilerInfo` stores environment values used by predefined macros and diagnostics context.

```c
typedef struct CompilerInfo {
    const char *compiler_path;   /* executable path or configured name */
    const char *current_file;    /* current logical file for diagnostics */
    size_t current_line;         /* current logical line for diagnostics */
    const char *date_str;        /* for __DATE__ */
    const char *time_str;        /* for __TIME__ */
} CompilerInfo;
```

Predefined macro behavior is specified in C11 preprocessing rules (C11 N1570, §6.10.8).

### `ConditionScope`

A conditional block (`#if...#endif`) needs state about branch activity and structural validity.

```c
typedef struct ConditionScope {
    int parent_active;       /* outer level active? */
    int branch_active;       /* current branch active? */
    int branch_taken;        /* has any previous branch matched? */
    int else_seen;           /* was #else already used? */
} ConditionScope;
```

`ConditionScopeArray` works as a stack:

- push on `#if`, `#ifdef`, `#ifndef`,
- update top on `#elif` / `#else`,
- pop on `#endif`.

### `Macro`

A macro must represent both object-like and function-like forms.

```c
typedef struct Macro {
    int is_function;
    int is_variadic;

    Token *name;           /* macro identifier token; .next is ignored */
    TokenPtrArray params;  /* function-like only; one token per named parameter */

    /* replacement token sequence clone; NULL for empty macro body */
    Token *body;
} Macro;
```

Token ownership rules used by this model:

- `name` and `params[i]` point to identifier tokens copied from the directive input line. The directive line's token list is freed after processing, so these fields must point to cloned tokens (not the originals). This is done during `#define` parsing: the macro name and each parameter name are duplicated via `pp_token_clone`.
- `body` is a full clone of replacement tokens up to end-of-line,
- for empty replacement lists (`#define EMPTY`), `body == NULL`.

About token text fields:

- for tokens produced directly by tokenizer input, `.pos` points into `File` content,
- `.str` is reserved for synthesized tokens (for example, stringification `#` or token pasting `##`),
- when `.str` exists, `.pos` points to `.str`.

### `PreprocessorState`

This is the single source of truth for preprocessing operations:

```c
typedef struct PreprocessorState {
    FilePtrArray included;
    ConstCharPtrArray search_paths;
    ConditionScopeArray cond_scopes;
    MacroPtrArray macros;
    CompilerInfo info;
    Token *hideset_mark;            /* NULL if no expansion is in progress */
    TokenPtrArray hideset_disabled; /* macro name tokens disabled during current expansion */
} PreprocessorState;
```

Field responsibilities:

- `included`: files already processed (used by include control and `#pragma once`),
- `search_paths`: include lookup order,
- `cond_scopes`: conditional compilation stack,
- `macros`: active macro definitions,
- `info`: diagnostics and predefined macro context,
- `hideset_mark`: token boundary that ends the current expansion tree; when `cur` reaches it, the hide-set is cleared,
- `hideset_disabled`: array of macro name tokens that have been expanded within the current expansion tree; used to prevent recursive re-expansion.

### Macro lookup/update strategy (array-based)

With arrays, lookup is a linear scan over `macros`:

1. compare requested identifier with `macro->name` token text,
2. return first exact match,
3. if not found, macro is undefined.

Updates:

- `#define`: replace existing macro with same name, or append if absent,
- `#undef`: remove matching entry if present,
- predefined macros can be initialized during preprocessor setup.

This is not the fastest design, but it is easy to read and correct for the tutorial baseline.

### Helper functions needed by the traversal loop

These helpers are used by the main loop (shown in the next section). Defining them here avoids circular forward references.

#### `pp_macro_capture_args` (unified argument capture and cursor advancement)

This function captures the arguments of a function-like macro invocation and advances `cur` to the closing `)`. For object-like macros, it does nothing and returns an empty array.

```c
static TokenPtrArray pp_macro_capture_args(PreprocessorState *st, Macro *m, Token **cur) {
    TokenPtrArray args = {0};

    if (!m->is_function)
        return args;  /* object-like: no arguments to capture */

    /* advance past the macro name and the opening `(` */
    *cur = (*cur)->next;  /* skip past `(` */

    int depth = 0;
    TokenPtrArray current_arg = {0};
    AC_ARRAY_INIT(&current_arg);

    while (*cur) {
        if ((*cur)->kind == TK_LPAREN) {
            depth++;
            AC_ARRAY_PUSH(current_arg, *cur);
        } else if ((*cur)->kind == TK_RPAREN) {
            if (depth == 0) {
                /* end of argument list: close last argument */
                AC_ARRAY_PUSH(args, (Token *)current_arg.items);
                current_arg.items = NULL;
                current_arg.length = 0;
                return args;
            }
            depth--;
            AC_ARRAY_PUSH(current_arg, *cur);
        } else if ((*cur)->kind == TK_COMMA && depth == 0) {
            /* close current argument and start next */
            AC_ARRAY_PUSH(args, (Token *)current_arg.items);
            current_arg.items = NULL;
            current_arg.length = 0;
        } else {
            AC_ARRAY_PUSH(current_arg, *cur);
        }
        *cur = (*cur)->next;
    }

    /* unbalanced — caller should handle error */
    current_arg.items = NULL;
    return args;
}
```

For object-like macros, `*cur` stays unchanged (still points to the macro name token). For function-like macros, `*cur` ends up pointing to the closing `)`, so that `(*cur)->next` captures `rest` (the token after the entire invocation) correctly.

The returned `TokenPtrArray` holds the argument sequences, one entry per argument. Each entry is a `Token*` pointing to the first token of that argument's captured sequence; the sequence is terminated by a NULL sentinel added during capture.

#### Hide-set helpers (recursion guard)

These are used by the main loop to prevent infinite recursive macro expansion. The mechanism is marker-based: macro names are pushed onto `hideset_disabled`, and when the cursor reaches `hideset_mark`, the entire tree is considered finished and the hide-set is cleared.

```c
/* Returns 1 if m->name is in the hideset_disabled array. */
static int macro_name_is_disabled(PreprocessorState *st, Macro *m) {
    int found;
    AC_ARRAY_FIND(st->hideset_disabled, m->name, eq_token_name, found);
    return found;
}

/* Pushes m->name onto hideset_disabled and sets the mark on first call. */
static void macro_name_set_disabled(PreprocessorState *st, Macro *m, Token *rest) {
    if (!st->hideset_mark)
        st->hideset_mark = rest;
    AC_ARRAY_PUSH(st->hideset_disabled, m->name);
}
```

Where `eq_token_name` compares two `Token *` by their identifier text:
```c
static int eq_token_name(Token *a, Token *b) {
    return ((a->len == b->len) && strncmp(a->pos, b->pos, a->len));
}
```

## Token stream traversal model

### Why this model is needed

Before explaining each directive and expansion rule, we need to understand **how the preprocessor moves through tokens**. All the operations described later (macro expansion, directive handling, include loading) happen inside a single traversal loop. Understanding this loop first makes every later section clearer.

### Two-list model

The preprocessor works with two distinct token lists:

- **ORIG** (original list): the input token stream. It starts as the tokenizer's output and can **grow** when macros expand or `#include` inserts new tokens.
- **CLONE** (output list): the result token stream being built for the parser. Only non-preprocessor tokens end up here. Directives and conditional-branch tokens never reach CLONE.

The preprocessor maintains a **cursor** that always advances forward through ORIG. It never backtracks or rewinds.

```
[ORIG ]  ──→  A ──→ B ──→ C ──→ D ──→ E ──→ F ──→ EOF
[CLONE]  ──→  (empty)
```

### The main loop

```c
Token *pp_traverse(PreprocessorState *st, Token *orig) {
    Token *clone_head = NULL;         /* start of output list */
    Token **clone_tail = &clone_head; /* pointer to end link */

    Token *cur = orig;

    while (cur && cur->kind != TK_EOF) {

        /* ----- 1) Check if we reached the end of an expansion tree ----- */
        if (cur == st->hideset_mark) {
            st->hideset_mark = NULL;
            st->hideset_disabled.length = 0;
        }

        /* ----- 2) Preprocessing directive? ----- */
        if (token_is_at_directive_start(cur)) {
            if (!pp_handle_directive(st, &cur)) {
                pp_token_list_free(clone_head);
                return NULL;           /* fatal preprocessing error */
            }
            continue;
        }

        /* ----- 3) Macro invocation (with hide-set check)? ----- */
        Macro *m = NULL;
        if (token_is_identifier(cur))
            m = macro_find(st, cur);

        if (m != NULL && !macro_name_is_disabled(st, m)) {
            /* capture arguments and advance cur to last token of invocation */
            TokenPtrArray args = pp_macro_capture_args(st, m, &cur);
            Token *rest = cur->next;

            macro_name_set_disabled(st, m, rest);

            Token *expansion = pp_expand_macro(st, m, args);

            if (expansion) {
                Token *last = expansion;
                while (last->next) last = last->next;
                last->next = rest;
                cur->next = expansion;
            }

            cur = cur->next;
            continue;
        }

        /* ----- 4) Normal token: clone to CLONE ----- */
        *clone_tail = pp_token_clone(cur);
        clone_tail = &(*clone_tail)->next;
        cur = cur->next;
    }

    /* cleanup in case EOF was reached before the mark */
    st->hideset_mark = NULL;
    st->hideset_disabled.length = 0;

    return clone_head;
}
```

Every line in this loop follows the same rule: **advance cur and let the next iteration decide what to do**. This is what makes the model simple — there is no recursion at the traversal level.

Key points about the macro invocation step:

- **`pp_macro_capture_args`**: for object-like macros, `cur` stays unchanged (still on the macro name token). For function-like macros, `cur` advances to the closing `)`, and the function returns a `TokenPtrArray` with the captured argument sequences.
- **`rest = cur->next`**: after `pp_macro_capture_args`, `cur` points to the last token of the invocation (the macro name for object-like, the closing `)` for function-like). So `cur->next` correctly captures the token after the entire invocation.
- **`macro_name_is_disabled`**: checks if `m->name` appears in `st->hideset_disabled` (textual comparison).
- **`macro_name_set_disabled`**: pushes `m->name` onto `hideset_disabled` and sets `hideset_mark` on the first call of the expansion.

### Walk-through examples

#### Normal token (clone to CLONE)

```
Before:
[ORIG ]  ──→ ... ──→ X ──→ Y ──→ ...
                      ↑
                    cur
[CLONE]  ──→ ... ──→ A

After:
[ORIG ]  ──→ ... ──→ X ──→ Y ──→ ...
                             ↑
                           cur
[CLONE]  ──→ ... ──→ A ──→ X
```

`X` is appended to CLONE. The cursor advances to `Y`.

#### Macro expansion (insert into ORIG)

Start: cursor on `C`, which matches an object-like macro `C → W X Y Z`.

```
[ORIG ]  ──→ A ──→ B ──→ C ──→ D ──→ E ──→ F ──→ EOF
                           ↑
                         cur
[CLONE]  ──→ A ──→ B
```

Step 1: `pp_macro_capture_args` for an object-like macro leaves `cur` unchanged (still on `C`).

Step 2: expand macro `C`, producing `W ──→ X ──→ Y ──→ Z` (a linked list).

Step 3: splice into ORIG after `C`:

```
[ORIG ]  ──→ A ──→ B ──→ C ──→ W ──→ X ──→ Y ──→ Z ──→ D ──→ E ──→ F ──→ EOF
                           ↑
                         cur
```

Step 4: advance `cur = cur->next`:

```
[ORIG ]  ──→ A ──→ B ──→ C ──→ W ──→ X ──→ Y ──→ Z ──→ D ──→ E ──→ F ──→ EOF
                                  ↑
                                cur
```

Now, on next iteration, `W` is processed. If `W` is also a macro, it expands in the same way — no separate rescan pass needed. This is **expansion-on-advance**: rescan happens naturally because the cursor walks through the newly inserted tokens.

#### `#include` (load and inject)

```
Before:
[ORIG ]  ──→ ... ──→ #include "header.h" ──→ D ──→ ...
                      ↑
                    cur
```

Step 1: `pp_handle_directive` detects `#include`, resolves the file, tokenizes and preprocesses it recursively:

```
Loaded tokens: H1 ──→ H2 ──→ H3 ──→ EOF_incl
```

Step 2: insert the preprocessed tokens into ORIG **after** the include directive line, positioning `cur` to the first inserted token:

```
[ORIG ]  ──→ ... ──→ #include "header.h" ──→ H1 ──→ H2 ──→ H3 ──→ D ──→ ...
                                               ↑
                                             cur
```

The directive itself stays in ORIG but is never cloned to CLONE — the main loop advances past it on the next iteration. The inserted tokens (`H1`, `H2`, `H3`) are processed normally by subsequent iterations.

#### Recursion guard in action (hide-set marker walk-through)

Suppose we have:

```c
#define A B
#define B A
```

And the original token stream starts with `A`:

```
[ORIG ]  ──→ A ──→ D ──→ EOF
[CLONE]  ──→  (empty)
```

**Iteration 1**: `cur` at `A`. `A` is a macro. `macro_name_is_disabled` returns 0 (hide-set is empty).

- `pp_macro_capture_args(st, m_A, &cur)`: `A` is object-like, so `cur` stays on `A`.
- `rest = cur->next` → `rest = D`.
- `macro_name_set_disabled(st, m_A, D)`: since `hideset_mark` is NULL, set `hideset_mark = D`.
- Push `A`'s name onto `hideset_disabled`.
- Expand `A` → produces `B`.
- Splice `B` into ORIG after `A`, `cur` advances to `B`.

```
[ORIG ]  ──→ A ──→ B ──→ D ──→ EOF
                    ↑
                  cur
State: hideset_mark = D, hideset_disabled = [A]
```

**Iteration 2**: `cur` at `B`. Not at `hideset_mark` (B != D). `B` is a macro.

- `macro_name_is_disabled(st, m_B)`: `B` not in `[A]`, returns 0.
- `macro_name_set_disabled(st, m_B, D)`: `hideset_mark` is already set (D), so no change.
- Push `B`'s name onto `hideset_disabled`.
- Expand `B` → produces `A`.
- Splice `A` into ORIG after `B`, `cur` advances to new `A`.

```
[ORIG ]  ──→ A ──→ B ──→ A ──→ D ──→ EOF
                           ↑
                         cur
State: hideset_mark = D, hideset_disabled = [A, B]
```

**Iteration 3**: `cur` at the new `A`. Not at `hideset_mark` (A != D). `A` is a macro.

- `macro_name_is_disabled(st, m_A)`: `A` is in `[A, B]`, returns 1.
- `A` is **not expanded**. It is cloned to CLONE as a normal identifier.
- `cur` advances to `D`.

```
[ORIG ]  ──→ A ──→ B ──→ A ──→ D ──→ EOF
                                  ↑
                                cur
[CLONE]  ──→ A
State: hideset_mark = D, hideset_disabled = [A, B]
```

**Iteration 4**: `cur == D == hideset_mark`. The hide-set is cleared:

```
State: hideset_mark = NULL, hideset_disabled = []
```

`D` is not a macro, so it is cloned to CLONE and the loop continues normally.

Final output: `A` (the `A` that `B` expanded to, stopped by the hide-set).

This is exactly the correct behavior: `A` is only expanded once, `B` once, and the second `A` produced by `B`'s expansion is treated as a normal identifier.

#### Inactive conditional branch (skip, no clone)

```
#if 0
int dead;
#endif
int alive;
```

When `#if 0` marks the branch inactive:
- `int` `dead` `;` are consumed from ORIG (cursor advances) but **not** cloned to CLONE,
- `#endif` is handled by the conditional logic (pops the scope),
- `int` `alive` `;` is cloned normally.

The conditional stack tracking happens inside `pp_handle_directive`. The main loop does not need special case logic for inactive branches — the directive handler simply advances `cur` past them.

### Summary of cursor behavior

| Token kind | ORIG | CLONE | Cursor advance |
|---|---|---|---|
| Normal token | Unchanged | Cloned | 1 position |
| Macro invocation | Expansion inserted after macro name | Unchanged | To last token of invocation (object-like: name; function-like: closing `)`) |
| `#define` / `#undef` | Consumed | Unchanged | Past directive line |
| `#include` | File tokens inserted after directive | Unchanged | First included token |
| Conditional directive | Consumed; scope state updated | Unchanged | Past directive line |
| Inactive branch tokens | Consumed | Unchanged | Past each token |
| Other directive (`#line`, etc.) | Consumed; state updated | Unchanged | Past directive line |

### Why ORIG grows instead of using a separate output queue

Inserting macro expansions back into ORIG simplifies the model in several ways:

1. **Rescan is automatic**: the cursor naturally walks through expanded tokens. There is no separate "rescan phase" or recursion beyond the macro expansion frame itself.
2. **Nested includes work**: loading a header inserts its tokens into ORIG at the current position, and the cursor processes them immediately. When the included file ends, the cursor reaches the next token after the `#include`.
3. **Single-list memory management**: all temporary nodes (expansion replacements, included-file tokens) live on the same ORIG list. When preprocessing finishes, a single `pp_token_list_free(orig)` releases every node at once — no need to track multiple independent lists for each expansion or include operation.

This design avoids maintaining multiple token queues or explicit rescan logic at the traversal level.

## `#define` and `#undef` directive model

Why this comes next:

- all later steps (`#if`, `#ifdef`, macro expansion) depend on correct macro state,
- these two directives define the lifecycle of entries in `PreprocessorState.macros`.

Reference: macro replacement and undefinition are specified in C11 preprocessing directives (C11 N1570, §6.10.3).

### Directive detection precondition

`#define` / `#undef` are handled only when:

1. current line is active in conditional scope,
2. `#` appears at logical line start,
3. next token is identifier `define` or `undef`.

If a directive appears in an inactive branch, tokens are skipped until end-of-line (except conditional-control directives handled by scope logic).

### Parsing `#define`

Input form:

- object-like: `#define NAME replacement...`
- function-like: `#define NAME(arg1, arg2, ...) replacement...`

Parsing steps:

1. Read macro name token (`Token *name`). Must be identifier. The name token is cloned so its lifetime extends beyond the directive line.
2. Detect function-like form only if `(` appears immediately after name (no whitespace split at directive level).
3. If function-like:
   - parse parameter identifiers into `TokenPtrArray params`, cloning each parameter name token,
   - detect trailing `...` and set `is_variadic = 1`,
   - reject malformed parameter list with diagnostic.
4. Clone replacement tokens from current position to logical end-of-line into a new linked list (`body`).
5. If replacement list is empty, set `body = NULL`.
6. Build `Macro` object and insert/replace in `state->macros`.

### Parsing `#undef`

Input form:

- `#undef NAME`

Parsing steps:

1. Read next token as macro identifier.
2. If not identifier, emit error diagnostic.
3. Remove matching macro entry from `state->macros` if present.
4. If not present, directive is a no-op.
5. Require end-of-line after identifier (extra tokens can be warned or rejected by strict mode).

### Insert/replace/remove algorithm in array table

Since `macros` is an array, operations are explicit and deterministic.

#### Insert or replace (`#define`)

1. Linear scan for existing macro with same name token text.
2. If found:
   - destroy old macro-owned allocations (`params`, cloned `body`, synthesized `.str`),
   - replace pointer with new `Macro*`.
3. If not found: append new `Macro*` to `MacroPtrArray`.

#### Remove (`#undef`)

1. Linear scan for macro by name.
2. If found:
   - destroy macro-owned allocations,
   - remove array slot (shift left to keep compact storage).
3. If absent: return success (no-op behavior).

### Ownership and lifetime summary

- `name` and `params[i]` own their token data (cloned during `#define` parsing),
- `body` is owning memory (full cloned token list),
- cloned tokens with synthesized text must release `.str`,
- replacing or removing a macro must free all owning fields before dropping pointer.

### Minimal pseudocode

```c
int pp_handle_define(PreprocessorState *st, Token *line) {
    Macro *m = parse_define_macro(line);
    if (!m) return 0;

    ssize_t idx = macro_find_index(st->macros, m->name);
    if (idx >= 0) {
        macro_destroy(st->macros.items[idx]);
        st->macros.items[idx] = m;
    } else {
        AC_ARRAY_PUSH(st->macros, m);
    }
    return 1;
}

int pp_handle_undef(PreprocessorState *st, Token *line) {
    Token *name = parse_undef_name(line);
    if (!name) return 0;

    ssize_t idx = macro_find_index(st->macros, name);
    if (idx < 0) return 1; /* no-op */

    macro_destroy(st->macros.items[idx]);
    AC_ARRAY_REMOVE(st->macros, (size_t)idx);
    return 1;
}
```

## Object-like macro expansion model

Why this step matters:

- object-like replacement is the base case of macro expansion,
- function-like expansion, `#`, and `##` all build on the same rescan mechanics.

Reference: macro replacement processing rules are defined in C11 (C11 N1570, §6.10.3.1).

### What is expanded in this step

This substep handles only object-like macros:

- candidate token is an identifier,
- matching macro has `is_function == 0`,
- replacement uses macro `body` cloned at definition time.

Function-like macros are intentionally deferred to the next section.

### Expansion entry conditions

For each token in active source stream:

1. Token kind is identifier.
2. Macro with same name exists in `state->macros`.
3. Macro is object-like.
4. Macro name is not currently disabled by recursion guard.

If any condition fails, emit token unchanged.

### Recursion guard (hide-set via ORIG cursor mark)

The main loop (described in the [Token stream traversal model](#token-stream-traversal-model)) handles the hide-set mechanism. The expansion function itself does not manage it.

Summary of the mechanism (already detailed in the main loop section):

- Before expanding a macro, the main loop pushes its name onto `st->hideset_disabled`.
- The first expansion in a tree sets `st->hideset_mark` to the token after the current invocation (`rest`).
- When the cursor reaches `hideset_mark`, the hide-set is cleared.
- Any macro whose name is in `hideset_disabled` is skipped (cloned without expansion).

### Replacement + rescan algorithm (how it connects to the traversal model)

In the main loop, when a macro invocation is detected, the loop calls `pp_expand_macro` (which wraps expansion) and **inserts the result into ORIG after the current token**. This means the rescan happens naturally as the cursor advances through the new tokens.

Within a single expansion frame:

1. Clone `macro->body` into a fresh token list for this expansion use.
2. If `body == NULL`, expansion yields no tokens.
3. Remove trailing sentinel EOF from temporary replacement sequence.
4. Rescan replacement tokens left-to-right, expanding any nested macros that are not disabled by the hide-set. This is done by a helper function `pp_rescan_object_like`, which walks the cloned replacement tokens and, for each identifier token, checks if it matches an object-like macro that is not disabled. If it does, that token is further expanded recursively (with hide-set checking via the same mechanism).
5. Return the resulting token sequence to the main loop, which splices it into ORIG.

Why clone again at expansion time:

- each expansion use needs independent `.next` rewiring,
- later passes (function-like substitution, `#`, `##`) may rewrite token text,
- shared mutable token nodes would cause aliasing bugs.

### Practical limits and diagnostics

To keep behavior safe:

- enforce maximum expansion depth (for example 256),
- if limit is exceeded, emit diagnostic and stop preprocessing,
- preserve token location metadata so diagnostics still point to useful source positions.

### The `pp_expand_macro` helper

The expansion work is split between the main loop (hide-set management + ORIG insertion) and a lean `pp_expand_macro` that only clones, substitutes, and rescans:

```c
Token *pp_expand_macro(PreprocessorState *st, Macro *m, TokenPtrArray args) {
    Token *rep = clone_macro_body(m->body); /* may be NULL */
    if (!rep) return NULL;

    rep = drop_trailing_eof(rep);

    /* For function-like: apply parameter substitution and paste/stringify */
    if (m->is_function) {
        rep = substitute_macro_params(m, args, rep);
        /* pp_apply_stringify and pp_apply_token_paste would also be called here */
    }

    return pp_rescan_object_like(st, rep);
}
```

The `pp_rescan_object_like` helper walks the expansion tokens and recursively expands any nested object-like macros that are not disabled. It uses the same hide-set check that the main loop uses (via `macro_name_is_disabled`). Practical implementation detail: since this rescan runs inside a single expansion frame, and the hide-set is managed at the main-loop level via `hideset_mark`, the rescan helper should apply recursive expansion only for macros whose names are not in `hideset_disabled`. The hide-set mark ensures that once the cursor (in the main loop) passes the entire expansion tree, the disable list is reset for subsequent tokens.

### Example

Definitions:

```c
#define SIZE 128
#define NAME SIZE
```

Input tokens:

```c
int a[NAME];
```

Expansion result after rescan:

```c
int a[128];
```

## Function-like macro expansion model

Why this step matters:

- function-like macros introduce argument parsing and substitution,
- variadic behavior depends on correct argument boundary detection,
- this enables practical macros used in real headers and codebases.

Reference: function-like replacement semantics are defined in C11 (C11 N1570, §6.10.3.1).

### What qualifies as a function-like invocation

An identifier token `X` is expanded as function-like macro only if:

1. `X` matches a macro with `is_function != 0`,
2. next preprocessing token is `(`,
3. `X` is not disabled by current recursion guard.

If `(` is not present immediately as the next token, `X` is emitted unchanged.

### Argument capture algorithm

Goal: split invocation arguments while respecting nested parentheses.

Input form:

```c
F(arg0, arg1, nested(a, b), ...)
```

Algorithm: `pp_macro_capture_args` (defined in the [Helper functions](#pp_macro_capture_args-unified-argument-capture-and-cursor-advancement) section) does both jobs at once: it captures the argument token sequences and advances `cur` to the closing `)`. The steps are:

1. Starting from the token after the macro name token, consume opening `(`.
2. Initialize `depth = 0` and start first argument buffer.
3. For each token until matching closing `)` at `depth == 0`:
   - if token is `(`, increment `depth` and append token,
   - if token is `)` and `depth > 0`, decrement `depth` and append token,
   - if token is `,` and `depth == 0`, close current argument and start next,
   - otherwise append token to current argument.
4. On final `)` at `depth == 0`, close last argument and end capture.
5. Return the `TokenPtrArray` containing all captured argument sequences.

Diagnostics:

- missing closing `)` -> preprocessing error,
- too few/far too many arguments (non-variadic) -> preprocessing error,
- variadic macros accept extra arguments in variadic tail.

### Parameter substitution model

Given captured arguments (`args`) and macro definition (`params`, `is_variadic`, `body`):

1. Clone macro `body` for this invocation.
2. Walk cloned body tokens left-to-right.
3. When body token matches a named parameter token text:
   - substitute with corresponding captured argument token sequence.
4. For variadic macros, substitute `__VA_ARGS__` with joined variadic argument sequence.
5. Tokens not matching parameters are copied unchanged.

Result is a new token list that is then rescanned for further macro expansion.

After parameter substitution and rescan, the result is returned to the main loop (see [Token stream traversal model](#token-stream-traversal-model)), which splices it into ORIG after the current token. This is the same insertion pattern used for object-like macros.

### Variadic argument mapping

Example:

```c
#define LOG(fmt, ...) printf(fmt, __VA_ARGS__)
```

- named parameter count = `params.length` (here `1` => `fmt`),
- invocation arguments at index `>= params.length` belong to variadic tail,
- if no variadic tail is provided, `__VA_ARGS__` expands to empty token sequence.

### Interaction with recursion guard and rescan

Function-like expansion uses the same hide-set mechanism as object-like expansion, but the hide-set check and push are done by the **main loop** (via `macro_name_is_disabled` / `macro_name_set_disabled`) rather than inside the expansion function itself. The main loop calls `pp_expand_macro` only after verifying the macro is not disabled.

The `pp_macro_capture_args` helper advances `cur` past the entire function-like invocation (including the `(args...)` part) before the main loop sets the hide-set and splices the expansion. This ensures `rest` points to the correct token after the closing `)`.

### Minimal pseudocode

The expansion body for function-like macros is the same `pp_expand_macro` shown in the object-like section — the main loop handles hide-set, `pp_macro_capture_args` captures arguments and advances the cursor, and `pp_expand_macro` only clones the body, substitutes parameters, and rescans:

```c
Token *pp_expand_macro(PreprocessorState *st, Macro *m, TokenPtrArray args) {
    Token *rep = clone_macro_body(m->body);
    if (!rep) return NULL;

    rep = drop_trailing_eof(rep);

    /* For function-like: substitute parameters */
    if (m->is_function) {
        rep = substitute_macro_params(m, args, rep);
        /* pp_apply_stringify and pp_apply_token_paste also called here */
    }

    return pp_rescan_object_like(st, rep);
}
```

### Example

Definitions:

```c
#define MUL(a, b) ((a) * (b))
#define TWO 2
```

Input:

```c
int x = MUL(TWO + 1, 5);
```

After function-like substitution and rescan:

```c
int x = ((2 + 1) * (5));
```

Note: stringification (`#`) and token pasting (`##`) are documented in the next dedicated sections.

## Stringification (`#`) behavior

Why this matters:

- stringification is widely used in diagnostics and logging macros,
- it has special expansion order rules different from normal parameter substitution.

Reference: `#` replacement is defined in C11 macro replacement rules (C11 N1570, §6.10.3.2).

### Valid use

`#` is valid only inside a function-like macro replacement list, and only before a parameter name.

Example:

```c
#define STR(x) #x
```

Invalid forms (diagnostic required):

- `#` before non-parameter token,
- `#` in object-like macro body,
- malformed replacement sequence where `#` has no following token.

### Expansion order rule

For `#param`, the argument corresponding to `param` is **not macro-expanded first**.

Instead:

1. take original argument token sequence,
2. convert it to a string-literal token text,
3. normalize internal whitespace to single spaces,
4. escape `\` and `"` as needed for valid C string literal content.

This generated token should use synthesized storage (`token->str`), with `token->pos = token->str`.

### Minimal pseudocode

```c
Token *pp_stringify_argument(Token *arg_tokens) {
    char *raw = tokens_to_pp_text(arg_tokens);
    char *norm = normalize_pp_whitespace(raw);
    char *esc = escape_for_c_string(norm);
    char *lit = wrap_with_quotes(esc); /* "..." */

    return make_synth_token(TK_STRING_LITERAL, lit);
}
```

## Token pasting (`##`) behavior

Why this matters:

- token pasting is needed for identifier generation and low-level macro metaprogramming,
- correctness depends on strict ordering and token validity checks.

Reference: `##` replacement is defined in C11 macro replacement rules (C11 N1570, §6.10.3.3).

### Valid use

`##` is valid only in function-like macro replacement lists.

Constraints:

- it cannot appear at the beginning or end of replacement list,
- both left and right operands must exist after parameter substitution,
- result of paste must form a valid single preprocessing token.

If paste result is not a valid preprocessing token, emit preprocessing error.

### Expansion order rule

Within one function-like expansion frame:

1. substitute parameters in replacement list,
2. apply `#` stringification where present,
3. evaluate `##` concatenations left-to-right,
4. after all pasting is done, rescan resulting tokens for further macro expansion.

For `##`, operands coming from parameters use argument tokens **without pre-expanding the specific pasted operand first**; full rescan happens after paste stage.

### Paste mechanics

For each `left ## right` pair:

1. serialize `left` token text + `right` token text,
2. tokenize the concatenated text as one preprocessing token,
3. if exactly one token is produced, replace triple with that token,
4. otherwise emit diagnostic.

Generated pasted tokens are synthesized (`.str` owned by token).

### Minimal pseudocode

```c
int pp_apply_token_paste(Token **headp) {
    Token *prev = NULL;
    Token *cur = *headp;

    while (cur) {
        if (!token_is_paste_op(cur)) {
            prev = cur;
            cur = cur->next;
            continue;
        }

        if (!prev || !cur->next) {
            return pp_error("invalid ## placement", cur);
        }

        Token *right = cur->next;
        Token *after = right->next;

        char *txt = concat_token_text(prev, right);
        Token *one = tokenize_single_pp_token(txt);
        if (!one) {
            return pp_error("invalid token paste result", cur);
        }

        one->next = after;

        if (*headp == prev) {
            *headp = one;
        } else {
            Token *scan = *headp;
            while (scan && scan->next != prev) {
                scan = scan->next;
            }
            if (!scan) return pp_error("broken token chain", cur);
            scan->next = one;
        }

        prev = one;
        cur = after;
    }

    return 1;
}
```

### Examples

```c
#define STR(x) #x
#define JOIN(a,b) a##b

STR(hello   world)   // "hello world"
JOIN(my_, var)       // my_var
```

After paste/stringification stage, normal macro rescan continues.

## Conditional compilation model

Why this matters:

- preprocessing must decide which lines are active before parser stage,
- inactive branches still need structural validation (`#if` nesting must match),
- diagnostics quality depends on consistent branch-state tracking.

Reference: conditional inclusion directives are defined in C11 (C11 N1570, §6.10.1).

### Active-line rule

A non-conditional directive or normal token line is processed only when:

1. all parent conditional scopes are active,
2. current branch (top scope) is active.

If not active:

- skip normal token emission,
- skip non-conditional directives,
- still parse conditional-control directives to keep stack consistent.

### `ConditionScope` state transitions

Reminder of fields:

- `parent_active`: whether the outer scope is active,
- `branch_active`: whether the current branch is active,
- `branch_taken`: whether one branch in this block already matched,
- `else_seen`: whether `#else` already appeared.

Current effective activity:

```c
int pp_is_currently_active(const PreprocessorState *st) {
    if (st->cond_scopes.length == 0) return 1;
    return st->cond_scopes.items[st->cond_scopes.length - 1].branch_active;
}
```

### The `defined` operator

The `defined` operator is special because its argument **is not macro-expanded**, unlike other tokens in an `#if` expression. It can appear in two forms:

- `defined NAME`
- `defined(NAME)`

Both produce 1 if the named macro is currently defined (even if empty), and 0 otherwise.

The evaluation pipeline handles `defined` before macro-expanding the rest of the expression tokens (see next subsection). This ensures that `#if defined(MACRO)` checks the pre-expansion state of `MACRO`, which is the correct C11 behavior.

### Simplified `#if` expression evaluator (first implementation)

Why simplified first:

- we need deterministic behavior early,
- full preprocessor constant-expression grammar is larger and can be added later.

Supported now:

- integer literals,
- unary `!`,
- binary `&&`, `||`,
- equality `==`, `!=`,
- parenthesized subexpressions,
- `defined IDENT` and `defined(IDENT)`.

Out of scope for this first pass:

- full set of relational/comparison operators (`>`, `>=`, `<`, `<=`),
- shifts (`<<`, `>>`),
- ternary (`? :`),
- bitwise operators (`&`, `|`, `^`, `~`),
- character constants and `sizeof`-like forms.

Note: `==` and `!=` are supported, as listed above.

### Evaluation pipeline

1. Handle `defined` expressions: evaluate them and replace with `0` or `1` tokens. The operand of `defined` is **not** macro-expanded.
2. Macro-expand remaining expression tokens (except the `defined` operands already resolved).
3. Replace undefined identifiers with `0`.
4. Parse with small precedence parser (`!` > `==/!=` > `&&` > `||`).
5. Convert final value to boolean (`0` false, non-zero true).

If expression is malformed, emit preprocessing error and mark branch inactive.

### Minimal pseudocode

```c
int pp_eval_if_expr(PreprocessorState *st, Token *expr, int *out_value) {
    Token *resolved = pp_resolve_defined_exprs(st, expr);
    Token *expanded = pp_expand_condition_expr(st, resolved);
    if (!expanded) return 0;

    Token *norm = pp_replace_undefined_ident_with_zero(expanded);
    ParseResult r = pp_parse_cond_expr(norm);
    if (!r.ok) return 0;

    *out_value = (r.value != 0);
    return 1;
}
```

### Directive behavior in conditional blocks

#### `#if`

Behavior:

1. compute `outer_active` from outer scope,
2. evaluate expression to `cond` (0/1),
3. push new scope:
   - `parent_active = outer_active`,
   - `branch_active = outer_active && cond`,
   - `branch_taken = outer_active && cond`,
   - `else_seen = 0`.

#### `#ifdef`

Equivalent to `#if defined(NAME)`.

`cond = macro_exists(NAME)` and then same push logic as `#if`.

#### `#ifndef`

Equivalent to `#if !defined(NAME)`.

`cond = !macro_exists(NAME)` and then same push logic as `#if`.

#### `#elif`

Valid only when a matching open conditional scope exists and `else_seen == 0`.

Update top scope:

1. if `branch_taken` is already true -> `branch_active = 0`,
2. else evaluate expression to `cond`,
3. set `branch_active = outer_active && cond`,
4. if branch became active, set `branch_taken = 1`.

#### `#else`

Valid only once per scope.

Update top scope:

1. if `else_seen` already true -> error,
2. set `else_seen = 1`,
3. set `branch_active = outer_active && !branch_taken`,
4. set `branch_taken = 1` when `branch_active` is true.

#### `#endif`

Pop one `ConditionScope`.

If stack is empty, emit unmatched `#endif` error.

At end of preprocessing, non-empty stack is an error (missing `#endif`).

### Unified control-flow pseudocode

```c
int pp_handle_conditional_directive(PreprocessorState *st, Token *line) {
    DirectiveKind k = pp_parse_directive_kind(line);

    switch (k) {
    case PP_IF: {
        int cond = 0;
        if (!pp_eval_if_expr(st, directive_expr_tokens(line), &cond)) return 0;
        return pp_push_if_scope(st, cond);
    }
    case PP_IFDEF:
        return pp_push_if_scope(st, macro_exists(st, directive_ident(line)));
    case PP_IFNDEF:
        return pp_push_if_scope(st, !macro_exists(st, directive_ident(line)));
    case PP_ELIF:
        return pp_handle_elif(st, directive_expr_tokens(line));
    case PP_ELSE:
        return pp_handle_else(st);
    case PP_ENDIF:
        return pp_handle_endif(st);
    default:
        return 0;
    }
}
```

### Example

```c
#define DEBUG 1

#if defined(DEBUG) && DEBUG
int trace = 1;
#elif defined(TEST)
int trace = 2;
#else
int trace = 0;
#endif
```

Resulting active output tokens:

```c
int trace = 1;
```

## Directive handling map

This table defines the implementation intent for upcoming sections. It appears here (after conditional compilation, `#define`, `#undef`, and macro expansion have been explained) so the reader has enough context for each entry.

| Directive | Primary action | Notes |
|---|---|---|
| `#include` | Load file and inject tokens | Uses configured search paths |
| `#define` | Register macro | Object-like and function-like |
| `#undef` | Remove macro | No-op if macro does not exist |
| `#if` | Evaluate expression and push conditional scope | Simplified evaluator first |
| `#ifdef` | Branch on macro-defined check | Equivalent to `defined(name)` |
| `#ifndef` | Branch on macro-not-defined check | Negated `defined(name)` |
| `#elif` | Continue same conditional block | Only if previous branches failed |
| `#else` | Final branch in block | At most one `#else` |
| `#endif` | Pop conditional scope | Must match a previous open scope |
| `#line` | Override logical line/file for diagnostics | Basic support |
| `#warning` | Emit warning diagnostic | Build continues |
| `#error` | Emit error diagnostic and fail preprocessing | Build stops |
| `#pragma` | Handle implementation-specific behavior | Support `once`; warn for unknown |

## `#include` handling model

Why this matters:

- parser must receive one flattened translation unit token stream,
- include lookup order changes program meaning,
- diagnostics must still point to the original included file location.

Reference: include directives are defined in C11 (C11 N1570, §6.10.2).

### Supported include forms

- `#include "path.h"` (quote form)
- `#include <path.h>` (angle form)

Macro-expanded include operands can be added later. First pass uses direct header-name token parsing.

### Search path resolution strategy

For quote form (`"x.h"`):

1. try directory of current file,
2. then try each entry in `state->search_paths` order.

For angle form (`<x.h>`):

1. skip current file directory,
2. try `state->search_paths` in order.

On first existing readable file, stop and load it.
If no match is found, emit preprocessing error.

### Include tracking and re-include prevention

`PreprocessorState.included` stores successfully loaded file identities.

First pass strategy:

- store canonical path string (or `File*` bound to canonical path),
- check this table when `#pragma once` has marked a file as once-only,
- skip reopening once-only file if already included.

Important distinction:

- a file can be included multiple times by default,
- re-include prevention applies only to files marked once-only (`#pragma once`) in this tutorial step.

### `#pragma once` interaction

When a file contains active `#pragma once`:

1. mark current file as once-only,
2. if the same file is requested again later, skip file processing,
3. continue preprocessing without error.

This models practical modern behavior and is easy to integrate with `included` tracking.

### Recursion depth limit

To prevent pathological include cycles:

- maintain current include depth counter,
- reject includes beyond a fixed limit (example: 200),
- emit diagnostic with include stack context.

Even with `#pragma once`, depth checks remain necessary because cycles may involve files without once guards.

### Include execution pipeline

The include handler follows the same ORIG insertion model used by macro expansion (see [Token stream traversal model](#token-stream-traversal-model)):

1. Parse header name token from directive line.
2. Resolve absolute/canonical path using search rules.
3. If file is once-only and already included, advance `cur` past the directive line and return success with no token injection.
4. Read file content and tokenize it.
5. Preprocess included token stream **recursively** (depth + 1). The `preprocess_with_depth` function calls `pp_traverse` on the included file's tokens, which processes all directives and macros within that file before returning the preprocessed token list.
6. Insert the preprocessed tokens into ORIG **after** the include directive (not replacing it), and position `cur` to the first included token.
7. Update logical file/line context for diagnostics before and after recursion.

The recursion model: `preprocess_with_depth(st, tokens, depth)` wraps `pp_traverse` with a check on `depth < MAX_INCLUDE_DEPTH`. This depth counter is distinct from the expansion depth limit; it prevents stack overflow from circular includes.

### Minimal pseudocode

```c
int pp_handle_include(PreprocessorState *st, Token **cur) {
    IncludeSpec spec = pp_parse_include_spec(*cur); /* "x.h" or <x.h> */
    if (!spec.ok) return pp_error("invalid #include syntax", *cur);

    const char *path = pp_resolve_include_path(st, st->info.current_file, spec);
    if (!path) return pp_error("include file not found", *cur);

    if (pp_is_once_already_included(st, path)) {
        /* skip directive line, no tokens injected */
        *cur = pp_skip_directive_line(*cur);
        return 1;
    }

    if (!pp_enter_include(st, path)) return pp_error("include depth exceeded", *cur);

    File *f = read_file(path);
    if (!f) return pp_error("cannot read include file", *cur);

    Token *tok = tokenize(f);
    /*
     * preprocess_with_depth calls pp_traverse recursively on the
     * included file's tokens. It returns a preprocessed token list
     * with all directives and macros within the included file
     * already resolved.
     */
    Token *pre = preprocess_with_depth(st, tok, st->include_depth + 1);

    pp_leave_include(st, path);

    /*
     * Insert preprocessed tokens after the include directive.
     * The directive stays in ORIG but is never cloned to CLONE.
     */
    Token *directive_end = pp_skip_directive_line(*cur);
    Token *rest = directive_end->next;

    if (pre) {
        Token *last = pre;
        while (last->next) last = last->next;
        /* splice: directive -> pre -> ... -> rest */
        directive_end->next = pre;
        last->next = rest;

        /* advance cursor to first token of the included content */
        *cur = pre;
    } else {
        /* empty include result: advance past directive line */
        *cur = directive_end->next;
    }

    return 1;
}
```

### Example

`main.c`:

```c
#include "config.h"
#include "config.h"
int x = VALUE;
```

`config.h`:

```c
#pragma once
#define VALUE 42
```

Output tokens after preprocessing:

```c
int x = 42;
```

Second include is skipped because file was marked once-only.

## `#line`, `#warning`, `#error`, and non-`once` `#pragma`

Why this matters:

- diagnostics should reference meaningful logical file/line locations,
- builds need a clear difference between warning and hard error directives,
- unknown pragmas must be handled predictably.

Reference: directive forms are defined in C11 (C11 N1570, §6.10.4, §6.10.5, §6.10.6, §6.10.9).

### `#line` (basic support)

Goal: override logical line/file used by diagnostics and predefined location macros.

Supported first-pass forms:

- `#line <decimal-integer>`
- `#line <decimal-integer> "file-name"`

Behavior:

1. parse mandatory line number (`>= 1`),
2. optionally parse string-literal file name,
3. update `state->info.current_line` and optional `state->info.current_file`,
4. apply to subsequent logical lines.

If syntax is malformed, emit preprocessing error.

### `#warning`

Goal: report a non-fatal diagnostic and continue.

Behavior:

1. capture trailing preprocessing tokens/text after directive name,
2. convert to user-facing message,
3. emit diagnostic with warning severity at current logical location,
4. continue preprocessing.

If no message is provided, emit a default warning text.

### `#error`

Goal: report a fatal preprocessing diagnostic and stop.

Behavior:

1. capture trailing message tokens/text,
2. emit error diagnostic at current logical location,
3. abort preprocessing for current translation unit.

If no explicit message is provided, use a default fatal text.

### Non-`once` `#pragma`

Scope policy for this tutorial:

- `#pragma once`: handled as documented in include section,
- other pragmas: accepted, logged as implementation-defined warning, preprocessing continues.

Why this policy is useful now:

- real projects contain many vendor/toolchain pragmas,
- hard-failing on unknown pragmas is too strict for a teaching compiler baseline,
- warning keeps behavior visible without blocking progress.

### Unified pseudocode

```c
int pp_handle_misc_directive(PreprocessorState *st, Token *line) {
    DirectiveKind k = pp_parse_directive_kind(line);

    switch (k) {
    case PP_LINE: {
        LineSpec s = pp_parse_line_spec(line);
        if (!s.ok) return pp_error("invalid #line syntax", line);

        st->info.current_line = s.line;
        if (s.file_name) st->info.current_file = s.file_name;
        return 1;
    }

    case PP_WARNING: {
        const char *msg = pp_directive_message_or_default(line, "#warning");
        pp_diag_warn(st, line, msg);
        return 1;
    }

    case PP_ERROR: {
        const char *msg = pp_directive_message_or_default(line, "#error");
        pp_diag_error(st, line, msg);
        return 0; /* stop preprocessing */
    }

    case PP_PRAGMA: {
        if (pp_is_pragma_once(line)) {
            pp_mark_current_file_once(st);
            return 1;
        }

        pp_diag_warn(st, line, "unknown pragma ignored");
        return 1;
    }

    default:
        return 0;
    }
}
```

### Example

```c
#line 200 "generated.c"
#warning building generated section
int value = 7;
```

Possible diagnostic output (conceptual):

```text
generated.c:200: warning: building generated section
```

If later we see:

```c
#error unsupported configuration
```

preprocessing stops with fatal diagnostic at current logical location.

## End-to-end preprocessor examples

Why include this now:

- we validate that all directive groups work together,
- we show both normal continuation and hard-stop failure,
- this gives a practical bridge to parser input expectations.

### Successful path example

Input files:

`config.h`

```c
#pragma once
#define ENABLE_FEATURE 1
#define VALUE 42
```

`main.c`

```c
#include "config.h"
#include "config.h"

#if defined(ENABLE_FEATURE) && ENABLE_FEATURE
int data = VALUE;
#else
int data = 0;
#endif

#warning feature path selected
```

Expected behavior summary:

1. first include loads `config.h`, second include is skipped due to `#pragma once`,
2. `ENABLE_FEATURE` condition is true,
3. `VALUE` expands to `42`,
4. one warning diagnostic is emitted,
5. preprocessing succeeds.

Resulting output tokens (conceptual C text):

```c
int data = 42;
```

Possible diagnostics:

```text
main.c:10: warning: feature path selected
```

### Error path example

Input (`build_config.h`):

```c
#define MODE_PROD 0

#if !defined(MODE_PROD)
#error production mode is required
#endif

int boot = 1;
```

Expected behavior summary:

1. `defined(MODE_PROD)` evaluates to 1 (macro exists),
2. `!1` is `0`, so `#if !defined(MODE_PROD)` is false,
3. the `#error` branch is **not entered**, preprocessing continues,
4. `int boot = 1;` is emitted normally.

This example avoids operators beyond the simplified evaluator's scope (`defined`, `!`, and integer literals are all supported). For a fatal error demonstration, consider:

```c
#undef MODE_PROD

#if !defined(MODE_PROD)
#error production mode is required
#endif
```

Now `defined(MODE_PROD)` is `0`, `!0` is `1`, the condition is true, and the `#error` fires:

```text
build_config.h:4: error: production mode is required
```

No final token stream is produced for parser stage because preprocessing failed.

## Forward reference

Next section: Information Structures (compiler semantic data model and lookup strategy).
