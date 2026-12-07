# C style

Three parts. The first is presentation: layout, declarations, naming, comments
and file boundaries. The second sets the language edition, toolchain, warnings,
formatting and C++ header contract. The third fixes the idioms code is written
in: how data, variants, failure, ownership, integers, capacities, text and state
are represented. Its first rule is that C is written as C, never translated or
transliterated from another language.

## The one rule behind most of the others

**Facts live in the strongest place that can hold them.** First a type, then a
name, then an assertion, and a comment only last.

```c
/* weak: untyped slots and an int boolean explained in prose */
typedef struct draw_cmd {
    int kind;
    float p[4]; /* border: p[0] width, p[1] deg; arc: p[0] width, p[1] start, p[2] sweep */
} draw_cmd;
int draw_submit(draw_ctx *ctx, draw_cmd cmd); /* returns 0 on failure */

/* strong: the compiler checks the variant and the return type speaks for itself */
typedef struct draw_cmd {
    draw_kind kind;
    union {
        struct {
            float width, degrees;
        } border;
        struct {
            float width, start_turns, sweep_turns;
        } arc;
    } data;
} draw_cmd;
bool draw_submit(draw_ctx *ctx, draw_cmd cmd);
```

When a comment maps array slots to meanings, explains what `0` and `-1` return,
or restates a field's units or type, the code underneath is missing a struct, a
union, an enum or a better name.

## Layout

The formatter owns whitespace. Copy `c-style.clang-format` beside this guide to
`.clang-format` and run `clang-format --dry-run -Werror` in CI:

- Four spaces; tabs never. Attached K&R braces; `InsertBraces: true` braces
  every `if`, `else`, `for` and `while` body.
- 120-column ceiling (a ceiling, not a target). One statement per line; never
  join assignments with the comma operator.
- Pointer stars bind right (`const char *name`, `node *next`). Never mix
  pointers and plain values in one declaration.
- No hand-aligned columns across declarations or trailing comments; the
  formatter collapses them.

One blank line separates top-level definitions; blank lines inside a function
separate phases. No trailing whitespace. Files end with a newline.

## Declarations and initializers

Zero-initialize empty state with `= {0}`. Use designated initializers with
**trailing commas** for multi-line structs, tables and vtables so field-order
changes cannot swap values and the formatter keeps one entry per line:

```c
foo_config cfg = {
    .capacity = 1024,
    .flags = FOO_STRICT,
};
```

Use compound literals when passing or resetting a struct value (`*r = (rect){0};`).
A block-scope compound literal dies with its block; never store its address past
that scope.

Tie enum-indexed tables to their enum with designators and `static_assert` so
element order cannot drift and a new enumerator cannot go unnoticed:

```c
static const char *const state_names[] = {
    [STATE_READY] = "ready",
    [STATE_LOST] = "lost",
    [STATE_FAILED] = "failed",
};
static_assert(sizeof state_names / sizeof *state_names == STATE_COUNT, "state_names length");
```

Keep counts **outside** enums that get switched on:

```c
typedef enum state {
    STATE_READY,
    STATE_LOST,
    STATE_FAILED,
} state;

enum {
    STATE_COUNT = STATE_FAILED + 1,
};
```

That keeps every exhaustive `switch` free of a fake `case STATE_COUNT:`.

Use anonymous `enum { ... };` for compile-time integer constants that fit in
`int` (array bounds, case labels). C11 enumerators have type `int`, so wide bit
masks belong in `#define` (`#define FOO_HIGH_BIT (UINT32_C(1) << 31)`). Use
`static const` for floats and typed constant objects when integer constant
expressions are not required.

## Naming

Lowercase `snake_case` for functions, variables, types and struct members.
`UPPER_SNAKE_CASE` for enumerators and macros.

Structs and enums both use a **same-name tagged typedef**:

```c
typedef struct foo_rect {
    float x, y;
    float width, height;
} foo_rect;

typedef struct foo_ctx foo_ctx;

typedef enum foo_status {
    FOO_OK = 0,
    FOO_NO_MEMORY,
    FOO_CAPACITY,
} foo_status;
```

