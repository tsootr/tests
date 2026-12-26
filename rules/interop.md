# Tests for the rules of [interop.md](https://github.com/tsootr/reference/blob/main/interop.md)

## Declarations

### 1. @extern(c, "name") on a function without a body declares the function name of a C library. `4962cde0`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_declarations` in `bootstrap/crates/types/tests/signatures.rs`.

### 2. It is allowed only in a package whose tsootr.toml has interop] c = true (E1903). `94c5187e`

Tested by `c_functions_outside_interop` in `bootstrap/crates/types/tests/signatures.rs`.

### 3. The function is declared in a module, not in an impl block, a trait or another function. `18738e83`

Tested by `c_declarations` in `bootstrap/crates/types/tests/signatures.rs`.

```tsootr compile_fail E1903
fn outer() -> () { @extern(c, "abs") fn abs(x: Int32) -> Int32; }
```

### 4. A function without a body needs @extern, and a function with @extern has no body (E1903). `74226ad6`

Tested by `c_declarations` in `bootstrap/crates/types/tests/signatures.rs`.

```tsootr compile_fail E1903
fn nothing() -> Int;
```

### 5. The function can be pub, have a with clause, default values and contracts, and be used as … `d410b470`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`, `wrong_calls` in `bootstrap/crates/driver/tests/interop.rs`.

### 6. The compiler can't check that a declaration matches the C function. `1539a5ed`

Not testable: it says what the compiler can't know.

## Types

### 1. A parameter has one of these types (E1904): `6b2d8d73`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_functions` in `bootstrap/crates/types/tests/signatures.rs`, `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

### 2. The result is a number type, Bool, (), Option<CStr> or Option<Handle<T>>. `59d33c50`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

### 3. The number types are those of C on 64-bit Linux: `19586330`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

### 4. The address of a Str, Bytes or BytesBuilder isn't null, also when it has no bytes. `40027e19`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### 5. The bytes that a mut BytesBuilder shares with other values, such as a Bytes that was … `dc35f40b`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### 6. No parameter is own. `e30dee5a`

Tested by `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

## Libraries

### 1. libs lists the libraries of the package by the names that the system knows them by, such … `4d853297`

Tested by `library_names` in `bootstrap/crates/resolve/tests/packages.rs`, `manifest_errors` in `bootstrap/crates/resolve/tests/packages.rs`, `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### 2. Building a program doesn't need the libraries. `64e79c73`

Tested by `missing_library` in `bootstrap/crates/driver/tests/interop.rs`.

### 3. Only a program that can call a C function depends on the libraries, and on the C library … `9e462b9a`

Tested by `static_without_calls` in `bootstrap/crates/driver/tests/interop.rs`.

### 4. When a library has several versions of a function under one name, the program gets the … `c876a278`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

### 5. tsootr build --emit=obj leaves the functions open for another linker, which can also take … `6ceea41a`

Tested by `object_file` in `bootstrap/crates/driver/tests/interop.rs`.

### 6. Supported is the C library glibc, version 2.34 or newer, on Linux. `6d3a5aaf`

Not testable: the tests run with the C library of one system.

## Calls

### 1. A call runs on a stack of 8 MiB that belongs to the thread, not on the stack of the task. `2985495e`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### 2. While a C function runs, its worker runs no other task. `972b0443`

Tested by `limits` in `bootstrap/crates/driver/tests/interop.rs`, `from_tasks` in `bootstrap/crates/driver/tests/interop.rs`.

### 3. Two calls of a @blocking function in one task can run on different threads. `acca1e08`

Not testable: which thread a call gets isn't fixed.

### 4. A cancelled task waits until the C function has returned. `20f4476a`

Tested by `from_tasks` in `bootstrap/crates/driver/tests/interop.rs`.

### 5. When the program ends, it ends as a C program does: what the C library still holds for … `9f7518ed`

Tested by `every_type` in `bootstrap/crates/driver/tests/interop.rs`.

## What C may do

### 1. It doesn't use an address of a Str, Bytes, CStr, BytesBuilder or mut variable after it … `98a8d851`

Not testable: it is a duty of the C function, which nothing can check.

### 2. It changes only what it gets through a mut parameter, or what belongs to C. `da125e9b`

Not testable: it is a duty of the C function, which nothing can check.

### 3. A function with a parameter Handle<T> can be called by several tasks at the same time … `1201ff13`

Tested by `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### 4. It returns normally. `0ced3c9d`

Not testable: it is a duty of the C function, which nothing can check.

### 5. It doesn't call back into Tsootr: there is no way to give it a function (*planned*). `1d602573`

Tested by `c_types` in `bootstrap/crates/types/tests/signatures.rs`.

## Running and testing

### 1. tsootr run builds the program as tsootr build does, and starts it. `d90167c4`

Tested by `run_starts_it` in `bootstrap/crates/driver/tests/interop.rs`.

### 2. tsootr test compiles each test that can reach a C function, and runs it as a process of … `377a6d46`

Tested by `tests_report_alike` in `bootstrap/crates/driver/tests/interop.rs`, `crashes_in_tests` in `bootstrap/crates/driver/tests/interop.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### 3. A compiled test has one worker, so its tasks don't run at the same time, except for calls … `205753fe`

Tested by `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### 4. A call of a C function during compilation is an error (E1302). `fc7ddf68`

Tested by `wrong_calls` in `bootstrap/crates/driver/tests/interop.rs`.
