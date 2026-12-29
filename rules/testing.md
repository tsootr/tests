# Tests for the rules about [tests](https://github.com/tsootr/lang/blob/main/docs/rules/24-tests.md)

The rules `R24xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Declaring a test

### R2401 `test "name" { … }` declares a test `d6dbc8e2`

Tested by `modules_and_test_files` in `bootstrap/crates/testrun/tests/run.rs`, `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.

```tsootr compile_fail E0002
test "" { expect(true); }
```

```tsootr compile_fail E0002
test "g" for x in [1] { } test "" for x in [1] { expect(x == 1); }
```

### R2402 A program doesn't contain its tests `653370bd`

Tested by `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.

### R2403 `test group "name" { … }` holds tests `39efcdf6`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E0002
test group "g" { struct Inside { n: Int } test "a" { expect(true); } }
```

```tsootr compile_fail E0002
test group "g" { val one: Int = 1; test "a" { expect(true); } }
```

```tsootr compile_fail E0002
test group "" { test "a" { expect(true); } }
```

### R2404 The functions of a group are visible only in it `3a58fd94`

```tsootr compile_fail E0124
test group "g" { fn one() -> Int => 1; test "a" { expect(one() == 1); } }
test "b" { expect(one() == 1); }
```

```tsootr compile_fail E0124
test group "g" { test group "h" { fn one() -> Int => 1; } test "a" { expect(one() == 1); } }
```

```tsootr compile_fail E1210
test group "g" { fn one() -> Int => 1; fn one() -> Int => 2; test "a" { expect(one() == 1); } }
```

### R2405 The full name of a test has the names of its groups `dff4ee7e`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`, `errors_in_declarations` in `bootstrap/crates/testrun/tests/run.rs`.

### R2406 Two tests of a module have different full names `2c2dfef2`

```tsootr compile_fail E1210
test "one" { expect(true); }
test "one" { expect(true); }
```

Shown by the tests of R2405.

### R2407 The body of a test can fail `3518ea4d`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct A {}
@derive(Error, Debug, Eq) @{ msg: "b" } struct B {}
fn f(n: Int) -> () fails A { if n > 0 { fail A {}; } }
test "errors" { try f(0); if false { fail B {}; } if false { try f(1); } }
```

## When a test fails

### R2408 A test passes when nothing went wrong `3be0a39d`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`.

Tested by `reports` in `bootstrap/crates/testrun/tests/run.rs`.

### R2409 A failed test doesn't change the others `1164d07f`

Shown by the tests of R2418.

## Assertions

### R2410 Assertions are visible only in tests `147bce2b`

Tested by `assertion_errors` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_values` in `bootstrap/crates/testrun/tests/run.rs`.

### R2411 A test goes on after a failed assertion `29052258`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`.

### R2412 `require`, `expect_ok` and `expect_some` stop the test `ce779288`

Shown by the tests of R2411.

### R2413 A failure shows the assertion and its values `44d63513`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_values` in `bootstrap/crates/testrun/tests/run.rs`.

### R2414 `expect` and `require` show the parts of a condition `b6869e89`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_values` in `bootstrap/crates/testrun/tests/run.rs`.

### R2415 The second argument of `expect_err` and `expect_match` is a pattern `171eb4d7`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E0124
test "names" { expect_match(some(1), some(n)); expect(n == 1); }
```

```tsootr compile_fail E0123
test "names" { val n = 1; expect_match(some(2), some(n)); }
```

```tsootr
@derive(Error, Debug)
enum Problem {
    @msg("taken")
    Taken(Int, Str),
    @msg("gone")
    Gone,
}
fn f(n: Int) -> Int fails Problem { if n == 0 { fail Problem.Taken(1, "x"); } n }
test "patterns" {
    expect_err(f(0), .Taken(..));
    expect_err(f(0), .Taken(1, _) | .Gone);
    expect_err(f(0), _);
    expect_match(some(3), some(2..=4),);
}
```

### R2416 The pattern of `expect_err` is for the error `f2cf430f`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_errors` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E0201
test "no failure" { expect_err(5, _); }
```

## Table tests

### R2417 A test with a table runs for each row `77151ade`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`, `reports` in `bootstrap/crates/testrun/tests/run.rs`.

### R2418 Each row is a test of its own `3524d480`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

### R2419 The name of a row shows its values `e1600e15`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`, `reports` in `bootstrap/crates/testrun/tests/run.rs`.

### R2420 `where` leaves out rows `79142996`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

### R2421 The body borrows its row `9f7d8727`

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Int => xs.len();
test "moves" for xs in [[1], [2]] { expect(take(xs) == 1); }
```

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Int => xs.len();
test "moves" for (xs: List<Int>) in any { expect(take(xs) >= 0); }
```

