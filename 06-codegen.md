# Code Generation

This section turns the parser output into machine-oriented output.

Input to this stage:

- AST from section 5,
- symbol/type metadata from section 4,
- semantic diagnostics context.

Output of this stage:

- semantic validation report (must pass before emission),
- target assembly text (`.s`) for one concrete backend,
- stable backend abstraction to add more targets later.

Why this matters:

- parser proves syntax; code generation must prove executable meaning,
- machine code needs concrete calling convention + storage layout,
- a clean backend boundary avoids rewriting the compiler per architecture.

References used in this section:

- conversions and usual arithmetic conversions (C11 N1570, §6.3.1.1, §6.3.1.8),
- assignment constraints (C11 N1570, §6.5.16),
- additive/multiplicative/logical expression constraints (C11 N1570, §6.5.5, §6.5.6, §6.5.13, §6.5.14),
- function calls and return constraints (C11 N1570, §6.5.2.2, §6.8.6.4).

---

## Concept introduced first: lowering

**Lowering** means converting high-level structures into lower-level operations.

- AST node: `a + b * c`
- lowered shape: evaluate `b * c`, then add `a`, then store result

Lowering is the bridge between language rules and machine instructions.

---

## Pipeline and coverage

We split code generation into two explicit phases:

1. **Semantic pass** (no instructions emitted)
2. **Emission pass** (AST lowered to target assembly)

We keep this separation on purpose:

- easier diagnostics,
- easier backend testing,
- cleaner future extension to optimization/IR.

### Why direct lowering first (AST -> assembly)

Two options exist:

- **AST -> IR -> assembly**: cleaner for big compilers, but more concepts at once.
- **AST -> assembly directly**: fewer moving parts for first backend.

This tutorial chooses **direct lowering** first. We still design interfaces so adding IR later is possible.

### C11 subset covered in this first codegen version

- global variables,
- local variables,
- integer/character constants,
- arithmetic + comparisons + logical operations,
- assignments,
- `if` / `if-else`, `while`, `for`,
- function definitions/calls,
- `return`.

Deferred examples for a later refinement pass:

- full aggregate initializer lowering,
- bit-fields,
- floating-point ABI details,
- full pointer arithmetic scaling across all composite types.

---

## Backend abstraction (multi-platform by design)

Before writing any ARM64 details, we define the target-independent interface.

### Backend interface

```c
typedef enum CGValueClass {
    CG_VAL_INT,
    CG_VAL_PTR,
    CG_VAL_ADDR,
    CG_VAL_BOOL
} CGValueClass;

typedef struct CGValue {
    int reg_id;              /* backend register id */
    CGValueClass vclass;
    CType *type;
    int is_lvalue;
} CGValue;

typedef enum CGBinOp {
    CG_BIN_ADD,
    CG_BIN_SUB,
    CG_BIN_MUL,
    CG_BIN_SDIV,
    CG_BIN_MOD,
    CG_BIN_AND,
    CG_BIN_OR,
    CG_BIN_XOR,
    CG_BIN_SHL,
    CG_BIN_SHR,
    CG_BIN_EQ,
    CG_BIN_NE,
    CG_BIN_LT,
    CG_BIN_LE,
    CG_BIN_GT,
    CG_BIN_GE
} CGBinOp;

typedef struct Backend Backend;
typedef struct CodegenContext CodegenContext;

struct Backend {
    const char *name; /* e.g. "arm64" */

    /* function-level structure */
    void (*emit_prologue)(CodegenContext *cg, const char *fn_name, size_t frame_size);
    void (*emit_epilogue)(CodegenContext *cg, const char *fn_name, size_t frame_size);

    /* data movement */
    void (*emit_move_imm)(CodegenContext *cg, int dst_reg, long long imm);
    void (*emit_move_reg)(CodegenContext *cg, int dst_reg, int src_reg);
    void (*emit_load)(CodegenContext *cg, int dst_reg, int base_reg, int offset_bytes);
    void (*emit_store)(CodegenContext *cg, int src_reg, int base_reg, int offset_bytes);

    /* arithmetic + control */
    void (*emit_binop)(CodegenContext *cg, CGBinOp op, int dst_reg, int lhs_reg, int rhs_reg);
    void (*emit_branch_zero)(CodegenContext *cg, int cond_reg, const char *label_if_zero);
    void (*emit_branch_nonzero)(CodegenContext *cg, int cond_reg, const char *label_if_nonzero);
    void (*emit_jump)(CodegenContext *cg, const char *label);
    void (*emit_call)(CodegenContext *cg, const char *symbol_name);
    void (*emit_return)(CodegenContext *cg);

    /* symbols/labels/directives */
    void (*emit_label)(CodegenContext *cg, const char *label);
    void (*emit_directive)(CodegenContext *cg, const char *text);

    /* register allocator hooks */
    int  (*reg_alloc)(CodegenContext *cg);
    void (*reg_free)(CodegenContext *cg, int reg_id);
    int  (*spill_slot_alloc)(CodegenContext *cg);
};
```

