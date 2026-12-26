# Tests for the rules of [testing.md](https://github.com/tsootr/reference/blob/main/testing.md)

## Test declarations

### 1. test "name" { … } declares a test. `e666e42e`

Tested by `modules_and_test_files` in `bootstrap/crates/testrun/tests/run.rs`, `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.

### 2. test group "name" { … } holds tests, functions and other groups. `233efe1e`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E0124
test group "g" { fn one() -> Int => 1; test "a" { expect(one() == 1); } }
test "b" { expect(one() == 1); }
```

```tsootr compile_fail E0124
test group "g" { test group "h" { fn one() -> Int => 1; } test "a" { expect(one() == 1); } }
```

### 3. The *full name* of a test is its name after the names of the groups around it, joined … `03d058f0`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`, `errors_in_declarations` in `bootstrap/crates/testrun/tests/run.rs`.

### 4. The body of a test is that of a function -> () fails Error: try and fail accept every … `acbc9f1d`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct A {}
@derive(Error, Debug, Eq) @{ msg: "b" } struct B {}
fn f(n: Int) -> () fails A { if n > 0 { fail A {}; } }
test "errors" { try f(0); if false { fail B {}; } if false { try f(1); } }
```

### 5. A test holds no capability. `3ff0afcf`

Tested by `errors_in_declarations` in `bootstrap/crates/testrun/tests/run.rs`, `attributes` in `bootstrap/crates/testrun/tests/run.rs`.

## When a test fails

### 1. an assertion doesn't hold; `d166aae2`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`.

### 2. the body returns an error; the report shows it with its causes; `19fa501a`

Tested by `reports` in `bootstrap/crates/testrun/tests/run.rs`.

### 3. the body panics; the report shows the message and the functions that were active. `b4c360a7`

Tested by `reports` in `bootstrap/crates/testrun/tests/run.rs`.

## Assertions

### 1. Assertions are visible in the body of a test and in the functions of a test group, and … `8be0e2ff`

Tested by `assertion_errors` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_values` in `bootstrap/crates/testrun/tests/run.rs`.

### 2. When an assertion doesn't hold, the test fails and goes on, so that one run reports every … `9e938ee3`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`.

### 3. A failure is reported with the source of the assertion, its line, and the values that … `f14168be`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_values` in `bootstrap/crates/testrun/tests/run.rs`.

### 4. expect(cond) and require(cond) show the values inside the condition: the operands of … `52b7570a`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_values` in `bootstrap/crates/testrun/tests/run.rs`.

### 5. A call that can fail, written directly as an argument of expect_ok, expect_err, … `abe2fc2d`

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct A {}
@derive(Error, Debug, Eq) @{ msg: "b" } struct B {}
fn f(n: Int) -> Int fails A { if n == 0 { fail A {}; } n }
test "no try" {
    expect_ok(f(1));
    expect_err(f(0), _);
    expect_eq(f(2), ok(2));
    expect_ne(f(0), ok(2));
    expect_match(f(3), ok(3));
}
```

```tsootr compile_fail E0701
@derive(Error, Debug, Eq) @{ msg: "a" } struct A {}
@derive(Error, Debug, Eq) @{ msg: "b" } struct B {}
fn f(n: Int) -> Int fails A => n;
fn twice(n: Int) -> Int => n * 2;
test "inside another call" for x in [1] { val y: Int = f(1); expect_eq(twice(y), 2); }
```

### 6. The second argument of expect_err and expect_match is a pattern, not an expression. `e391f426`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E0124
test "names" { expect_match(some(1), some(n)); expect(n == 1); }
```

### 7. The pattern of expect_err is for the error: .Empty, .BadDigit(at: 1, ..), _. `a584dc57`

Tested by `assertions` in `bootstrap/crates/testrun/tests/run.rs`, `assertion_errors` in `bootstrap/crates/testrun/tests/run.rs`.

## Table tests

### 1. test "name" for pattern in table { … } runs the body once for each item of table, with … `165db1c8`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`, `reports` in `bootstrap/crates/testrun/tests/run.rs`.

### 2. Each row is a test of its own: it passes or fails without effect on the other rows. `0db27042`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

### 3. The full name of a row is the name of the test, and in brackets the values of the … `b2f53b1a`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`, `reports` in `bootstrap/crates/testrun/tests/run.rs`.

### 4. where condition after the table leaves out the rows for which the condition is false. `57d5934b`

Tested by `declarations` in `bootstrap/crates/testrun/tests/run.rs`.

