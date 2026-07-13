# Utility Libraries
- [x] Define scope and API of internal utility libraries
- [x] Write Utility Libraries section document
- [x] Write Dynamic Array subsection (redesigned with AC_ARRAY_* macro API)
- [x] Write File I/O subsection
- [x] Write Logger subsection

# Tokenizer
- [x] Write tokenizer intro, goals, and token data model
- [x] Write tokenize_skip (whitespace/comments with line+column tracking)
- [x] Write tokenize() main loop with recognizer chain and EOF emission
- [x] Write tokenize_number as pp-number scanner (C11 §6.4.8)
- [x] Write tokenize_string (double-quoted literals and escapes)
- [x] Write tokenize_char_literal (single-quoted literals like 'a', '\0377')
- [x] Write tokenize_ident (identifier scanning)
- [x] Write tokenize_punctuation (multi-char and single-char punctuators)
- [x] Write helper APIs (token_new, TokenizerError, report_error)
- [x] Add end-to-end tokenizer example
- [x] Replace EOF token with NULL-terminated list (TKN_EOF removed, tokenize() returns NULL-terminated list, updated all consumers)

# Preprocessor
- [x] Complete structural review: reorder data model before traversal, add missing fields and explanations, fix ownership and notation issues, merge redundant sections
- [x] Unify pp_macro_capture_args (capture + cursor advance in one function, remove call_args from PreprocessorState)
- [x] Fix #include model: tokens inserted after directive (not replacing it)
- [x] Fix Summary of cursor behavior table (macro invocation and #include rows)
- [x] Add single-list memory management point to "Why ORIG grows"
- [x] Define supported preprocessor features and phased rollout
- [x] Write preprocessor introduction and scope
- [x] Define preprocessor data model (`PreprocessorState`, `Macro`, `ConditionScope`, `CompilerInfo`)
- [x] Define AC array types used by preprocessor state (`FilePtrArray`, `ConstCharPtrArray`, `ConditionScopeArray`, `MacroPtrArray`)
- [x] Define macro lookup/update strategy using arrays (no hash map)
- [x] Document `#define` directive behavior and parsing model
- [x] Document `#undef` directive behavior and parsing model
- [x] Document object-like macro expansion algorithm
- [x] Document recursion guard via hide-set (marker-based ORIG cursor approach)
- [x] Document macro_move_last, macro_name_is_disabled, macro_name_set_disabled helpers
- [x] Update main loop to integrate hide-set checks (cur == hideset_mark, hideset_disabled)
- [x] Replace old pp_expand_object_like/pp_expand_function_like with lean pp_expand_macro (main loop handles hide-set)
- [x] Add hide-set walk-through example (A → B → A) showing recursion prevention step by step
- [x] Document function-like macro expansion algorithm
- [x] Document stringification (`#`) behavior
- [x] Document token pasting (`##`) behavior
- [x] Document conditional compilation scope model
- [x] Document simplified `#if` expression evaluator
- [x] Document `#ifdef` behavior
- [x] Document `#ifndef` behavior
- [x] Document `#elif` behavior
- [x] Document `#else` behavior
- [x] Document `#endif` behavior
- [x] Document `#include` search path model
- [x] Document include tracking / re-include prevention model
- [x] Document `#pragma once` behavior
- [x] Document `#line` behavior (basic support)
- [x] Document `#warning` behavior
- [x] Document `#error` behavior
- [x] Document `#pragma` behavior for unknown pragmas
- [x] Add preprocessor end-to-end example (successful path)
- [x] Add preprocessor end-to-end example (error path)
- [x] Document token stream traversal model (ORIG/CLONE two-list model, main loop, cursor-based advancement)
- [x] Document expansion-on-advance rescan strategy (macro expansion inserts into ORIG, rescan happens via cursor)
- [x] Update include pseudocode to use ORIG insertion pattern (Token **cur parameter, splice into ORIG)
- [x] Update object-like and function-like expansion sections to reference traversal model
- [x] Write Preprocessor section document

# Information Structures

## Concepts
- [x] Introduce semantic concepts: types, symbols, scopes (why before parsing)
- [x] Explain C11 scope kinds: file, block, function-prototype, function (§6.2.1)
- [x] Explain C11 linkage kinds: external, internal, none (§6.2.2)

## Type System
- [x] Define TypeKind enum (void, bool, char, signed/unsigned integer variants, float variants, pointer, array, function, struct, union, enum) — C11 §6.2.5
- [x] Define CType tagged union (TypeKind + qualifier bitfield + sub-type union)
- [x] Define type qualifiers as bitfield on CType (const, volatile, restrict — §6.7.3)
- [x] Define PointerType sub-struct (CType *pointee)
- [x] Define ArrayType sub-struct (CType *elem, size_t count, int is_vla)
- [x] Define StructMember and StructType (name, member array, complete flag — §6.7.2.1)
- [x] Define EnumConstant and EnumType (name, constant list — §6.7.2.2)
- [x] Define Parameter and FunctionType (return type, param array, variadic flag — §6.7.6)
- [x] Define AC_ARRAY_DEFINE types needed: CTypePtrArray, StructMemberArray, EnumConstantArray, ParameterArray
- [x] Add type_describe() debug helper (prints a CType to a string)

## Symbol Table
- [x] Define StorageClass enum (auto, register, static, extern, typedef — §6.7.1)
- [x] Define Symbol struct (name, CType*, StorageClass, scope_depth, TokenLocation for diagnostics, optional const value for enumerators)
- [x] Define SymbolArray using AC_ARRAY_DEFINE
- [x] Define SymbolTable struct (SymbolArray + current scope_depth counter)
- [x] Document and implement scope_enter / scope_exit (depth +1 / sweep entries at depth and decrement)
- [x] Document and implement symbol_define (adds to current scope; detects redefinition in same scope)
- [x] Document and implement symbol_lookup (innermost-to-outermost walk — §6.2.1 name resolution)

## FunctionInfo
- [x] Define FunctionInfo struct (name, FunctionType*, defined flag, linkage, TokenLocation)
- [x] Define FunctionInfoPtrArray using AC_ARRAY_DEFINE

## End-to-End Examples
- [x] Walk through: declare int x at file scope, enter block, declare float x, lookup x from inside block (gets float), exit block, lookup x (gets int)
- [x] Walk through: declare a struct with two members, look up a member by name

## Document
- [x] Write Information Structures section document

# Parser

## Introduction & Strategy
- [x] Introduce parser role in the pipeline (input/output contract, relation with tokenizer/preprocessor)
- [x] Explain why recursive-descent is used first (didactic priority over compact grammar transformations)
- [x] Define coverage goals for C11 grammar in this section (with explicit boundaries and forward references)

## AST Model
- [x] Introduce AST concept before usage (what it represents and why codegen needs it)
- [x] Define `ASTNodeKind` enum for translation unit, declarations, statements, expressions, and C11-specific constructs
- [x] Define tagged-union `ASTNode` structure and location tracking fields
- [x] Define dynamic array aliases for AST children lists (`ASTNodePtrArray`) using `AC_ARRAY_DEFINE`
- [x] Define minimal AST construction helpers and ownership notes

## Parser Infrastructure
- [x] Define `Parser` state (`Token *current`, diagnostics state, error count, recovery flags, `SymbolTable *` reference)
- [x] Implement core helpers (`peek`, `match`, `consume`, `expect`) and location-aware diagnostics
- [x] Implement synchronization/panic-mode recovery boundaries (`;`, `}`, top-level declaration starters)

## G1 — Translation Unit
- [x] Show original grammar (ANSI C Yacc / C11 Annex A style) for `translation_unit` and `external_declaration`
- [x] Convert G1 grammar to EBNF and explain each rewrite decision
- [x] Implement `parse_translation_unit` and `parse_external_declaration`
- [x] Show original grammar for `function_definition`
- [x] Convert `function_definition` to EBNF and explain recursive-descent mapping
- [x] Implement `parse_function_definition`

## G2 — Declarations (including C11 features)
- [x] Show original grammar for declaration-related nonterminals (`declaration`, `declaration_specifiers`, `init_declarator_list`, declarators)
- [x] Convert declaration core grammar to EBNF with step-by-step rewrite notes
- [x] Implement `parse_declaration` and `parse_declaration_specifiers`
- [x] Show original grammar for type specifiers and qualifiers
- [x] Convert type-specifier grammar to EBNF and implement `parse_type_specifier`
- [x] Show original grammar and implement struct/union parsing (`parse_struct_or_union_specifier`, member declarations)
- [x] Show original grammar and implement enum parsing (`parse_enum_specifier`, enumerator list)
- [x] Show original grammar and implement declarator family (`parse_declarator`, `parse_direct_declarator`, `parse_pointer`)
- [x] Show original grammar and implement parameter parsing (`parse_parameter_type_list`, `parse_parameter_declaration`)
- [x] Show original grammar and implement initializer parsing (`parse_initializer`, `parse_initializer_list`)
- [x] Include C11-specific forms in grammar + implementation notes: `_Alignas`, `_Atomic`, `_Static_assert`, `_Generic`

## G3 — Statements
- [x] Show original grammar for `statement` dispatcher and subrules
- [x] Convert statement grammar to EBNF and explain ambiguity handling for recursive-descent
- [x] Implement `parse_statement` dispatcher
- [x] Implement `parse_compound_statement`
- [x] Implement labeled/selection/iteration/jump statement parsers

## G4 — Expressions
- [x] Show original grammar for expression hierarchy (`primary` to `expression`)
- [x] Convert expression grammar to EBNF by precedence levels with short rationale per level
- [x] Implement `parse_primary_expression` and `parse_postfix_expression`
- [x] Implement `parse_unary_expression` and `parse_cast_expression`
- [x] Implement binary precedence chain (`multiplicative` → `logical_or`)
- [x] Implement `parse_conditional_expression`, `parse_assignment_expression`, and comma-expression parser
- [x] Include C11 generic-selection parsing path (`_Generic`) in expression group

## Symbol Table Interaction (Parser-side only)
- [x] Document parser responsibilities: scope enter/exit + symbol insertion during declarations
- [x] Integrate `scope_enter`, `scope_exit`, and `symbol_define` calls in parsing flow
- [x] Explicitly defer type checking/validation to Code Generation section

## Error Handling & Recovery
- [x] Define syntax error format and examples with `TokenLocation`
- [x] Implement recovery walk-through examples (missing `;`, mismatched braces, malformed declarator)
- [x] Document limits of first recovery strategy and possible improvements

## End-to-End Example
- [x] Parse a small C11 file and print AST tree output
- [x] Show how declarations/statements/expressions map from source to AST nodes

## Optimization Notes (deferred on purpose)
- [x] List grammar/implementation areas intentionally not optimized yet
- [x] Point out where left-factoring/table-driven parsing could reduce code size later

## Document
- [x] Write Parser section document (`05-parser.md`) with the required per-group flow: original grammar → EBNF conversion → recursive-descent implementation

## Parser Refinement — C11 Canonical Grammar Alignment
- [x] Replace "original grammar" blocks sourced from ANSI Yacc with C11 N1570 Annex A excerpts
- [x] Add a short notation primer before G1 (C11 grammar notation + EBNF symbols)
- [x] Clarify C89/C99/C11 compatibility note for `function-definition` (`declaration-specifiers` mandatory since C99)
- [x] Align parser pseudo-code with C11 rule by requiring `declaration-specifiers` in `looks_like_function_definition`

# Code Generation

## Intro & Pipeline
- [x] Introduce codegen role: input (AST + SymbolTable) → output (assembly text file)
- [x] Explain direct lowering vs IR strategies; justify direct lowering for this tutorial
- [x] Define C11 subset covered in this section (globals, locals, arithmetic, control flow, function calls)

## Backend Abstraction (multi-platform by design)
- [x] Define target-independent `Backend` interface (`emit_prologue`, `emit_epilogue`, `emit_move`, `emit_load`, `emit_store`, `emit_binop`, `emit_branch`, `emit_call`, `emit_return`, `emit_label`, `emit_directive`)
- [x] Define `CodegenContext` (`Backend *`, `SymbolTable *`, output stream, stack-frame state, register-allocation state)
- [x] Define backend registration/selection flow (first implementation: `arm64`; future targets plug into the same interface)

## Separate Semantic Pass (before emission)
- [x] Explain why semantic validation runs before instruction emission (type compatibility, implicit conversions, lvalue/rvalue rules — C11 §6.3, §6.5)
- [x] Define semantic diagnostics model and error reporting format
- [x] Implement semantic pass skeleton (assignment checks, arithmetic operand checks, return-type checks, call-argument checks)

## ARM64 Target (initial backend)
- [x] Introduce ARM64 register model (`x0`-`x30`, `sp`, `xzr`, `w*` aliases)
- [x] Document AAPCS64 assumptions (args `x0`-`x7`, return `x0`, callee-saved `x19`-`x28`, frame pointer `x29`, link register `x30`)
- [x] Define ARM64 stack frame layout (saved FP/LR, locals, spill slots, alignment)
- [x] Define ARM64 instruction subset used in tutorial (`MOV`, `LDR`, `STR`, `ADD`, `SUB`, `MUL`, `SDIV`, `CMP`, `B.cond`, `BL`, `RET`, `STP`, `LDP`)
- [x] Implement ARM64 backend that satisfies the target-independent `Backend` interface

## Register Allocation (simple, explicit)
- [x] Explain first strategy: caller-saved temporaries + stack spills when registers are exhausted
- [x] Define `RegAllocState` (free-reg bitmask, spill counter, spill-slot map)
- [x] Implement `reg_alloc`, `reg_free`, and spill/reload helpers for ARM64

## Instruction Selection (AST → ARM64)
- [x] Implement globals emission (`.data` / `.bss`, alignment directives)
- [x] Implement local-variable stack slot assignment
- [x] Implement literals emission (integer, char, string)
- [x] Implement identifier load/store (local stack slot vs global symbol)
- [x] Implement arithmetic/bitwise binary operations (`+`, `-`, `*`, `/`, `%`, `&`, `|`, `^`, `<<`, `>>`)
- [x] Implement comparisons/logical operations (`==`, `!=`, `<`, `>`, `<=`, `>=`, `&&`, `||`, `!`)
- [x] Implement assignment expressions and lvalue stores
- [x] Implement block + expression statements
- [x] Implement `if` / `if-else`
- [x] Implement `while` and `for`
- [x] Implement `return`
- [x] Implement function calls (argument evaluation/moves, `BL`, result handling)
- [x] Implement function definitions (prologue/epilogue + body lowering)

## Assembly Emission Layer
- [x] Define textual assembly conventions (`.text`, `.global`, labels, comments) for GNU/Clang ARM64 assemblers
- [x] Implement low-level emit helpers (`emit_label`, `emit_instr`, `emit_directive`, `emit_comment`)
- [x] Document assembly + link commands (`clang file.s -o prog`, and `as`+`ld` variant)

## End-to-End Example
- [x] Add complete sample program (globals + function + branch + loop + call)
- [x] Walk through AST nodes to generated ARM64 assembly with brief rationale

## Document
- [x] Write Code Generation section document (`06-codegen.md`)

# Linker

## Scope & Role
- [x] Define linker goals and non-goals for this tutorial
- [x] Explain linker input/output contract in the pipeline (`.o` + libraries -> executable)

## Object File Model
- [x] Introduce object file structure at a practical level (sections, symbol table, relocation table)
- [x] Explain defined vs undefined symbols and why both appear in `.o` files

## Symbol Resolution
- [x] Explain symbol resolution flow across multiple translation units
- [x] Explain strong vs weak symbol behavior (practical rule set)
- [x] Add examples for common linker diagnostics (`undefined reference`, `multiple definition`)

## Relocation
- [x] Explain why relocation exists (unknown final addresses at compile/assemble time)
- [x] Describe ARM64-relevant relocation intuition for this tutorial (`CALL26`, page-based addressing)
- [x] Walk through one relocation example from emitted assembly to patched executable code

## Static and Dynamic Linking
- [x] Explain static libraries (`.a`) vs dynamic libraries (`.dylib`/`.so`)
- [x] Explain when to prefer each strategy in small compiler projects

## Practical Workflow
- [x] Explain the convenience strategy: generate `.s` and delegate assembling/linking to `cc`/`clang` driver
- [x] Document end-to-end build flow: `.c` -> `.s` -> `.o` -> executable
- [x] Document practical linker flags used by `clang` driver (`-L`, `-l`, `-Wl,...`)
- [x] Show basic inspection commands (`nm`, `objdump`/`otool`, `readelf` where available)

## Document
- [x] Write Linker section document (`07-linker.md`)

# Pipeline Walkthrough

## Scope and Example
- [x] Define end-to-end walkthrough goal across tokenizer, preprocessor, structures, parser, codegen, and linker
- [x] Add walkthrough source example using macro token pasting (`MAKE_ADD(TYPE)` with `add_##TYPE`)

## Stage-by-stage Walkthrough
- [x] Add tokenizer snapshot for the walkthrough input
- [x] Add preprocessor expansion walkthrough including `##` behavior
- [x] Add information-structures snapshot (symbols, scopes, function signatures)
- [x] Add AST excerpt after parsing
- [x] Add ARM64 codegen notes for integer and float paths
- [x] Add link/symbol verification steps

## Document Integration
- [x] Write Pipeline Walkthrough section document (`08-pipeline-walkthrough.md`)
- [x] Add section index entry in `README.md`