# Information Structures

This section defines the semantic data model used after preprocessing and before full parser/codegen work.

Input to this stage:

- token stream produced by tokenizer + preprocessor,
- source locations (`TokenLocation`) already available for diagnostics.

Output of this stage:

- reusable C structs/enums representing **types**, **symbols**, **scopes**, and **function metadata**.

Why this matters:

- parser code needs a concrete representation for declarations,
- semantic checks need reliable name lookup across nested scopes,
- code generation later depends on final type and linkage information.

This section is grounded in:

- C11 type model (C11 N1570, §6.2.5),
- scope and linkage rules (C11 N1570, §6.2.1, §6.2.2),
- declaration specifiers and qualifiers (C11 N1570, §6.7.1, §6.7.3),
- declarator/parameter structure (C11 N1570, §6.7.6),
- struct/union/enum declarations (C11 N1570, §6.7.2.1, §6.7.2.2).

Forward reference: parser section will map declaration grammar to these structures using ANSI C Yacc grammar productions (`declaration_specifiers`, `declarator`, `direct_declarator`, `parameter_type_list`).

---

## Concepts introduced first

### Type

A type describes memory interpretation and valid operations (`int`, pointer-to-`char`, function returning `double`, etc.).

### Symbol

A symbol binds a name to semantic information (type, storage class, scope depth, declaration location).

### Scope

A scope defines visibility boundaries for identifiers. We track nested scopes with a depth counter.

### Function metadata

Functions need extra metadata beyond a plain symbol: declaration vs definition state, linkage, and normalized function type.

---

## C11 scope and linkage model (used by our structures)

### Scope kinds (C11 N1570, §6.2.1)

- **file scope**: declarations outside functions,
- **block scope**: declarations inside `{ ... }`,
- **function-prototype scope**: names in function parameter type lists,
- **function scope**: only for labels.

Initial implementation focus:

- file scope + block scope,
- explicit note fields for future extension to prototype/function-label rules.

### Linkage kinds (C11 N1570, §6.2.2)

- **external linkage**: name visible across translation units,
- **internal linkage**: visible only inside current translation unit,
- **no linkage**: block-local names, parameters, etc.

---

## Type system model

We use a tagged representation: `TypeKind` + `CType` union payload.

Design choice:

- keep model explicit and teachable,
- no type interning yet,
- dynamic arrays from section 1 (`AC_ARRAY_DEFINE`) for member/parameter collections.

### Type kinds

```c
typedef enum TypeKind {
    TY_VOID,
    TY_BOOL,

    TY_CHAR,
    TY_SCHAR,
    TY_UCHAR,
    TY_SHORT,
    TY_USHORT,
    TY_INT,
    TY_UINT,
    TY_LONG,
    TY_ULONG,
    TY_LLONG,
    TY_ULLONG,

    TY_FLOAT,
    TY_DOUBLE,
    TY_LDOUBLE,

    TY_POINTER,
    TY_ARRAY,
    TY_FUNCTION,
    TY_STRUCT,
    TY_UNION,
    TY_ENUM
} TypeKind;
```

### Shared qualifier flags (C11 N1570, §6.7.3)

```c
enum {
    TYPE_QUAL_CONST    = 1u << 0,
    TYPE_QUAL_VOLATILE = 1u << 1,
    TYPE_QUAL_RESTRICT = 1u << 2
};
```

### Supporting nodes

```c
typedef struct CType CType;
typedef CType *CTypePtr;

typedef struct StructMember {
    const char *name;
    CType *type;
    size_t offset_bytes; /* set later during layout */
} StructMember;
AC_ARRAY_DEFINE(StructMember);

typedef struct EnumConstant {
    const char *name;
    long long value;
} EnumConstant;
AC_ARRAY_DEFINE(EnumConstant);

typedef struct Parameter {
    const char *name; /* can be NULL in abstract declarations */
    CType *type;
} Parameter;
AC_ARRAY_DEFINE(Parameter);

AC_ARRAY_DEFINE(CTypePtr);
```

### Composite type payloads

```c
typedef struct PointerType {
    CType *pointee;
} PointerType;

typedef struct ArrayType {
    CType *element;
    size_t count; /* 0 when unspecified */
    int is_vla;   /* 1 => variable length array */
} ArrayType;

typedef struct FunctionType {
    CType *return_type;
    ParameterArray params;
    int is_variadic;
} FunctionType;

typedef struct StructType {
    const char *tag_name;      /* can be NULL for anonymous */
    StructMemberArray members;
    int is_complete;           /* 0 => forward declaration */
} StructType;

typedef struct EnumType {
    const char *tag_name;      /* can be NULL for anonymous */
    EnumConstantArray constants;
    int is_complete;
} EnumType;
```

