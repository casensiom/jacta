# Parser

The parser turns the preprocessed token stream into an **AST (Abstract Syntax Tree)**.

Input to this stage:

- a linked token stream from the preprocessor (`Token *head`),
- source locations (`TokenLocation`) attached to each token,
- semantic containers from section 4 (`SymbolTable`, `CType`, etc.).

Output of this stage:

- an AST for the translation unit,
- parser diagnostics (syntax errors + recovery context),
- symbol table updates for declarations/scope boundaries.

Why this matters:

- code generation needs structured program shape, not a flat token list,
- declarations and scopes must be recognized before codegen can map storage/layout,
- syntax diagnostics belong here (type checking is deferred to code generation in this tutorial).

References used in this section:

- official C11 grammar and syntax categories (C11 N1570, Annex A + §6.5, §6.7, §6.8, §6.9),
- C11 feature additions used here: `_Alignas`, `_Atomic`, `_Static_assert`, `_Generic` (C11 N1570, §6.7.5, §6.7.2.4, §6.7.10, §6.5.1.1).

---

## Parsing strategy

We use **recursive-descent parsing**.

Why first:

- easiest strategy to read and teach step by step,
- each grammar nonterminal maps to one C function,
- error messages are easier to place near the grammar intent.

Trade-off accepted here:

- this approach is verbose,
- we intentionally avoid heavy grammar optimization now,
- we list optimization opportunities at the end.

---

## Concept introduced first: AST

An AST is a tree representation of source structure:

- each node has a **kind** (declaration, `if`, binary `+`, call, etc.),
- each node may own child nodes,
- each node keeps source location for diagnostics.

We keep this AST explicit because code generation in the next major task will consume it.

## AST model (first version)

```c
typedef struct ASTNode ASTNode;
typedef ASTNode *ASTNodePtr;
AC_ARRAY_DEFINE(ASTNodePtr);

typedef enum ASTNodeKind {
    AST_TRANSLATION_UNIT,

    /* declarations */
    AST_DECLARATION,
    AST_INIT_DECLARATOR,
    AST_FUNCTION_DEFINITION,
    AST_PARAMETER_DECLARATION,
    AST_TYPE_NAME,
    AST_STRUCT_SPECIFIER,
    AST_UNION_SPECIFIER,
    AST_ENUM_SPECIFIER,
    AST_ENUMERATOR,
    AST_STATIC_ASSERT_DECL,
    AST_ALIGNAS_SPEC,
    AST_ATOMIC_TYPE_SPEC,

    /* declarator forms */
    AST_DECLARATOR,
    AST_POINTER_DECLARATOR,
    AST_ARRAY_DECLARATOR,
    AST_FUNCTION_DECLARATOR,
    AST_IDENTIFIER_DECLARATOR,

    /* statements */
    AST_COMPOUND_STMT,
    AST_LABEL_STMT,
    AST_CASE_STMT,
    AST_DEFAULT_STMT,
    AST_EXPR_STMT,
    AST_IF_STMT,
    AST_SWITCH_STMT,
    AST_WHILE_STMT,
    AST_DO_WHILE_STMT,
    AST_FOR_STMT,
    AST_GOTO_STMT,
    AST_CONTINUE_STMT,
    AST_BREAK_STMT,
    AST_RETURN_STMT,

    /* expressions */
    AST_IDENTIFIER_EXPR,
    AST_CONSTANT_EXPR,
    AST_STRING_LITERAL_EXPR,
    AST_GENERIC_SELECTION_EXPR,
    AST_CALL_EXPR,
    AST_SUBSCRIPT_EXPR,
    AST_MEMBER_EXPR,
    AST_POST_INC_EXPR,
    AST_POST_DEC_EXPR,
    AST_PRE_INC_EXPR,
    AST_PRE_DEC_EXPR,
    AST_UNARY_EXPR,
    AST_CAST_EXPR,
    AST_BINARY_EXPR,
    AST_CONDITIONAL_EXPR,
    AST_ASSIGN_EXPR,
    AST_COMMA_EXPR,
    AST_SIZEOF_EXPR,
    AST_ALIGNOF_EXPR
} ASTNodeKind;

typedef struct ASTGenericAssociation {
    int is_default;
    CType *assoc_type;          /* NULL if default */
    ASTNode *expr;
} ASTGenericAssociation;
AC_ARRAY_DEFINE(ASTGenericAssociation);

typedef struct ASTNode {
    ASTNodeKind kind;
    TokenLocation location;

    union {
        struct {
            ASTNodePtrArray external_declarations;
        } translation_unit;

        struct {
            ASTNodePtrArray declaration_specifiers;
            ASTNodePtrArray init_declarators;
        } declaration;

        struct {
            ASTNode *declarator;
            ASTNode *initializer;
        } init_declarator;

        struct {
            ASTNodePtrArray declaration_specifiers;
            ASTNode *declarator;
            ASTNodePtrArray declarations;
            ASTNode *body;
        } function_definition;

        struct {
            const char *identifier;
            size_t identifier_len;
        } identifier;

        struct {
            const char *literal_text;
            size_t literal_len;
        } literal;

        struct {
            ASTNode *assignment_expr;
            ASTGenericAssociationArray associations;
        } generic_selection;

        struct {
            ASTNode *lhs;
            ASTNode *rhs;
            int op_token_kind;
        } binary;

        struct {
            ASTNode *cond;
            ASTNode *then_expr;
            ASTNode *else_expr;
        } conditional;

        struct {
            ASTNode *target;
            ASTNode *value;
            int assign_op_token_kind;
        } assign;

        struct {
            ASTNodePtrArray items;
        } list;

        struct {
            ASTNode *callee;
            ASTNodePtrArray args;
        } call;

        struct {
            ASTNode *base;
            const char *member_name;
            size_t member_name_len;
            int is_arrow;
        } member;

        struct {
            ASTNode *body;
        } stmt;

        struct {
            ASTNode *init;
            ASTNode *cond;
            ASTNode *post;
            ASTNode *body;
        } for_stmt;

        struct {
            ASTNode *expr;
        } single_expr;

        struct {
            CType *type;
            ASTNode *expr;
        } cast;
    } as;
} ASTNode;
```

