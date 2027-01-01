# Tests for the rules of [contracts.md](https://github.com/tsootr/reference/blob/main/contracts.md)

## Declarations

### 1. contract name(params) = expr else "message"; declares a contract whose body is one Bool … `1aec00c1`

```tsootr
contract positive(n: Int) = n > 0 else "not {n}";
contract even(n: Int) = n % 2 == 0;
fn f(n: Int) -> () requires positive(n), even(n) {}

test "contracts" {
    f(2);
    expect_panics(fn() => f(0), "not 0");
    expect_panics(fn() => f(3), "even(n)");
}
```

```tsootr compile_fail E0201
contract wrong(n: Int) = n + 1;
```

### 2. contract name(params) { clause; clause; … } declares a contract whose body is a list of … `0192bbfe`

```tsootr
contract small(n: Int) {
    n > 0 else "too low";
    n < 10;
}
fn f(n: Int) -> () requires small(n) {}

test "contracts" {
    expect(small(5));
    expect(!small(0));
    expect(!small(10));
    expect_panics(fn() => f(0), "too low");
    expect_panics(fn() => f(10), "n < 10");
}
```

```tsootr compile_fail E0002
contract wrong(n: Int) {
    val m = n + 1;
    m > 0;
}
```

### 3. A contract's result type is Bool and is never written. `e29a26fb`

```tsootr
contract positive(n: Int) = n > 0;
val b: Bool = positive(1);
println(b);
// Output:
// true
```

```tsootr compile_fail E0002
contract positive(n: Int) -> Bool = n > 0;
```

### 4. A contract may have type parameters and bounds, and may be pub, like a function. `6e627d79`

```tsootr
export contract sorted<T: Ord + Copy>(xs: List<T>) = xs.windows(2).all(fn(w) => w[0] <= w[1]);

test "contracts" {
    expect(sorted([1, 2]));
    expect(!sorted(["b", "a"]));
}
```

```tsootr compile_fail E0604
struct A {}
contract top<T: Ord>(a: T) = a <= a;
println(top(A {}));
```

### 5. A contract declared in an impl block or a trait takes self and may be called as x.name(…) … `6b1b9c0c`

```tsootr
struct Tank { level: Int }
impl Tank { contract within(self, max: Int) = self.level <= max; }
trait Sized { fn len(self) -> Int; contract short(self) = self.len() < 3; }
impl Sized for Tank { fn len(self) -> Int => self.level; }
fn f(t: Tank) -> () requires t.within(4), t.short() {}

test "contracts" {
    val t = Tank { level: 2 };
    expect(t.within(2) && !t.within(1) && t.short());
    f(t);
    expect_panics(fn() => f(Tank { level: 5 }), "t.within(4)");
    expect_panics(fn() => f(Tank { level: 3 }), "t.short()");
}
```

### 6. The message of else is an interpolated string that may use the parameters. `ee55164a`

```tsootr
contract below(n: Int, max: Int) = n < max else "{n} reaches {max}";
fn f(n: Int) -> () requires below(n, 3) {}

test "contracts" {
    expect_panics(fn() => f(4), "message:  4 reaches 3");
}
```

## Restrictions on contract bodies

### 1. A contract has no with clause, and calls only other contracts and functions without a … `1102e058`

```tsootr compile_fail E1701
contract late(t: Time) = Time.now() > t;
```

```tsootr compile_fail E0002
contract late(t: Time) with Clock = Time.now() > t;
```

```tsootr
fn double(n: Int) -> Int => n * 2;
contract even(n: Int) = n % 2 == 0;
contract fine(n: Int) = even(double(n));
println(fine(3));
// Output:
// true
```

### 2. Its parameters use the default convention: mut and own are errors (E1702). `431e6971`

```tsootr compile_fail E1702
contract a(mut n: Int) = n > 0;
```

```tsootr compile_fail E1702
contract a(own n: Str) = n == "";
```

### 3. A contract has no fails clause and uses neither try nor fail, and calls no function that … `5a8524c8`

```tsootr compile_fail E1701
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
fn f(n: Int) -> Int fails No { fail No {} }
contract a(n: Int) = (f(n) catch 1) == 1;
```

```tsootr compile_fail E1701
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
fn f(n: Int) -> Int fails No { fail No {} }
contract a(n: Int) = try f(n) == 1;
```

```tsootr
contract first(xs: List<Int>) = xs[0] == 1;
fn f(xs: List<Int>) -> () requires first(xs) {}

test "contracts" {
    expect_panics(fn() => f([]), "contract violated: requires `first(xs)`");
}
```

### 4. A contract doesn't call itself, directly or through other contracts (E1703). `5bcc755a`