### 5. The body borrows its row, as the body of a for loop does. `2d9cbbbb`

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Int => xs.len();
test "moves" for xs in [[1], [2]] { expect(take(xs) == 1); }
```

## Property tests

### 1. test "name" for pattern in any { … } generates the variables of the pattern. `4050dc6d`

```tsootr
test "one" for (x: Int) in any { expect(x == x); }
test "two" for (a: Int, b: Str) in any { expect(a == a && b == b); }
```

```tsootr compile_fail E0201
test "no type" for x in any { expect(true); }
```

```tsootr compile_fail E0604
struct P {}
test "no generator" for (p: P) in any { expect(true); }
```

### 2. test "name" for pattern in g { … }, where g is a Gen<T>, takes the inputs from g. `d7a6f658`

Tested by `properties` in `bootstrap/crates/testrun/tests/run.rs`, `smallest_inputs` in `bootstrap/crates/testrun/tests/run.rs`.

### 3. The body runs for 100 inputs. `25f6cf7d`

Tested by `reports` in `bootstrap/crates/testrun/tests/run.rs`, `seeds` in `bootstrap/crates/testrun/tests/run.rs`.

### 4. where condition leaves out the inputs for which the condition is false. `0d7a7293`

Tested by `properties` in `bootstrap/crates/testrun/tests/run.rs`, `properties_that_end` in `bootstrap/crates/testrun/tests/run.rs`.

### 5. A property test is one test, and stops at the first input that fails. `064a0451`

Tested by `smallest_inputs` in `bootstrap/crates/testrun/tests/run.rs`, `properties_that_end` in `bootstrap/crates/testrun/tests/run.rs`.

### 6. The inputs depend only on the full name of the test and on the *seed*, which is 0 unless … `8547d8bc`

Tested by `seeds` in `bootstrap/crates/testrun/tests/run.rs`, `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.

### 7. The body borrows its input, as in a table test. `e62f061f`

Tested by `properties_that_end` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Int => xs.len();
test "moves" for (xs: List<Int>) in any { expect(take(xs) >= 0); }
```

## Attributes of tests

### 1. The value of an attribute is a literal of the type shown (E1301). `fa8364b0`

Tested by `wrong_attributes` in `bootstrap/crates/testrun/tests/run.rs`.

```tsootr compile_fail E1301
@cases(5)
test "not a property" { expect(true); }
```

```tsootr compile_fail E1301
@cases(5)
test "a table" for x in [1] { expect(true); }
```

### 2. When the environment variable CI is set, a run in which a test has @only fails, so that … `37e3bfe8`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### 3. @timeout counts real time, not the time of the virtual clock. `0285572d`

Tested by `attributes` in `bootstrap/crates/testrun/tests/run.rs`.

### 4. A test that failed and then passed because of @flaky is reported as *flaky*, with its … `f784b466`

Tested by `flaky` in `bootstrap/crates/testrun/tests/run.rs`.

### 5. An @integration test that holds the capability Clock uses the real clock. `e95c81f3`

Tested by `flaky` in `bootstrap/crates/testrun/tests/run.rs`.

## Snapshots

### 1. expect_snapshot(value) compares the text of value with the one stored in a file. `1de69a07`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### 2. The file is __snapshots__/<name>.snap, in the directory of the source file. `f161bd25`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### 3. When the file doesn't exist, it is written, and the assertion holds. `dd388286`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### 4. When the text differs, the assertion doesn't hold. `b5572ac1`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

### 5. Two tests whose snapshots would have the same file fail. `851d9f83`

Tested by `snapshots` in `bootstrap/crates/testrun/tests/run.rs`.

## Running tests

### 1. tsootr test checks the package of the current directory. `86d03d59`

Tested by `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`, `modules_and_test_files` in `bootstrap/crates/testrun/tests/run.rs`, `limits` in `bootstrap/crates/driver/tests/interop.rs`.

### 2. tsootr test filter runs the tests whose full name contains filter. `6c69b70d`

Tested by `filters` in `bootstrap/crates/testrun/tests/run.rs`.

### 3. The clock of a test is virtual: sleep takes no real time (with one exception). `7212bcc7`

```tsootr
struct TestClock {}
impl Clock for TestClock {}
test "a long wait" {
    using Clock = TestClock {} {
        val start = Time.now();
        sleep(1000s);
        expect(Time.now() >= start + 1000s);
    }
}
```

### 4. The exit code is 0 when every test passed, also when there was none to run. `3fc88125`

Tested by `test_runs_the_package` in `bootstrap/crates/driver/tests/cli.rs`.