Minimal helpers:

```c
static ASTNode *ast_new(ASTNodeKind kind, TokenLocation loc);
static ASTNode *ast_error_node(TokenLocation loc);
static void ast_append(ASTNodePtrArray *arr, ASTNode *node);
```

---

## Parser infrastructure

We parse with a cursor over linked tokens.

```c
typedef struct Parser {
    Token *current;
    int error_count;
    int recovering;

    SymbolTable *symbols;
} Parser;

static Token *peek(Parser *p) {
    return p != NULL ? p->current : NULL;
}

static int token_is(Token *t, TokenKind kind, const char *spelling) {
    if (t == NULL || t->type != kind) return 0;
    if (spelling == NULL) return 1;
    if (t->len != strlen(spelling)) return 0;
    return strncmp(t->pos, spelling, t->len) == 0;
}

static int match_punct(Parser *p, const char *spelling) {
    Token *t = peek(p);
    if (!token_is(t, TKN_PUNCT, spelling)) return 0;
    p->current = t->next;
    return 1;
}

static int match_id_kw(Parser *p, const char *spelling) {
    Token *t = peek(p);
    if (!token_is(t, TKN_ID, spelling)) return 0;
    p->current = t->next;
    return 1;
}

static Token *expect_punct(Parser *p, const char *spelling) {
    Token *t = peek(p);
    if (token_is(t, TKN_PUNCT, spelling)) {
        p->current = t->next;
        return t;
    }

    parser_error(p, t, "expected punctuator '%s'", spelling);
    return NULL;
}

static Token *expect_kind(Parser *p, TokenKind kind, const char *what) {
    Token *t = peek(p);
    if (t != NULL && t->type == kind) {
        p->current = t->next;
        return t;
    }

    parser_error(p, t, "expected %s", what);
    return NULL;
}
```

Diagnostics + recovery:

```c
static void parser_error(Parser *p, Token *at, const char *fmt, ...);

static void parser_sync(Parser *p) {
    Token *t;

    if (p == NULL) return;

    p->recovering = 1;
    for (t = p->current; t != NULL && t->type != TKN_EOF; t = t->next) {
        if (token_is(t, TKN_PUNCT, ";")) {
            p->current = t->next;
            p->recovering = 0;
            return;
        }

        if (token_is(t, TKN_PUNCT, "}")) {
            p->current = t;
            p->recovering = 0;
            return;
        }

        if (t->type == TKN_ID &&
            (token_is(t, TKN_ID, "if") || token_is(t, TKN_ID, "for") ||
             token_is(t, TKN_ID, "while") || token_is(t, TKN_ID, "return") ||
             token_is(t, TKN_ID, "int") || token_is(t, TKN_ID, "struct"))) {
            p->current = t;
            p->recovering = 0;
            return;
        }
    }

    p->current = t;
    p->recovering = 0;
}
```

---

## Grammar notation used in this section

