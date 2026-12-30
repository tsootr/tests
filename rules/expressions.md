# Tests for the rules about [expressions and control flow](https://github.com/tsootr/lang/blob/main/docs/rules/02-expressions.md)

The rules `R02xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Values

### R0201 Control flow gives values `765df7c2`

```tsootr
val c = true;
val a = if c { 1 } else { 2 };
val b = match a { 1 => "one", _ => "more" };
val d = loop { break 4; };
val e = { val x = 2; x * 3 };
val f = scope { val t = spawn { 5 }; t.join() };
println("{a} {b} {d} {e} {f}");
// Output: 1 one 4 6 5
```

### R0202 What leaves a place has the type `Never` `2df0aff3`

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(n: Int) -> Int fails No {
    val x: Int = if n == 0 { return 10; } else { n };
    val y: Int = if n == 1 { fail No {} } else { x };
    mut last = 0;
    for i in 0..3 { val z: Int = if i == 1 { continue } else { i }; last = z; }
    val w: Str = loop { val s: Str = if last == 2 { break "w" } else { "" }; };
    if n == 9 { panic("nine") } else { y + w.len() }
}
println("{f(0) catch 0} {f(1) catch -1} {f(2) catch 0}");
// Output: 10 -1 3
```

```tsootr
val c = true;
println(if c { 1 } else { panic("no") });
println(if !c { panic("no") } else { "text" });
println(match c { false => panic("no"), true => 2 });
println([if c { 1.5 } else { unreachable() }]);
// Output:
// 1
// text
// 2
// [1.5]
```

```tsootr
test "a call that only panics" {
    expect_panics(fn() { _ = some(panic("only")); }, "only");
}
```

## Order

### R0203 Parts are computed from left to right `6af77a1b`

```tsootr
struct P { a: Int, b: Int }
impl P { fn sum(self, x: Int, y: Int) -> Int => self.a + x + y; }
fn n(x: Int) -> Int with Stdio { print("{x} "); x }
fn p() -> P with Stdio { print("p "); P { a: 0, b: 0 } }
fn main() -> () {
    _ = n(1) + n(2) * n(3) - n(4); println("");
    _ = [n(1), n(2)]; _ = (n(3), n(4)); println("");
    _ = P { b: n(1), a: n(2) }; println("");
    _ = p().sum(n(1), n(2)); println("");
    _ = n(1) < n(2); _ = "{n(3)}{n(4)}"; println("");
    mut k = 1;
    println(k + { k = 5; k } + k);
}
// Output:
// 1 2 3 4 
// 1 2 3 4 
// 1 2 
// p 1 2 
// 1 2 3 4 
// 11
```

### R0204 Arguments and fields are computed as they are written `0fa2d4be`

```tsootr
fn n(x: Int) -> Int with Stdio { print("{x} "); x }
fn f(a: Int, b: Int = 7, c: Int = 8) -> () {}
struct P { a: Int = one(), b: Int, c: Int = two() }
fn one() -> Int => 1;
fn two() -> Int => 2;
fn main() -> () {
    f(c: n(1), a: n(2));
    f(n(3), c: n(4), b: n(5));
    val p = P { b: n(6) };
    println("{p.a} {p.c}");
}
// Output: 1 2 3 4 5 6 1 2
```

### R0205 Default values are computed last `c7e3c594`

Shown by the tests of R0204.

### R0206 Some right sides are computed only when they are needed `be82bd0c`

```tsootr
fn said(b: Bool) -> Bool with Stdio { println("asked"); b }

println(false && said(true));
println(true || said(true));
println(true && said(false));
// Output:
// false
// true
// asked
// false
```

```tsootr
fn b(x: Bool) -> Bool with Stdio { print("b "); x }
fn n(x: Int) -> Int with Stdio { print("n "); x }
struct P { x: Int }
impl P { fn add(self, y: Int) -> Int => self.x + y; }
fn main() -> () {
    val some_p = some(P { x: 1 });
    val no_p: Option<P> = none;
    _ = false && b(true); _ = true || b(true); _ = some(1) ?? n(2); _ = no_p?.add(n(3));
    println("|");
    _ = true && b(true); _ = false || b(true); _ = none ?? n(2); _ = some_p?.add(n(3));
    println("|");
}
// Output:
// |
// b b n n |
```

### R0207 An assignment computes its place first `aa7edb45`

