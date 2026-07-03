# Utility Libraries

Before implementing tokenizer, parser, and code generation, we need reusable building blocks. The first one is a dynamic array.

This section explains **why** we need it and then presents a **macro-based, type-safe** implementation in plain C.

## Why a dynamic array?

A compiler stores many variable-length collections:

- tokenizer output tokens,
- symbols in nested scopes,
- AST node lists,
- function parameter and argument lists.

Fixed-size arrays are too rigid. We need a structure that grows on demand.

In C, that means explicit memory management with `malloc`, `realloc`, and `free` (C11 §7.22.3).

## Naming convention for macros

All macros follow this pattern:

- `AC` → namespace (project prefix)
- `ARRAY` → module
- `ACTION` → operation

Example: `AC_ARRAY_DEFINE`.

This avoids collisions with other libraries and keeps API intent explicit.

## Data model macro

The element type is part of the generated struct name.

```c
#define AC_ARRAY_DEFINE(TYPE)            \
    typedef struct TYPE##Array {         \
        TYPE *items;                     \
        size_t count;                    \
        size_t capacity;                 \
    } TYPE##Array
```

Example:

```c
AC_ARRAY_DEFINE(int);
/* Creates: typedef struct intArray { ... } intArray; */
```

## Full implementation

```c
#include <stdlib.h>
#include <stdbool.h>
#include <stddef.h>

#define AC_ARRAY_DEFINE(TYPE)            \
    typedef struct TYPE##Array {         \
        TYPE *items;                     \
        size_t count;                    \
        size_t capacity;                 \
    } TYPE##Array

/*
 * Shared internal helper.
 * It is not type-specific: it only resizes a raw block.
 */
static bool ac__array_grow(void **items, size_t *capacity, size_t elem_size) {
    size_t new_capacity;
    void *new_block;

    if (items == NULL || capacity == NULL || elem_size == 0) {
        return false;
    }

    if (*capacity == 0) {
        new_capacity = 8;
    } else {
        if (*capacity > ((size_t)-1) / 2) {
            return false; /* overflow guard */
        }
        new_capacity = (*capacity) * 2;
    }

    if (new_capacity > ((size_t)-1) / elem_size) {
        return false; /* byte size overflow guard */
    }

    new_block = realloc(*items, new_capacity * elem_size);
    if (new_block == NULL) {
        return false;
    }

    *items = new_block;
    *capacity = new_capacity;
    return true;
}

/*
 * CREATE
 * Does not return a value.
 * Caller checks arr.items (or arr.capacity) to validate success.
 */
#define AC_ARRAY_CREATE(arr, initial_capacity)                               \
    do {                                                                     \
        size_t ac__cap = (size_t)(initial_capacity);                         \
        (arr).items = NULL;                                                  \
        (arr).count = 0;                                                     \
        (arr).capacity = 0;                                                  \
        if (ac__cap > 0 && ac__cap <= ((size_t)-1) / sizeof(*(arr).items)) { \
            (arr).items = malloc(ac__cap * sizeof(*(arr).items));            \
            if ((arr).items != NULL) {                                       \
                (arr).capacity = ac__cap;                                    \
            }                                                                \
        }                                                                    \
    } while (0)

/*
 * DESTROY
 */
#define AC_ARRAY_DESTROY(arr)            \
    do {                                 \
        free((arr).items);               \
        (arr).items = NULL;              \
        (arr).count = 0;                 \
        (arr).capacity = 0;              \
    } while (0)

/*
 * PUSH (unordered append)
 * Does not return a value.
 * Caller can validate by checking count growth.
 */
#define AC_ARRAY_PUSH(arr, value)                                                \
    do {                                                                         \
        if ((arr).count == (arr).capacity) {                                     \
            (void)ac__array_grow((void **)&((arr).items),                        \
                                  &((arr).capacity),                             \
                                  sizeof(*(arr).items));                         \
        }                                                                        \
        if ((arr).count < (arr).capacity) {                                      \
            (arr).items[(arr).count] = (value);                                  \
            (arr).count += 1;                                                    \
        }                                                                        \
    } while (0)

/*
 * REMOVE (unordered remove via swap with last)
 * Does not return a value.
 */
#define AC_ARRAY_REMOVE(arr, index)                                              \
    do {                                                                         \
        size_t ac__idx = (size_t)(index);                                        \
        if ((arr).count > 0 && ac__idx < (arr).count) {                          \
            size_t ac__last = (arr).count - 1;                                   \
            if (ac__idx != ac__last) {                                           \
                (arr).items[ac__idx] = (arr).items[ac__last];                    \
            }                                                                    \
            (arr).count -= 1;                                                    \
        }                                                                        \
    } while (0)

/*
 * FIND
 * Writes the index into out_index, or -1 if not found.
 * Comparator receives typed values (not void*).
 */
#define AC_ARRAY_FIND(arr, needle_value, eq_fn, out_index)                       \
    do {                                                                         \
        size_t ac__i;                                                            \
        (out_index) = -1;                                                        \
        for (ac__i = 0; ac__i < (arr).count; ++ac__i) {                          \
            if ((eq_fn)((arr).items[ac__i], (needle_value))) {                   \
                (out_index) = (int)ac__i;                                        \
                break;                                                           \
            }                                                                    \
        }                                                                        \
    } while (0)
```