```tsootr compile_fail E1703
contract a(n: Int) = n == 0 || a(n - 1);
```

```tsootr compile_fail E1703
contract a(n: Int) = b(n);
contract b(n: Int) = a(n);
```

```tsootr compile_fail E1703
struct S {}
impl S { contract a(self) = self.a(); }
```

### 5. A contract changes nothing: it doesn't assign to a parameter and doesn't pass one to a … `ef4a5589`

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
contract a(xs: List<Int>) = add(&xs);
```

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Bool => true;
contract a(xs: List<Int>) = take(xs);
```

## Clause lists

### 1. requires, ensures and invariant each take a clause list: clauses separated by commas or … `8ce58a3d`

```tsootr
contract positive(n: Int) = n > 0;
struct Pair { a: Int, b: Int, invariant a <= b, invariant positive(a) else "a is {a}", }
fn f(a: Int, b: Int) -> Int
    requires a > 0, positive(b) else "b is {b}"
    ensures result > 2, result < 9
    => a + b;

test "contracts" {
    expect(f(2, 3) == 5);
    expect_panics(fn() { _ = f(0, 1); }, "requires `a > 0`");
    expect_panics(fn() { _ = f(1, 0); }, "b is 0");
    expect_panics(fn() { _ = f(1, 1); }, "ensures `result > 2`");
    expect_panics(fn() { _ = f(8, 1); }, "ensures `result < 9`");
    expect_panics(fn() { _ = Pair { a: 2, b: 1 }; }, "invariant `a <= b`");
    expect_panics(fn() { _ = Pair { a: 0, b: 1 }; }, "a is 0");
}
```

### 2. A function may have several requires and several ensures clauses; they combine as one … `815a3f00`

```tsootr
fn f(n: Int) -> Int
    requires n > 0
    requires n < 5
    ensures result > 1
    ensures result != 3
    => n;

test "contracts" {
    expect(f(2) == 2);
    expect_panics(fn() { _ = f(0); }, "n > 0");
    expect_panics(fn() { _ = f(5); }, "n < 5");
    expect_panics(fn() { _ = f(1); }, "result > 1");
    expect_panics(fn() { _ = f(3); }, "result != 3");
}
```

### 3. In ensures, result denotes the success value of the function, and old(expr) denotes the … `1c1fb6a8`

```tsootr compile_fail E0124
fn f(n: Int) -> Int ensures comptime old(1) == 1 { n }
```

```tsootr compile_fail E0124
fn f(n: Int) -> Int ensures [1].iter().all(fn[n](x) => old(n) == n && x > 0) { n }
```

```tsootr
struct Bag { items: List<Int> }
impl Bag {
    fn add(mut self, x: Int) -> Int
        ensures result == old(self.items.len()) + 1, self.items != old(self.items.copy())
    {
        if x > 0 { self.items.push(x); }
        self.items.len()
    }
}

test "contracts" {
    mut b = Bag { items: [] };
    expect(b.add(1) == 1);
    expect_panics(fn() { mut c = Bag { items: [] }; _ = c.add(0); }, "ensures");
}
```

```tsootr compile_fail E0124
fn f(n: Int) -> Int ensures old(result) == 1 => n;
```

```tsootr compile_fail E0124
fn f(xs: List<Int>) -> Int ensures xs.all(fn(x) => old(x) == 1) => 1;
```

```tsootr compile_fail E0303
struct Bag { items: List<Int> }
impl Bag { fn f(mut self) -> () ensures old(self.items) == self.items {} }
```

### 4. In a function with a fails clause, ensures is checked only when the function succeeds. `899a119a`

```tsootr
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
fn f(n: Int) -> Int fails No ensures result > 1 {
    if n == 0 { fail No {} }
    n
}

test "contracts" {
    expect_err(f(0), No {});
    expect((f(2) catch 0) == 2);
    expect_panics(fn() { _ = f(1) catch 0; }, "result > 1");
}
```

### 5. A clause follows the restrictions on contract bodies: it calls no function that requires … `35f1538f`

```tsootr compile_fail E0207
fn f(n: Int) -> Int requires n > 0 && return 5 { n }
```

```tsootr compile_fail E1701
fn f(t: Time) -> () with Clock requires Time.now() > t {}
```

```tsootr compile_fail E1701
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
fn g() -> Bool fails No { fail No {} }
fn f() -> () fails No requires try g() {}
```

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
fn f(mut xs: List<Int>) -> () ensures add(&xs) {}
```

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
fn f() -> List<Int> ensures add(&result) => [];
```

### 6. The function has taken the values of its own parameters. `c21a3045`