```tsootr
fn n(x: Int) -> Int with Stdio { print("{x} "); x }
fn main() -> () {
    mut xs = [0, 0, 0];
    xs[n(1)] = n(2);
    xs[n(0)] += n(3);
    mut x = 1;
    x += { x = 10; 5 };
    println("{xs} {x}");
}
// Output: 1 2 0 3 [3, 2, 0] 15
```

### R0208 `x += e` computes `e` before it reads `x` `03bf7d02`

Shown by the tests of R0207.

## Conditions

### R0209 A condition is a `Bool` `d94dcbea`

```tsootr compile_fail E0201
if 1 { println("x"); }
```

```tsootr compile_fail E0201
val o = some(1);
if o { println("x"); }
```

```tsootr compile_fail E0201
while 1 { println("x"); }
```

### R0210 The branches of an `if` have braces `29931d69`

```tsootr compile_fail E0002
val c = true;
if c println("x");
```

```tsootr compile_fail E0002
val c = true;
if c { println("x"); } else println("y");
```

### R0211 An `if` that is used as a value has an `else` `7e856d8b`

```tsootr compile_fail E0201
val c = true;
val x: Int = if c { 1 };
```

### R0212 An `if` without `else` has the value `()` `d4c55ff1`

```tsootr
val c = true;
val u: () = if c { println("a"); };
println("{u:?}");
// Output:
// a
// ()
```

### R0213 The branches of an `if` have one type `0a503cc9`

```tsootr compile_fail E0201
val c = true;
val x = if c { 1 } else { "a" };
```

## Pattern tests

### R0214 `is` tests a pattern and gives a `Bool` `6c093a6f`

```tsootr
val o = some(3);
val b: Bool = o is some(3);
println("{b} {o is none} {[o is some(_), 1 is 2]}");
// Output: true false [true, false]
```

### R0215 The names of a test exist where it is true `41d11b9f`

```tsootr
fn f(o: Option<Int>) -> Int {
    if o is some(n) && n > 1 { return n; }
    guard o is some(m) else { return 0; }
    m + 100
}
println("{f(some(5))} {f(some(1))} {f(none)} {some(2) is some(k) && k == 2}");
// Output: 5 101 0 true
```

### R0216 The names of a test don't exist elsewhere `efb5a9c4`

```tsootr compile_fail E0121
val o = some(1);
if o is some(n) { println(n); } else { println(n); }
```

```tsootr compile_fail E0124
val o = some(1);
println(o is some(n) || n > 1);
```

```tsootr compile_fail E0124
val o = some(1);
if !(o is some(n)) { println(n); }
```

```tsootr compile_fail E0121
val o = some(1);
if o is some(n) { println(n); }
println(n);
```

```tsootr compile_fail E0124
fn f(o: Option<Int>) -> Int { guard o is some(a) else { return a; } a }
```

### R0217 `&` lets a pattern change the value `05b48c85`

```tsootr
struct P { o: Option<Int> }
mut p = P { o: some(1) };
if &p.o is some(mut n) { n += 5; }
if p.o is some(n) { println(n); }
// Output: 6
```

```tsootr compile_fail E0120
mut o = some([1]);
if o is some(n) { n.push(1); }
```

```tsootr
struct Two { a: Option<Int>, xs: List<Int> }
mut p = Two { a: some(1), xs: [1] };
match &p { Two { a: some(mut n), xs: mut ys } => { n += 1; ys.push(5); }, _ => {} }
match p { Two { a, xs } => println("{a ?? 0} {xs}") }
// Output: 2 [1, 5]
```

### R0218 The place after `&` can change `9daf327f`

```tsootr compile_fail E0120
val o = some(1);
match &o { some(mut n) => { n = 2; }, none => {} }
```

```tsootr compile_fail E0211
fn f() -> Option<Int> => some(1);
match &f() { some(mut n) => { n = 2; }, none => {} }
```

### R0219 The place stays borrowed as long as its names are used `e05d8342`

```tsootr compile_fail E0310
mut o = some([1]);
if &o is some(mut n) { o = none; n.push(1); }
```

## `guard`

### R0220 `guard` runs its `else` when the condition is false `147099ee`

```tsootr
fn f(n: Int) -> Str { guard n > 2 else { return "small"; } "large" }
println("{f(1)} {f(3)}");
// Output: small large
```