### Main type node (`CType`)

```c
struct CType {
    TypeKind kind;
    unsigned qualifiers; /* TYPE_QUAL_* bitmask */

    union {
        PointerType pointer;
        ArrayType array;
        FunctionType function;
        StructType struct_type;
        StructType union_type; /* same shape as struct */
        EnumType enum_type;
    } as;
};
```

---

## `type_describe`: debug helper for diagnostics

This helper is intentionally simple. It is for debug messages, not full C declarator pretty-printing.

```c
#include <stdio.h>
#include <string.h>

static int append_text(char *out, size_t out_cap, size_t *io_len, const char *text) {
    size_t text_len;

    if (out == NULL || io_len == NULL || text == NULL) {
        return 0;
    }

    text_len = strlen(text);
    if (*io_len + text_len + 1 > out_cap) {
        return 0;
    }

    memcpy(out + *io_len, text, text_len);
    *io_len += text_len;
    out[*io_len] = '\0';
    return 1;
}

static int type_describe_rec(const CType *type, char *out, size_t out_cap, size_t *io_len) {
    char buf[64];

    if (type == NULL) {
        return append_text(out, out_cap, io_len, "<null-type>");
    }

    switch (type->kind) {
        case TY_VOID:    return append_text(out, out_cap, io_len, "void");
        case TY_BOOL:    return append_text(out, out_cap, io_len, "_Bool");
        case TY_CHAR:    return append_text(out, out_cap, io_len, "char");
        case TY_SCHAR:   return append_text(out, out_cap, io_len, "signed char");
        case TY_UCHAR:   return append_text(out, out_cap, io_len, "unsigned char");
        case TY_SHORT:   return append_text(out, out_cap, io_len, "short");
        case TY_USHORT:  return append_text(out, out_cap, io_len, "unsigned short");
        case TY_INT:     return append_text(out, out_cap, io_len, "int");
        case TY_UINT:    return append_text(out, out_cap, io_len, "unsigned int");
        case TY_LONG:    return append_text(out, out_cap, io_len, "long");
        case TY_ULONG:   return append_text(out, out_cap, io_len, "unsigned long");
        case TY_LLONG:   return append_text(out, out_cap, io_len, "long long");
        case TY_ULLONG:  return append_text(out, out_cap, io_len, "unsigned long long");
        case TY_FLOAT:   return append_text(out, out_cap, io_len, "float");
        case TY_DOUBLE:  return append_text(out, out_cap, io_len, "double");
        case TY_LDOUBLE: return append_text(out, out_cap, io_len, "long double");

        case TY_POINTER:
            if (!type_describe_rec(type->as.pointer.pointee, out, out_cap, io_len)) {
                return 0;
            }
            return append_text(out, out_cap, io_len, "*");

        case TY_ARRAY:
            if (!type_describe_rec(type->as.array.element, out, out_cap, io_len)) {
                return 0;
            }
            if (type->as.array.is_vla) {
                return append_text(out, out_cap, io_len, "[vla]");
            }
            snprintf(buf, sizeof(buf), "[%zu]", type->as.array.count);
            return append_text(out, out_cap, io_len, buf);

        case TY_FUNCTION:
            if (!append_text(out, out_cap, io_len, "fn(")) {
                return 0;
            }
            if (!append_text(out, out_cap, io_len, "...) -> ")) {
                return 0;
            }
            return type_describe_rec(type->as.function.return_type, out, out_cap, io_len);

        case TY_STRUCT:
            return append_text(out, out_cap, io_len,
                               type->as.struct_type.tag_name ? "struct <tag>" : "struct <anon>");
        case TY_UNION:
            return append_text(out, out_cap, io_len,
                               type->as.union_type.tag_name ? "union <tag>" : "union <anon>");
        case TY_ENUM:
            return append_text(out, out_cap, io_len,
                               type->as.enum_type.tag_name ? "enum <tag>" : "enum <anon>");
        default:
            return append_text(out, out_cap, io_len, "<unknown-type>");
    }
}

/* Returns 1 on success, 0 on output overflow/invalid input. */
static int type_describe(const CType *type, char *out, size_t out_cap) {
    size_t len = 0;

    if (out == NULL || out_cap == 0) {
        return 0;
    }

    out[0] = '\0';
    return type_describe_rec(type, out, out_cap, &len);
}
```