### Codegen context

```c
typedef struct LocalSlot {
    const Symbol *symbol;
    int offset_bytes;   /* negative from frame pointer for locals */
    size_t size_bytes;
    size_t align_bytes;
} LocalSlot;
AC_ARRAY_DEFINE(LocalSlot);

typedef struct LabelStackEntry {
    char break_label[64];
    char continue_label[64];
} LabelStackEntry;
AC_ARRAY_DEFINE(LabelStackEntry);

typedef struct RegAllocState {
    unsigned long free_mask;
    int next_spill_index;
} RegAllocState;

struct CodegenContext {
    const Backend *backend;
    SymbolTable *symbols;
    FILE *out;

    /* per-function state */
    const char *current_function;
    size_t frame_size_bytes;
    LocalSlotArray locals;
    LabelStackEntryArray loop_stack;
    RegAllocState reg_state;

    /* labels + diagnostics */
    unsigned long next_label_id;
    int error_count;
};
```

### Backend registration and selection

```c
typedef const Backend *(*BackendFactoryFn)(void);

typedef struct BackendRegistryEntry {
    const char *name;
    BackendFactoryFn create;
} BackendRegistryEntry;

static const BackendRegistryEntry g_backend_registry[] = {
    { "arm64", backend_arm64_create },
    { NULL, NULL }
};

const Backend *backend_select_or_null(const char *name) {
    size_t i;
    if (name == NULL) return NULL;

    for (i = 0; g_backend_registry[i].name != NULL; ++i) {
        if (strcmp(g_backend_registry[i].name, name) == 0) {
            return g_backend_registry[i].create();
        }
    }
    return NULL;
}
```

Current first backend: **`arm64`**.

Future targets (x86_64, riscv64, etc.) only add new backend files and registry entries.

---

## Separate semantic pass (before emission)

Parser validated syntax only. Before emitting instructions, we validate semantics that affect machine behavior.

### Why this phase exists

Without this phase, code emission would need many inline checks and could emit partial invalid code.

We validate first, then either:

- emit full assembly, or
- stop cleanly with semantic diagnostics.

### Diagnostic model

```c
typedef struct SemanticError {
    TokenLocation loc;
    char message[256];
} SemanticError;
AC_ARRAY_DEFINE(SemanticError);

typedef struct SemanticContext {
    SymbolTable *symbols;
    SemanticErrorArray errors;
    CType *current_return_type;
} SemanticContext;
```

Suggested format:

```text
semantic error: <file>:<line>:<col>: <message>
```

### Semantic rules implemented in this section

1. Assignment compatibility (`lhs = rhs`) with C constraints (C11 N1570, §6.5.16).
2. Arithmetic/logical operand requirements (C11 N1570, §6.5.5, §6.5.6, §6.5.13, §6.5.14).
3. Return statement compatibility with function return type (C11 N1570, §6.8.6.4).
4. Function call arity/type checks against function type metadata (C11 N1570, §6.5.2.2).

### Semantic traversal skeleton

```c
static CType *sema_expr(SemanticContext *sx, const ASTNode *expr);
static void sema_stmt(SemanticContext *sx, const ASTNode *stmt);

int sema_run_translation_unit(SemanticContext *sx, const ASTNode *tu) {
    size_t i;
    if (sx == NULL || tu == NULL) return 0;

    for (i = 0; i < tu->as.translation_unit.items.count; ++i) {
        const ASTNode *item = tu->as.translation_unit.items.items[i];
        if (item->kind == AST_FUNCTION_DEFINITION) {
            sx->current_return_type = item->as.function_definition.fn_type->return_type;
            sema_stmt(sx, item->as.function_definition.body);
        } else if (item->kind == AST_DECLARATION) {
            /* top-level declaration checks as needed */
        }
    }
    return sx->errors.count == 0;
}
```