### R0221 The `else` of a `guard` leaves the block around it `d65062c3`

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(n: Int) -> Int fails No {
    guard n != 0 else { fail No {} }
    guard n != 1 else { if n > 5 { return 1; } else { return 2; } }
    for i in 0..5 { guard i > 0 else { continue; } guard i < 2 else { break; } }
    guard n != 9 else { panic("nine") }
    n
}
println("{f(0) catch -1} {f(1) catch 0} {f(3) catch 0}");
// Output: -1 2 3
```

```tsootr compile_fail E0206
fn f(n: Int) -> Int { guard n > 0 else { println("x"); } n }
```

```tsootr compile_fail E0206
fn f(n: Int) -> Int { guard n > 0 else { if n == 0 { return 1; } } n }
```

### R0222 The names of a `guard` exist until the end of the block `2d471ddd`

```tsootr
fn f(o: Option<Int>, p: Option<Int>) -> Int { guard o is some(a) && p is some(b) else { return 0; } a + b }
println("{f(some(1), some(2))} {f(some(1), none)}");
// Output: 3 0
```

```tsootr compile_fail E0121
fn f(o: Option<Int>) -> Int { { guard o is some(a) else { return 0; } } a }
```

## `match`

### R0223 A `match` covers every value `daf45c8e`

```tsootr compile_fail E0202
fn f(o: Option<Int>) -> Int => match o { some(n) => n };
```

```tsootr compile_fail E0202
fn f(n: Int) -> Int => match n { 0 => 1, 1..=9 => 2 };
```

```tsootr compile_fail E0202
val xs: [Int; 2] = [1, 2];
match xs { [0, b] => {} }
```

### R0224 An arm with a guard may not match `4d556fb0`

```tsootr compile_fail E0202
fn f(b: Bool) -> Int => match b { true => 1, b if !b => 2 };
```

### R0225 An arm that can never run is an error `e0ce52c5`

```tsootr compile_fail E0220
fn f(o: Option<Int>) -> Int => match o { some(n) => n, none => 0, _ => 1 };
```

```tsootr compile_fail E0220
fn f(n: Int) -> Int => match n { 1 => 1, 1 => 2, _ => 0 };
```

```tsootr compile_fail E0220
val n = 5;
match n { 0..=9 => {}, 3 => {}, _ => {} }
```

```tsootr compile_fail E0220
val c = 'c';
match c { 'a'..='m' => {}, 'n'..='z' => {}, 'f'..='p' => {}, _ => {} }
```

```tsootr
fn f(n: Int) -> Str => match n { 0..=9 => "a", 5..=10 => "b", 11 => "c", _ => "d" };
fn g(p: (Int, Bool)) -> Str => match p { (0..=9, true) => "a", (3, false) => "b", _ => "c" };
println("{f(9)} {f(10)} {f(11)} {f(12)} {g((3, true))} {g((3, false))}");
// Output: a b c d a b
```

```tsootr compile_fail E0220
println(match 3 { 1 | 1 => "a", _ => "b" });
```

```tsootr compile_fail E0220
println("a" is "a" | "\u{61}");
```

```tsootr compile_fail E0220
println(3 is 5..1);
```

```tsootr compile_fail E0220
println(5 is 5..5);
```

```tsootr
fn size(b: UInt8) -> Str => match b { 0..=99 => "small", 100..=255 => "large" };
fn known(b: UInt8) -> Str => match b { 0..=99 => "small", 100..=255 => "large", _ => "never" };
println("{size(7)} {known(200)}");
// Output: small large
```

### R0226 The first arm that matches runs `2f256a3a`

```tsootr
fn f(n: Int) -> Str => match n { 0..=5 => "low", 3..=9 => "mid", _ => "high" };
println("{f(4)} {f(7)} {f(20)}");
// Output: low mid high
```

### R0227 Variants in patterns need no enum name `56837a9b`

```tsootr
enum Card { Visa(Int), Cash }
enum Pay { Visa(Str), Cash }
fn f(own c: Card, own p: Pay) -> Str => match (c, p) { (Visa(n), Visa(s)) => "{n}{s}", (Cash, _) => "cash", (_, .Cash) => "other" };
println("{f(.Visa(1), .Visa("a"))} {f(.Cash, .Cash)} {f(.Visa(1), .Cash)}");
// Output: 1a cash other
```

### R0228 An arm has an expression or a block `b922bb2a`

```tsootr
fn f(n: Int) -> Int => match n {
    0 => 5,
    1 => { val x = 2; x + 1 }
    2 => { 8 },
    _ => 9
};
println("{f(0)} {f(1)} {f(2)} {f(3)}");
// Output: 5 3 8 9
```

```tsootr compile_fail E0002
fn f(n: Int) -> Int => match n { 0 => 5 _ => 9 };
```

### R0229 The arms of a `match` have one type `59a08774`

```tsootr compile_fail E0201
val n = 1;
val x = match n { 0 => 1, _ => "a" };
```

## Patterns

### R0230 What a pattern matches `7c551153`

```tsootr
struct Rgb(Int, Int, Int);
struct User { name: Str, age: Int }
enum Pay { Cash, Card(name: Str, cents: Int) }
fn rgb(c: Rgb) -> Int => match c { Rgb(r, _, 0) => r, Rgb(0, ..) => -1, _ => -2 };
fn user(u: User) -> Str => match u { User { name, age: 18..=25, .. } => "young {name}", User { name, .. } => "{name}" };
fn pay(p: Pay) -> Int => match p { Cash => 0, Card(cents: 5, ..) => 5, Card(_, n) if n > 9 => n, _ => 1 };
fn list(xs: List<Int>) -> Str => match xs { [] => "empty", [a, b] => "{a}-{b}", [first, ..] if first > 5 => "big", [.., last] => "{last}" };
fn at(n: Int) -> Str => match n { k @ 1..=9 => "one digit {k}", 10 | 20 => "ten or twenty", _ => "more" };
fn res(r: Result<Int, Str>) -> Str => match r { ok(n) => "{n}", err(e) => e };
println("{rgb(Rgb(7, 1, 0))} {rgb(Rgb(0, 1, 1))} {rgb(Rgb(1, 1, 1))}");
println("{user(User { name: "Ann", age: 20 })}, {user(User { name: "Bo", age: 50 })}");
println("{pay(.Cash)} {pay(.Card("a", 5))} {pay(.Card("a", 30))} {pay(.Card("a", 2))}");
println("{list([])} {list([1, 2])} {list([6, 0, 0])} {list([1, 2, 3])}");
println("{at(4)}, {at(20)}, {at(21)}, {res(ok(1))} {res(err("no"))} {(0, 3) is (0, y) && y == 3}");
// Output:
// 7 -1 -2
// young Ann, Bo
// 0 5 30 1
// empty 1-2 big 3
// one digit 4, ten or twenty, more, 1 no true
```

```tsootr
fn part(n: Int) -> Str => match n { 1..5 => "low", 5..=9 => "high", _ => "none" };
println("{part(1)} {part(4)} {part(5)} {part(9)} {part(10)}");
// Output: low low high high none
```

```tsootr compile_fail E0002
println(7 is 1..);
```

```tsootr compile_fail E0002
println(match 7 { 1.. => "a", _ => "b" });
```

```tsootr compile_fail E0002
println(match 7 { ..9 => "a", _ => "b" });
```

```tsootr compile_fail E0002
println([1, 2, 3] is [.., 2, ..]);
```

```tsootr compile_fail E0201
enum Pay { Cash, Card(Str) }
println(Pay.Cash is .Cash());
```

```tsootr compile_fail E0201
enum Pay { Cash, Card(Str) }
enum Coin { Cash, Paper }
println(Pay.Cash is Coin.Cash);
```

```tsootr
val xs = [true, false, true, true];
println(match xs { [] | [_] | [true, false] | [_, true, ..] | [.., false, _] => "a", _ => "b" });
// Output: b
```

### R0231 A pattern names every field or ends with `..` `916e2af2`

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val P { x } = P { x: 1, y: 2 };
```