## Property tests

### R2422 A test for `any` runs with values that are made up `499a4946`

```tsootr
test "one" for (x: Int) in any { expect(x == x); }
test "two" for (a: Int, b: Str) in any { expect(a == a && b == b); }
```

```tsootr compile_fail E0201
test "no type" for x in any { expect(true); }
```

### R2423 The type of such a variable has `Arbitrary` `643f3fd9`

```tsootr compile_fail E0604
struct P {}
test "no generator" for (p: P) in any { expect(true); }
```

### R2424 A test can take its values from a `Gen` `9e52e36a`

Tested by `properties` in `bootstrap/crates/testrun/tests/run.rs`, `smallest_inputs` in `bootstrap/crates/testrun/tests/run.rs`.

### R2425 A property test runs 100 times `d9f7644c`

Tested by `reports` in `bootstrap/crates/testrun/tests/run.rs`, `seeds` in `bootstrap/crates/testrun/tests/run.rs`.

### R2426 The inputs begin with the simplest values `130d24f9`

Shown by the tests of R2425.

### R2427 `where` leaves out inputs `e8148be8`

Tested by `properties` in `bootstrap/crates/testrun/tests/run.rs`, `properties_that_end` in `bootstrap/crates/testrun/tests/run.rs`.

### R2428 An input that breaks a `requires` is left out `9b7de8f5`

Shown by the tests of R2427.

### R2429 A property test that leaves out too much fails `96a7a8db`

Shown by the tests of R2427.

### R2430 A property test reports the smallest input `039b5d5a`

Tested by `smallest_inputs` in `bootstrap/crates/testrun/tests/run.rs`, `properties_that_end` in `bootstrap/crates/testrun/tests/run.rs`.

### R2431 A property test has the same inputs in every run `43a83a85`

Tested by `seeds` in `bootstrap/crates/testrun/tests/run.rs`, `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.

### R2432 `@timeout` counts for all inputs together `e327e2fd`

Tested by `properties_that_end` in `bootstrap/crates/testrun/tests/run.rs`.

### R2433 A property test has no snapshots `3a88dd32`

Shown by the tests of R2432.

## Attributes of tests

### R2434 The value of an attribute of a test is a literal `1eaafcad`

Tested by `wrong_attributes` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E1301
@cases(0)
test "never runs" for (x: Int) in any { expect(x == x); }
```

```tsootr compile_fail E1301
@flaky(retries: 0)
test "no second time" { expect(true); }
```

### R2435 `@cases` is only for property tests `3a1801be`

```tsootr compile_fail E1301
@cases(5)
test "not a property" { expect(true); }
```

```tsootr compile_fail E1301
@cases(5)
test "a table" for x in [1] { expect(true); }
```

### R2436 An attribute of a test is only for tests `eaed4815`

```tsootr compile_fail E1301
@only
fn f() -> () {}
```

Shown by the tests of R2434.

```tsootr compile_fail E1301
@slow
test group "g" { test "a" { expect(true); } }
```

### R2437 What the attributes of tests do `5340a996`

Shown by the tests of R2439.

### R2438 `@only` isn't left in by mistake `9caa2187`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### R2439 `@timeout` counts real time `93c25b12`

Tested by `attributes` in `bootstrap/crates/testrun/tests/run.rs`.

### R2440 A test that passes in a later try is `flaky` `ec5bffb0`

Tested by `flaky` in `bootstrap/crates/testrun/tests/run.rs`.

## Snapshots

### R2441 `expect_snapshot(x)` compares a text with a file `148959a1`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### R2442 Where a snapshot is stored `5811301a`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### R2443 A missing snapshot is written `bf47717f`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### R2444 A different text fails the test `af4ae6c9`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### R2445 Two tests don't share a snapshot `623c8adf`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

## Running tests

### R2446 `tsootr test` checks the package and runs its tests `5e28f796`

Tested by `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`, `modules_and_test_files` in `bootstrap/crates/testrun/tests/run.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### R2447 `tsootr test <text>` chooses tests by name `58317f48`

Tested by `filters` in `bootstrap/crates/testrun/tests/run.rs`.

### R2448 The clock of a test is virtual `59367e0f`

```tsootr
import std/prelude.{SystemClock};
test "a long wait" {
    using Clock = SystemClock {
        val start = Time.now();
        sleep(1000s);
        expect(Time.now() >= start + 1000s);
    }
}
```

### R2449 An `@integration` test with `Clock` has the real clock `7677b3ad`

Tested by `flaky` in `bootstrap/crates/testrun/tests/run.rs`.

### R2450 The exit status of `tsootr test` `c4cd23dd`

Tested by `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.