```tsootr compile_fail E0301
fn f(own xs: List<Int>) -> List<Int> ensures result == xs => xs;
```

```tsootr
fn f(own xs: List<Int>, own s: Str, own n: Int) -> List<Int>
    ensures result == old(xs.copy()), s != "", n > 0
    => xs;

test "contracts" {
    expect(f([1], "a", 1) == [1]);
    expect_panics(fn() { _ = f([1], "", 1); }, "s != ");
    expect_panics(fn() { _ = f([1], "a", 0); }, "n > 0");
}
```

### 7. The order is: the requires clauses in the order of the source, the old(…) expressions, … `75ce2ff2`

```tsootr
struct Step { log: List<Str>, invariant log.len() != 4 else "after {log}", }
impl Step {
    fn go(mut self, n: Int) -> ()
        requires n != 1 else "first", n < 3 else "second"
        ensures self.log.len() == old(self.log.len()) + 2 else "third", n != 0 else "fourth"
    {
        defer self.log.push("defer");
        self.log.push("body");
        if n == -1 { self.log.push("more"); }
    }
}
fn start(log: List<Str>) -> Step => Step { log: log.copy() };

test "contracts" {
    mut s = start([]);
    s.go(2);
    expect(s.log == ["body", "defer"]);
    expect_panics(fn() { mut z = start([]); z.go(1); }, "first");
    expect_panics(fn() { mut z = start([]); z.go(3); }, "second");
    expect_panics(fn() { mut z = start(["x"]); z.go(-1); }, "after [x, body, more, defer]");
    expect_panics(fn() { mut z = start([]); z.go(-1); }, "third");
    expect_panics(fn() { mut z = start([]); z.go(0); }, "fourth");
}
```

## Type invariants

### 1. invariant clauses, in a struct declaration states clauses about its values. `7b4299b4`

```tsootr
struct Range2 { lo: Int, hi: Int, invariant lo <= hi, invariant self.lo > 0, }

test "contracts" {
    val r = Range2 { lo: 1, hi: 2 };
    expect(r.lo < r.hi);
    expect_panics(fn() { _ = Range2 { lo: 3, hi: 2 }; }, "lo <= hi");
    expect_panics(fn() { _ = Range2 { lo: 0, hi: 2 }; }, "self.lo > 0");
}
```

### 2. An invariant is checked after a value is built (by a literal or a constructor function) … `daff59d0`

```tsootr
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
struct Tank { level: Int, invariant level < 5, }
impl Tank {
    fn new(level: Int) -> Tank => Tank { level };
    fn set(mut self, n: Int) -> () { self.level = n; }
    fn drained(mut self, n: Int) -> () { self.set(n); self.level = 0; }
    fn failing(mut self, n: Int) -> () fails No { self.level = n; fail No {} }
}

test "contracts" {
    mut t = Tank.new(1);
    t.set(4);
    expect_panics(fn() { _ = Tank { level: 5 }; }, "level < 5");
    expect_panics(fn() { _ = Tank.new(5); }, "level < 5");
    expect_panics(fn() { mut z = Tank.new(1); z.set(5); }, "level < 5");
    expect_panics(fn() { mut z = Tank.new(1); z.drained(5); }, "level < 5");
    expect_panics(fn() { mut z = Tank.new(1); z.failing(5) catch {}; }, "level < 5");
}
```

### 3. An invariant isn't checked after drop, after a panic, or after a field was changed … `966c1d43`

```tsootr
struct Tank { level: Int, invariant level < 5, }
impl Tank { fn burst(mut self) -> () { self.level = 9; panic("burst"); } fn look(self) -> Int => self.level; }
impl Drop for Tank with Stdio { fn drop(mut self) -> () { self.level = 7; println("dropped"); } }

fn main() -> () {
    mut t = Tank { level: 1 };
    t.level = 8;
    println(t.look());
    match isolate(fn() { mut u = Tank { level: 1 }; u.burst(); }) {
        ok(_) => {},
        err(p) => println(p.message),
    }
}
// Output:
// 8
// dropped
// burst
// dropped
```

### 4. An invariant follows the restrictions on contract bodies. `f278c7c1`

```tsootr compile_fail E1701
struct A { t: Time, invariant Time.now() > t, }
```

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
struct A { xs: List<Int>, invariant add(&xs), }
```

## Contracts on trait methods

### 1. requires and ensures on a trait method apply to every implementation. `dc08b3e8`

```tsootr
trait Store {
    fn size(self) -> Int;
    fn put(mut self, n: Int) -> () requires n > 0 ensures self.size() > 0;
}
struct A { n: Int }
impl Store for A { fn size(self) -> Int => self.n; fn put(mut self, n: Int) -> () { if n < 9 { self.n = n; } } }
struct B { xs: List<Int> }
impl Store for B { fn size(self) -> Int => self.xs.len(); fn put(mut self, n: Int) -> () { if n < 9 { self.xs.push(n); } } }