Before Group G1, we need one shared notation guide.

### 1) Standard grammar notation (C11 N1570)

The C11 standard uses its own BNF-like notation in Annex A.

Important details:

- alternatives are usually listed as **separate indented lines**,
- optional items are written with `_opt` suffix,
- token sets sometimes appear under `one of` lists.

Example (C11 N1570, Annex A.2.4):

```text
function-definition:
    declaration-specifiers declarator declaration-listopt compound-statement
```

### 2) EBNF notation (our teaching conversion)

After showing the standard rule, we rewrite it to EBNF because it is easier to map to recursive-descent code.

| Symbol | Meaning | Example |
|---|---|---|
| `=` | defines a rule | `statement = ...` |
| `;` | end of rule | `... ;` |
| `\|` | alternative (OR) | `"int" \| "char"` |
| `[ x ]` | optional (0 or 1 time) | `[ "else" statement ]` |
| `{ x }` | repetition (0 or more) | `{ declaration }` |
| `{ x }+` | repetition (1 or more) | `{ declaration-specifier }+` |
| `( x )` | grouping | `( "+" \| "-" )` |
| `"..."` | terminal literal token | `";"` |
| `name` (no quotes) | nonterminal (another rule) | `declarator` |

### 3) Regex analogy (quick intuition)

EBNF is similar to regular-expression operators:

- `[x]` looks like optional `x?`,
- `{x}` looks like repetition `x*`,
- `{x}+` looks like repetition `x+`.

But grammar rules are stronger than regex: nonterminals can reference other rules recursively.

---

## Group G1 — Translation unit and function definitions

### Original grammar (C11 N1570, Annex A.2.4)

```text
translation-unit:
    external-declaration
    translation-unit external-declaration

external-declaration:
    function-definition
    declaration

function-definition:
    declaration-specifiers declarator declaration-listopt compound-statement
```

Note:

- C11 requires `declaration-specifiers` in `function-definition` (C11 N1570 §6.9.1, Annex A.2.4).
- The older ANSI C Yacc grammar had extra alternatives without `declaration-specifiers` (implicit `int` era, removed in C99 and therefore absent in C11).

### EBNF conversion

```ebnf
translation-unit      = { external-declaration } ;
external-declaration  = function-definition | declaration ;

function-definition   = declaration-specifiers declarator
                        [ declaration-list ]
                        compound-statement ;
```

Why this rewrite:

- left recursion in `translation_unit` becomes `{ ... }`,
- `declaration-listopt` becomes `[ declaration-list ]`.

### Recursive-descent implementation

```c
static ASTNode *parse_external_declaration(Parser *p);

static ASTNode *parse_translation_unit(Parser *p) {
    ASTNode *tu;

    if (p == NULL || p->current == NULL) return NULL;
    tu = ast_new(AST_TRANSLATION_UNIT, p->current->location);
    if (tu == NULL) return NULL;

    while (peek(p) != NULL && peek(p)->type != TKN_EOF) {
        ASTNode *ext = parse_external_declaration(p);
        if (ext != NULL) {
            ast_append(&tu->as.translation_unit.external_declarations, ext);
            continue;
        }

        parser_sync(p);
        if (peek(p) == NULL || peek(p)->type == TKN_EOF) break;
    }

    return tu;
}

static int looks_like_function_definition(Parser *p) {
    Parser probe;
    ASTNode *decl;

    if (p == NULL) return 0;
    probe = *p;

    if (parse_declaration_specifiers(&probe) == NULL) {
        return 0;
    }

    decl = parse_declarator(&probe);
    if (decl == NULL) return 0;

    return token_is(peek(&probe), TKN_PUNCT, "{");
}

static ASTNode *parse_external_declaration(Parser *p) {
    if (looks_like_function_definition(p)) {
        return parse_function_definition(p);
    }
    return parse_declaration(p);
}

static ASTNode *parse_function_definition(Parser *p) {
    ASTNode *fn;
    ASTNode *decl;

    if (p == NULL || peek(p) == NULL) return NULL;

    fn = ast_new(AST_FUNCTION_DEFINITION, peek(p)->location);
    if (fn == NULL) return NULL;

    {
        ASTNode *decl_specs = parse_declaration_specifiers(p);
        if (decl_specs == NULL) {
            parser_error(p, peek(p), "expected declaration specifiers in function definition");
            return NULL;
        }
        ast_append(&fn->as.function_definition.declaration_specifiers, decl_specs);
    }

    decl = parse_declarator(p);
    if (decl == NULL) {
        parser_error(p, peek(p), "expected function declarator");
        return NULL;
    }
    fn->as.function_definition.declarator = decl;

    while (is_declaration_start(peek(p))) {
        ASTNode *d = parse_declaration(p);
        if (d == NULL) {
            parser_sync(p);
            break;
        }
        ast_append(&fn->as.function_definition.declarations, d);
    }

    fn->as.function_definition.body = parse_compound_statement(p);
    if (fn->as.function_definition.body == NULL) {
        parser_error(p, peek(p), "expected function body");
        return NULL;
    }

    return fn;
}
```

