# Tokenizer

The tokenizer is the first stage that turns raw source bytes into structured compiler input.

Before this stage, we only have a file buffer (`File.content`). After this stage, we have a linked list of `Token` objects with source locations.

Why this matters:

- parser logic becomes simpler (it works with token categories, not raw characters),
- diagnostics become precise (line/column per token),
- preprocessing behavior can be preserved (`has_spaces`, `is_eol`) for later stages.

As defined by C11 lexical rules (§6.4), this stage is where we classify lexical elements into identifiers, constants, string literals, punctuators, and end-of-file markers.

## Scope of this tokenizer

This tokenizer is designed for a preprocessor-aware pipeline.

- Numeric tokens are parsed as **pp-number** (preprocessing number) according to C11 §6.4.8.
- Token spelling usually references the original file buffer through `pos` + `len`.
- `str` is reserved for generated/composed tokens (for example, future preprocessing expansions).

This design keeps tokenization fast (mostly zero-copy) and still supports future token synthesis.

## Token kinds

```c
typedef enum TokenKind {
    TKN_UNKNOWN,
    TKN_ID,
    TKN_PUNCT,
    TKN_STR,
    TKN_NUM,
    TKN_EOF
} TokenKind;
```

Notes:

- `TKN_NUM` stores preprocessing numbers (not typed numeric values yet).
- `TKN_STR` will be used for both string literals and character literals at tokenizer level; semantic differentiation can happen later if needed.

## Source location model

```c
typedef struct TokenLocation {
    File *file;
    size_t line;
    size_t column;
} TokenLocation;
```

Each token captures:

- the source file,
- the 1-based logical line,
- the 1-based logical column.

`tokenize_skip` will advance these counters while consuming whitespace and comments, so diagnostics always report accurate positions.

## Token structure

```c
typedef struct Token {
    TokenKind type;
    TokenLocation location;
    const char *pos;
    size_t len;
    int is_eol;
    int has_spaces;

    struct Token *next;
    const char *str;
} Token;
typedef Token *TokenPtr;
AC_ARRAY_DEFINE(TokenPtr);
```

Design decisions:

- `pos` + `len` points into `File.content` (no copy in the common path).
- `str` is optional owned/generated content for synthesized tokens.
- `next` forms the main output stream consumed by preprocessing/parsing.
- `is_eol` and `has_spaces` preserve lexical context needed by later preprocessor rules.

## Error model for tokenization

Each token recognizer returns either:

- a valid token, or
- an error payload (`TokenizerError`) containing message and error position.

This keeps the main loop simple: try recognizers in order, emit token on first success, and report a precise diagnostic when a recognizer detects malformed syntax.

## `tokenize_skip`: whitespace/comments with location tracking

Before trying token recognizers, the tokenizer must consume non-code text while preserving lexical context.

Why this step exists:

- parser/preprocessor should not see raw spaces/comments as normal tokens,
- diagnostics still need exact positions,
- later preprocessor behavior may depend on spacing/newline boundaries.

This follows translation-phase lexical behavior from C11 §5.1.1.2 and comment rules from C11 §6.4.9.

### API

```c
typedef struct TokenizerError {
    const char *message;
    const char *pos;
} TokenizerError;

static void tokenize_skip(
    const char **pp,
    TokenLocation *loc,
    int *out_has_spaces,
    int *out_is_eol,
    TokenizerError *error
);
```

Contract:

- `*pp` advances past spaces, tabs, newlines, and comments.
- `loc->line` / `loc->column` are updated for each consumed character.
- `*out_has_spaces` becomes `1` if any horizontal spacing/comment was consumed.
- `*out_is_eol` becomes `1` if at least one newline was consumed.
- `error` is set for malformed comments (for example, unterminated `/* ...`).

### Full implementation