test "contracts" {
    mut a = A { n: 0 };
    a.put(1);
    expect_panics(fn() { mut z = A { n: 0 }; z.put(0); }, "requires `n > 0`");
    expect_panics(fn() { mut b = B { xs: [] }; b.put(0); }, "requires `n > 0`");
    expect_panics(fn() { mut z = A { n: 0 }; z.put(9); }, "ensures `self.size() > 0`");
    expect_panics(fn() { mut b = B { xs: [] }; b.put(9); }, "ensures `self.size() > 0`");
}
```

### 2. An implementation may add ensures clauses but not requires clauses (E1704). `37c0c7cf`

```tsootr compile_fail E1704
trait Half { fn half(self, n: Int) -> Int; }
struct A {}
impl Half for A { fn half(self, n: Int) -> Int requires n > 0 => n / 2; }
```

```tsootr
trait Half { fn half(self, n: Int) -> Int; }
struct A {}
impl Half for A { fn half(self, n: Int) -> Int ensures result * 2 == n => n / 2; }

test "contracts" {
    expect(A {}.half(4) == 2);
    expect_panics(fn() { _ = A {}.half(3); }, "result * 2 == n");
}
```

### 3. The clauses of the trait apply however the implementation is called: on a value of its … `01f9427b`

```tsootr
capability trait Users { fn find(self, id: Int) -> Int requires id > 0 ensures result < 9; }
struct Fake {}
impl Users for Fake { fn find(self, id: Int) -> Int => id; }
trait Sizer { fn size(self, n: Int) -> Int requires n > 0 else "trait" ensures result < 9 else "trait after"; }
struct A {}
impl Sizer for A { fn size(self, n: Int) -> Int ensures result != 9 else "own" => n; }
fn through<S: Sizer>(s: S, n: Int) -> Int => s.size(n);
fn as_trait(s: Sizer, n: Int) -> Int => s.size(n);
fn find(n: Int) -> Int with Users => Users.find(n);

test "contracts" {
    expect(A {}.size(1) == 1);
    expect_panics(fn() { _ = A {}.size(0); }, "trait");
    expect_panics(fn() { _ = through(A {}, 0); }, "trait");
    expect_panics(fn() { _ = as_trait(A {}, 0); }, "trait");
    expect_panics(fn() { _ = as_trait(A {}, 10); }, "trait after");
    expect_panics(fn() { _ = A {}.size(9); }, "own");
    using Users = Fake {} {
        expect(find(1) == 1);
        expect_panics(fn() { _ = find(0); }, "id > 0");
        expect_panics(fn() { _ = find(9); }, "result < 9");
    }
}
```

## Contracts as functions

### 1. Outside clause positions, a contract is called like a function and returns a Bool. `c033c868`

```tsootr
contract positive(n: Int) = n > 0;
val b: Bool = positive(2) && !positive(-2);
println(b);
println([1, -1].filter(fn(n) => positive(n)));
// Output:
// true
// [1]
```

### 2. Such a call always runs, whatever the checking mode. `fe834f56`

Tested by `modes` in `bootstrap/crates/comptime/tests/contracts.rs`.

## Checking

### 1. A violation is a panic (errors) with a report that names the failing clause, its message, … `7525d526`

```tsootr
contract positive(n: Int) = n > 0;
fn f(n: Int, m: Int) -> () requires positive(n) else "n too low" {}

test "contracts" {
    expect_panics(fn() => f(-5, 1), "contract violated: requires `positive(n)` of `f`");
    expect_panics(fn() => f(-5, 1), "message:  n too low");
    expect_panics(fn() => f(-5, 1), "values:   n = -5");
    expect_panics(fn() => f(-5, 1), "<- blamed");
}
```

### 2. A violation can't be caught with catch and is never part of a fails clause. `2c71dce0`

```tsootr
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
fn f(n: Int) -> Int fails No requires n > 0 { if n == 1 { fail No {} } n }

test "contracts" {
    expect((f(1) catch 7) == 7);
    expect_panics(fn() { _ = f(0) catch 7; }, "contract violated");
    expect_panics(fn() { _ = f(0) catch { _ => 7 }; }, "contract violated");
}
```

### 3. The checking mode is set with tsootr build --contracts=all|pub|none, and with the same … `8c45d9b5`

Tested by `run_checks_the_contracts_that_the_mode_says` in `bootstrap/crates/driver/tests/cli.rs`, `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