### Example: assignment check helper

```c
static int sema_check_assignment(SemanticContext *sx,
                                 TokenLocation loc,
                                 CType *lhs,
                                 CType *rhs) {
    if (lhs == NULL || rhs == NULL) {
        sema_error(sx, loc, "invalid assignment with unknown type");
        return 0;
    }

    if (!type_is_assignable(lhs, rhs)) {
        char lhs_buf[96], rhs_buf[96];
        type_describe(lhs, lhs_buf, sizeof(lhs_buf));
        type_describe(rhs, rhs_buf, sizeof(rhs_buf));
        sema_errorf(sx, loc,
                    "cannot assign value of type '%s' to '%s'",
                    rhs_buf, lhs_buf);
        return 0;
    }
    return 1;
}
```

If semantic pass reports errors, **emission does not start**.

---

## ARM64 target assumptions (first backend)

Concept first: a backend needs three fixed contracts:

1. register usage,
2. calling convention,
3. stack frame layout.

### Register model introduced

- `x0`..`x30`: 64-bit general-purpose registers,
- `w0`..`w30`: low 32-bit views,
- `sp`: stack pointer,
- `x29`: frame pointer,
- `x30`: link register,
- `xzr`/`wzr`: zero register.

First tutorial policy:

- use integer path first (`x*`/`w*`),
- reserve callee-saved restoration discipline,
- use simple temporary allocation over caller-saved pool.

### AAPCS64 assumptions used

For the initial implementation we rely on the common AAPCS64 contract:

- arguments 1..8 in `x0`..`x7`,
- integer return value in `x0`,
- callee-saved: `x19`..`x28`,
- frame pointer: `x29`, link register: `x30`.

### Stack frame layout used in this tutorial

```text
high addresses
    ... caller frame ...
-------------------------------
saved x29 (fp)
saved x30 (lr)
------------------------------- <- new fp (x29)
local slots (negative offsets)
spill slots
alignment padding (16-byte)
------------------------------- <- sp
low addresses
```

### ARM64 instruction subset used

- prologue/epilogue: `stp`, `ldp`, `ret`
- data movement: `mov`, `ldr`, `str`
- arithmetic: `add`, `sub`, `mul`, `sdiv`
- comparisons/branches: `cmp`, `b.eq`, `b.ne`, `b.lt`, `b.le`, `b.gt`, `b.ge`, `b`
- calls: `bl`

This is intentionally small and enough for the first end-to-end compiler path.

---

## Register allocation (simple first strategy)

Concept first: register allocation chooses where temporary values live.

First algorithm:

- allocate from a small caller-saved pool,
- spill to stack when no register is free,
- reload from spill slot when needed.

Good for clarity; not optimal.

### State

```c
/* example temporary pool: x9..x15 (7 registers) */
enum {
    ARM64_TMP_MIN = 9,
    ARM64_TMP_MAX = 15
};

typedef struct SpillEntry {
    int virtual_id;
    int slot_index;
} SpillEntry;
AC_ARRAY_DEFINE(SpillEntry);

typedef struct Arm64RegAlloc {
    unsigned int free_mask; /* bit0=>x9 ... bit6=>x15 */
    int next_virtual_id;
    int next_spill_slot;
    SpillEntryArray spills;
} Arm64RegAlloc;
```

### Helpers

```c
static int arm64_reg_alloc(CodegenContext *cg) {
    Arm64RegAlloc *ra = (Arm64RegAlloc *)&cg->reg_state;
    unsigned i;
    for (i = 0; i <= (ARM64_TMP_MAX - ARM64_TMP_MIN); ++i) {
        unsigned bit = 1u << i;
        if ((ra->free_mask & bit) != 0u) {
            ra->free_mask &= ~bit;
            return (int)(ARM64_TMP_MIN + i);
        }
    }
    return -1;
}

static void arm64_reg_free(CodegenContext *cg, int reg_id) {
    Arm64RegAlloc *ra = (Arm64RegAlloc *)&cg->reg_state;
    if (reg_id < ARM64_TMP_MIN || reg_id > ARM64_TMP_MAX) return;
    ra->free_mask |= (1u << (reg_id - ARM64_TMP_MIN));
}

static int arm64_spill_slot_alloc(CodegenContext *cg) {
    Arm64RegAlloc *ra = (Arm64RegAlloc *)&cg->reg_state;
    return ra->next_spill_slot++;
}
```