```c
static void tokenize_skip(
    const char **pp,
    TokenLocation *loc,
    int *out_has_spaces,
    int *out_is_eol,
    TokenizerError *error
) {
    const char *p;

    if (pp == NULL || *pp == NULL || loc == NULL ||
        out_has_spaces == NULL || out_is_eol == NULL || error == NULL) {
        return;
    }

    p = *pp;
    *out_has_spaces = 0;
    *out_is_eol = 0;
    error->message = NULL;
    error->pos = NULL;

    while (*p != '\0') {
        /* horizontal whitespace */
        if (*p == ' ' || *p == '\t' || *p == '\v' || *p == '\f') {
            *out_has_spaces = 1;
            p += 1;
            loc->column += 1;
            continue;
        }

        /* new line */
        if (*p == '\n') {
            *out_is_eol = 1;
            p += 1;
            loc->line += 1;
            loc->column = 1;
            continue;
        }

        /* line comment: // ... \n */
        if (p[0] == '/' && p[1] == '/') {
            *out_has_spaces = 1;
            p += 2;
            loc->column += 2;

            while (*p != '\0' && *p != '\n') {
                p += 1;
                loc->column += 1;
            }
            continue;
        }

        /* block comment: / * ... * / */
        if (p[0] == '/' && p[1] == '*') {
            *out_has_spaces = 1;
            p += 2;
            loc->column += 2;

            while (*p != '\0') {
                if (p[0] == '*' && p[1] == '/') {
                    p += 2;
                    loc->column += 2;
                    break;
                }

                if (*p == '\n') {
                    p += 1;
                    *out_is_eol = 1;
                    loc->line += 1;
                    loc->column = 1;
                } else {
                    p += 1;
                    loc->column += 1;
                }
            }

            if (*p == '\0') {
                error->message = "Unterminated block comment";
                error->pos = p;
                *pp = p;
                return;
            }

            continue;
        }

        break;
    }

    *pp = p;
}
```

### Behavior example

Input (starting at line 1, column 1):

```c
"  // note\n/* x */abc"
```

After `tokenize_skip`:

- pointer stops at `'a'`,
- `line == 2`,
- `column == 8`,
- `out_has_spaces == 1`,
- `out_is_eol == 1`.

## Main loop: `tokenize(File *file)`

Now we connect all recognizers into one deterministic scanning loop.

Why this shape:

- recognizers are tried in a fixed order,
- first successful recognizer wins,
- location and spacing metadata are attached exactly once per emitted token,
- lexical errors are reported at the earliest precise position.

### Recognizer order

The following order is intentional:

1. `tokenize_number` (pp-number, C11 §6.4.8)
2. `tokenize_string`
3. `tokenize_char_literal`
4. `tokenize_ident`
5. `tokenize_punctuation`

This prevents ambiguous prefixes from being misclassified.

### API used by the loop

```c
static Token *tokenize_number(const char *p, TokenLocation loc, TokenizerError *error);
static Token *tokenize_string(const char *p, TokenLocation loc, TokenizerError *error);
static Token *tokenize_char_literal(const char *p, TokenLocation loc, TokenizerError *error);
static Token *tokenize_ident(const char *p, TokenLocation loc, TokenizerError *error);
static Token *tokenize_punctuation(const char *p, TokenLocation loc, TokenizerError *error);

static Token *token_new(TokenKind kind, const char *start, const char *end, TokenLocation loc);
static void report_error(TokenLocation loc, const char *pos, const char *fmt, ...);
```

### Full implementation