Never add `_t` to user types (POSIX reserves `*_t`), never use PascalCase, and
never hide pointer indirection behind a typedef (`typedef struct foo *foo_handle`).

Every identifier in a header — types, functions, enumerators, macros — carries
the library prefix (`foo_`, `FOO_`). Private cross-TU helpers use `foo_internal_`
or a subsystem prefix (`foo_layout_`), never `foo__` (double underscores are
reserved in C++). File-local names are short and contextual.

**A noun names a query; a change has a verb:**

- Lifecycle: `foo_open` / `foo_close` for owned objects, or `foo_init` /
  `foo_deinit` for caller-owned storage. Pick one pair per library.
- Queries: `foo_count` for properties, `foo_is_empty` / `foo_has_node` for
  predicates, `foo_find` for lookups. Skip `get_` unless disambiguating.
- Mutators: explicit verbs (`foo_set_limit`, `foo_insert`, `foo_clear`). Never
  name a setter with a bare noun.

One word, one meaning within a library; do not overload `slot`, `take`, `frame`
or `ref` for unrelated concepts. Keep commit hashes, revision numbers and old
symbol names out of identifiers and comments.

## Comments

A comment earns its place only by stating a fact an informed reader cannot
recover from the code, its names, its types or an assertion — a driver quirk, a
memory-ordering argument, a cited numerical bound.

**A comment run is at most three lines**, counted across consecutive
comment-only lines regardless of delimiters (`/* */` or `//`), with no keyword
exemptions in `.c` files.

- Zero restating comments, zero ornamental section banners (`----`, `====`,
  `****` — a banner in a `.c` file is telling you to split the file), and zero
  hand-written byte-offset comments beside a `static_assert`.
- Zero file-header essays duplicating external docs or narrating history.
  License headers sit outside the limit.
- Each public header may open with **one** longer defaults block stating the
  library's standing rules: pointer ownership, borrow duration, nullability,
  threading, units and failure state. Per-declaration comments then stay within
  three lines and state only where that declaration departs from the defaults.
  A function whose contract still will not fit does too much.

## Files, headers and translation units

C has no language modules; a translation unit owns one coherent representation,
operation family or platform boundary.

- Mark every file-local function and variable `static`.
- Cross-TU private declarations belong in narrow subsystem headers, never one
  catch-all `internal.h` exposing every subsystem to every other.
- Include order: a `.c` file's own header first (proving self-containment), a
  blank line, standard C headers alphabetically, a blank line, external and
  project headers alphabetically. Use plain `#ifndef FOO_BAR_H` guards.
- Public headers expose opaque handles for private mutable state and plain
  structs for values. Never leak private base-layer vocabulary types across a
  library's public ABI.
- Author modular `.c` sources. Offer a unity `.c` file only when consumers need
  single-TU builds, and compile it in CI to catch collisions between file-local
  `static` names.

---

# Using modern C

**Language edition: ISO C11 (`-std=c11`, or `-std=c17`, which adds only defect
fixes).** Keep shared C sources strictly C11-compatible so every consumer builds
them under one dialect flag. Define constants like `PI` yourself; `M_PI` is not
ISO C. Feature-test compiler attributes cleanly behind narrow macros without
breaking ISO builds.

## Hosted and freestanding profiles

Hosted C11 uses libc and isolates OS calls in dedicated platform files.
Freestanding core C11 takes caller-supplied storage or typed pools, makes no
unapproved libc or libm calls, and verifies its exact link-time imports on the
target (do not rely on `-ffreestanding` alone to prevent compiler libcalls).
Cores promising cross-platform numerical determinism guard
`#pragma STDC FP_CONTRACT OFF` under `#ifdef __clang__` at the top of each `.c`
file (GCC ignores that pragma and flags it under `-Wunknown-pragmas`), pass
`-ffp-contract=off` in the build, and `#error` on `__FAST_MATH__`.

