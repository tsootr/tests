# Tests for the rules of [grammar.md](https://github.com/tsootr/reference/blob/main/grammar.md)

## Changes since version 0

### 1. **Package names in import paths** (December 2026). `ee8a02a1`

```tsootr compile_fail E1205
import github.com/acme/my-lib;
```

```tsootr compile_fail E1205
import a.b.{C};
```

```tsootr compile_fail E0002
import github . com/acme;
```

```tsootr compile_fail E0002
import my - lib;
```

```tsootr
import std/sync.{Atomic};
println(Atomic.new(3).load());
// Output: 3
```

### 2. **Defaults in traits** (December 2026). `0d348e29`

```tsootr
trait Join<R = Self> { type Out = Self; fn join(self, other: R) -> Self.Out; }
struct M { n: Int }
impl Join for M { fn join(self, other: M) -> M => M { n: self.n + other.n }; }
impl Join<Int> for M { type Out = Int; fn join(self, other: Int) -> Int => self.n * other; }
val m: M = M { n: 2 }.join(M { n: 3 });
println(m.n);
val n: Int = M { n: 2 }.join(5);
println(n);
// Output:
// 5
// 10
```

```tsootr
struct Money { cents: Int }
impl Add for Money { fn add(self, other: Money) -> Money => Money { cents: self.cents + other.cents }; }
println((Money { cents: 5 } + Money { cents: 7 }).cents);
// Output: 12
```

### 3. **Keywords as names of functions and fields** (December 2026). `b77c3550`

```tsootr
struct Token { type: Int, match: Str }
impl Token {
    fn spawn(self) -> Int => self.type + 1;
    fn or(self, other: Int) -> Int => self.type + other;
}
val t = Token { type: 1, match: "m" };
println("{t.type} {t.match} {t.spawn()} {t.or(4)}");
val Token { type: kind, match: _ } = t;
println(kind);
// Output:
// 1 m 2 5
// 1
```

```tsootr compile_fail E0002
variant E { type, B }
```

```tsootr compile_fail E0002
val type = 1;
```

```tsootr compile_fail E0002
struct match { n: Int }
```

### 4. **Capabilities on impl blocks** (December 2026). `6c863380`

```tsootr
struct Temp { name: Str }
impl Drop for Temp with Stdio { fn drop(mut self) -> () { println("end {self.name}"); } }
{ val _t = Temp { name: "a" }; println("in"); }
// Output:
// in
// end a
```

```tsootr compile_fail E1001
struct Temp { name: Str }
impl Drop for Temp { fn drop(mut self) -> () { println("end {self.name}"); } }
```

### 5. **Associated types in bounds** (December 2026). `4f286494`

```tsootr
fn total<I: Iterator<Item = Int>>(own it: I) -> Int { mut n = 0; for x in it { n += x; } n }
fn both<A: Iterator<Item = Int>, B>(own a: A, own b: B) -> Int where B: Iterator<Item = Int> => total(a) + total(b);
println(both([1, 2].iter(), [3].iter()));
// Output: 6
```

```tsootr compile_fail E0604
fn total<I: Iterator<Item = Int>>(own it: I) -> Int { mut n = 0; for x in it { n += x; } n }
println(total(["a"].iter()));
```

### 6. **s.spawn** (December 2026). `820827d0`

```tsootr
fn one() -> Int => 1;
fn start(s: Spawner) -> Int {
    val a = s.spawn one();
    val b = s.spawn { 5 };
    a.join() * 10 + b.join()
}
println(scope as s { start(s) });
// Output: 15
```

```tsootr
struct Cmd { n: Int }
impl Cmd { fn spawn(self) -> Int => self.n; }
println(Cmd { n: 4 }.spawn());
// Output: 4
```

### 7. **Associated types of traits used as types** (December 2026). `b13f0a1c`

```tsootr
fn first(mut it: Iterator<Item = Int>) -> Int => (it.next() ?? 0) + 1;
mut it: Iterator<Item = Int> = [7, 8].iter();
println(first(&it));
println(first(&it));
// Output:
// 8
// 9
```

```tsootr compile_fail E0201
mut it: Iterator<Item = Str> = ["a"].iter();
val n: Option<Int> = it.next();
```

### 8. **Constants in traits** (December 2026). `dac4c029`