```c
static Token *tokenize(File *file) {
    Token head = {0};
    Token *cur = &head;
    TokenLocation loc;
    const char *p;

    if (file == NULL || file->content == NULL) {
        return NULL;
    }

    loc.file = file;
    loc.line = 1;
    loc.column = 1;
    p = file->content;

    while (*p != '\0') {
        TokenizerError error;
        Token *t;
        int has_spaces;
        int is_eol;

        tokenize_skip(&p, &loc, &has_spaces, &is_eol, &error);
        if (error.message != NULL) {
            report_error(loc, error.pos, "%s", error.message);
            return NULL;
        }

        if (*p == '\0') {
            break;
        }

        error.message = NULL;
        error.pos = NULL;
        t = NULL;

        if (t == NULL && error.message == NULL)
            t = tokenize_number(p, loc, &error);
        if (t == NULL && error.message == NULL)
            t = tokenize_string(p, loc, &error);
        if (t == NULL && error.message == NULL)
            t = tokenize_char_literal(p, loc, &error);
        if (t == NULL && error.message == NULL)
            t = tokenize_ident(p, loc, &error);
        if (t == NULL && error.message == NULL)
            t = tokenize_punctuation(p, loc, &error);

        if (t != NULL) {
            t->has_spaces = has_spaces;
            t->is_eol = is_eol;

            cur = cur->next = t;
            p += t->len;
            loc.column += t->len;
            continue;
        }

        if (error.message != NULL) {
            report_error(loc, error.pos, "%s", error.message);
            return NULL;
        }

        report_error(
            loc,
            p,
            "Unexpected token '%c' -> %d | 0x%X (offset: %zu)",
            *p,
            (int)*p,
            (unsigned int)(unsigned char)*p,
            (size_t)(p - file->content)
        );
        return NULL;
    }

    cur->next = token_new(TKN_EOF, p, p, loc);
    if (cur->next == NULL) {
        return NULL;
    }

    cur = cur->next;
    cur->has_spaces = 0;
    cur->is_eol = 1;

    return head.next;
}
```

### Design notes

- EOF token is always emitted to simplify parser loops.
- On lexical error, tokenization aborts and returns `NULL` after diagnostic.
- `has_spaces` / `is_eol` are attached to the emitted token that follows skipped text.

## `tokenize_number`: preprocessing numbers (`pp-number`)

At tokenizer level we do **not** infer numeric type (`int`, `long`, `double`, etc.).

Why:

- C preprocessing treats numeric-looking sequences as preprocessing numbers first,
- full semantic typing belongs to later parsing/semantic phases,
- this keeps tokenization deterministic and simple.

This follows C11 §6.4.8 (preprocessing numbers).

### Minimal rule we implement

A `pp-number` starts with either:

- a digit (`0`-`9`), or
- `.` followed by a digit.

After the start, we continue consuming while one of these forms matches:

- alphanumeric character (`[0-9a-zA-Z]`),
- underscore (`_`),
- dot (`.`),
- exponent/sign continuation pattern: `e+`, `e-`, `E+`, `E-`, `p+`, `p-`, `P+`, `P-`.

This captures tokens such as:

- `123`
- `0x1f`
- `1.5e-3`
- `.25`
- `0x1.fp+2`

without trying to validate final numeric legality in this stage.

### Helper predicates

```c
static int is_digit_char(char ch) {
    return ch >= '0' && ch <= '9';
}

static int is_alpha_char(char ch) {
    return (ch >= 'a' && ch <= 'z') || (ch >= 'A' && ch <= 'Z');
}

static int is_alnum_char(char ch) {
    return is_alpha_char(ch) || is_digit_char(ch);
}
```

### Full implementation

```c
static Token *tokenize_number(const char *p, TokenLocation loc, TokenizerError *error) {
    const char *start;

    if (p == NULL || error == NULL) {
        return NULL;
    }

    error->message = NULL;
    error->pos = NULL;

    /* pp-number start: digit OR '.' followed by digit */
    if (!(is_digit_char(p[0]) || (p[0] == '.' && is_digit_char(p[1])))) {
        return NULL;
    }

    start = p;
    p += 1;

    while (*p != '\0') {
        if (is_alnum_char(*p) || *p == '_' || *p == '.') {
            p += 1;
            continue;
        }

        if ((p[0] == 'e' || p[0] == 'E' || p[0] == 'p' || p[0] == 'P') &&
            (p[1] == '+' || p[1] == '-')) {
            p += 2;
            continue;
        }

        break;
    }

    return token_new(TKN_NUM, start, p, loc);
}
```

### Notes

- `tokenize_number` returning `NULL` means "no match", not necessarily "error".
- Numeric validity diagnostics (for invalid suffix/type) should be emitted in later semantic stages.

## `tokenize_string`: double-quoted string literals

At tokenizer stage, a string literal is recognized as one token that starts with `"` and ends at the matching closing `"`.

Why this matters:

- parser/preprocessor should receive one lexical unit,
- malformed strings must fail early with precise location,
- escape handling must avoid false end-of-string detection.