## End-to-end usage example

```c
#include <stdio.h>
#include <stdbool.h>

AC_ARRAY_DEFINE(int);

static bool int_eq(int lhs, int rhs) {
    return lhs == rhs;
}

static void print_int_array(const intArray *arr) {
    size_t i;

    printf("count=%zu, capacity=%zu, items=[", arr->count, arr->capacity);
    for (i = 0; i < arr->count; ++i) {
        printf("%d", arr->items[i]);
        if (i + 1 < arr->count) {
            printf(", ");
        }
    }
    printf("]\n");
}

int main(void) {
    intArray arr;
    int index;

    AC_ARRAY_CREATE(arr, 0);
    if (arr.items == NULL && arr.capacity != 0) {
        fprintf(stderr, "AC_ARRAY_CREATE failed\n");
        return 1;
    }

    AC_ARRAY_PUSH(arr, 10);
    AC_ARRAY_PUSH(arr, 20);
    AC_ARRAY_PUSH(arr, 30);
    AC_ARRAY_PUSH(arr, 40);
    AC_ARRAY_PUSH(arr, 50);

    if (arr.count != 5) {
        fprintf(stderr, "AC_ARRAY_PUSH failed\n");
        AC_ARRAY_DESTROY(arr);
        return 1;
    }

    printf("After inserts: ");
    print_int_array(&arr);

    AC_ARRAY_FIND(arr, 30, int_eq, index);
    if (index < 0) {
        fprintf(stderr, "value 30 not found\n");
        AC_ARRAY_DESTROY(arr);
        return 1;
    }

    printf("Found 30 at index %d\n", index);

    AC_ARRAY_REMOVE(arr, index);
    if (arr.count != 4) {
        fprintf(stderr, "AC_ARRAY_REMOVE failed\n");
        AC_ARRAY_DESTROY(arr);
        return 1;
    }

    printf("After remove: ");
    print_int_array(&arr);

    AC_ARRAY_DESTROY(arr);
    return 0;
}
```

Expected behavior:

- after 5 inserts, `count == 5`,
- `AC_ARRAY_FIND` returns the index for `30`,
- `AC_ARRAY_REMOVE` swaps with the last item and decrements `count`,
- no per-element heap allocation is required.

## Design note

This approach removes extra per-call type parameters in `create` and `push`, while preserving type clarity through `TYPE##Array` and typed comparator signatures.

If you need stable ordering later, add `AC_ARRAY_REMOVE_ORDERED` as a separate macro.

## String Utilities

Before filesystem and include resolution, we need a few string helpers.

Why these helpers:

- compiler code frequently slices and formats strings,
- standard C APIs are low-level and repetitive,
- we want small, explicit wrappers with clear ownership rules.

```c
static char *string_copy(const char *str, size_t len);
static char *string_format(const char *fmt, ...);
static int string_ensure_len(const char *pos, size_t len);
static const char *string_search_char(const char *str, char c, int occurrences);
```

### Full implementation