---

## Group G2 — Declarations (including C11 features)

### Original grammar (C11 N1570, Annex A.2.2 + A.2.1 excerpt)

```text
declaration:
    declaration-specifiers init-declarator-listopt ;
    static_assert-declaration

declaration-specifiers:
    storage-class-specifier declaration-specifiersopt
    type-specifier declaration-specifiersopt
    type-qualifier declaration-specifiersopt
    function-specifier declaration-specifiersopt
    alignment-specifier declaration-specifiersopt

type-specifier:
    void
    char
    short
    int
    long
    float
    double
    signed
    unsigned
    _Bool
    _Complex
    atomic-type-specifier
    struct-or-union-specifier
    enum-specifier
    typedef-name

atomic-type-specifier:
    _Atomic ( type-name )

alignment-specifier:
    _Alignas ( type-name )
    _Alignas ( constant-expression )

static_assert-declaration:
    _Static_assert ( constant-expression , string-literal ) ;

generic-selection:
    _Generic ( assignment-expression , generic-assoc-list )
```

Note:

- `generic-selection` is formally part of expressions (C11 N1570 §6.5.1.1, Annex A.2.1).
- We still show it in this group because `_Generic` appears often next to C11 declaration features in teaching examples; full parsing path is implemented in Group G4.

### EBNF conversion

```ebnf
declaration              = static-assert-declaration
                         | declaration-specifiers [ init-declarator-list ] ";" ;

declaration-specifiers   = { storage-class-specifier
                           | type-specifier
                           | type-qualifier
                           | function-specifier
                           | alignment-specifier }+ ;

type-specifier           = "void" | "char" | "short" | "int" | "long"
                         | "float" | "double" | "signed" | "unsigned"
                         | "_Bool" | "_Complex"
                         | struct-or-union-specifier
                         | enum-specifier
                         | typedef-name
                         | atomic-type-specifier ;

atomic-type-specifier    = "_Atomic" "(" type-name ")" ;

alignment-specifier      = "_Alignas" "(" ( type-name | constant-expression ) ")" ;

static-assert-declaration = "_Static_assert" "(" constant-expression ","
                            string-literal ")" ";" ;

generic-selection        = "_Generic" "(" assignment-expression ","
                           generic-assoc-list ")" ;
```

### Recursive-descent implementation (core)