This follows C11 string-literal lexical rules (§6.4.5). Escape sequence forms are aligned with C11 escape syntax (§6.4.4.4).

### Minimal rule we implement

A valid string token:

- starts with `"`,
- may contain escaped characters (for example `\\`, `\"`, `\n`, `\t`),
- may contain octal escapes (`\0`, `\377`) and hex escapes (`\x1f`),
- must not contain a raw newline before closing `"`,
- must end before `\0`.

Tokenizer responsibility here is lexical shape, not semantic decoding of final string bytes.

### Full implementation

```c
static Token *tokenize_string(const char *p, TokenLocation loc, TokenizerError *error) {
    const char *start;

    if (p == NULL || error == NULL) {
        return NULL;
    }

    error->message = NULL;
    error->pos = NULL;

    if (*p != '"') {
        return NULL;
    }

    start = p;
    p += 1;

    while (*p != '\0') {
        /* closing quote */
        if (*p == '"') {
            p += 1;
            return token_new(TKN_STR, start, p, loc);
        }

        /* newline inside a normal string literal is a lexical error */
        if (*p == '\n') {
            error->message = "Unterminated string literal (newline in string)";
            error->pos = p;
            return NULL;
        }

        if (*p == '\\') {
            p += 1;
            if (*p == '\0') {
                error->message = "Unterminated string literal (trailing escape)";
                error->pos = p;
                return NULL;
            }

            /* consume escaped character (lexical step only) */
            p += 1;
            continue;
        }

        p += 1;
    }

    error->message = "Unterminated string literal";
    error->pos = p;
    return NULL;
}
```

### Notes

- If the current character is not `"`, the function returns `NULL` (no match).
- If it starts with `"` but cannot be closed correctly, it returns an error.
- Detailed escape validation/decoding can be done in later stages if needed.

## `tokenize_char_literal`: single-quoted character literals

A character literal is scanned as one token that starts with `'` and ends at the matching `'`.

Why this matters:

- parser receives one lexical unit instead of raw characters,
- malformed literals fail early with precise position,
- escape sequences must not break quote matching.

This follows C11 character-constant lexical rules (§6.4.4.4).

### Minimal rule we implement

A valid character literal:

- starts with `'`,
- contains one character unit or one escaped form,
- may include octal/hex escape forms (`'\0'`, `'\377'`, `'\x41'`),
- must not contain raw newline,
- must close with `'` before `\0`.

Tokenizer responsibility here is lexical shape only, not value-range validation.

### Full implementation

```c
static Token *tokenize_char_literal(const char *p, TokenLocation loc, TokenizerError *error) {
    const char *start;

    if (p == NULL || error == NULL) {
        return NULL;
    }

    error->message = NULL;
    error->pos = NULL;

    if (*p != '\'') {
        return NULL;
    }

    start = p;
    p += 1;

    if (*p == '\0') {
        error->message = "Unterminated character literal";
        error->pos = p;
        return NULL;
    }

    if (*p == '\n') {
        error->message = "Unterminated character literal (newline in literal)";
        error->pos = p;
        return NULL;
    }

    if (*p == '\\') {
        p += 1;
        if (*p == '\0' || *p == '\n') {
            error->message = "Unterminated character literal (invalid escape tail)";
            error->pos = p;
            return NULL;
        }
        p += 1;
    } else {
        p += 1;
    }

    if (*p != '\'') {
        error->message = "Unterminated or too-long character literal";
        error->pos = p;
        return NULL;
    }

    p += 1;
    return token_new(TKN_STR, start, p, loc);
}
```

### Notes

- If current character is not `'`, function returns `NULL` (no match).
- If it starts with `'` but cannot be closed correctly, function returns an error.
- Detailed semantic checks (multi-char constants, range/encoding constraints) can be done later.

## `tokenize_ident`: identifier scanning

Identifiers are names for variables, functions, types, macros, and tags.

Why this matters:

- parser needs a dedicated token kind for names,
- later phases (symbol table, semantic analysis) depend on consistent identifier tokens,
- tokenizer should apply lexical rules once, centrally.