```c
#include <stdlib.h>
#include <stdio.h>
#include <stdarg.h>
#include <string.h>

/*
 * Copies exactly len bytes and adds '\0'.
 * Caller owns returned memory.
 */
static char *string_copy(const char *str, size_t len) {
    char *out;

    if (str == NULL) {
        return NULL;
    }

    if (len > ((size_t)-1) - 1) {
        return NULL;
    }

    out = (char *)malloc(len + 1);
    if (out == NULL) {
        return NULL;
    }

    if (len > 0) {
        memcpy(out, str, len);
    }
    out[len] = '\0';
    return out;
}

/*
 * Allocating formatter.
 * Uses variadic arguments (C11 §7.16) and vsnprintf (C11 §7.21.6.12).
 * Caller owns returned memory.
 */
static char *string_format(const char *fmt, ...) {
    va_list ap;
    va_list ap_copy;
    int needed;
    char *out;

    if (fmt == NULL) {
        return NULL;
    }

    va_start(ap, fmt);
    va_copy(ap_copy, ap);
    needed = vsnprintf(NULL, 0, fmt, ap);
    va_end(ap);

    if (needed < 0) {
        va_end(ap_copy);
        return NULL;
    }

    out = (char *)malloc((size_t)needed + 1);
    if (out == NULL) {
        va_end(ap_copy);
        return NULL;
    }

    if (vsnprintf(out, (size_t)needed + 1, fmt, ap_copy) < 0) {
        free(out);
        va_end(ap_copy);
        return NULL;
    }

    va_end(ap_copy);
    return out;
}

/*
 * Returns 1 if there are at least len bytes available from pos
 * before reaching '\0'. Otherwise returns 0.
 */
static int string_ensure_len(const char *pos, size_t len) {
    size_t i;

    if (pos == NULL) {
        return 0;
    }

    for (i = 0; i < len; ++i) {
        if (pos[i] == '\0') {
            return 0;
        }
    }

    return 1;
}

/*
 * Finds the N-th occurrence of c (1-based, occurrences > 0).
 * Returns pointer to the match, or NULL if not found.
 */
static const char *string_search_char(const char *str, char c, int occurrences) {
    int seen;

    if (str == NULL || occurrences <= 0) {
        return NULL;
    }

    seen = 0;
    while (*str != '\0') {
        if (*str == c) {
            seen += 1;
            if (seen == occurrences) {
                return str;
            }
        }
        str += 1;
    }

    return NULL;
}
```

## Filesystem Utilities

The preprocessor must resolve `#include` paths against multiple search directories.

So we need:

- path utilities (current dir, absolute checks, join),
- file existence checks,
- full file loading into memory.

### File structure for include resolution

```c
typedef struct File {
    const char *path;      /* absolute full path (owned string) */
    const char *filename;  /* pointer into path: included filename part */
    char       *content;   /* loaded content (malloc'd) */
    size_t      length;    /* content length in bytes */
} File;
```

`filename` points into `path` memory (offset pointer). That avoids duplicated allocations for basename extraction.

### API

```c
static char *path_current_dir();
static int path_is_absolute(const char *file_path);
static char *path_join(const char *path, const char *file);

static int file_exists(const char *file_path);
static int file_read_content(File *file);
```

### Full implementation

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <errno.h>
#include <limits.h>

#if defined(_WIN32)
#include <direct.h>
#define AC_GETCWD _getcwd
#else
#include <unistd.h>
#define AC_GETCWD getcwd
#endif

static int ac__is_sep(char ch) {
    return ch == '/' || ch == '\\';
}

static const char *ac__basename_ptr(const char *path) {
    const char *last;

    if (path == NULL) {
        return NULL;
    }

    last = path;
    while (*path != '\0') {
        if (ac__is_sep(*path)) {
            last = path + 1;
        }
        path += 1;
    }
    return last;
}

/*
 * Returns a newly allocated current directory string.
 * Caller owns returned memory.
 */
static char *path_current_dir() {
    size_t size;
    char *buf;

    size = 128;
    while (1) {
        buf = (char *)malloc(size);
        if (buf == NULL) {
            return NULL;
        }

        if (AC_GETCWD(buf, (int)size) != NULL) {
            return buf;
        }

        free(buf);

#if defined(_WIN32)
        if (errno != ERANGE) {
            return NULL;
        }
#else
        if (errno != ERANGE) {
            return NULL;
        }
#endif

        if (size > ((size_t)-1) / 2) {
            return NULL;
        }
        size *= 2;
    }
}

/*
 * Cross-platform absolute path check.
 */
static int path_is_absolute(const char *file_path) {
    if (file_path == NULL || file_path[0] == '\0') {
        return 0;
    }

    /* POSIX absolute path */
    if (file_path[0] == '/') {
        return 1;
    }

    /* Windows UNC path: \\server\share */
    if (file_path[0] == '\\' && file_path[1] == '\\') {
        return 1;
    }

    /* Windows drive path: C:\... or C:/... */
    if (((file_path[0] >= 'A' && file_path[0] <= 'Z') ||
         (file_path[0] >= 'a' && file_path[0] <= 'z')) &&
        file_path[1] == ':' &&
        (file_path[2] == '\\' || file_path[2] == '/')) {
        return 1;
    }

    return 0;
}

/*
 * Joins path + file, inserting one separator only if needed.
 * Caller owns returned memory.
 */
static char *path_join(const char *path, const char *file) {
    size_t path_len;
    size_t file_len;
    int need_sep;
    size_t total;
    char sep;
    char *out;

    if (path == NULL || file == NULL) {
        return NULL;
    }

    path_len = strlen(path);
    file_len = strlen(file);
    need_sep = 0;

    if (path_len > 0 && file_len > 0 &&
        !ac__is_sep(path[path_len - 1]) &&
        !ac__is_sep(file[0])) {
        need_sep = 1;
    }

    sep = '/';
    if (strchr(path, '\\') != NULL) {
        sep = '\\';
    }

    total = path_len + (size_t)need_sep + file_len;
    if (total > ((size_t)-1) - 1) {
        return NULL;
    }

    out = (char *)malloc(total + 1);
    if (out == NULL) {
        return NULL;
    }

    memcpy(out, path, path_len);
    if (need_sep) {
        out[path_len] = sep;
    }
    memcpy(out + path_len + (size_t)need_sep, file, file_len);
    out[total] = '\0';

    return out;
}