```c
static ASTNode *parse_declaration(Parser *p) {
    ASTNode *decl;

    if (match_id_kw(p, "_Static_assert")) {
        return parse_static_assert_declaration_after_kw(p);
    }

    if (!is_declaration_start(peek(p))) {
        return NULL;
    }

    decl = ast_new(AST_DECLARATION, peek(p)->location);
    if (decl == NULL) return NULL;

    if (!parse_declaration_specifiers_into(p, decl)) {
        parser_error(p, peek(p), "expected declaration specifiers");
        return NULL;
    }

    if (!token_is(peek(p), TKN_PUNCT, ";")) {
        ASTNode *item = parse_init_declarator(p);
        if (item == NULL) {
            parser_error(p, peek(p), "expected init declarator");
            parser_sync(p);
            return decl;
        }
        ast_append(&decl->as.declaration.init_declarators, item);

        while (match_punct(p, ",")) {
            item = parse_init_declarator(p);
            if (item == NULL) {
                parser_error(p, peek(p), "expected declarator after ','");
                break;
            }
            ast_append(&decl->as.declaration.init_declarators, item);
        }
    }

    expect_punct(p, ";");
    parser_define_symbols_from_declaration(p, decl);
    return decl;
}

static int parse_declaration_specifiers_into(Parser *p, ASTNode *decl) {
    int count = 0;

    while (is_decl_specifier_start(peek(p))) {
        ASTNode *spec = parse_declaration_specifier(p);
        if (spec == NULL) break;
        ast_append(&decl->as.declaration.declaration_specifiers, spec);
        count += 1;
    }

    return count > 0;
}

static ASTNode *parse_type_specifier(Parser *p) {
    Token *t = peek(p);
    if (t == NULL) return NULL;

    if (is_builtin_type_keyword(t)) {
        p->current = t->next;
        return ast_identifier_from_token(AST_TYPE_NAME, t);
    }

    if (token_is(t, TKN_ID, "struct") || token_is(t, TKN_ID, "union")) {
        return parse_struct_or_union_specifier(p);
    }

    if (token_is(t, TKN_ID, "enum")) {
        return parse_enum_specifier(p);
    }

    if (token_is(t, TKN_ID, "_Atomic")) {
        return parse_atomic_type_specifier(p);
    }

    if (is_typedef_name_token(t)) {
        p->current = t->next;
        return ast_identifier_from_token(AST_TYPE_NAME, t);
    }

    return NULL;
}

static ASTNode *parse_atomic_type_specifier(Parser *p) {
    ASTNode *node;

    if (!match_id_kw(p, "_Atomic")) return NULL;
    node = ast_new(AST_ATOMIC_TYPE_SPEC, peek(p)->location);
    if (node == NULL) return NULL;

    expect_punct(p, "(");
    node->as.cast.type = parse_type_name(p);
    expect_punct(p, ")");
    return node;
}

static ASTNode *parse_alignment_specifier(Parser *p) {
    ASTNode *node;

    if (!match_id_kw(p, "_Alignas")) return NULL;
    node = ast_new(AST_ALIGNAS_SPEC, peek(p)->location);
    if (node == NULL) return NULL;

    expect_punct(p, "(");
    if (is_type_name_start(peek(p))) {
        node->as.cast.type = parse_type_name(p);
    } else {
        node->as.single_expr.expr = parse_constant_expression(p);
    }
    expect_punct(p, ")");
    return node;
}

static ASTNode *parse_static_assert_declaration_after_kw(Parser *p) {
    ASTNode *node;

    node = ast_new(AST_STATIC_ASSERT_DECL, peek(p)->location);
    if (node == NULL) return NULL;

    expect_punct(p, "(");
    node->as.list.items.items[0] = parse_constant_expression(p);
    expect_punct(p, ",");
    node->as.list.items.items[1] = parse_string_literal(p);
    expect_punct(p, ")");
    expect_punct(p, ";");
    return node;
}
```

### Original grammar for declarators (C11 N1570, Annex A.2.2 excerpt)

```text
declarator:
    pointeropt direct-declarator

direct-declarator:
    identifier
    ( declarator )
    direct-declarator [ type-qualifier-listopt assignment-expressionopt ]
    direct-declarator [ static type-qualifier-listopt assignment-expression ]
    direct-declarator [ type-qualifier-list static assignment-expression ]
    direct-declarator [ type-qualifier-listopt * ]
    direct-declarator ( parameter-type-list )
    direct-declarator ( identifier-listopt )

pointer:
    * type-qualifier-listopt
    * type-qualifier-listopt pointer
```

```ebnf
declarator         = [ pointer ] direct-declarator ;
direct-declarator  = identifier | "(" declarator ")"
                     { "[" ... "]" | "(" ... ")" } ;
```

```c
static ASTNode *parse_declarator(Parser *p) {
    ASTNode *ptr = NULL;
    ASTNode *direct;

    if (token_is(peek(p), TKN_PUNCT, "*")) {
        ptr = parse_pointer(p);
    }

    direct = parse_direct_declarator(p);
    if (direct == NULL) return NULL;

    if (ptr == NULL) return direct;
    ptr->as.single_expr.expr = direct;
    return ptr;
}

static ASTNode *parse_pointer(Parser *p) {
    ASTNode *head = ast_new(AST_POINTER_DECLARATOR, peek(p)->location);
    ASTNode *tail = head;

    while (match_punct(p, "*")) {
        parse_type_qualifier_list_opt(p, tail);
        if (token_is(peek(p), TKN_PUNCT, "*")) {
            ASTNode *next = ast_new(AST_POINTER_DECLARATOR, peek(p)->location);
            tail->as.single_expr.expr = next;
            tail = next;
        }
    }

    return head;
}

static ASTNode *parse_direct_declarator(Parser *p) {
    ASTNode *base;

    if (peek(p)->type == TKN_ID) {
        Token *id = expect_kind(p, TKN_ID, "identifier");
        base = ast_identifier_from_token(AST_IDENTIFIER_DECLARATOR, id);
    } else if (match_punct(p, "(")) {
        base = parse_declarator(p);
        expect_punct(p, ")");
    } else {
        return NULL;
    }

    for (;;) {
        if (match_punct(p, "(")) {
            ASTNode *fn = ast_new(AST_FUNCTION_DECLARATOR, peek(p)->location);
            fn->as.single_expr.expr = base;
            if (!match_punct(p, ")")) {
                parse_parameter_type_list_into(p, fn);
                expect_punct(p, ")");
            }
            base = fn;
            continue;
        }

        if (match_punct(p, "[")) {
            ASTNode *arr = ast_new(AST_ARRAY_DECLARATOR, peek(p)->location);
            arr->as.single_expr.expr = base;
            if (!match_punct(p, "]")) {
                arr->as.cast.expr = parse_assignment_expression(p);
                expect_punct(p, "]");
            }
            base = arr;
            continue;
        }

        break;
    }

    return base;
}
```