This follows C11 identifier lexical rules (§6.4.2.1).

### Minimal rule we implement

An identifier:

- starts with alphabetic character or underscore (`_`),
- continues with alphanumeric characters or underscore,
- is emitted as one `TKN_ID` token.

Keyword classification is intentionally deferred to parser/semantic stage in this tutorial.

### Helper predicates

```c
static int is_ident_start_char(char ch) {
    return is_alpha_char(ch) || ch == '_';
}

static int is_ident_continue_char(char ch) {
    return is_alnum_char(ch) || ch == '_';
}
```

### Full implementation

```c
static Token *tokenize_ident(const char *p, TokenLocation loc, TokenizerError *error) {
    const char *start;

    if (p == NULL || error == NULL) {
        return NULL;
    }

    error->message = NULL;
    error->pos = NULL;

    if (!is_ident_start_char(*p)) {
        return NULL;
    }

    start = p;
    p += 1;

    while (is_ident_continue_char(*p)) {
        p += 1;
    }

    return token_new(TKN_ID, start, p, loc);
}
```

### Notes

- Returning `NULL` here means lexical non-match (not an error).
- Universal character names and extended identifier forms can be added later if needed.
- Keyword mapping can be done after tokenization by checking token spelling.

## `tokenize_punctuation`: punctuator scanning

Punctuators are operator and delimiter tokens such as `+`, `==`, `->`, `(`, `)`, `{`, `}`.

Why this matters:

- parser depends on exact punctuation classification,
- many operators share prefixes (`>`, `>=`, `>>`, `>>=`),
- we must apply **longest match** to avoid mis-tokenization.

This follows C11 punctuator lexical rules (§6.4.6).

### Matching strategy

We keep a table of punctuator spellings sorted by descending length.

Then:

1. test each spelling at current `p`,
2. first match wins,
3. emit one `TKN_PUNCT` token.

This guarantees longest-match behavior with simple code.

### Helper

```c
static int starts_with(const char *p, const char *kw) {
    size_t i;

    if (p == NULL || kw == NULL) {
        return 0;
    }

    for (i = 0; kw[i] != '\0'; i += 1) {
        if (p[i] != kw[i]) {
            return 0;
        }
    }
    return 1;
}
```

### Full implementation

```c
static Token *tokenize_punctuation(const char *p, TokenLocation loc, TokenizerError *error) {
    static const char *const puncts[] = {
        ">>=", "<<=", "...", "##",
        "->", "++", "--", "<<", ">>", "<=", ">=", "==", "!=",
        "&&", "||", "*=", "/=", "%=", "+=", "-=", "&=", "^=", "|=",
        "[", "]", "(", ")", "{", "}", ".", "&", "*", "+", "-", "~",
        "!", "/", "%", "<", ">", "^", "|", "?", ":", ";", "=", ",", "#",
        NULL
    };
    size_t i;

    if (p == NULL || error == NULL) {
        return NULL;
    }

    error->message = NULL;
    error->pos = NULL;

    for (i = 0; puncts[i] != NULL; i += 1) {
        const char *kw = puncts[i];
        if (starts_with(p, kw)) {
            return token_new(TKN_PUNCT, p, p + strlen(kw), loc);
        }
    }

    return NULL;
}
```

### Notes

- `NULL` return here means "not a punctuator at this position".
- No dedicated error is needed in this recognizer; unknown bytes are handled by main loop fallback.
- If needed later, digraph punctuators can be added to the `puncts` table.

## Helper APIs: `TokenizerError`, `token_new`, `report_error`

These helpers keep recognizers small and consistent.

Why this matters:

- all recognizers share one error contract,
- token construction logic is centralized,
- diagnostics have one formatting path.

### `TokenizerError` contract

`TokenizerError` is the lightweight error payload that recognizers use.

```c
typedef struct TokenizerError {
    const char *message;
    const char *pos;
} TokenizerError;
```

Rules:

- `message == NULL` means no lexical error,
- `message != NULL` means malformed token at `pos`,
- non-match is represented by returning `NULL` token with no error message.

### `token_new`: central token constructor