Spill slot byte offset (example):

```c
static int arm64_spill_offset_bytes(int slot_index) {
    return -16 - (slot_index * 8);
}
```

---

## Instruction selection (AST -> ARM64)

Concept first: instruction selection maps each AST pattern to a machine sequence.

### Core expression contract

Every expression lowering function returns a `CGValue`.

- if it is an lvalue address, `is_lvalue = 1`,
- materialize to rvalue before arithmetic,
- caller frees temporary registers.

```c
static CGValue cg_emit_expr(CodegenContext *cg, const ASTNode *expr);
static void cg_emit_stmt(CodegenContext *cg, const ASTNode *stmt);
```

### Globals emission (`.data` / `.bss`)

```c
static void cg_emit_global_decl(CodegenContext *cg, const Symbol *sym) {
    char line[256];
    snprintf(line, sizeof(line), ".global %s", sym->name);
    cg->backend->emit_directive(cg, line);

    if (symbol_has_initializer(sym)) {
        cg->backend->emit_directive(cg, ".data");
        snprintf(line, sizeof(line), "%s:", sym->name);
        cg->backend->emit_label(cg, line);
        /* simplified integer initializer path */
        snprintf(line, sizeof(line), ".quad %lld", symbol_init_i64(sym));
        cg->backend->emit_directive(cg, line);
    } else {
        cg->backend->emit_directive(cg, ".bss");
        snprintf(line, sizeof(line), "%s:", sym->name);
        cg->backend->emit_label(cg, line);
        snprintf(line, sizeof(line), ".zero %zu", type_sizeof(sym->type));
        cg->backend->emit_directive(cg, line);
    }
}
```

### Local variable slots

```c
static void cg_assign_local_slots(CodegenContext *cg, const ASTNode *fn_body) {
    size_t i;
    int offset = 0;

    LocalSlotArray_init(&cg->locals);
    collect_locals_from_ast(cg, fn_body, &cg->locals);

    for (i = 0; i < cg->locals.count; ++i) {
        size_t sz = cg->locals.items[i].size_bytes;
        size_t al = cg->locals.items[i].align_bytes;
        offset = align_down_int(offset - (int)sz, (int)al);
        cg->locals.items[i].offset_bytes = offset;
    }

    cg->frame_size_bytes = align_up_size((size_t)(-offset), 16u);
}
```

### Literals

```c
static CGValue cg_emit_int_literal(CodegenContext *cg, long long v, CType *type) {
    CGValue out;
    out.reg_id = cg->backend->reg_alloc(cg);
    out.vclass = CG_VAL_INT;
    out.type = type;
    out.is_lvalue = 0;

    if (out.reg_id < 0) {
        cg_error(cg, "register exhaustion while emitting integer literal");
        return out;
    }
    cg->backend->emit_move_imm(cg, out.reg_id, v);
    return out;
}
```

String literals are emitted in a read-only data area and expression value becomes label address.

### Identifier load/store

```c
static CGValue cg_emit_ident_expr(CodegenContext *cg, const Symbol *sym) {
    CGValue out;
    out.type = sym->type;
    out.is_lvalue = 1;

    out.reg_id = cg->backend->reg_alloc(cg);
    if (out.reg_id < 0) {
        cg_error(cg, "register exhaustion for identifier address");
        return out;
    }

    if (symbol_is_local(sym)) {
        int fp_reg = 29; /* x29 */
        int ofs = cg_lookup_local_offset(cg, sym);
        cg->backend->emit_move_reg(cg, out.reg_id, fp_reg);
        /* address = fp + ofs (simplified sequence) */
        cg_emit_add_imm(cg, out.reg_id, out.reg_id, ofs);
    } else {
        cg_emit_address_of_global(cg, out.reg_id, sym->name);
    }
    return out;
}
```

To materialize lvalue to rvalue, emit `ldr` from computed address.

### Arithmetic, bitwise, comparison, logical

```c
static CGValue cg_emit_binary(CodegenContext *cg,
                              const ASTNode *node,
                              CGBinOp op) {
    CGValue lhs = cg_emit_expr_rvalue(cg, node->as.binary.left);
    CGValue rhs = cg_emit_expr_rvalue(cg, node->as.binary.right);

    CGValue out;
    out.reg_id = lhs.reg_id;
    out.type = node->resolved_type;
    out.vclass = CG_VAL_INT;
    out.is_lvalue = 0;

    cg->backend->emit_binop(cg, op, out.reg_id, lhs.reg_id, rhs.reg_id);
    cg->backend->reg_free(cg, rhs.reg_id);
    return out;
}
```

