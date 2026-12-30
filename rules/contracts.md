# Tests for the rules about [contracts](https://github.com/tsootr/lang/blob/main/docs/rules/17-contracts.md)

The rules `R17xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Declaring a contract

### R1701 A contract is a condition with a name `c7f75ef3`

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

### R1702 A contract can have several clauses `448c8e75`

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

```tsootr compile_fail E0002
contract wrong(n: Int) { }
```

### R1703 The result type of a contract isn't written `ce921a10`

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

### R1704 A contract can be generic and `pub` `7f189ccf`

```tsootr
pub contract sorted<T: Ord + Copy>(xs: List<T>) = xs.windows(2).all(fn(w) => w[0] <= w[1]);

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

### R1705 A contract can belong to a type or a trait `b176b03b`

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

### R1706 `else` gives a message `e6c205e0`

```tsootr
contract below(n: Int, max: Int) = n < max else "{n} reaches {max}";
fn f(n: Int) -> () requires below(n, 3) {}

test "contracts" {
    expect_panics(fn() => f(4), "message:  4 reaches 3");
}
```

The message is any expression of type `Str`:

```tsootr
fn reason(n: Int) -> Str => "{n} is too big";
fn g(n: Int) -> () requires n < 3 else reason(n) {}

test "message" {
    expect_panics(fn() => g(4), "message:  4 is too big");
}
```

Shown by the tests of R1717.

### R1707 A contract is also a function `ee710d68`

```tsootr
contract positive(n: Int) = n > 0;
val b: Bool = positive(2) && !positive(-2);
println(b);
println([1, -1].filter(fn(n) => positive(n)));
// Output:
// true
// [1]
```

Its parameters can have default values:

```tsootr
contract above(n: Int, least: Int = 0) = n > least;
struct Tank { level: Int }
impl Tank { contract has(self, least: Int = 1) = self.level >= least; }
println("{above(1)} {above(1, least: 2)} {Tank { level: 1 }.has()}");
// Output: true false true
```

```tsootr compile_fail E0201
contract above(n: Int, least: Int = "a") = n > least;
```

### R1708 Such a call always runs `d3386fac`

Tested by `modes` in `bootstrap/crates/comptime/tests/contracts.rs`.

## What a condition can do

### R1709 A condition uses no capability `09c1f53c`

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

```tsootr compile_fail E1701
fn f(t: Time) -> () with Clock requires Time.now() > t {}
```

```tsootr compile_fail E1701
struct A { t: Time, invariant Time.now() > t, }
```

### R1710 A condition can't fail `2fa7c93a`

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

```tsootr compile_fail E1701
@derive(Error, Debug)
@{ msg: "no" }
struct No {}
fn g() -> Bool fails No { fail No {} }
fn f() -> () fails No requires try g() {}
```

### R1711 A condition changes nothing `9524bc5a`

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
contract a(xs: List<Int>) = add(&xs);
```

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
fn f(mut xs: List<Int>) -> () ensures add(&xs) {}
```

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
fn f() -> List<Int> ensures add(&result) => [];
```

```tsootr compile_fail E1701
fn add(mut xs: List<Int>) -> Bool { xs.push(1); true }
struct A { xs: List<Int>, invariant add(&xs), }
```

```tsootr compile_fail E1701
contract a(n: Int) = { n = 2; true };
```

### R1712 The parameters of a contract are borrowed `ba16f430`

```tsootr compile_fail E1702
contract a(mut n: Int) = n > 0;
```

```tsootr compile_fail E1702
contract a(own n: Str) = n == "";
```

### R1713 A contract can't give its parameters away `4b384b7a`

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Bool => true;
contract a(xs: List<Int>) = take(xs);
```

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Bool => true;
fn f(own xs: List<Int>) -> () requires take(xs) {}
```

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Bool => true;
struct S { xs: List<Int>, invariant take(xs), }
```

### R1714 A contract doesn't call itself `1176995a`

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

### R1715 `return` can't leave a clause `9878ab7c`

```tsootr compile_fail E0207
fn f(n: Int) -> Int requires n > 0 && return 5 { n }
```

```tsootr compile_fail E1701
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f() -> () fails No requires fail No {} {}
```

### R1716 A panic in a condition breaks the contract `142d155f`

```tsootr
contract first(xs: List<Int>) = xs[0] == 1;
fn f(xs: List<Int>) -> () requires first(xs) {}

test "contracts" {
    expect_panics(fn() => f([]), "contract violated: requires `first(xs)`");
}
```