```tsootr compile_fail E0210
enum E { A(Int, Int), B }
println(E.B is A(_));
```

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val P { x, x: a, .. } = P { x: 1, y: 2 };
```

```tsootr compile_fail E0002
struct P { x: Int, y: Int }
val P { .., x } = P { x: 1, y: 2 };
```

```tsootr compile_fail E0002
enum E { A(Int, Int), B }
println(E.B is A(.., 1));
```

```tsootr
struct P { x: Int, y: Int }
val P { x, .. } = P { x: 1, y: 2 };
println(x);
// Output: 1
```

### R0232 The fields in a pattern are visible `38544914`

```tsootr compile_fail E1202
import std/fs.{Path};
val p: Path = "a.txt";
val Path { text } = p;
```

### R0233 A struct without fields is matched through its module `fc3aa223`

```tsootr
import std/math/stats;
val r: Result<Float, stats.EmptyInput> = Result.of(fn() => try stats.mean([]));
println("{r is err(stats.EmptyInput)}");
// Output: true
```

### R0234 A pattern can leave out type arguments `1c410d99`

```tsootr
struct Pair<T> { a: T, b: T }
val Pair { a, b } = Pair { a: 1, b: 2 };
println(a + b);
match Pair { a: "x", b: "y" } { Pair { a: "x", b: c } => println(c), _ => {} }
println(Pair { a: 1, b: 2 } is Pair<Int> { a: 1, .. });
// Output:
// 3
// y
// true
```

```tsootr compile_fail E0201
struct Pair<T> { a: T, b: T }
struct Other<T> { a: T }
val Other { a } = Pair { a: 1, b: 2 };
```

### R0235 The length of an array is known `0b488a3a`

```tsootr
val xs: [Int; 2] = [1, 2];
match xs { [a, b] => println(a + b) }
match xs { [0, ..] => println("zero"), [.., last] => println(last) }
// Output:
// 3
// 2
```

```tsootr compile_fail E0201
val xs: [Int; 2] = [1, 2];
match xs { [a] => {}, _ => {} }
```

### R0236 A name in a pattern is a new variable `9ceca861`

```tsootr
val x = 1;
fn f(n: Int) -> Int => match n { y => y + 1 };
println(f(x));
// Output: 2
```

### R0237 A pattern that tests doesn't have the name of a constant `6d209854`

```tsootr compile_fail E0221
val LOW: Int = 1;
fn f(n: Int) -> Bool => n is LOW;
fn g() -> Int => LOW;
```

```tsootr compile_fail E0221
val LOW: Int = 1;
fn f(n: Option<Int>) -> Int => match n { some(LOW) => 1, _ => 2 };
fn g() -> Int => LOW;
```

### R0238 Some places need a pattern that always matches `bc857b4f`

```tsootr compile_fail E0208
val some(x) = some(1);
```

```tsootr compile_fail E0208
for some(x) in [some(1)] { println(x); }
```

```tsootr
@derive(Error, Debug) enum Bad { @{ msg: "a" } A(n: Int), @{ msg: "b" } B }
fn f(n: Int) -> Int fails Bad { if n > 0 { fail .A(n: n); } fail .B }
val (a, _) = (1, 2);
for (i, x) in [(1, 2)] { println("{a} {i} {x}"); }
println("{f(3) catch { .A(n) => n, .B => 0 }} {f(0) catch { .A(n) => n, .B => 0 }}");
// Output:
// 1 1 2
// 3 0
```

```tsootr compile_fail E0208
test "rows" for some(n) in [some(1), none] { expect(n == 1); }
```

### R0239 Alternatives have the same names `da4b8c94`

```tsootr compile_fail E0209
enum E { A(Int), B(Int) }
fn f(e: E) -> Int => match e { A(a) | B(b) => 1 };
```

```tsootr compile_fail E0209
enum E { A(Int), B(Str) }
fn f(e: E) -> Int => match e { A(a) | B(a) => 1 };
```

### R0240 A name can stand for different parts in the alternatives `fe71f8c8`

```tsootr
enum Line { Name(Str), Entry(Int, Str) }
fn take(own l: Line) -> Str => match l { Name(s) | Entry(_, s) => s };
@derive(Error, Debug) enum Bad { @{ msg: "a" } A(s: Str), @{ msg: "b" } B(n: Int, s: Str) }
fn f() -> Int fails Bad => fail .B(1, "four");
println("{take(.Name("x"))} {take(.Entry(1, "y"))} {f() catch { .A(s) | .B(_, s) => s.len() }}");
mut l = Line.Entry(1, "z");
match &l { Name(mut s) | Entry(_, mut s) => s += "!" }
println(take(l));
// Output:
// x y 4
// z!
```

### R0241 After `is`, such a name is a copy `7732a486`

```tsootr
enum Num { One(Int), Two(Int, Int) }
fn last(n: Num) -> Int { guard n is One(a) | Two(_, a) else { return 0; } a }
println("{last(.One(1))} {last(.Two(1, 2))}");
// Output: 1 2
```

```tsootr compile_fail E0604
enum Line { Name(Str), Entry(Int, Str) }
fn f(l: Line) -> Bool => l is Name(s) | Entry(_, s) && s == "";
```

```tsootr compile_fail E0209
enum Num { One(Int), Two(Int, Int) }
mut n = Num.One(1);
if &n is One(mut a) | Two(_, mut a) { a += 1; }
```

## Loops

### R0242 `for` goes through an `Iterable` `a0f64a63`

```tsootr
struct Count(Int);
struct Up { at: Int, end: Int }
impl Iterable for Count { type Iter = Up; fn iter(self) -> Up => Up { at: 0, end: self.0 }; }
impl Iterator for Up { type Item = Int; fn next(mut self) -> Option<Int> { if self.at == self.end { return none; } self.at += 1; some(self.at) } }
for x in Count(3) { print("{x} "); }
for c in "ab".chars() { print("{c} "); }
println("");
// Output: 1 2 3 a b 
```

```tsootr compile_fail E0604
for x in 5 { println("x"); }
```

### R0243 `for x in xs` borrows the collection `1833408b`

```tsootr compile_fail E0310
mut xs = [1, 2];
for x in xs { xs.push(x); }
```

### R0244 `for mut x in xs` changes the elements in place `9fbaa2a4`

```tsootr
mut xs = [1, 2];
mut arr: [Int; 2] = [3, 4];
mut m = ["a": 1];
for mut x in xs { x *= 2; }
for mut x in arr { x += 1; }
for mut (k, v) in m { v += 5; }
println("{xs} {arr} {m}");
// Output: [2, 4] [4, 5] [a: 6]
```

```tsootr compile_fail E0120
val xs = [1, 2];
for mut x in xs { x *= 2; }
```

### R0245 `for x in own xs` takes the elements out `3f46959d`

```tsootr
struct D { n: Int }
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.n}"); } }
for d in own [D { n: 1 }, D { n: 2 }, D { n: 3 }] { println("got {d.n}"); if d.n == 2 { break; } }
println("end");
// Output:
// got 1
// drop 1
// got 2
// drop 2
// drop 3
// end
```

```tsootr
val lists = ["a": [1], "b": [2]];
mut all: List<List<Int>> = [];
for (key, xs) in own lists { print("{key} "); all.push(xs); }
println(all);
// Output: a b [[1], [2]]
```

### R0278 `for x in it` takes an iterator `8a64bc7f`

```tsootr
val r = 1..=3;
for n in r.copy() { print("{n} "); }
for n in r { print("{n} "); }
println("");
// Output: 1 2 3 1 2 3 
```

```tsootr compile_fail E0302
val r = 0..3;
for n in r { println(n); }
println(r.start);
```

```tsootr compile_fail E0301
val it = [1, 2].iter();
for n in it { println(n); }
for n in it { println(n); }
```

```tsootr compile_fail E0303
fn sum(r: Range<Int>) -> Int { mut s = 0; for n in r { s += n; } s }
```

### R0246 `for mut` over another value has a variable `8a725257`

```tsootr
for mut s in own ["a", "b"] { s += "!"; print(s); }
for mut n in 0..3 { n *= 2; print("{n}"); }
println("");
// Output: a!b!024
```

### R0247 The variable of a loop is assigned only with `mut` `94a7889f`

```tsootr compile_fail E0120
for x in [1] { x = 2; }
```

```tsootr compile_fail E0120
for i in 0..3 { i += 1; }
```

### R0248 A loop over a map gives the key and the value `ae2361a8`

```tsootr
struct D { n: Int }
mut m = ["a": D { n: 1 }];
for (k, v) in m { print("{k}{v.n} "); }
for mut (k, v) in m { v.n = 7; }
for (k, v) in m { print("{k}{v.n} "); }
for entry in ["b": 2] { println("{entry.0}{entry.1}"); }
// Output: a1 a7 b2
```

### R0249 The keys of a map don't change in a loop `3849689e`

```tsootr compile_fail E0120
mut m = ["a": 1];
for mut (k, v) in m { k = "b"; }
```

Shown by the tests of R0248.

### R0250 One name for an entry of a map is a copy `8737b449`

```tsootr compile_fail E0604
struct D { n: Int }
val m = ["a": D { n: 1 }];
for entry in m { println(entry.0); }
```

Shown by the tests of R0248.

### R0251 One name for an entry can't be `mut` `cbf409f6`

```tsootr compile_fail E0120
mut m = ["a": 1];
for mut entry in m { entry.1 = 2; }
```

### R0252 `while` tests before each pass `3b284486`

```tsootr
mut n = 0;
while n < 3 { n += 1; }
loop { n += 1; if n > 5 { break; } }
fn f() -> Int { mut k = 0; loop { k += 1; if k == 4 { return k; } } }
println("{n} {f()}");
// Output: 6 4
```

### R0253 `loop` repeats until something leaves it `af1d657d`

Shown by the tests of R0252.

### R0254 `for` and `while` have the value `()` `ce8c8fad`

```tsootr compile_fail E0201
val a: Int = for x in [1] {};
```

Shown by the tests of R0255.

### R0255 A `loop` has the type of its `break` values `3b0ff169`

```tsootr
val a: () = for x in [1] {};
val b: () = while false {};
val c: Int = loop { break 1; };
fn never(stop: Bool) -> Int { if stop { return 1; } loop { panic("x"); } }
println("{a:?} {b:?} {c} {never(true)}");
// Output: () () 1 1
```

```tsootr compile_fail E0201
val c: Int = loop { break "a"; };
```

## `break`, `continue` and labels

### R0256 `break` leaves the innermost loop `c3429a22`

```tsootr
for i in 0..2 { for j in 0..5 { if j == 1 { continue; } if j == 3 { break; } print("{i}{j} "); } }
println("");
// Output: 00 02 10 12 
```

### R0257 `break` and `continue` stand in a loop `85f38005`

```tsootr compile_fail E0207
break;
```

```tsootr compile_fail E0207
fn f() -> () { continue; }
```

```tsootr compile_fail E0207
outer: loop { defer { loop { break outer; } }; break; }
```

```tsootr
for i in 0..2 { defer { for j in 0..9 { if j == 1 { break; } print("{i}{j} "); } }; }
println("");
// Output: 00 10 
```

### R0258 A label stands before a loop `1e7395af`

```tsootr
outer: for i in 0..3 { for j in 0..3 { if j == 1 { continue outer; } print("{i}{j} "); } }
mut n = 0;
up: while true { loop { n += 1; if n > 3 { break up; } } }
val v = find: loop { loop { break find 7; } };
println("{n} {v}");
// Output: 00 10 20 4 7
```

```tsootr compile_fail E0002
val v = here: { 1 };
```

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### R0259 `break name` and `continue name` mean the loop with this label `2416079b`

```tsootr
fn f() -> Int { a: for i in 0..9 { b: for j in 0..9 { if j == 2 { continue a; } if i == 2 { break a; } if j == 1 { break b; } } return i; } -1 }
println(f());
// Output: 0
```

```tsootr compile_fail E0124
a: for i in 0..3 { break a; }
for i in 0..3 { continue a; }
```

```tsootr compile_fail E0124
for i in 0..3 { break nowhere; }
```

Shown by the tests of R0258.

### R0260 A loop can't have the label of a loop around it `b1c0df6a`

```tsootr compile_fail E0123
a: for i in 0..3 { a: for j in 0..3 { break a; } }
```

### R0261 A label isn't visible inside a function in the loop `2b52296f`

```tsootr compile_fail E0215
outer: for i in 0..3 { val f = fn() { break outer; }; f(); }
```

```tsootr compile_fail E0215
outer: for i in 0..3 { fn f() -> () { continue outer; } f(); }
```

### R0262 `break value` gives a value to a `loop` `11e064d0`

```tsootr
val a = loop { break 5; };
val b = out: loop { for i in 0..3 { if i == 2 { break out i * 10; } } };
println("{a} {b}");
// Output: 5 20
```

```tsootr compile_fail E0207
for i in 0..3 { break 1; }
```

```tsootr compile_fail E0207
while true { break 1; }
```

```tsootr compile_fail E0207
out: for i in 0..3 { loop { break out 1; } }
```

### R0263 How a value after a label begins `526fa19d`

```tsootr
val t = true;
val a = out: loop { break out !t; };
val b = out: loop { break out "s"; };
val c = out: loop { break out if t { 1 } else { 2 }; };
val d = out: loop { break out a; };
val outer = 5;
val e = loop { break outer - 1; };
println("{a} {b} {c} {d} {e}");
// Output: false s 1 false 4
```

### R0264 A label is used `e4b52b28`

Tested by `lints` in `bootstrap/crates/driver/tests/cli.rs`.

## `return`

### R0265 `return` ends the function with a value `3105c243`

```tsootr
fn f(n: Int) -> () { if n == 1 { return; } }
fn g(n: Int) -> Int { if n == 1 { return 5; } n }
f(1);
println("{g(1)} {g(2)}");
// Output: 5 2
```

```tsootr compile_fail E0201
fn g() -> Int { return "a"; }
```

```tsootr compile_fail E0201
fn g() -> Int { return; }
```

### R0266 `return` stands in the body of a function `d8914fc4`

```tsootr compile_fail E0207
fn f() -> Str { val n: Int = comptime { if 1 < 2 { return "a"; } 6 }; "{n + 1}" }
```

```tsootr compile_fail E0207
val X: Int = { if 1 < 2 { return 5; } 6 };
fn g(a: Int = { return 8; }) -> () {}
```

## Arrays of one value

### R0267 `[value; count]` repeats a value `740de9e2`

```tsootr
fn next(mut n: Int) -> Int { n += 1; n }
mut n = 0;
val a = [next(&n); 3];
mut b = [["x"]; 2];
b[0].push("y");
println("{a} {n} {b:?}");
// Output: [1, 1, 1] 1 [["x", "y"], ["x"]]
```

```tsootr compile_fail E0604
struct Task { name: Str }
val a = [Task { name: "a" }; 2];
```

### R0268 The count is a length `5661a99d`

```tsootr compile_fail E0410
val n = 3;
val xs = [0; n];
```

```tsootr compile_fail E0410
val xs = [0; -1];
```

### R0269 `[none; count]` works for every type `84223519`

```tsootr
struct Task { name: Str }
mut tasks: [Option<Task>; 3] = [none; 3];
tasks[1] = some(Task { name: "shell" });
for t in tasks { println(t is some(_)); }
// Output:
// false
// true
// false
```

```tsootr compile_fail E0604
struct Task { name: Str }
val empty: Option<Task> = none;
val tasks = [empty; 3];
```

## Indexing

### R0270 An index outside a collection panics `370a08d5`

```tsootr
struct P { name: Str }
fn at(i: Int) -> Int { val xs = [1, 2, 3]; xs[i] }
fn arr(i: Int) -> Int { val xs: [Int; 2] = [1, 2]; xs[i] }
fn byte(i: Int) -> Int { val b = "ab".to_bytes(); Int(b[i]) }
val m = ["a": 1];
println("{at(2)} {arr(1)} {byte(0)} {m["a"] ?? 0} {m["b"] is none}");
test "indices outside" {
    expect_panics(fn() { _ = at(3); }, "index");
    expect_panics(fn() { _ = at(-1); }, "index");
    expect_panics(fn() { _ = arr(2); }, "index");
    expect_panics(fn() { _ = byte(2); }, "index");
    expect_panics(fn() { val names = [P { name: "a" }]; names[1].name; }, "index");
}
// Output: 3 2 97 1 true
```

```tsootr compile_fail E0002
val xs = [1];
println(xs[]);
```

### R0271 The compiler leaves out checks that can't fail `f809bb96`

Planned.

### R0272 There is no index without a check `67f7815f`

Planned.

### R0273 `xs[a..b]` is a new list `dc170421`

```tsootr
val xs = [1, 2, 3, 4]; val arr: [Int; 3] = [5, 6, 7];
println("{xs[1..3]} {xs[2..]} {xs[..1]} {xs[..]} {xs[..=1]} {arr[1..]} {"abc"[1..]}");
test "outside" { expect_panics(fn() { val ys = [1]; _ = ys[0..2]; }, "out of bounds"); }
// Output: [2, 3] [3, 4] [1] [1, 2, 3, 4] [1, 2] [6, 7] bc
```

```tsootr compile_fail E0604
struct A {}
val xs = [A {}];
val ys = xs[0..1];
```

### R0274 `s[a..b]` is a part of the text `0335fbc4`

Shown by the tests of R0273.

### R0275 A range outside the length panics `85df80d9`

Shown by the tests of R0273.

### R0276 Between the brackets, a range can leave out an end `f3c4239a`

```tsootr compile_fail E0201
val r = 1..;
```

```tsootr compile_fail E0201
val r = ..3;
```

Shown by the tests of R0273.

### R0277 Nothing changes through a part of a list `c56451eb`

```tsootr compile_fail E0120
mut xs = [3, 2, 1];
xs[0..2].sort();
```

```tsootr compile_fail E0120
mut xs = [3, 2, 1];
xs[0..2] = [1, 2];
```