Logical short-circuit (`&&`, `||`) is lowered with labels and conditional branches.

### Assignment

```c
static CGValue cg_emit_assignment(CodegenContext *cg, const ASTNode *node) {
    CGValue lhs_addr = cg_emit_expr_lvalue(cg, node->as.assign.left);
    CGValue rhs_val  = cg_emit_expr_rvalue(cg, node->as.assign.right);
    int tmp = cg->backend->reg_alloc(cg);

    cg->backend->emit_store(cg, rhs_val.reg_id, lhs_addr.reg_id, 0);
    if (tmp >= 0) {
        cg->backend->emit_move_reg(cg, tmp, rhs_val.reg_id);
    }

    cg->backend->reg_free(cg, lhs_addr.reg_id);
    cg->backend->reg_free(cg, rhs_val.reg_id);

    return (CGValue){ .reg_id = tmp, .vclass = CG_VAL_INT, .type = node->resolved_type, .is_lvalue = 0 };
}
```

### Statements (`if`, loops, return, block, expression statement)

```c
static void cg_emit_if(CodegenContext *cg, const ASTNode *stmt) {
    char l_else[64], l_end[64];
    cg_make_label(cg, "if_else", l_else, sizeof(l_else));
    cg_make_label(cg, "if_end", l_end, sizeof(l_end));

    CGValue cond = cg_emit_expr_rvalue(cg, stmt->as.if_stmt.cond);
    cg->backend->emit_branch_zero(cg, cond.reg_id, l_else);
    cg->backend->reg_free(cg, cond.reg_id);

    cg_emit_stmt(cg, stmt->as.if_stmt.then_branch);
    cg->backend->emit_jump(cg, l_end);

    cg->backend->emit_label(cg, l_else);
    if (stmt->as.if_stmt.else_branch != NULL) {
        cg_emit_stmt(cg, stmt->as.if_stmt.else_branch);
    }
    cg->backend->emit_label(cg, l_end);
}
```

```c
static void cg_emit_return(CodegenContext *cg, const ASTNode *stmt) {
    CGValue v;
    if (stmt->as.return_stmt.expr != NULL) {
        v = cg_emit_expr_rvalue(cg, stmt->as.return_stmt.expr);
        cg->backend->emit_move_reg(cg, 0, v.reg_id); /* x0 */
        cg->backend->reg_free(cg, v.reg_id);
    }
    cg->backend->emit_jump(cg, ".Lreturn");
}
```

### Function calls

```c
static CGValue cg_emit_call(CodegenContext *cg, const ASTNode *call) {
    size_t i;
    for (i = 0; i < call->as.call.args.count && i < 8; ++i) {
        CGValue arg = cg_emit_expr_rvalue(cg, call->as.call.args.items[i]);
        cg->backend->emit_move_reg(cg, (int)i, arg.reg_id); /* x0..x7 */
        cg->backend->reg_free(cg, arg.reg_id);
    }

    cg->backend->emit_call(cg, call->as.call.callee_name);

    {
        int dst = cg->backend->reg_alloc(cg);
        if (dst >= 0) {
            cg->backend->emit_move_reg(cg, dst, 0);
        }
        return (CGValue){ .reg_id = dst, .vclass = CG_VAL_INT, .type = call->resolved_type, .is_lvalue = 0 };
    }
}
```

### Function definition prologue/epilogue

```c
static void cg_emit_function(CodegenContext *cg, const ASTNode *fn) {
    cg->current_function = fn->as.function_definition.name;
    cg_assign_local_slots(cg, fn->as.function_definition.body);

    cg->backend->emit_directive(cg, ".text");
    cg_emit_global_symbol(cg, cg->current_function);
    cg->backend->emit_label(cg, cg->current_function);
    cg->backend->emit_prologue(cg, cg->current_function, cg->frame_size_bytes);

    cg_emit_stmt(cg, fn->as.function_definition.body);

    cg->backend->emit_label(cg, ".Lreturn");
    cg->backend->emit_epilogue(cg, cg->current_function, cg->frame_size_bytes);
}
```

---

## ARM64 backend implementation sketch