---

## Group G3 — Statements

### Original grammar (C11 N1570, Annex A.2.3 excerpt)

```text
statement:
    labeled-statement
    compound-statement
    expression-statement
    selection-statement
    iteration-statement
    jump-statement

compound-statement:
    { block-item-listopt }

selection-statement:
    if ( expression ) statement
    if ( expression ) statement else statement
    switch ( expression ) statement

iteration-statement:
    while ( expression ) statement
    do statement while ( expression ) ;
    for ( expressionopt ; expressionopt ; expressionopt ) statement
    for ( declaration expressionopt ; expressionopt ) statement
```

### EBNF conversion

```ebnf
statement          = labeled-statement
                   | compound-statement
                   | expression-statement
                   | selection-statement
                   | iteration-statement
                   | jump-statement ;

compound-statement = "{" { block-item } "}" ;
block-item         = declaration | statement ;

selection-statement = "if" "(" expression ")" statement [ "else" statement ]
                    | "switch" "(" expression ")" statement ;

iteration-statement = "while" "(" expression ")" statement
                    | "do" statement "while" "(" expression ")" ";"
                    | "for" "(" ( declaration | expression-statement )
                                 expression-statement
                                 [ expression ] ")"
                                 statement ;
```

### Recursive-descent implementation

```c
static ASTNode *parse_statement(Parser *p) {
    Token *t = peek(p);
    if (t == NULL) return NULL;

    if (token_is(t, TKN_PUNCT, "{")) return parse_compound_statement(p);
    if (token_is(t, TKN_ID, "if") || token_is(t, TKN_ID, "switch"))
        return parse_selection_statement(p);
    if (token_is(t, TKN_ID, "while") || token_is(t, TKN_ID, "do") || token_is(t, TKN_ID, "for"))
        return parse_iteration_statement(p);
    if (token_is(t, TKN_ID, "goto") || token_is(t, TKN_ID, "continue") ||
        token_is(t, TKN_ID, "break") || token_is(t, TKN_ID, "return"))
        return parse_jump_statement(p);
    if (token_is(t, TKN_ID, "case") || token_is(t, TKN_ID, "default") ||
        (t->type == TKN_ID && t->next != NULL && token_is(t->next, TKN_PUNCT, ":")))
        return parse_labeled_statement(p);

    return parse_expression_statement(p);
}

static ASTNode *parse_compound_statement(Parser *p) {
    ASTNode *node;

    expect_punct(p, "{");
    scope_enter(p->symbols);

    node = ast_new(AST_COMPOUND_STMT, peek(p)->location);
    if (node == NULL) return NULL;

    while (!token_is(peek(p), TKN_PUNCT, "}") && peek(p)->type != TKN_EOF) {
        ASTNode *item;
        if (is_declaration_start(peek(p))) {
            item = parse_declaration(p);
        } else {
            item = parse_statement(p);
        }

        if (item == NULL) {
            parser_sync(p);
            continue;
        }

        ast_append(&node->as.list.items, item);
    }

    expect_punct(p, "}");
    scope_exit(p->symbols);
    return node;
}
```

---

## Group G4 — Expressions

### Original grammar (C11 N1570, Annex A.2.1 excerpt)

```text
primary-expression:
    identifier
    constant
    string-literal
    ( expression )
    generic-selection

postfix-expression:
    primary-expression
    postfix-expression [ expression ]
    postfix-expression ( argument-expression-listopt )
    postfix-expression . identifier
    postfix-expression -> identifier
    postfix-expression ++
    postfix-expression --
    ( type-name ) { initializer-list }
    ( type-name ) { initializer-list , }

unary-expression:
    postfix-expression
    ++ unary-expression
    -- unary-expression
    unary-operator cast-expression
    sizeof unary-expression
    sizeof ( type-name )
    _Alignof ( type-name )

conditional-expression:
    logical-OR-expression
    logical-OR-expression ? expression : conditional-expression

assignment-expression:
    conditional-expression
    unary-expression assignment-operator assignment-expression

expression:
    assignment-expression
    expression , assignment-expression
```

