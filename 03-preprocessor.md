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
- non-`once` pragmas are accepted but treated as implementation-defined warnings.

Later subtasks can extend behavior without changing the public model.

## Preprocessor concepts introduced now

Before implementing details, we define the core concepts used in upcoming subtasks.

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

## End-to-end flow (high level)

1. Read tokenizer output tokens.
2. Detect preprocessing directives at logical line start.
3. Update preprocessor state (macros, conditional stack, includes, diagnostics).
4. Emit expanded tokens only from active conditional branches.
5. Return final preprocessed token stream to the parser.

## Directive handling map

This table defines the implementation intent for upcoming subtasks.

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

## Preprocessor data model (first concrete design)

Why define this now:

- every directive needs shared mutable state,
- macro expansion and conditional branches must see the same context,
- include handling needs global tracking across nested files.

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

- `name` and `params[i]` point to identifier tokens from directive input (their `.next` links are ignored),
- `body` is a full clone of replacement tokens up to end-of-line,
- cloning `body` allows changing the last cloned token's `.next` to a sentinel EOF token without mutating original tokenizer output,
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
} PreprocessorState;
```

Field responsibilities:

- `included`: files already processed (used by include control and `#pragma once`),
- `search_paths`: include lookup order,
- `cond_scopes`: conditional compilation stack,
- `macros`: active macro definitions,
- `info`: diagnostics and predefined macro context.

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

## `#define` and `#undef` directive model

Why this comes first:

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

1. Read macro name token (`Token *name`). Must be identifier.
2. Detect function-like form only if `(` appears immediately after name (no whitespace split at directive level).
3. If function-like:
   - parse parameter identifiers into `TokenPtrArray params`,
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

- `name` and `params[i]` are non-owning pointers to directive input tokens,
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
        AC_ARRAY_PUSH(MacroPtr, &st->macros, m);
    }
    return 1;
}

