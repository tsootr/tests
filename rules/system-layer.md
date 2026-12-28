# Tests for the rules about [the system layer](https://github.com/tsootr/lang/blob/main/docs/rules/19-system-layer.md)

The rules `R19xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Permission

### R1901 A package asks for system code `e3ee8b48`

Tested by `permission_for_system_code` in `bootstrap/crates/driver/tests/packages.rs`, `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1902 The built package allows the system code of others `2c795cb1`

Tested by `permission_for_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1903 `allow` names only packages with system code `6dd41bc4`

Shown by the tests of R1902.

### R1904 No argument of a command allows system code `ad0ea2d0`

Not testable: it says what the commands don't have.

### R1905 A single file can't contain system code `676dfb6c`

Tested by `permission_for_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1906 Only the standard library uses `std/runtime` and `@builtin` `a8000899`

Tested by `builtin_misuse_in_std` in `bootstrap/crates/types/tests/signatures.rs`.

## Marks

### R1907 `@system { … }` allows system code `3b7d6e28`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1908 A `@system` function needs something from its caller `208e551c`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

Shown by the tests of R1918.

### R1909 The body of a `@system` function is ordinary code `0b60d669`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1910 A `@system` method belongs to a `@system` method of the trait `cf21ee13`

Shown by the tests of R1908.

### R1911 `main` can't be `@system` `489dfb46`

Shown by the tests of R1908.

### R1912 Each mark has a `Safety:` text `9aa08ca4`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

Shown by the tests of R1926.

### R1913 A `pub` function with an address is `@system` `e2124a1b`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1914 System code switches no check off `832a5e05`

Tested by `checks_in_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### R1915 `tsootr audit --system` lists the marks `296ab4b0`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### R1916 Code that uses `std/sys` is compiled to run `ff0f80f1`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`.

## Addresses

### R1917 `sys.Ptr<T>` and `sys.PtrMut<T>` are addresses `687441e1`

Shown by the tests of R1913.

### R1918 `p.read()` and `p.write(x)` use the memory `a137c120`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, which changes packed fields at every byte.

### R1919 `sys.with_ptr(x, f)` gives the address of a variable `fe15690e`

Shown by the tests of R1921.

### R1920 `sys.lend_at(at, f)` lends the value at an address `92821671`

Tested by `lent_in_place` in `bootstrap/crates/driver/tests/memory.rs`, `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `lent_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### R1921 `sys.allocate(size)` gives new memory `d0b6aca4`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`, `allocate_nothing` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### R1922 `sys.static_of<T>()` gives memory that exists once `73788403`

Shown by the tests of R1923.

### R1923 `static_of` can ask for an alignment `e2390754`

Tested by `aligned_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### R1924 Values can be seen as bytes `95b10ee0`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`.

## Addresses and tasks

### R1925 An address isn't `Send` `2110446a`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### R1926 `@system impl Send` makes a type with addresses `Send` `c361714c`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### R1927 The promise is only about the addresses `3129e1c6`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### R1928 An `impl` of `Send` has no other bounds `0a422098`

Shown by the tests of R1927.

### R1929 The number of an address is `Send` `fb4decb0`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

## What system code leaves true

### R1930 Every value is valid for its type `f3570411`

Not testable: it is a duty of the author, which the compiler can't check.

### R1931 Every value has one owner and is destroyed at most once `9a8bd03b`

Not testable: it is a duty of the author, which the compiler can't check.

### R1932 Nothing else uses a value that is being changed `484b45cb`

Not testable: it is a duty of the author, which the compiler can't check.

### R1933 Memory is given back once, with its size `644e50ca`

Not testable: it is a duty of the author, which the compiler can't check.

### R1934 An address from `with_ptr` isn't kept `e70348c4`

Not testable: it is a duty of the author, which the compiler can't check.

### R1935 Threads share memory only through atomics or a lock `d62b5dc7`