This struct is the concrete `Backend` implementation.

```c
static void arm64_emit_prologue(CodegenContext *cg, const char *fn_name, size_t frame_size);
static void arm64_emit_epilogue(CodegenContext *cg, const char *fn_name, size_t frame_size);
static void arm64_emit_move_imm(CodegenContext *cg, int dst_reg, long long imm);
static void arm64_emit_move_reg(CodegenContext *cg, int dst_reg, int src_reg);
static void arm64_emit_load(CodegenContext *cg, int dst_reg, int base_reg, int offset_bytes);
static void arm64_emit_store(CodegenContext *cg, int src_reg, int base_reg, int offset_bytes);
static void arm64_emit_binop(CodegenContext *cg, CGBinOp op, int dst_reg, int lhs_reg, int rhs_reg);
static void arm64_emit_branch_zero(CodegenContext *cg, int cond_reg, const char *label_if_zero);
static void arm64_emit_branch_nonzero(CodegenContext *cg, int cond_reg, const char *label_if_nonzero);
static void arm64_emit_jump(CodegenContext *cg, const char *label);
static void arm64_emit_call(CodegenContext *cg, const char *symbol_name);
static void arm64_emit_return(CodegenContext *cg);
static void arm64_emit_label(CodegenContext *cg, const char *label);
static void arm64_emit_directive(CodegenContext *cg, const char *text);

static const Backend g_backend_arm64 = {
    .name = "arm64",
    .emit_prologue = arm64_emit_prologue,
    .emit_epilogue = arm64_emit_epilogue,
    .emit_move_imm = arm64_emit_move_imm,
    .emit_move_reg = arm64_emit_move_reg,
    .emit_load = arm64_emit_load,
    .emit_store = arm64_emit_store,
    .emit_binop = arm64_emit_binop,
    .emit_branch_zero = arm64_emit_branch_zero,
    .emit_branch_nonzero = arm64_emit_branch_nonzero,
    .emit_jump = arm64_emit_jump,
    .emit_call = arm64_emit_call,
    .emit_return = arm64_emit_return,
    .emit_label = arm64_emit_label,
    .emit_directive = arm64_emit_directive,
    .reg_alloc = arm64_reg_alloc,
    .reg_free = arm64_reg_free,
    .spill_slot_alloc = arm64_spill_slot_alloc
};

const Backend *backend_arm64_create(void) {
    return &g_backend_arm64;
}
```

Example prologue/epilogue emission:

```c
static void arm64_emit_prologue(CodegenContext *cg, const char *fn_name, size_t frame_size) {
    (void)fn_name;
    fprintf(cg->out, "    stp x29, x30, [sp, #-16]!\n");
    fprintf(cg->out, "    mov x29, sp\n");
    if (frame_size > 0) {
        fprintf(cg->out, "    sub sp, sp, #%zu\n", frame_size);
    }
}

static void arm64_emit_epilogue(CodegenContext *cg, const char *fn_name, size_t frame_size) {
    (void)fn_name;
    if (frame_size > 0) {
        fprintf(cg->out, "    add sp, sp, #%zu\n", frame_size);
    }
    fprintf(cg->out, "    ldp x29, x30, [sp], #16\n");
    fprintf(cg->out, "    ret\n");
}
```

---

## Assembly emission layer

We keep raw text emission centralized.

### Helpers

```c
static void cg_emit_comment(CodegenContext *cg, const char *msg) {
    if (cg == NULL || cg->out == NULL || msg == NULL) return;
    fprintf(cg->out, "    // %s\n", msg);
}

static void cg_emit_label(CodegenContext *cg, const char *name) {
    if (cg == NULL || cg->out == NULL || name == NULL) return;
    fprintf(cg->out, "%s:\n", name);
}

static void cg_emit_instr(CodegenContext *cg, const char *text) {
    if (cg == NULL || cg->out == NULL || text == NULL) return;
    fprintf(cg->out, "    %s\n", text);
}

static void cg_emit_directive(CodegenContext *cg, const char *text) {
    if (cg == NULL || cg->out == NULL || text == NULL) return;
    fprintf(cg->out, "%s\n", text);
}
```

### Conventions used

- `.text` for code,
- `.data` for initialized globals,
- `.bss` for zero-initialized globals,
- `.global <symbol>` for exported function/global names,
- labels as `<name>:` and internal labels `.L*`.