int pp_handle_undef(PreprocessorState *st, Token *line) {
    Token *name = parse_undef_name(line);
    if (!name) return 0;

    ssize_t idx = macro_find_index(st->macros, name);
    if (idx < 0) return 1; /* no-op */

    macro_destroy(st->macros.items[idx]);
    AC_ARRAY_REMOVE(MacroPtr, &st->macros, (size_t)idx);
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

Function-like macros are intentionally deferred to the next subtask.

### Expansion entry conditions

For each token in active source stream:

1. Token kind is identifier.
2. Macro with same name exists in `state->macros`.
3. Macro is object-like.
4. Macro name is not currently disabled by recursion guard.

If any condition fails, emit token unchanged.

### Recursion guard (hide-set style simplification)

To prevent immediate infinite recursion (`#define A A`), maintain a temporary disabled set during one expansion path:

1. Before expanding macro `M`, mark `M` as disabled.
2. Emit replacement tokens.
3. Rescan emitted tokens for further macro names.
4. After finishing this expansion frame, re-enable `M`.

In this tutorial version, a simple stack/set of macro names is enough.
Later refinements can move to a full hide-set model.

### Replacement + rescan algorithm

Core behavior:

1. Clone `macro->body` into a fresh token list for this expansion use.
2. If `body == NULL`, expansion yields no tokens.
3. Remove trailing sentinel EOF from temporary replacement sequence.
4. Rescan replacement tokens left-to-right:
   - apply object-like expansion recursively where allowed,
   - keep non-expandable tokens unchanged.
5. Splice resulting token sequence into output stream.

Why clone again at expansion time:

- each expansion use needs independent `.next` rewiring,
- later passes (function-like substitution, `#`, `##`) may rewrite token text,
- shared mutable token nodes would cause aliasing bugs.

### Practical limits and diagnostics

To keep behavior safe:

- enforce maximum expansion depth (for example 256),
- if limit is exceeded, emit diagnostic and stop preprocessing,
- preserve token location metadata so diagnostics still point to useful source positions.

### Minimal pseudocode

```c
Token *pp_expand_object_like(PreprocessorState *st, Token *in) {
    if (!token_is_identifier(in)) return clone_token_node(in);

    Macro *m = macro_find(st, in);
    if (!m || m->is_function) return clone_token_node(in);
    if (macro_is_disabled(st, m)) return clone_token_node(in);

    macro_disable(st, m);

    Token *rep = clone_macro_body(m->body); /* may be NULL */
    rep = drop_trailing_eof(rep);

    Token *out = pp_rescan_object_like(st, rep);

    macro_enable(st, m);
    return out; /* may be NULL for empty macro */
}
```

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

Algorithm:

1. Consume opening `(`.
2. Initialize `depth = 0` and start first argument buffer.
3. For each token until matching closing `)` at `depth == 0`:
   - if token is `(`, increment `depth` and append token,
   - if token is `)` and `depth > 0`, decrement `depth` and append token,
   - if token is `,` and `depth == 0`, close current argument and start next,
   - otherwise append token to current argument.
4. On final `)` at `depth == 0`, close last argument and end capture.

Diagnostics:

- missing closing `)` -> preprocessing error,
- too few/far too many arguments (non-variadic) -> preprocessing error,
- variadic macros accept extra arguments in variadic tail.

### Parameter substitution model

Given captured arguments and macro definition (`params`, `is_variadic`, `body`):

1. Clone macro `body` for this invocation.
2. Walk cloned body tokens left-to-right.
3. When body token matches a named parameter token text:
   - substitute with corresponding captured argument token sequence.
4. For variadic macros, substitute `__VA_ARGS__` with joined variadic argument sequence.
5. Tokens not matching parameters are copied unchanged.

Result is a new token list that is then rescanned for further macro expansion.

### Variadic argument mapping

Example:

```c
#define LOG(fmt, ...) printf(fmt, __VA_ARGS__)
```

- named parameter count = `params.length` (here `1` => `fmt`),
- invocation arguments at index `>= params.length` belong to variadic tail,
- if no variadic tail is provided, `__VA_ARGS__` expands to empty token sequence.

### Interaction with recursion guard and rescan

Function-like expansion uses the same guard idea as object-like expansion:

1. disable current macro name before substitution,
2. produce substituted token list,
3. rescan result tokens for expandable macros,
4. re-enable macro name after finishing expansion frame.

This avoids direct self-recursion while still allowing nested expansion of other macros.

### Minimal pseudocode

```c
Token *pp_expand_function_like(PreprocessorState *st, Token *ident) {
    Macro *m = macro_find(st, ident);
    if (!m || !m->is_function) return clone_token_node(ident);
    if (!next_token_is_lparen(ident)) return clone_token_node(ident);
    if (macro_is_disabled(st, m)) return clone_token_node(ident);

    MacroCall call = parse_macro_call_arguments(ident->next);
    if (!call.ok) return pp_error_token("invalid macro call", ident);

    macro_disable(st, m);

    Token *rep = clone_macro_body(m->body);
    Token *sub = substitute_macro_params(m, call.args, rep);
    Token *out = pp_rescan_object_like(st, sub);

    macro_enable(st, m);
    return out;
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

Note: stringification (`#`) and token pasting (`##`) are documented in the next dedicated subtasks.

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

- `parent_active`: outer level active state,
- `branch_active`: active state of current branch,
- `branch_taken`: whether one branch in this block already matched,
- `else_seen`: whether `#else` already appeared.

Current effective activity:

```c
int pp_is_currently_active(const PreprocessorState *st) {
    if (st->cond_scopes.length == 0) return 1;
    return st->cond_scopes.items[st->cond_scopes.length - 1].branch_active;
}
```

## Simplified `#if` expression evaluator (first implementation)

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

- arithmetic/bitwise precedence full set,
- `> >= < <=`, shifts, ternary,
- character constants and `sizeof`-like forms.

### Evaluation pipeline

1. Macro-expand expression tokens (except operand of `defined`).
2. Replace undefined identifiers with `0`.
3. Parse with small precedence parser (`!` > `==/!=` > `&&` > `||`).
4. Convert final value to boolean (`0` false, non-zero true).

If expression is malformed, emit preprocessing error and mark branch inactive.

### Minimal pseudocode

```c
int pp_eval_if_expr(PreprocessorState *st, Token *expr, int *out_value) {
    Token *expanded = pp_expand_condition_expr(st, expr);
    if (!expanded) return 0;

    Token *norm = pp_replace_undefined_ident_with_zero(expanded);
    ParseResult r = pp_parse_cond_expr(norm);
    if (!r.ok) return 0;

    *out_value = (r.value != 0);
    return 1;
}
```

## Directive behavior in conditional blocks

### `#if`

Behavior:

1. compute `parent_active` from outer scope,
2. evaluate expression to `cond` (0/1),
3. push new scope:
   - `parent_active = parent_active`,
   - `branch_active = parent_active && cond`,
   - `branch_taken = parent_active && cond`,
   - `else_seen = 0`.

### `#ifdef`

Equivalent to `#if defined(NAME)`.

`cond = macro_exists(NAME)` and then same push logic as `#if`.

### `#ifndef`

Equivalent to `#if !defined(NAME)`.

`cond = !macro_exists(NAME)` and then same push logic as `#if`.

### `#elif`

Valid only when a matching open conditional scope exists and `else_seen == 0`.

Update top scope:

1. if `branch_taken` is already true -> `branch_active = 0`,
2. else evaluate expression to `cond`,
3. set `branch_active = parent_active && cond`,
4. if branch became active, set `branch_taken = 1`.

### `#else`

Valid only once per scope.

Update top scope:

1. if `else_seen` already true -> error,
2. set `else_seen = 1`,
3. set `branch_active = parent_active && !branch_taken`,
4. set `branch_taken = 1` when `branch_active` is true.

### `#endif`

Pop one `ConditionScope`.

If stack is empty, emit unmatched `#endif` error.

At end of preprocessing, non-empty stack is an error (missing `#endif`).

## Unified control-flow pseudocode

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

## Example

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

1. Parse header name token from directive line.
2. Resolve absolute/canonical path using search rules.
3. If file is once-only and already included, return success with no token injection.
4. Read file content and tokenize it.
5. Preprocess included token stream recursively (depth + 1).
6. Splice resulting tokens into current output stream.
7. Update logical file/line context for diagnostics before and after recursion.

### Minimal pseudocode

```c
int pp_handle_include(PreprocessorState *st, Token *line, Token **out_tokens) {
    IncludeSpec spec = pp_parse_include_spec(line); /* "x.h" or <x.h> */
    if (!spec.ok) return pp_error("invalid #include syntax", line);

    const char *path = pp_resolve_include_path(st, st->info.current_file, spec);
    if (!path) return pp_error("include file not found", line);

    if (pp_is_once_already_included(st, path)) {
        *out_tokens = NULL;
        return 1;
    }

    if (!pp_enter_include(st, path)) return pp_error("include depth exceeded", line);

    File *f = read_file(path);
    if (!f) return pp_error("cannot read include file", line);

    Token *tok = tokenize(f);
    Token *pre = preprocess_with_depth(st, tok, st->include_depth + 1);
    if (!pre) return 0;

    pp_leave_include(st, path);
    *out_tokens = pre;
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

## Constraints and non-goals (current step)

This subtask defines architecture and behavior scope only.

Not implemented in this step:

- full parser-level expression evaluator for all `#if` operators,
- full portability behavior for every vendor-specific pragma,
- optimization of macro lookups beyond array-based storage.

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

#if !defined(MODE_PROD) || (MODE_PROD == 0)
#error production mode is required
#endif

int boot = 1;
```

Expected behavior summary:

1. conditional expression evaluates true,
2. `#error` emits fatal diagnostic,
3. preprocessing stops,
4. tokens after the fatal directive are not emitted.

Possible diagnostics:

```text
build_config.h:4: error: production mode is required
```

No final token stream is produced for parser stage because preprocessing failed.

## Forward reference

Next section: Information Structures (compiler semantic data model and lookup strategy).