## Warnings and mechanical gates

Baseline flags for owned code under GCC and Clang:

```sh
-std=c11 -Wall -Wextra -Wpedantic -Wshadow -Wconversion
-Wstrict-prototypes -Wmissing-prototypes -Wmissing-variable-declarations
-Wvla -Wundef -Wcast-qual -Wwrite-strings -Wformat=2 -Wimplicit-fallthrough
# Clang adds: -Wcomma
# Project-controlled CI builds add: -Werror
```

Turn nothing in `-Wall -Wextra` off globally. Keep `-Wmissing-field-initializers`
enabled: it fires only on partial positional initializers, enforcing designated
initialization (exempt individual files that expand third-party macros). Never
export `-Werror` to downstream consumers or user-side install scripts.

- **`-Wpedantic`** catches C23 and GNU drift (`= {}`, `0b` literals, enumerators
  above `INT_MAX`, `##__VA_ARGS__`, statement expressions). Load `dlsym`
  function pointers through `void *` and `memcpy` so GCC and Clang stay clean.
- **`-Wswitch` (in `-Wall`), never `-Wswitch-enum`:** `-Wswitch-enum` floods
  switches over third-party enums even when `default:` is present. Omit
  `default:` on enums the project owns so `-Wswitch` checks exhaustiveness, and
  put an explicit fallback statement after the switch to satisfy GCC's
  `-Wreturn-type`. Include `default:` on third-party or open-ended enums.
- **Fallthrough:** mark intentional switch fallthrough with
  `__attribute__((fallthrough));` (clean on GCC and Clang under `-Wpedantic`;
  Clang ignores `/* fallthrough */` comments).
- **Opt-in diagnostics:** `-Wenum-float-conversion` (fires on anonymous enums in
  float math), `-Wdouble-promotion` (numeric/embedded only), `-Wjump-misses-init`
  (GCC audit).

Two lexical gates and two test gates belong in CI:

- **Comment runs:** at most 3 consecutive comment lines (outside a header's
  opening defaults block and license notice).
- **Function length:** hard cap at 100 lines; review above 60. In C, table-shaped
  dispatch belongs in a `static const` table rather than an oversized `switch`.
  Never split a cohesive acquisition sequence into trivial `_step` wrappers just
  to game the metric.
- **Formatter:** `clang-format --dry-run -Werror` using `c-style.clang-format`.
  Never mix bulk reformatting into behavioral changes.
- **Sanitizers:** run hosted test suites under `-fsanitize=address,undefined`,
  exercising boundary and capacity-exhaustion paths, plus no writable
  function-local `static` variables.

## Public headers consumed from C++

Keep `.c` implementations strictly C; make public headers C11/C++ polyglot by
wrapping declarations in `#ifdef __cplusplus extern "C" { #endif` with all
`#include` lines outside the block, and compile-test every public header under
both C11 and the supported C++ dialect (`-std=c++26`):

- Pass bitmask flags as `uint32_t`, never a flag-enum parameter (`A | B` has
  type `int` and is a hard error in C++).
- Use `static_assert` from `<assert.h>` (valid in C11 and C++; `_Static_assert`
  breaks `g++`), and `<stdbool.h>` (`bool` is clean in C++26).
- Write `(void)` on zero-argument prototypes; never put `restrict`, C++ keywords
  (`new`, `class`, `delete`), anonymous structs, flexible array members,
  compound literals or designated initializers in public header definitions.
- Header helpers must be `static inline`, never bare `inline` (which fails to
  link at `-O0` under C99 linkage rules).
- Assert cross-language struct sizes and offsets with `static_assert` and
  generate mirrored constants where another language reads raw memory.

---

# Writing C, not a translation

**Data carries the meaning. Control flow carries the lifetime.**

Never translate or transliterate another language into C. Code shaped by C++,
Java, Rust, Python or JavaScript compiles as C and still fights the machine:
small values become heap allocations, single implementations hide behind
factories and vtables, exceptions turn into macros, optional values become
ambiguous sentinels, and plain loops disappear behind callback pipelines.