Not testable: it is a duty of the author, which the compiler can't check.

### R1936 A task goes on only after its registers are saved `64b88b15`

Not testable: it is a duty of the author, which the compiler can't check.

### R1937 Code of an interrupt doesn't allocate or wait `e7e39bcc`

Not testable: it is a duty of the author, which the compiler can't check.

### R1938 A field that a block relies on is private `00eddd1b`

Not testable: it is a duty of the author, which the compiler can't check.

## Layout

### R1939 `@repr(C, overlay)` puts all fields at the start `682b703d`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### R1940 The fields of an overlay have a fixed layout and no `Drop` `b076f966`

Shown by the tests of R1939.

### R1941 An overlay has no `invariant` `1b49fff2`

Shown by the tests of R1939.

### R1942 An overlay is written with one field `23b883c5`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### R1943 Assigning to a field of an overlay changes only its bytes `334f9842`

Shown by the tests of R1942.

### R1944 The fields of an overlay are one place `cfd83600`

Shown by the tests of R1942.

### R1945 Reading a field of an overlay is system code `36d8ade6`

Tested by `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### R1946 An overlay can derive only `Plain` and `Copy` `799bb9d2`

Shown by the tests of R1945.

### R1947 `sys.size_of<T>()` and `sys.align_of<T>()` give bytes `5b701d5e`

Tested by `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### R1948 `sys.offset_of<T>("field")` says where a field starts `f4717fbb`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### R1949 There are no fields of single bits `d0768348`

Not testable: it says what the language doesn't have.

## Order of accesses

### R1950 `volatile_read` and `volatile_write` are one access each `162112ca`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`, `one_access_each` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### R1951 What a volatile access can read `8f47556d`

Shown by the tests of R1950.

### R1952 A volatile access says nothing to other threads `f7fa1d43`

Not testable: it says what a volatile access doesn't promise.

### R1953 The atomic operations `f59d906b`

Shown by the tests of R1954.

### R1954 An atomic operation has an order `6a21fc69`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`, `one_access_each` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### R1955 `.Acquire` sees what came before a `.Release` `500b2b7b`

Shown by the tests of R1954.

### R1956 A load has no `.Release`, and a store no `.Acquire` `76bc4839`

Tested by `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### R1957 A `compare_swap` that finds another value only reads `ab9dfbf3`

Shown by the tests of R1956.

### R1958 `sys.fence(order)` orders the accesses around it `33f54426`

Tested by `one_access_each` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### R1959 `sys.compiler_fence(order)` orders only for the compiler `7d1bf974`

Shown by the tests of R1958.

### R1960 `Atomic<T>` of `std/sync` is always `.Sequential` `0c50d0ce`

Not testable: it says what the type doesn't have.

## Checks in tests

### R1961 `--sys-check` checks each access to an address `3913acbe`

Tested by `in_tests` in `bootstrap/crates/driver/tests/memory.rs`, `not_in_a_finished_program` in `bootstrap/crates/driver/tests/memory.rs`, `accesses` in `bootstrap/crates/driver/tests/memory.rs`.

### R1962 The check includes all system code of the program `a16490e3`

Tested by `in_tests` in `bootstrap/crates/driver/tests/memory.rs`, `mistakes` in `bootstrap/crates/driver/tests/memory.rs`. The CI also runs the compiled programs of the link crate with the checks.

### R1963 What the check finds `a226033d`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`.

### R1964 The check knows the memory of the program `8af16b72`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`.

### R1965 `sys.mark_free` and `sys.mark_used` divide memory for the check `d1867eed`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`.

### R1966 A mistake that the check finds ends the program `75412e3b`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `in_tests` in `bootstrap/crates/driver/tests/memory.rs`.

### R1967 The check doesn't find everything `3d0bb40f`

Not testable: it says what the check doesn't find.

## Libraries of the system

### R1968 System code can load a library while the program runs `c5dbf7d2`

Planned.