/*
 * Returns 1 if file can be opened, 0 otherwise.
 */
static int file_exists(const char *file_path) {
    FILE *fp;

    if (file_path == NULL || file_path[0] == '\0') {
        return 0;
    }

    fp = fopen(file_path, "rb");
    if (fp == NULL) {
        return 0;
    }

    fclose(fp);
    return 1;
}

/*
 * Reads full file content into memory.
 * Expects file->path to be set.
 * Sets file->content, file->length, and file->filename.
 * Returns 1 on success, 0 on error.
 */
static int file_read_content(File *file) {
    FILE *fp;
    long raw_size;
    size_t read_count;
    char *buf;

    if (file == NULL || file->path == NULL) {
        return 0;
    }

    fp = fopen(file->path, "rb");
    if (fp == NULL) {
        return 0;
    }

    if (fseek(fp, 0, SEEK_END) != 0) {
        fclose(fp);
        return 0;
    }

    raw_size = ftell(fp);
    if (raw_size < 0) {
        fclose(fp);
        return 0;
    }

    if (fseek(fp, 0, SEEK_SET) != 0) {
        fclose(fp);
        return 0;
    }

    if ((size_t)raw_size > ((size_t)-1) - 1) {
        fclose(fp);
        return 0;
    }

    buf = (char *)malloc((size_t)raw_size + 1);
    if (buf == NULL) {
        fclose(fp);
        return 0;
    }

    read_count = fread(buf, 1, (size_t)raw_size, fp);
    if (read_count != (size_t)raw_size) {
        free(buf);
        fclose(fp);
        return 0;
    }

    buf[read_count] = '\0';
    fclose(fp);

    file->content = buf;
    file->length = read_count;
    file->filename = ac__basename_ptr(file->path);
    return 1;
}
```

### Example usage

```c
int main(void) {
    char *cwd;
    char *full_path;
    File file;

    cwd = path_current_dir();
    if (cwd == NULL) {
        fprintf(stderr, "path_current_dir failed\n");
        return 1;
    }

    full_path = path_join(cwd, "main.c");
    free(cwd);

    if (full_path == NULL) {
        fprintf(stderr, "path_join failed\n");
        return 1;
    }

    file.path = full_path;
    file.filename = NULL;
    file.content = NULL;
    file.length = 0;

    if (!file_exists(file.path)) {
        fprintf(stderr, "file not found: %s\n", file.path);
        free(full_path);
        return 1;
    }

    if (!file_read_content(&file)) {
        fprintf(stderr, "file_read_content failed: %s\n", file.path);
        free(full_path);
        return 1;
    }

    printf("Loaded %zu bytes from %s\n", file.length, file.filename);

    free(file.content);
    free(full_path);
    return 0;
}
```

## Logger Utilities

Compiler stages should produce consistent diagnostic output.

Why this logger layer:

- one shared message format for all stages,
- clear stream routing (`stdout` for debug/info, `stderr` for warn/error),
- compact call sites (`LOG_INFO(...)` instead of repeated `fprintf` patterns).

### API and implementation

```c
#include <stdio.h>
#include <stdarg.h>

#define LOG_DEBUG(fmt, ...) log_msg(stdout, "[DEBUG]", fmt, ##__VA_ARGS__)
#define LOG_INFO(fmt, ...)  log_msg(stdout, "[INFO]",  fmt, ##__VA_ARGS__)
#define LOG_WARN(fmt, ...)  log_msg(stderr, "[WARN]",  fmt, ##__VA_ARGS__)
#define LOG_ERROR(fmt, ...) log_msg(stderr, "[ERROR]", fmt, ##__VA_ARGS__)

static void log_msg(FILE *out, const char *level, const char *fmt, ...) {
    va_list args;
    va_start(args, fmt);
    fprintf(out, "%s ", level);
    vfprintf(out, fmt, args);
    va_end(args);
    fprintf(out, "\n");
}
```

### Example usage

```c
int main(void) {
    const char *file_name = "input.c";
    int line = 42;

    LOG_DEBUG("Tokenizer started");
    LOG_INFO("Parsing file: %s", file_name);
    LOG_WARN("Deprecated syntax at line %d", line);
    LOG_ERROR("Unexpected token near line %d", line);
    return 0;
}
```