Port behavior. Read the original for its inputs, outputs, invariants and
failures, then write the C from its representation, ownership and control flow.

## Data before objects

C's primary abstraction is a data representation operated on by plain functions.
A rectangle is a value, not a heap object with a constructor and four setters:

```c
rect r = {
    .x = 20.0f,
    .y = 40.0f,
    .width = 100.0f,
    .height = 80.0f,
};
```

Prefer contiguous arrays and lifetime-grouped storage over pointer-linked node
webs, and plain `for` loops over generic iterator or callback frameworks.
Function-pointer tables earn their place at genuine dispatch boundaries
(backends, allocators, callbacks) — never as a speculative interface wrapping a
single implementation.

## A variant is a tagged union

Replace untyped parameter bags (`float p[4]`, `uint32_t ref`) and bit-packed
internal integers with explicit fields or tagged unions, and distinguish
domain geometries (`rect { x, y, w, h }` vs. `span { x0, y0, x1, y1 }`) as
separate structs instead of `float[4]`.

Use one `enum` for mutually exclusive states (`READY`, `LOST`, `FAILED`) rather
than scattered booleans; keep independent flags independent. Where mixing two
integer IDs would cause a real defect, wrap them in distinct structs
(`typedef struct node_id { uint32_t value; } node_id;`) — a plain `typedef`
alias offers zero type safety.

## Return types say what they mean

A return type that needs a comment to explain `0` and `-1` is the wrong type:

- Infallible calculation: return the value directly.
- Two outcomes (predicate or simple fallible op): `bool`, never `int`.
- Lookup with expected absence: nullable borrowed pointer, or `bool` plus `*out`.
- Fallible operation with distinct causes: library `foo_status` enum (`FOO_OK = 0`).
- Platform calls: read `errno` immediately after the failing call and translate
  it to the library status; never leak `-1` plus `errno` out of your own API.

**Out-parameters** are non-null, come last, and remain **unchanged on failure**
(compute into a local and publish `*out = value;` on success). Size queries and
partial-progress counters are the documented exceptions, stated in the header's
defaults block. Pick one error model per library; never mix `why` buffers,
last-error globals and status codes in the same API.

## Failure follows control flow

Use early returns before acquiring resources. Once resources are acquired, use
one of two visible unwinding patterns:

For an owner object, allocate zeroed with `calloc`, populate fields in order,
and delegate cleanup to a `close` function that accepts `NULL` and partly built
state:

```c
foo_status foo_open(const char *path, foo **out) {
    foo *f = calloc(1, sizeof *f);
    if (f == NULL) {
        return FOO_NO_MEMORY;
    }

    foo_status status = source_open(path, &f->source);
    if (status == FOO_OK) {
        status = index_build(f->source, &f->index);
    }
    if (status != FOO_OK) {
        foo_close(f);
        return status;
    }

    *out = f;
    return FOO_OK;
}
```

For resources held in local variables, use a reverse-order `goto` cleanup
cascade so each label releases what succeeded before it and never reads an
uninitialized variable:

```c
foo_status process_file(const char *path, result *out) {
    file_handle fd = file_open(path);
    if (!file_is_valid(fd)) {
        return FOO_IO_ERROR;
    }

    buf scratch = {0};
    foo_status status = buf_alloc(&scratch, 4096);
    if (status != FOO_OK) {
        goto close_file;
    }

    status = parse_into(fd, &scratch, out);
    buf_free(&scratch);
close_file:
    file_close(fd);
    return status;
}
```

Never cast the result of `malloc` or `calloc` in C; size allocations with
`sizeof *ptr`. Always assign `realloc` to a temporary pointer so failure never
leaks the original block.

## Ownership and state are explicit

Every borrowed input pointer is valid only for the duration of the call unless
the header contract states retention; never stash a borrowed pointer silently.
Qualify read-only borrowed parameters `const` (remembering `const` in C is
shallow). Add `restrict` only where callers can uphold non-aliasing.