---

## Symbol table model

We track symbols in a flat dynamic array with a current `scope_depth`.

Why this strategy now:

- implementation is short and transparent,
- directly compatible with section 1 array macros,
- sufficient for tutorial scale before introducing hash maps.

### Storage class and linkage enums

```c
typedef enum StorageClass {
    SC_NONE,
    SC_AUTO,
    SC_REGISTER,
    SC_STATIC,
    SC_EXTERN,
    SC_TYPEDEF
} StorageClass;

typedef enum LinkageKind {
    LINK_NONE,
    LINK_INTERNAL,
    LINK_EXTERNAL
} LinkageKind;
```

### Symbol and table structures

`TokenLocation` is reused from tokenizer section.

```c
typedef struct Symbol {
    const char *name;
    CType *type;

    StorageClass storage_class;
    LinkageKind linkage;
    size_t scope_depth;

    TokenLocation location; /* declaration point for diagnostics */

    int has_const_value;    /* useful for enum constants */
    long long const_value;
} Symbol;

AC_ARRAY_DEFINE(Symbol);

typedef struct SymbolTable {
    SymbolArray entries;
    size_t scope_depth;
} SymbolTable;
```

### Core symbol APIs

```c
#include <string.h>

static void symbol_table_init(SymbolTable *tab) {
    if (tab == NULL) {
        return;
    }
    AC_ARRAY_CREATE(tab->entries, 32);
    tab->scope_depth = 0;
}

static void symbol_table_destroy(SymbolTable *tab) {
    if (tab == NULL) {
        return;
    }
    AC_ARRAY_DESTROY(tab->entries);
    tab->scope_depth = 0;
}

static void scope_enter(SymbolTable *tab) {
    if (tab == NULL) {
        return;
    }
    tab->scope_depth += 1;
}

/* Removes all declarations from current scope depth and exits scope. */
static void scope_exit(SymbolTable *tab) {
    size_t i;

    if (tab == NULL) {
        return;
    }
    if (tab->scope_depth == 0) {
        return;
    }

    i = tab->entries.count;
    while (i > 0) {
        i -= 1;
        if (tab->entries.items[i].scope_depth == tab->scope_depth) {
            AC_ARRAY_REMOVE(tab->entries, i);
        }
    }

    tab->scope_depth -= 1;
}

/* Finds name only in current scope. */
static Symbol *symbol_lookup_current(SymbolTable *tab, const char *name) {
    size_t i;

    if (tab == NULL || name == NULL) {
        return NULL;
    }

    for (i = tab->entries.count; i > 0; --i) {
        Symbol *s = &tab->entries.items[i - 1];
        if (s->scope_depth == tab->scope_depth && strcmp(s->name, name) == 0) {
            return s;
        }
    }

    return NULL;
}

/* Finds visible name from innermost to outermost scope. */
static Symbol *symbol_lookup(SymbolTable *tab, const char *name) {
    size_t i;

    if (tab == NULL || name == NULL) {
        return NULL;
    }

    for (i = tab->entries.count; i > 0; --i) {
        Symbol *s = &tab->entries.items[i - 1];
        if (strcmp(s->name, name) == 0) {
            return s;
        }
    }

    return NULL;
}

/* Returns 1 on success, 0 on redefinition-in-same-scope or memory failure. */
static int symbol_define(SymbolTable *tab, const Symbol *sym) {
    if (tab == NULL || sym == NULL || sym->name == NULL || sym->type == NULL) {
        return 0;
    }

    if (symbol_lookup_current(tab, sym->name) != NULL) {
        return 0; /* redefinition in same scope */
    }

    AC_ARRAY_PUSH(tab->entries, *sym);
    if (tab->entries.count == 0) {
        return 0;
    }

    tab->entries.items[tab->entries.count - 1].scope_depth = tab->scope_depth;
    return 1;
}
```

---

## FunctionInfo model

A function appears both as a symbol and as a declaration/definition entity.

We keep a dedicated structure for parser + semantic checks:

```c
typedef struct FunctionInfo {
    const char *name;
    FunctionType *type;

    int is_defined; /* 0 => declaration only, 1 => definition seen */
    LinkageKind linkage;

    TokenLocation location;
} FunctionInfo;

typedef FunctionInfo *FunctionInfoPtr;
AC_ARRAY_DEFINE(FunctionInfoPtr);
```

---

## End-to-end example 1: scope shadowing

Goal:

- file scope: `int x;`
- inner block: `float x;`
- lookup inside block returns float symbol,
- after block exit lookup returns file-scope int symbol.