### EBNF conversion (precedence-oriented)

```ebnf
primary-expression     = identifier | constant | string-literal
                       | "(" expression ")"
                       | generic-selection ;

postfix-expression     = primary-expression
                         { "[" expression "]"
                         | "(" [ argument-expression-list ] ")"
                         | ("." | "->") identifier
                         | "++" | "--" } ;

unary-expression       = postfix-expression
                       | ( "++" | "--" | "&" | "*" | "+" | "-" | "~" | "!" ) cast-expression
                       | "sizeof" ( unary-expression | "(" type-name ")" )
                       | "_Alignof" "(" type-name ")" ;

conditional-expression = logical-or-expression
                       [ "?" expression ":" conditional-expression ] ;

assignment-expression  = conditional-expression
                       | unary-expression assignment-operator assignment-expression ;

expression             = assignment-expression { "," assignment-expression } ;
```

### Recursive-descent implementation (selected core)

```c
static ASTNode *parse_primary_expression(Parser *p) {
    Token *t = peek(p);

    if (t == NULL) return NULL;

    if (t->type == TKN_ID) {
        if (token_is(t, TKN_ID, "_Generic")) {
            return parse_generic_selection(p);
        }

        p->current = t->next;
        return ast_identifier_from_token(AST_IDENTIFIER_EXPR, t);
    }

    if (t->type == TKN_NUM) {
        p->current = t->next;
        return ast_literal_from_token(AST_CONSTANT_EXPR, t);
    }

    if (t->type == TKN_STR) {
        p->current = t->next;
        return ast_literal_from_token(AST_STRING_LITERAL_EXPR, t);
    }

    if (match_punct(p, "(")) {
        ASTNode *expr = parse_expression(p);
        expect_punct(p, ")");
        return expr;
    }

    return NULL;
}

static ASTNode *parse_postfix_expression(Parser *p) {
    ASTNode *expr = parse_primary_expression(p);
    if (expr == NULL) return NULL;

    for (;;) {
        if (match_punct(p, "[")) {
            ASTNode *idx = parse_expression(p);
            ASTNode *node = ast_new(AST_SUBSCRIPT_EXPR, expr->location);
            node->as.binary.lhs = expr;
            node->as.binary.rhs = idx;
            expect_punct(p, "]");
            expr = node;
            continue;
        }

        if (match_punct(p, "(")) {
            ASTNode *call = ast_new(AST_CALL_EXPR, expr->location);
            call->as.call.callee = expr;
            if (!match_punct(p, ")")) {
                ast_append(&call->as.call.args, parse_assignment_expression(p));
                while (match_punct(p, ",")) {
                    ast_append(&call->as.call.args, parse_assignment_expression(p));
                }
                expect_punct(p, ")");
            }
            expr = call;
            continue;
        }

        if (match_punct(p, ".") || match_punct(p, "->")) {
            int arrow = token_is(p->current, TKN_PUNCT, "->");
            Token *id = expect_kind(p, TKN_ID, "member name");
            ASTNode *m = ast_new(AST_MEMBER_EXPR, expr->location);
            m->as.member.base = expr;
            m->as.member.member_name = id->pos;
            m->as.member.member_name_len = id->len;
            m->as.member.is_arrow = arrow;
            expr = m;
            continue;
        }

        if (match_punct(p, "++")) {
            ASTNode *n = ast_new(AST_POST_INC_EXPR, expr->location);
            n->as.single_expr.expr = expr;
            expr = n;
            continue;
        }

        if (match_punct(p, "--")) {
            ASTNode *n = ast_new(AST_POST_DEC_EXPR, expr->location);
            n->as.single_expr.expr = expr;
            expr = n;
            continue;
        }

        break;
    }

    return expr;
}

static ASTNode *parse_generic_selection(Parser *p) {
    ASTNode *node;

    if (!match_id_kw(p, "_Generic")) return NULL;
    node = ast_new(AST_GENERIC_SELECTION_EXPR, peek(p)->location);
    if (node == NULL) return NULL;

    expect_punct(p, "(");
    node->as.generic_selection.assignment_expr = parse_assignment_expression(p);
    expect_punct(p, ",");
    parse_generic_assoc_list_into(p, node);
    expect_punct(p, ")");

    return node;
}
```

Binary precedence chain (not optimized on purpose):