Libraries pass mutable state explicitly through a context pointer (`foo_ctx *`)
and forbid writable function-local `static` variables and hidden global state.
A module that has one instance by construction — a freestanding WASM module or
a program's `main.c` — may hold explicit file-scope state.

## Integers name their domain

Choose integer types by domain, never `int` or `uint32_t` universally: `size_t`
for object sizes, allocation sizes and native array loops; `uint32_t` for
explicitly bounded indices, handles and fixed layouts; `int` for ordinary signed
arithmetic and OS descriptors. Match loop counters to the extent, and count down
unsigned indices without underflow:

```c
for (size_t i = count; i-- > 0;) {
    process(items[i]);
}
```

Widen **before** multiplying — neither GCC nor Clang warns when two `uint16_t`
operands promote to `int` and overflow before widening:

```c
uint64_t area = (uint64_t)width * height;
```

Check multiplication and narrowing bounds before allocating or converting:

```c
if (count > SIZE_MAX / sizeof *items) {
    return FOO_OVERFLOW;
}
if (count > UINT32_MAX) {
    return FOO_CAPACITY;
}
uint32_t node_count = (uint32_t)count;
```

**A cast expresses a proven conversion, never silences `-Wconversion`.** Guard
shift widths, signed left shifts and zero inputs to `__builtin_clz`/`ctz`.

## Capacities are contracts

A fixed capacity never silently drops entries, truncates inconsistently or
writes past its bound. When bounded storage fills, either grow, return an
explicit error (reporting needed capacity when useful), or apply a documented
eviction policy. Where partial state would break callers, publish atomically so
failure leaves the prior coherent snapshot intact.

## Validate at the boundary, assert inside

Decode and validate untrusted external input once where it enters — checking
lengths, ranges and UTF-8 before internal logic runs. Return status codes for
expected operational failures. Assert internal invariants rather than sprinkling
silent `if (p == NULL) return;` checks inside private helpers that mask broken
callers. (`foo_close(NULL)` accepting `NULL`, like `free`, is an explicit
convention, not defensive masking.)

## Text, bytes and C strings

Distinguish length-delimited UTF-8 text (`text_view { const char *data; size_t len; }`),
raw bytes (`byte_view { const unsigned char *data; size_t len; }`), and
NUL-terminated C strings at OS or FFI edges. Public UTF-8 parameters take
`const char *` plus a length (`uint32_t` or `size_t`) — `const uint8_t *` triggers
`-Wpointer-sign` on plain string literals, and C++ `u8` literals bind to neither.

Never assume external text is valid UTF-8. Ban `gets`, `strcpy`, `strcat`,
`sprintf`, `atoi` and mechanical `strncpy` replacements. Check `snprintf` return
values for truncation and validate `strtol` end pointers and ranges. If empty
views permit `{NULL, 0}`, guard `len == 0` before calling `memcpy` or `memcmp`
(passing `NULL` to libc even with length zero is undefined behavior).

## Objects, storage and aliasing

Three rules govern low-level storage:

1. Typed objects live in typed storage: a typed static array or allocated memory.
2. Reusing a declared byte array for arbitrary structs relies on an explicit
   compiler or allocator contract (`-fno-strict-aliasing` or documented backing),
   not strict ISO C11 effective-type rules; state that contract in the build.
3. Raw byte storage that holds other objects is `unsigned char`, not `uint8_t`
   (only character types are exempt from strict aliasing).

Type-pun with `memcpy`, never incompatible pointer casts. Never compare ordinary
structs with `memcmp` — padding bytes defeat bitwise equality.

## The preprocessor is for what needs it

Prefer ordinary and `static inline` functions over function-like macros so
arguments evaluate once and types stay checked. Reserve macros for include
guards, compiler attributes, wide bit constants, X-macro tables and compile-time
selection. Never hide `return`, `break` or `goto` inside a macro. Wrap
legitimate multi-statement macros in `do { ... } while (0)`.