```c
#include <stdio.h>
#include <string.h>

static CType g_int_type = { .kind = TY_INT, .qualifiers = 0 };
static CType g_float_type = { .kind = TY_FLOAT, .qualifiers = 0 };

int main(void) {
    SymbolTable tab;
    Symbol sx_file;
    Symbol sx_block;
    Symbol *found;
    char type_text[128];

    symbol_table_init(&tab);
    if (tab.entries.items == NULL && tab.entries.capacity != 0) {
        fprintf(stderr, "symbol_table_init failed\n");
        return 1;
    }

    memset(&sx_file, 0, sizeof(sx_file));
    sx_file.name = "x";
    sx_file.type = &g_int_type;
    sx_file.storage_class = SC_EXTERN;
    sx_file.linkage = LINK_EXTERNAL;
    if (!symbol_define(&tab, &sx_file)) {
        fprintf(stderr, "failed to define file-scope x\n");
        symbol_table_destroy(&tab);
        return 1;
    }

    scope_enter(&tab);

    memset(&sx_block, 0, sizeof(sx_block));
    sx_block.name = "x";
    sx_block.type = &g_float_type;
    sx_block.storage_class = SC_AUTO;
    sx_block.linkage = LINK_NONE;
    if (!symbol_define(&tab, &sx_block)) {
        fprintf(stderr, "failed to define block-scope x\n");
        symbol_table_destroy(&tab);
        return 1;
    }

    found = symbol_lookup(&tab, "x");
    if (found == NULL || !type_describe(found->type, type_text, sizeof(type_text))) {
        fprintf(stderr, "lookup/type_describe failed inside block\n");
        symbol_table_destroy(&tab);
        return 1;
    }
    printf("Inside block, x is: %s\n", type_text); /* expected: float */

    scope_exit(&tab);

    found = symbol_lookup(&tab, "x");
    if (found == NULL || !type_describe(found->type, type_text, sizeof(type_text))) {
        fprintf(stderr, "lookup/type_describe failed after scope exit\n");
        symbol_table_destroy(&tab);
        return 1;
    }
    printf("After block, x is: %s\n", type_text); /* expected: int */

    symbol_table_destroy(&tab);
    return 0;
}
```

---

## End-to-end example 2: struct member lookup

Goal:

- define `struct Pair { int left; int right; }`,
- query member metadata by name.

```c
static StructMember *struct_find_member(StructType *st, const char *name) {
    size_t i;

    if (st == NULL || name == NULL) {
        return NULL;
    }

    for (i = 0; i < st->members.count; ++i) {
        if (strcmp(st->members.items[i].name, name) == 0) {
            return &st->members.items[i];
        }
    }

    return NULL;
}

int main(void) {
    CType int_type;
    CType pair_type;
    StructMember m;
    StructMember *found;

    int_type.kind = TY_INT;
    int_type.qualifiers = 0;

    pair_type.kind = TY_STRUCT;
    pair_type.qualifiers = 0;
    pair_type.as.struct_type.tag_name = "Pair";
    pair_type.as.struct_type.is_complete = 1;
    AC_ARRAY_CREATE(pair_type.as.struct_type.members, 2);
    if (pair_type.as.struct_type.members.items == NULL) {
        fprintf(stderr, "members array allocation failed\n");
        return 1;
    }

    m.name = "left";
    m.type = &int_type;
    m.offset_bytes = 0;
    AC_ARRAY_PUSH(pair_type.as.struct_type.members, m);

    m.name = "right";
    m.type = &int_type;
    m.offset_bytes = sizeof(int);
    AC_ARRAY_PUSH(pair_type.as.struct_type.members, m);

    found = struct_find_member(&pair_type.as.struct_type, "right");
    if (found == NULL) {
        fprintf(stderr, "member lookup failed\n");
        AC_ARRAY_DESTROY(pair_type.as.struct_type.members);
        return 1;
    }

    printf("Found member '%s' at offset %zu\n", found->name, found->offset_bytes);

    AC_ARRAY_DESTROY(pair_type.as.struct_type.members);
    return 0;
}
```

---

## Practical limits of this first implementation

What is intentionally simplified for now:

- no canonicalized (interned) type graph,
- no hash table for symbol lookup,
- no full declarator printer (`type_describe` is debug-oriented),
- no complete handling yet for function-prototype scope and label scope,
- no full VLA semantic validation, only `is_vla` field.

These are valid next steps once parser and semantic passes are integrated.