```c
static ASTNode *parse_multiplicative_expression(Parser *p);
static ASTNode *parse_additive_expression(Parser *p);
static ASTNode *parse_shift_expression(Parser *p);
static ASTNode *parse_relational_expression(Parser *p);
static ASTNode *parse_equality_expression(Parser *p);
static ASTNode *parse_and_expression(Parser *p);
static ASTNode *parse_exclusive_or_expression(Parser *p);
static ASTNode *parse_inclusive_or_expression(Parser *p);
static ASTNode *parse_logical_and_expression(Parser *p);
static ASTNode *parse_logical_or_expression(Parser *p);
```

Each function:

- calls the next tighter precedence parser,
- then loops over its operators,
- builds left-associative `AST_BINARY_EXPR` nodes.

This is repetitive but very readable for beginners.

---

## Symbol table interaction (parser responsibilities only)

In this tutorial split:

- parser **does**: scope management + symbol insertion from declarations,
- parser **does not**: full type checking, implicit conversion validation, assignment compatibility checks.

Those semantic checks are intentionally deferred to code generation phase in this project workflow.

Minimal integration points:

```c
/* in parse_compound_statement */
scope_enter(p->symbols);
...
scope_exit(p->symbols);

/* after successful declaration parsing */
parser_define_symbols_from_declaration(p, decl_ast);
```

---

## Error reporting and recovery

Error format (example):

```text
error: expected ')' after parameter list
  at file main.c:12:24
  token: '{'
```

Recovery strategy (first version):

1. report one local syntax error,
2. enter recovery mode,
3. skip until safe boundary:
   - `;`
   - `}`
   - top-level starters (`int`, `struct`, `if`, `for`, etc.),
4. resume normal parsing.

This allows collecting multiple errors in one run.

### Recovery walkthroughs

Missing `;` in declaration:

```c
int x
int y;
```

- parser fails at end of first declaration,
- recovery skips until it reaches `int` of `int y;`,
- parser continues and still emits AST for `y`.

Malformed declarator:

```c
int (*f(;
```

- parser reports declarator mismatch,
- recovery synchronizes at `;` or `}`,
- outer translation-unit parsing continues.

---

## End-to-end example

Input:

```c
_Alignas(16) int g = 3;

int max(int a, int b) {
    _Static_assert(1, "always true");
    return _Generic(a, int: (a > b ? a : b), default: b);
}
```

High-level AST sketch:

```text
TRANSLATION_UNIT
  DECLARATION
    ALIGNAS_SPEC(16)
    TYPE_NAME(int)
    INIT_DECLARATOR
      IDENTIFIER_DECLARATOR(g)
      CONSTANT_EXPR(3)

  FUNCTION_DEFINITION
    TYPE_NAME(int)
    FUNCTION_DECLARATOR(max)
      PARAMETER_DECLARATION(int a)
      PARAMETER_DECLARATION(int b)
    COMPOUND_STMT
      STATIC_ASSERT_DECL(1, "always true")
      RETURN_STMT
        GENERIC_SELECTION_EXPR
          control: IDENTIFIER_EXPR(a)
          assoc: int -> CONDITIONAL_EXPR(a > b ? a : b)
          assoc: default -> IDENTIFIER_EXPR(b)
```

Minimal driver:

```c
ASTNode *parse_translation_unit_entry(Token *tokens, SymbolTable *symbols) {
    Parser p;
    p.current = tokens;
    p.error_count = 0;
    p.recovering = 0;
    p.symbols = symbols;

    return parse_translation_unit(&p);
}
```

---

## What we intentionally did **not** optimize yet

Didactic priority first. Current parser is intentionally verbose.

Potential future optimizations:

1. **Operator precedence table-driven parser**
   - reduce repeated `parse_*_expression` code.

2. **Lookahead memoization in declaration/function disambiguation**
   - avoid reparsing in `looks_like_function_definition`.

3. **Arena allocator for AST nodes**
   - simpler lifetime management and faster bulk free.

4. **Token classification caches**
   - speed up `is_declaration_start`/keyword checks.

These are improvements for a later cleanup phase, not for the first teaching implementation.

---

## Section recap

You now have a complete recursive-descent parser blueprint that:

- follows C11-oriented grammar groups,
- presents original grammar then EBNF then implementation,
- includes C11 forms `_Alignas`, `_Atomic`, `_Static_assert`, `_Generic`,
- builds an explicit AST,
- updates scopes/symbols,
- and recovers after syntax errors.

Forward reference: the next major section will walk this AST and emit target code.