```tsootr
trait Limited { val LIMIT: Int; val NAME: Str = "any"; }
struct A {}
struct B {}
impl Limited for A { val LIMIT: Int = 3; }
impl Limited for B { val LIMIT: Int = 4; val NAME: Str = "b"; }
println("{A.LIMIT} {A.NAME} {B.LIMIT} {B.NAME}");
// Output: 3 any 4 b
```

```tsootr compile_fail E0002
trait Limited { val LIMIT; }
```

```tsootr compile_fail E0002
trait Limited { val LIMIT: Int; }
struct A {}
impl Limited for A { val LIMIT = 3; }
```

```tsootr compile_fail E0605
trait Limited { val LIMIT: Int; }
struct A {}
impl Limited for A {}
```

### 9. **No dyn** (December 2026). `0566ca3e`

```tsootr
trait Shape { fn area(self) -> Int; }
struct Sq { a: Int }
struct Rect { a: Int, b: Int }
impl Shape for Sq { fn area(self) -> Int => self.a * self.a; }
impl Shape for Rect { fn area(self) -> Int => self.a * self.b; }
val all: List<Shape> = [Sq { a: 2 }, Rect { a: 2, b: 5 }];
for s in all { println(s.area()); }
val dyn = 1;
println(dyn);
// Output:
// 4
// 10
// 1
```

```tsootr
trait A { fn a(self) -> Int; }
trait B { fn b(self) -> Int; }
struct S {}
impl A for S { fn a(self) -> Int => 1; }
impl B for S { fn b(self) -> Int => 2; }
fn sum(x: A + B) -> Int => x.a() + x.b();
println(sum(S {}));
// Output: 3
```

```tsootr compile_fail E0001
trait Shape {}
fn f(s: dyn Shape) -> () {}
```

### 10. **Patterns as arguments** (December 2026). `c2fda2d9`

```tsootr
@derive(Error, Debug)
variant Problem {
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

```tsootr compile_fail E0124
fn other(a: Int, b: Int) -> () {}
other(1, _);
```

### 11. **Symbols for logic and bits** (December 2026). `4a8a7780`

```tsootr
val (t, f) = (true, false);
println("{!t} {t && f} {t || f}");
println("{~5} {6 & 3} {6 | 3} {6 ^ 3} {1 << 4} {-16 >> 2}");
// Output:
// false false true
// -6 2 7 5 16 -4
```

```tsootr
fn not(and: Bool) -> Bool => !and;
val or = not(true);
println(or);
// Output: false
```

```tsootr compile_fail E0001
val a = true and false;
```

```tsootr compile_fail E0001
val a = not true;
```

```tsootr compile_fail E0204
val a = 6.bit_and(3);
```

### 12. **Several struct literals in one using** (December 2026). `487e3136`

```tsootr
capability trait A { fn a(self) -> Int; }
capability trait B { fn b(self) -> Int; }
struct One { n: Int }
struct Two {}
impl A for One { fn a(self) -> Int => self.n; }
impl B for Two { fn b(self) -> Int => 2; }
using A = One { n: 1 }, B = Two {} { println(A.a() + B.b()); }
using B = Two {}, A = One { n: 5 } { println(A.a() + B.b()); }
val n = using A = One { n: 3 } { A.a() };
println(n);
// Output:
// 3
// 7
// 3
```

```tsootr compile_fail E0002
struct One { n: Int }
if true, b = One { n: 1 } {}
```

### 13. A subscript has a parameter (December 2026). `1c325520`

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self) -> Int { yield self.n; } }
```

```tsootr compile_fail E0002
val xs = [1];
println(xs[]);
```

### 14. Any byte in a literal (December 2026). `59e68c2f`

```tsootr
val b = b"a\xE0\\x\u{e9}";
println("{b:?} {b.len()} {b'\xE9'} {b'\u{41}'}");
println(match b { b"a\xE0" => 1, b"a\xE0\\x\xC3\xA9" => 2, _ => 3 });
// Output:
// Bytes(61e05c78c3a9) 6 233 65
// 2
```

```tsootr compile_fail E0002
val s = "\xE9";
```

```tsootr compile_fail E0002
val b = b"\xE";
```

```tsootr compile_fail E0002
val b = b'\u{e9}';
```