### 4. Removing the checks doesn't change the behaviour of a program in which no contract is … `10ab11a1`

Tested by `modes` in `bootstrap/crates/comptime/tests/contracts.rs`.

### 5. A method of a trait counts as pub when the trait is. `4e5ff1a5`

Tested by `modes` in `bootstrap/crates/comptime/tests/contracts.rs`.

### 6. Code that runs during compilation checks every clause. `b7c9acc9`

```tsootr compile_fail E1302
fn half(n: Int) -> Int requires n > 1 => n / 2;
val A = half(0);
fn main() -> () { println(A); }
```

```tsootr compile_fail E1302
struct Even { n: Int, invariant n % 2 == 0, }
val A = Even { n: 3 };
fn main() -> () { println(A.n); }
```

## The report

### 1. The first line gives the clause as written in the function, the trait or the type. `b7d20e38`

```tsootr
fn f(n: Int) -> () requires n + 1 > 0 {}
trait A { fn g(self, n: Int) -> () requires n > 1; }
struct S { n: Int, invariant n > 2, }
impl A for S { fn g(self, n: Int) -> () {} }

test "contracts" {
    expect_panics(fn() => f(-1), "requires `n + 1 > 0` of `f`");
    expect_panics(fn() => S { n: 3 }.g(1), "requires `n > 1` of `A.g`");
    expect_panics(fn() { _ = S { n: 2 }; }, "invariant `n > 2` of `S`");
}
```

### 2. clause is there when that clause is a call of a contract. `27c069b9`

```tsootr
contract low(n: Int) = n < 5;
contract fine(n: Int) { n > 0; low(n); }
fn f(n: Int) -> () requires fine(n) {}
fn g(n: Int) -> () requires n > 0 {}

test "contracts" {
    expect_panics(fn() => f(0), "clause:   n > 0 (contract `fine`");
    expect_panics(fn() => f(5), "clause:   n < 5 (contract `low`");
    match isolate(fn() => g(0)) {
        ok(_) => expect(false),
        err(p) => expect(!p.message.contains("clause:")),
    }
}
```

### 3. message gives the text of else. `8768c3c9`

```tsootr
contract low(n: Int) = n < 5 else "inner";
contract fine(n: Int) = low(n) else "middle";
fn f(n: Int) -> () requires fine(n) else "outer" {}

test "contracts" {
    match isolate(fn() => f(5)) {
        ok(_) => expect(false),
        err(p) => {
            val at = fn(s: Str) => p.message.find(s) ?? -1;
            expect(at("inner") > 0 && at("inner") < at("middle") && at("middle") < at("outer"));
        },
    }
}
```

### 4. values gives the parameters that the clause on the first line uses, and result, as Debug … `b3af6317`

```tsootr
struct Hidden(Int);
fn f(a: Int, b: Str, h: Hidden) -> Int requires a > 0 || b == "x" || h.0 == 1 ensures result > 5 => a;
fn g(a: Int, b: Int) -> () requires a > 0 {}

test "contracts" {
    expect_panics(fn() { _ = f(0, "y", Hidden(0)); }, "a = 0, b = \"y\"");
    expect_panics(fn() { _ = f(1, "y", Hidden(0)); }, "values:   result = 1");
    match isolate(fn() => f(0, "y", Hidden(0))) {
        ok(_) => expect(false),
        err(p) => expect(!p.message.contains("h = ")),
    }
    match isolate(fn() => g(0, 3)) {
        ok(_) => expect(false),
        err(p) => expect(!p.message.contains("b = 3")),
    }
}
```

### 5. When the evaluation of a clause panics, panic gives the message of that panic, in place … `b67c2453`

```tsootr
fn f(xs: List<Int>) -> () requires xs[2] == 1 else "message" {}

test "contracts" {
    expect_panics(fn() => f([1]), "panic:    index");
    match isolate(fn() => f([1])) {
        ok(_) => expect(false),
        err(p) => expect(!p.message.contains("values:") && !p.message.contains("message:")),
    }
}
```

### 6. For requires, caller is the place of the call. `d08a712b`

```tsootr
fn f(n: Int) -> Int requires n > 0 ensures result < 5 => n;
struct S { n: Int, invariant n > 2, }

test "contracts" {
    expect_panics(fn() { _ = f(0); }, "caller:");
    expect_panics(fn() { _ = [1, 0].map(f); }, "caller:");
    expect_panics(fn() { _ = f(5); }, "function:");
    expect_panics(fn() { _ = S { n: 0 }; }, "type:");
}
```
