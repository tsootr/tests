# Tests for the rules about [calling C](https://github.com/tsootr/lang/blob/main/docs/rules/25-calling-c.md)

The rules `R25xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Declarations

### R2501 `@extern(c, "name")` declares a function of C `13448e6e`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_declarations` in `bootstrap/crates/types/tests/signatures.rs`.

### R2502 A package asks for calls of C `fe722757`

Tested by `c_functions_outside_interop` in `bootstrap/crates/types/tests/signatures.rs`.

### R2503 A function of C is declared in a module `c02bfda3`

Tested by `c_declarations` in `bootstrap/crates/types/tests/signatures.rs`.

```tsootr compile_fail E1903
fn outer() -> () { @extern(c, "abs") fn abs(x: Int32) -> Int32; }
```

### R2504 What a declaration of C can't have `d6b93280`

Shown by the tests of R2503.

### R2505 `@extern` and a body exclude each other `45f228d5`

Tested by `c_declarations` in `bootstrap/crates/types/tests/signatures.rs`.

```tsootr compile_fail E1903
fn nothing() -> Int;
```

### R2506 A function of C is used like any other `3168d59a`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`, `wrong_calls` in `bootstrap/crates/driver/tests/interop.rs`.

### R2507 The author answers for the declaration `725176a4`

Not testable: it says what the compiler can't know.

## Types

### R2508 What a parameter of C can be `9e92bfa6`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_functions` in `bootstrap/crates/types/tests/signatures.rs`, `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

### R2509 What a function of C can return `828ae932`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

### R2510 The numbers of C `4b4bf3ca`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

### R2511 The address of bytes is never null `8baed89e`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### R2512 C changes only the bytes of the builder `442f0f2b`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### R2513 No parameter of C is `own` `8482fdf3`

Tested by `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

## Libraries

### R2514 `libs` names the libraries `4c5e3f8c`

Tested by `library_names` in `bootstrap/crates/resolve/tests/packages.rs`, `manifest_errors` in `bootstrap/crates/resolve/tests/packages.rs`, `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### R2515 The system loads the libraries when the program starts `46955f66`

Tested by `missing_library` in `bootstrap/crates/driver/tests/interop.rs`.

### R2516 Only a program that can call C needs a library `4319952c`

Tested by `static_without_calls` in `bootstrap/crates/driver/tests/interop.rs`.

### R2517 A function with several versions is the one that C takes `80699194`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### R2518 An object file leaves the functions open `7e6f6ddf`

Tested by `object_file` in `bootstrap/crates/driver/tests/interop.rs`.

### R2519 Calls of C work with glibc on Linux `9c2ffac1`

Not testable: the tests run with the C library of one system.

## Calls

### R2520 C runs on a stack of the thread `9a2e8d2f`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### R2521 A call of C stops its worker `fa6063a9`

Tested by `limits` in `bootstrap/crates/driver/tests/interop.rs`, `from_tasks` in `bootstrap/crates/driver/tests/interop.rs`.

### R2522 `@blocking` is for functions of C that take long `539e32d8`

Shown by the tests of R2521.

### R2523 A `@blocking` function keeps nothing for its thread `9577780b`

Not testable: which thread a call gets isn't fixed.

### R2524 A cancelled task waits for its call of C `53e4be51`

Tested by `from_tasks` in `bootstrap/crates/driver/tests/interop.rs`.

### R2525 A program with C ends like one in C `80d5116b`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

## What C has to keep

### R2526 C doesn't keep an address of a value `af67bec3`

Not testable: it is a duty of the author, which the compiler can't check.

### R2527 C changes only what is `mut` or its own `836e5a82`

Not testable: it is a duty of the author, which the compiler can't check.

### R2528 Several tasks can use one `Handle` at once `b6049664`

Tested by `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### R2529 C returns normally `67373bec`

Not testable: it is a duty of the author, which the compiler can't check.

### R2530 C can't call a function of Tsootr `c9ba4466`

Tested by `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

## Running and testing

### R2531 A program that can call C is compiled to run `c4bfc0ae`

Tested by `run_starts_it` in `bootstrap/crates/driver/tests/interop.rs`.

### R2532 A test that can call C is a process of its own `d6c46a2e`

Tested by `tests_report_alike` in `bootstrap/crates/driver/tests/interop.rs`, `crashes_in_tests` in `bootstrap/crates/driver/tests/interop.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### R2533 A compiled test has one worker `868822dc`

Tested by `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### R2534 C can't run during compilation `6a9dcc9c`

Tested by `wrong_calls` in `bootstrap/crates/driver/tests/interop.rs`.