## Clauses of a function

### R1717 `requires` says what is true before a call `23a8d419`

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

### R1718 Several clauses of a kind work as one `0e782632`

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

### R1719 `result` is the value that the function returned `2033b0b7`

```tsootr compile_fail E0124
fn f(n: Int) -> Int requires result > 0 => n;
```

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Bool => true;
fn f() -> List<Int> ensures take(result) { [1] }
```

Shown by the tests of R1720.

### R1720 `old(e)` is the value from the start of the function `997112ac`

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
fn f(n: Int) -> Int requires old(n) > 0 => n;
```

```tsootr compile_fail E0203
fn f(n: Int) -> Int ensures old() == result => n;
```

```tsootr compile_fail E0303
fn take(own xs: List<Int>) -> Bool => true;
fn f(xs: List<Int>) -> () ensures take(old(xs.copy())) {}
```

### R1721 `old(e)` uses only parameters `e3651a74`

```tsootr compile_fail E0124
fn f(n: Int) -> Int ensures old(result) == 1 => n;
```

```tsootr compile_fail E0124
fn f(xs: List<Int>) -> Int ensures xs.all(fn(x) => old(x) == 1) => 1;
```

### R1722 `old` can't be in `comptime` or in a closure with a capture list `299c9f73`

```tsootr compile_fail E0124
fn f(n: Int) -> Int ensures comptime old(1) == 1 { n }
```

```tsootr compile_fail E0124
fn f(n: Int) -> Int ensures [1].iter().all(fn[n](x) => old(n) == n && x > 0) { n }
```

### R1723 `old` copies nothing by itself `4be99db1`

```tsootr compile_fail E0303
struct Bag { items: List<Int> }
impl Bag { fn f(mut self) -> () ensures old(self.items) == self.items {} }
```

### R1724 `ensures` is checked only after a success `48f658d5`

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

### R1725 `ensures` can't use an `own` parameter `3169309c`

```tsootr compile_fail E0301
fn f(own xs: List<Int>) -> List<Int> ensures result == xs => xs;
```

### R1726 An `own` parameter that is copied implicitly can be used in `ensures` `ff022b1a`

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

### R1727 The order of the checks `aff9b8b6`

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

## Invariants

### R1728 `invariant` says what is true for every value of a struct `fc3a8dc1`

```tsootr
struct Range2 { lo: Int, hi: Int, invariant lo <= hi, invariant self.lo > 0, }

test "contracts" {
    val r = Range2 { lo: 1, hi: 2 };
    expect(r.lo < r.hi);
    expect_panics(fn() { _ = Range2 { lo: 3, hi: 2 }; }, "lo <= hi");
    expect_panics(fn() { _ = Range2 { lo: 0, hi: 2 }; }, "self.lo > 0");
}
```

### R1729 An invariant is checked when a value is made `f2510d52`

Shown by the tests of R1730.

### R1730 An invariant is checked after each `mut self` method `5a29c832`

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

### R1731 An invariant isn't checked elsewhere `7bc22bbc`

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

## Contracts of traits

### R1732 The clauses of a trait hold for every call `dbbc6477`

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

### R1733 The clauses of the trait are around those of the implementation `94548ca6`

Shown by the tests of R1732.

## Checking

### R1734 A contract that is broken panics `fe684d12`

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

### R1735 `catch` doesn't see a broken contract `e30fedea`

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

### R1736 Who is blamed `79452227`

Shown by the tests of R1746.

### R1737 The mode says which clauses are checked `07a203a0`

Tested by `run_checks_the_contracts_that_the_mode_says` in `bootstrap/crates/driver/tests/cli.rs`, `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

Tested by `modes` in `bootstrap/crates/comptime/tests/contracts.rs`.

### R1738 A release build checks no contract `2c6082dd`

Shown by the tests of R1737.

### R1739 Leaving out the checks changes no correct program `c7beb9d5`

Tested by `modes` in `bootstrap/crates/comptime/tests/contracts.rs`.

### R1740 During compilation every clause is checked `86be06c1`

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

### R1741 Contracts can be proved `f518952b`

Planned.

## The report

### R1742 The first line names the clause `8367b736`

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

### R1743 `clause` shows the part of a contract that failed `4d0fba36`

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

### R1744 `message` shows the texts of `else` `ff762e76`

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

### R1745 `values` shows what the clause used `39bf106f`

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

### R1746 The last lines show the place `cd0183bc`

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

### R1747 `panic` replaces the lines about the clause `b0ccc9a7`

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