This output format is compatible with GNU assembler syntax used by `clang` integrated assembler on ARM64 targets.

### Build commands

Single-step with clang driver:

```bash
clang hello.s -o hello
```

Two-step variant:

```bash
as hello.s -o hello.o
ld hello.o -o hello
```

For macOS ARM64, using `clang` driver is usually simpler because it picks the platform linker defaults.

---

## End-to-end walkthrough (AST -> ARM64 assembly)

### Input C program

```c
int g = 10;

int add_loop(int n) {
    int i = 0;
    int acc = 0;

    while (i < n) {
        acc = acc + i;
        i = i + 1;
    }

    if (acc > g) {
        return acc;
    }
    return g;
}
```

### Simplified lowering map

1. `g = 10` -> emit `.data`, label `g`, `.quad 10`
2. function `add_loop` -> emit prologue and local slots for `i`, `acc`, `n`
3. `while (i < n)` -> create loop labels + compare/branch
4. assignments in loop -> load, add, store
5. `if (acc > g)` -> compare + conditional branch
6. `return` -> move value to `x0`, jump epilogue

### Example generated assembly (illustrative)

```asm
.data
.global g
g:
    .quad 10

.text
.global add_loop
add_loop:
    stp x29, x30, [sp, #-16]!
    mov x29, sp
    sub sp, sp, #32

    mov x9, #0
    str x9, [x29, #-8]      // i
    mov x10, #0
    str x10, [x29, #-16]    // acc
    str x0, [x29, #-24]     // n (from arg register)

.Lwhile_cond_0:
    ldr x9, [x29, #-8]      // i
    ldr x10, [x29, #-24]    // n
    cmp x9, x10
    b.ge .Lwhile_end_0

    ldr x9, [x29, #-16]     // acc
    ldr x10, [x29, #-8]     // i
    add x9, x9, x10
    str x9, [x29, #-16]

    ldr x9, [x29, #-8]
    add x9, x9, #1
    str x9, [x29, #-8]
    b .Lwhile_cond_0

.Lwhile_end_0:
    ldr x9, [x29, #-16]     // acc
    adrp x10, g@PAGE
    add x10, x10, g@PAGEOFF
    ldr x10, [x10]
    cmp x9, x10
    b.le .Lif_else_1

    mov x0, x9
    b .Lreturn

.Lif_else_1:
    mov x0, x10

.Lreturn:
    add sp, sp, #32
    ldp x29, x30, [sp], #16
    ret
```

Notes:

- label names are compiler-generated,
- exact global-address sequence can vary by platform assembler dialect,
- first version prioritizes correctness and readability over instruction count.

---

## Full top-level codegen driver

```c
int codegen_run(FILE *out,
                ASTNode *translation_unit,
                SymbolTable *symbols,
                const char *target_name) {
    const Backend *backend;
    SemanticContext sx;
    CodegenContext cg;

    if (out == NULL || translation_unit == NULL || symbols == NULL || target_name == NULL) {
        return 0;
    }

    backend = backend_select_or_null(target_name);
    if (backend == NULL) {
        fprintf(stderr, "error: unknown backend '%s'\n", target_name);
        return 0;
    }

    semantic_context_init(&sx, symbols);
    if (!sema_run_translation_unit(&sx, translation_unit)) {
        semantic_context_print_errors(&sx, stderr);
        semantic_context_dispose(&sx);
        return 0;
    }
    semantic_context_dispose(&sx);

    codegen_context_init(&cg, backend, symbols, out);
    cg_emit_translation_unit(&cg, translation_unit);
    codegen_context_dispose(&cg);

    return cg.error_count == 0;
}
```

This makes the separation explicit:

1. select backend,
2. run semantic pass,
3. emit target code only when semantic checks succeed.

---

## What is intentionally simple in this first version

- no SSA/IR,
- no graph-coloring register allocation,
- no advanced scheduling/peephole optimizations,
- no target-independent optimizer pipeline.

Why this is acceptable now:

- first goal is a correct and understandable end-to-end compiler path,
- architecture boundary is already ready for future growth,
- semantic pass separation keeps complexity under control.

---

## Summary

By the end of this section, we have:

- a **target-independent backend interface**,
- a **separate semantic pass** before emission,
- a complete **ARM64 first backend**,
- AST-to-assembly lowering for the core C11 subset,
- a clean extension point for future targets.

Forward reference: next section explains linking object-level outputs into a final executable.