```c
static Token *token_new(TokenKind kind, const char *start, const char *end, TokenLocation loc) {
    Token *t;

    if (start == NULL || end == NULL || end < start) {
        return NULL;
    }

    t = (Token *)calloc(1, sizeof(Token));
    if (t == NULL) {
        return NULL;
    }

    t->type = kind;
    t->location = loc;
    t->pos = start;
    t->len = (size_t)(end - start);
    t->is_eol = 0;
    t->has_spaces = 0;
    t->next = NULL;
    t->str = NULL;

    return t;
}
```

Notes:

- uses `calloc` so fields start in a known state,
- keeps the fast zero-copy model (`pos` + `len` into file buffer),
- returns `NULL` on allocation/argument failure.

### `report_error`: unified tokenizer diagnostics

```c
static void report_error(TokenLocation loc, const char *pos, const char *fmt, ...) {
    va_list ap;
    size_t offset;

    fprintf(stderr, "error:");

    if (loc.file != NULL && loc.file->path != NULL) {
        fprintf(stderr, " %s", loc.file->path);
    }
    fprintf(stderr, ":%zu:%zu: ", loc.line, loc.column);

    va_start(ap, fmt);
    vfprintf(stderr, fmt, ap);
    va_end(ap);

    if (loc.file != NULL && loc.file->content != NULL && pos != NULL) {
        offset = (size_t)(pos - loc.file->content);
        fprintf(stderr, " (offset=%zu)", offset);
    }

    fputc('\n', stderr);
}
```

Required includes for this helper section:

```c
#include <stdarg.h>
#include <stddef.h>
#include <stdio.h>
#include <stdlib.h>
```

### Integration note

With these helpers in place, each recognizer can focus only on lexical shape:

- create token with `token_new(...)` on success,
- set `error->message`/`error->pos` on malformed input,
- return `NULL` with empty error for non-match.

## Forward reference

In the next subtask we will add a compact end-to-end tokenizer example (input, token stream, and failure cases).

## End-to-end tokenizer example

Now we connect everything with one realistic input.

Why this matters:

- you can validate recognizer order,
- you can verify `has_spaces` / `is_eol` behavior,
- you can see how malformed input is reported.

### Example source

```c
int main(void) {
    int x = 10;
    x += 2;
    return x;
}
```

### Expected token stream (simplified)

```text
TKN_ID("int")
TKN_ID("main")
TKN_PUNCT("(")
TKN_ID("void")
TKN_PUNCT(")")
TKN_PUNCT("{")
TKN_ID("int")
TKN_ID("x")
TKN_PUNCT("=")
TKN_NUM("10")
TKN_PUNCT(";")
TKN_ID("x")
TKN_PUNCT("+=")
TKN_NUM("2")
TKN_PUNCT(";")
TKN_ID("return")
TKN_ID("x")
TKN_PUNCT(";")
TKN_PUNCT("}")
TKN_EOF
```

Note: at tokenizer stage, keywords such as `int` and `return` are still `TKN_ID`.

### Spacing/newline metadata example

For this input:

```c
x   += 1
  +2
```

- token `"+="` has `has_spaces = 1`, `is_eol = 0`,
- token `"+"` (line 2) has `has_spaces = 1`, `is_eol = 1` because a newline was skipped before it.

This is useful for preprocessor-aware behavior in later stages.

### Failure case 1: unterminated string literal

Input:

```c
char *s = "hello;
```

Expected result:

- `tokenize_string` sets error: `"Unterminated string literal (newline in string)"`,
- `tokenize(...)` reports diagnostic with location and stops.

### Failure case 2: unterminated block comment

Input:

```c
int x = 1; /* missing end
```

Expected result:

- `tokenize_skip` sets error: `"Unterminated block comment"`,
- main loop reports the error and returns `NULL`.

### Practical checklist

When you test tokenizer output, verify:

1. token kind sequence is correct,
2. token spelling (`pos` + `len`) matches source,
3. `line`/`column` are correct on representative tokens,
4. `has_spaces` / `is_eol` are set on boundary cases,
5. malformed input aborts with precise diagnostics.