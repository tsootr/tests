# Tests for the rules about [functions and closures](https://github.com/tsootr/lang/blob/main/docs/rules/04-functions.md)

The rules `R04xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Declarations

### R0401 A function writes its types `ecb3b751`

```tsootr
fn f(a: Int, b: Str) -> Str => "{a}{b}";
fn g() -> () {}
println("{f(1, "x")} {g():?}");
// Output: 1x ()
```

```tsootr compile_fail E0002
fn f(a) -> Int => 1;
```

```tsootr compile_fail E0002
fn f(a: Int) { println(a); }
```

```tsootr compile_fail E0002
trait T { fn f(self); }
```

```tsootr compile_fail E0201
fn f() -> Int => "a";
```

### R0402 The clauses of a function have an order `5e56aa9e`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f<T>(x: T, n: Int) -> Int fails A, B with Stdio, Clock where T: Show requires n > 0 requires n < 9 ensures result > 0 {
    println("{x}");
    n
}
println(f("s", 3) catch 0);
// Output:
// s
// 3
```

```tsootr compile_fail E0002
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int with Stdio fails A => 1;
```

```tsootr compile_fail E0002
fn f<T>(x: T) -> Int where T: Show with Stdio => 1;
```

```tsootr compile_fail E0002
fn f(n: Int) -> Int requires n > 0 with Stdio => 1;
```

```tsootr compile_fail E0002
fn f() -> Int with Stdio with Clock => 1;
```

### R0403 A body is a block or one expression `7d024926`

```tsootr
fn a() -> Int { 1 }
fn b() -> Int => 2;
trait T { fn c(self) -> Int; }
println(a() + b());
// Output: 3
```

```tsootr compile_fail E0002
fn a() -> Int => 2
fn b() -> Int => 1;
```

### R0404 A function without a body is declared elsewhere `93f06ca9`

```tsootr compile_fail E1903
fn a() -> Int;
```

```tsootr compile_fail E1903
struct P {}
impl P { fn a(self) -> Int; }
```

### R0405 A name means one function `1cbe529a`

```tsootr compile_fail E1210
fn a(n: Int) -> Int => n;
fn a(s: Str) -> Int => 1;
```

```tsootr compile_fail E1210
struct P {}
impl P { fn a(self) -> Int => 1; fn a(self, n: Int) -> Int => n; }
```

```tsootr compile_fail E1210
struct f {}
fn f() -> Int => 1;
```

### R0406 Functions can be declared inside functions `de39e41c`

```tsootr
fn outer(n: Int) -> Int {
    fn twice(k: Int) -> Int { fn add(a: Int, b: Int) -> Int => a + b; add(k, k) }
    twice(n) + 1
}
println(outer(4));
// Output: 9
```

```tsootr compile_fail E0124
fn outer() -> Int { fn inner() -> Int => 1; inner() }
fn other() -> Int => inner();
```

```tsootr compile_fail E0121
fn outer() -> Int { val n = inner(); fn inner() -> Int => 1; n }
```

```tsootr compile_fail E0121
fn outer() -> Int { { fn inner() -> Int => 1; } inner() }
```

```tsootr
fn labels() -> Str {
    fn label<T: Show>(own x: T, end: Str = "!") -> Str => "{x}{end}";
    label(1) + label("a", end: "?")
}
println(labels());
// Output: 1!a?
```

### R0464 No other declaration can be inside a function `b8dad9ac`

```tsootr compile_fail E0002
fn f() -> () { struct A { b: Int } }
```

```tsootr compile_fail E0002
fn f() -> () { @derive(Eq) enum E { X } }
```

```tsootr compile_fail E0002
fn f() -> () { trait T {} }
```

```tsootr compile_fail E0002
struct A;
fn f() -> () { impl A {} }
```

```tsootr compile_fail E0002
fn f() -> () { type T = Int; }
```

```tsootr compile_fail E0002
fn f() -> () { test "a" {} }
```

### R0407 A nested function doesn't see the variables around it `a459741d`

```tsootr compile_fail E0124
fn outer(n: Int) -> Int { fn add(x: Int) -> Int => x + n; add(1) }
```

```tsootr compile_fail E0124
fn outer<T>(own x: T) -> T { fn same(own y: T) -> T => y; same(x) }
```

```tsootr compile_fail E0124
struct S { n: Int }
impl S { fn f(self) -> Int { fn g(s: Self) -> Int => s.n; g(self) } }
```

## Recursion

### R0408 A function can call itself `7d942731`

Shown by the tests of R0409.

### R0409 With `@tailrec`, a call to itself is a jump `ad93da7e`

```tsootr
@tailrec
fn count(n: Int, own seen: List<Int>) -> Int {
    if n == 0 { return seen.len(); }
    mut more = seen;
    more.push(n);
    count(n - 1, more)
}

@tailrec
fn check_all(n: Int) -> () fails Error {
    if n > 0 { try check_all(n - 1); }
}

test "deep recursion" {
    expect(count(100_000, []) == 100_000);
    try check_all(100_000);
}
```

### R0410 A `@tailrec` call is the last thing that happens `69b264ea`

```tsootr compile_fail E0412
@tailrec
fn sum(n: Int) -> Int => if n == 0 { 0 } else { n + sum(n - 1) };
```

```tsootr
@tailrec
fn all_even(n: Int, xs: List<Int>) -> Bool => n == xs.len() || xs[n] % 2 == 0 && all_even(n + 1, xs);

test "the right side of `&&` and `||`" {
    val xs: List<Int> = (0..100_000).map(fn(n) => n * 2).collect();
    expect(all_even(0, xs));
}
```

Shown by the tests of R0409.

### R0411 The variables are destroyed before the jump `1b46c4a8`

```tsootr
struct D { n: Int }
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.n}"); } }
@tailrec
fn down(n: Int) -> () with Stdio {
    val d = D { n };
    println("in {d.n}");
    if n > 1 { down(n - 1); }
}
down(2);
// Output:
// in 2
// drop 2
// in 1
// drop 1
```

### R0412 The arguments of a `@tailrec` call outlive the jump `85f76a62`

```tsootr compile_fail E0412
@tailrec
fn borrows(xs: List<Int>) -> Int => if xs.len() > 9 { 1 } else { borrows([1]) };
```

### R0413 Where `@tailrec` stands `d7bceded`

```tsootr compile_fail E0412
@tailrec
fn once(n: Int) -> Int => n;
```

```tsootr compile_fail E0412
@tailrec
fn checked(n: Int) -> Int requires n >= 0 => if n == 0 { 0 } else { checked(n - 1) };
```

## Arguments

### R0414 Arguments without a name come first `aa3bb118`

```tsootr
fn f(a: Int, b: Int, c: Int) -> Int => a * 100 + b * 10 + c;
println("{f(1, 2, 3)} {f(1, c: 3, b: 2)} {f(c: 3, a: 1, b: 2)}");
// Output: 123 123 123
```

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val x = f(a: 1, 2);
```

### R0415 A variable can stand for the parameter with its name `c519c23f`

```tsootr
enum E { Big(size: Int, most: Int) }
fn g(a: Int, b: Int, c: Int = 9) -> Int => a * 100 + b * 10 + c;
val most = 3;
if E.Big(size: 2, most) is E.Big(x, y) { println("{x} {y}"); }
val (b, c) = (1, 3);
println("{g(a: 2, c, b)} {g(a: 2, b)}");
// Output:
// 2 3
// 213 219
```

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val other = 2;
val x = f(a: 1, other);
```

### R0416 Every parameter gets one argument `db29d67a`

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val x = f(1, 2, a: 3);
```

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val x = f(1);
```

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val x = f(1, 2, 3);
```

```tsootr compile_fail E0203
fn f(a: Int) -> Int => a;
val x = f(1, c: 3);
```

```tsootr compile_fail E0203
fn f(a: Int) -> Int => a;
val x = f(a: 1, a: 3);
```

### R0417 A parameter with a default can be left out `2efbca5b`

```tsootr
fn next(mut n: List<Int>) -> Int { n.push(0); n.len() }
fn tick() -> Int with Stdio { print("tick "); 5 }
fn f(a: Int, b: Int = tick()) -> Int with Stdio => a + b;
trait Greet { fn hi(self, name: Str = "you") -> Str; }
struct P {}
impl Greet for P { fn hi(self, name: Str) -> Str => "hi {name}"; }
println(f(1));
println(f(1, 2));
println(f(1));
println("{P {}.hi()} {P {}.hi("me")}");
// Output:
// tick 6
// 3
// tick 6
// hi you hi me
```

### R0418 A default is computed at each call `4e61e527`

Shown by the tests of R0417.

### R0419 The defaults of a trait's method stand in the trait `72c94680`

```tsootr compile_fail E0605
trait Greet { fn hi(self, name: Str) -> Str; }
struct P {}
impl Greet for P { fn hi(self, name: Str = "you") -> Str => "hi {name}"; }
```

```tsootr compile_fail E0605
trait T { fn f(self, n: Int) -> Int; }
struct A;
impl T for A { fn f(self, n: Int = 1) -> Int => n; }
```

Shown by the tests of R0417.

### R0420 A number or a `Bool` in a long call has a name `d5ec4a78`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### R0421 What can be called `12e7d32c`

```tsootr
struct Id(Int);
enum E { One(Int), Two }
fn f(n: Int) -> Int => n;
val g = f;
val i = Id(3);
println("{g(1)} {i.0} {E.One(2) is .One(2)} {some(2).map(Id) is some(_)}");
// Output: 1 3 true true
```

```tsootr compile_fail E0205
val n = 1;
val x = n(2);
```

```tsootr compile_fail E0205
struct P { a: Int }
val x = P(2);
```

```tsootr compile_fail E0205
enum E { One(Int), Two }
val x = E.Two(1);
```

```tsootr
fn make(n: Int) -> fn() -> Int => fn() => n;
println("{make(1)()} {[make(2)(), 3]}");
println(make(4)());
// Output:
// 1 [2, 3]
// 4
```

## `comptime` parameters

### R0422 A `comptime` parameter takes a value known during compilation `eba60cf4`

```tsootr
enum Mode { Up, Down }
struct Lim { n: Int }
struct Account {}
impl Account { val LIMIT: Int = 6; }
trait Lt { val LIMIT: Int; }
impl Lt for Account2 { val LIMIT: Int = 7; }
struct Account2 {}
val SIZE: Int = 4;
val LIM: Lim = Lim { n: 5 };
fn f(comptime n: Int) -> Int => n;
fn g(comptime n: Int) -> Int => f(n) + 1;
fn h(comptime m: Mode) -> Int => match m { Up => 1, Down => 2 };
fn sum(comptime a: [Int; 2]) -> Int => a[0] + a[1];
fn t<T: Lt>(x: T) -> Int => f(T.LIMIT);
fn all() -> List<Int> => [f(3), f(SIZE), f(LIM.n), f(Account.LIMIT), t(Account2 {}), g(8), h(.Down), sum([1, SIZE]), f(comptime SIZE * 2)];
fn long(comptime n: Int) -> Int { val a = [0; n]; a.len() }
println("{all()} {f(Int.MAX) == Int.MAX} {long(comptime comptime 6 - 2)}");
// Output: [3, 4, 5, 6, 7, 9, 2, 5, 8] true 4
```

```tsootr compile_fail E0410
fn f(comptime n: Int) -> Int => n;
fn g(n: Int) -> Int => f(n);
```

```tsootr compile_fail E0410
fn f(comptime n: Int) -> Int => n;
fn g() -> Int { val k = 3; f(k) }
```

```tsootr compile_fail E0410
fn f(comptime n: Int) -> Int => n;
fn one() -> Int => 1;
fn g() -> Int => f(one());
```

```tsootr
fn five() -> Int => 5;
fn a(x: Int, comptime n: Int = 3, comptime m: Mode = .Down) -> Int => if m is .Up { x + n } else { x - n };
fn b(comptime n: Int = SIZE, comptime m: Int = Account.LIMIT) -> Int => [0; n].len() * m;
fn c(comptime n: Int = comptime five() + SIZE, comptime ns: [Int; 2] = [-1, 2]) -> Int => n * ns[0];
println("{a(1)} {a(1, 2)} {a(1, m: .Up)} {b()} {b(m: 1)} {c()}");
// Output: -2 -1 4 24 4 -9
```

```tsootr compile_fail E0410
fn one() -> Int => 1;
fn f(comptime n: Int = one()) -> Int => n;
```

```tsootr compile_fail E0410
trait Lt { val LIMIT: Int; }
fn f<T: Lt>(x: T, comptime n: Int = T.LIMIT) -> Int => n;
fn g<T: Lt>(x: T) -> Int => f(x);
```

### R0423 The types of `comptime` parameters `7bde832b`

```tsootr
enum Mode { Up, Down }
fn f(comptime a: Int, comptime b: Bool, comptime c: Mode, comptime d: [Mode; 2]) -> Int => if b && c is .Up && d[1] is .Down { a } else { 0 };
println(f(3, true, .Up, [.Up, .Down]));
// Output: 3
```

```tsootr compile_fail E0411
fn f(comptime s: Str) -> Int => 1;
```

```tsootr compile_fail E0411
enum E { A(Int) }
fn f(comptime e: E) -> Int => 1;
```

```tsootr compile_fail E0411
fn f(comptime e: List<Int>) -> Int => 1;
```

### R0424 A `comptime` parameter has no convention `98d07fef`

```tsootr compile_fail E0002
fn f(comptime mut n: Int) -> Int => n;
```

```tsootr compile_fail E0002
fn f(own comptime n: Int) -> Int => n;
```

### R0425 A `comptime` parameter is a constant in the function `bb15509c`

```tsootr
fn zeros(comptime n: Int) -> [Int; n] => [0; n];
fn len<comptime N: Int>(a: [Int; N]) -> Int => N;
fn f(comptime n: Int) -> Int { val a: [Int; n] = [1; n]; len<n>(a) + len(a) }
println("{zeros(3)} {f(2)}");
// Output: [0, 0, 0] 4
```

### R0426 Each combination of `comptime` arguments has its own copy `9a42fa16`

Not testable: how often the compiler copies a function doesn't change what a program does.

### R0427 `comptime assert` is checked for each copy `e734a32a`

```tsootr
fn f(comptime n: Int) -> Int { comptime assert(n > 2, "too small"); n }
println(f(3));
// Output: 3
```

```tsootr compile_fail E1302
fn f(comptime n: Int) -> Int { comptime assert(n > 2, "too small"); n }
fn g() -> Int => f(3) + f(1);
```

## Closures

### R0428 The forms of a closure `bda89319`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
val f = fn(n: Int) -> Int fails A { if n == 0 { fail A {}; } n * 2 };
val g = fn(n: Int) => n + 1;
val h = fn(a: Int, b: Int) { a * b };
println("{f(2) catch 0} {f(0) catch -1} {g(1)} {h(2, 3)}");
// Output: 4 -1 2 6
```

### R0429 The full form writes what the closure gives `e286f603`

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
val f = fn(n: Int) -> Int { fail A {}; };
```

```tsootr compile_fail E0201
val f = fn(n: Int) -> Int { "a" };
```

```tsootr compile_fail E0218
val f = fn(n) -> Int { 1 };
```

```tsootr
fn apply(f: fn(Int) -> Int) -> Int => f(1);
println(apply(fn(n) -> Int { n + 1 }));
// Output: 2
```

### R0430 The short form infers its types `b7f27ddf`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn risky(n: Int) -> Int fails A { if n == 0 { fail A {}; } n }
val f: fn(Int) -> Int = fn(n) => n + 1;
val g = fn(n: Int) => try risky(n);
println("{f(1)} {g(0) catch 5} {[1, 2].map(fn(n) => "{n}!")}");
// Output: 2 5 [1!, 2!]
```

### R0431 The parameters of a closure have conventions `83004ada`

```tsootr
fn change(mut n: Int, f: fn(mut Int) -> ()) -> () { f(&n); }
fn give(own s: Str, f: fn(own Str) -> Str) -> Str => f(s);
mut n = 1;
change(&n, fn(mut v) { v += 4; });
change(&n, fn(v) { _ = v + 1; });
println("{n} {give("a", fn(own s) => s)} {give("b", fn(s) => s)}");
// Output: 5 a b
```

```tsootr compile_fail E0201
fn read(f: fn(Int) -> ()) -> () { f(1); }
read(fn(mut v) { v += 4; });
```

```tsootr compile_fail E0201
fn read(f: fn(Str) -> ()) -> () { f("a"); }
read(fn(own v) { _ = v; });
```

### R0432 A closure can leave out `own` `159391d1`

Shown by the tests of R0431.

### R0433 A closure without `mut` only reads `c16ed650`

```tsootr compile_fail E0120
fn change(mut n: Int, f: fn(mut Int) -> ()) -> () { f(&n); }
mut n = 1;
change(&n, fn(v) { v += 4; });
```

Shown by the tests of R0431.

### R0434 The parameter of a closure can be a pattern `61a83079`

```tsootr
fn each(mut xs: List<(Str, Int)>, f: fn(mut (Str, Int)) -> ()) -> () { for mut x in xs { f(&x); } }
mut xs = [("a", 1), ("b", 2)];
each(&xs, fn(mut (_, n)) { n *= 10; });
println("{xs.map(fn((k, v)) => "{k}{v}")}");
// Output: [a10, b20]
```

```tsootr compile_fail E0208
val f = [some(1)].map(fn(some(n)) => n);
```

### R0435 A closure uses the capabilities around it `187dd76e`

```tsootr
fn run(f: fn() -> ()) -> () { f(); }
fn main() -> () { run(fn() { println("printed"); }); }
// Output: printed
```

```tsootr compile_fail E1001
fn run(f: fn() -> ()) -> () { f(); }
fn quiet() -> () { run(fn() { println("printed"); }); }
```

```tsootr compile_fail E0002
val f = fn() -> () with Stdio { println("a"); };
```

```tsootr compile_fail E0002
val f = fn() with Stdio => println("a");
```

### R0436 `fn(` and `fn[` start a closure `ace5f424`

```tsootr
val k = 2;
val f = fn(n: Int) => n * 2;
val g = fn[k](n: Int) => n * k;
fn h(n: Int) -> Int => n * 3;
println("{f(1)} {g(2)} {h(1)} {(fn(n: Int) => n)(7)}");
// Output: 2 4 3 7
```

```tsootr
fn outer(n: Int) -> Int { fn twice(x: Int) -> Int => x * 2; twice(n) + 1 }
println(outer(3));
// Output: 7
```

## Captures

### R0437 Which closures escape `fee3a94f`

```tsootr
fn call(f: fn() -> ()) -> () { f(); }
mut n = 0;
call(fn() { n += 1; });
println(n);
// Output: 1
```

Shown by the tests of R0441.

### R0438 A closure that doesn't escape borrows `c0f75eca`

```tsootr
fn call(f: fn() -> ()) -> () { f(); f(); }
fn add(mut xs: List<Int>) -> () { xs.push(1); }
mut xs: List<Int> = [];
val s = "read";
call(fn() { add(&xs); _ = s.len(); });
println("{xs} {s}");
// Output: [1, 1] read
```

```tsootr compile_fail E0310
fn both(mut a: List<Int>, f: fn() -> ()) -> () { f(); }
mut xs = [1];
both(&xs, fn() { xs.push(1); });
```

```tsootr compile_fail E0310
fn two(f: fn() -> (), g: fn() -> ()) -> () { f(); g(); }
mut n = 0;
two(fn() { n += 1; }, fn() { _ = n; });
```

```tsootr
fn run(f: fn() -> ()) -> () { f(); }
fn take(own xs: List<Int>) -> Int => xs.len();
mut xs = [1];
run(fn() { run(fn() { xs.push(2); }); });
println(take(xs));
// Output: 2
```

### R0439 A closure that doesn't escape can change variables `85f0510c`

```tsootr
mut sum = 0;
[1, 2].iter().for_each(fn(x) { sum += x; });
println(sum);
// Output: 3
```

```tsootr compile_fail E0120
fn call(f: fn() -> ()) -> () { f(); }
val n = 0;
call(fn() { n += 1; });
```

Shown by the tests of R0437.

### R0440 An escaping closure takes its values `db5a4325`

```tsootr
fn make(own s: Str, n: Int) -> fn() -> Str => fn() => "{s}{n}";
mut n = 1;
val s = "a";
val f = fn() => n + 1;
n = 10;
val g = fn() => s.len();
println("{f()} {g()} {make("z", 5)()}");
// Output: 2 1 z5
```

```tsootr compile_fail E0302
val s = [1];
val f = fn() => s.len();
println(s);
println(f());
```

```tsootr
val t = "a";
val h = fn[t = t.copy()]() => t.len();
println("{t} {h()}");
// Output: a 1
```

### R0441 An escaping closure can't change variables around it `295c1f27`

```tsootr compile_fail E0305
fn f() -> fn() -> () { mut n = 0; fn() { n += 1; } }
```

```tsootr compile_fail E0305
mut n = 0;
val f = fn() { n += 1; };
f();
```

```tsootr compile_fail E0305
struct K { f: fn() -> () }
fn keep(own f: fn() -> ()) -> K => K { f };
fn g() -> () { mut n = 0; val k = keep(fn() { n += 1; }); }
```

### R0442 A capture list says what a closure takes `02dd955e`

```tsootr
val a = 1; val b = "b";
val f = fn[x = a + 1, b]() => "{x}{b}";
println(f());
// Output: 2b
```

```tsootr compile_fail E0124
val a = 1; val b = 2;
val f = fn[a]() => a + b;
```

```tsootr compile_fail E0302
val xs = [1];
val f = fn[xs]() => xs.len();
println(f() + xs.len());
```

```tsootr
val xs = [1];
val f = fn[xs = xs.copy()]() => xs.len();
println(f() + xs.len());
// Output: 2
```

### R0443 A capture list has each name once `80220db3`

```tsootr compile_fail E0123
val a = 1;
val f = fn[a, a = 2]() => a;
```

### R0444 A closure is `Send` when its captures are `2f7e7bb8`

```tsootr
val n = 1;
val f: fn() -> Int = fn() => n;
val t = scope { spawn { f() }.join() };
println(t);
// Output: 1
```

### R0445 Only a `Send` closure is kept `c601f47f`

```tsootr compile_fail E0902
fn make() -> fn() -> Int { val r = SharedPtr.new([1]); fn() => r.len() }
```

```tsootr compile_fail E0902
val r = SharedPtr.new([1, 2]);
val it = (0..2).map(fn(i) => r[i]);
```

### R0446 A closure is never `Copy` `59d65d6f`

```tsootr compile_fail E0204
val f: fn(Int) -> Int = fn(x) => x + 1;
val g = f.copy();
```

```tsootr
struct Act { run: fn(Int) -> Int }
val a = SharedPtr.new(Act { run: fn(x) => x + 1 }); val b = a.copy();
println("{(a.run)(1)} {(b.run)(2)}");
// Output: 2 3
```

## Closures in a chain

### R0447 What a chain is `ff4fe258`

Shown by the tests of R0448.

### R0448 When a chain is used up in place `3b124e9f`

```tsootr
val xs = ["a", "b", "a"];
println((0..xs.len()).filter(fn(i) => xs[i] == "a").map(fn(i) => "{i}{xs[i]}").collect());
println((0..3).skip(1).map(fn(i) => xs[i].copy()).next());
for i in (0..3).filter(fn(i) => xs[i] == "b") { println(i); }
println(xs.len());
// Output:
// [0a, 2a]
// some(b)
// 1
// 3
```

```tsootr
fn stop(own xs: List<Str>) -> Str {
    for i in ((0..xs.len()).filter(fn(i) => xs[i] != "a")) { return xs[i].copy(); }
    "none"
}
println(stop(["a", "b", "c"]));
// Output: b
```

### R0449 A chain can contain others `af67b1ca`

```tsootr
val xs = ["a", "b"]; val ys = [7, 8];
println((0..2).map(fn(i) => xs[i].copy()).zip((0..2).filter(fn(i) => ys[i] > 7)).collect());
println((0..1).chain((0..2).filter(fn(i) => ys[i] > 7)).map(fn(i) => xs[i].copy()).collect());
// Output:
// [(a, 1)]
// [a, b]
```

### R0450 A closure in such a chain borrows `e50e4440`

```tsootr
mut xs = ["a"];
val first = (0..1).map(fn(i) => xs[i].copy()).collect();
xs.push("b");
println("{first} {xs}");
// Output: [a] [a, b]
```

### R0451 The borrows last until the chain is used up `3bafd222`

```tsootr compile_fail E0310
mut xs = [1, 2];
for i in (0..2).filter(fn(i) => xs[i] > 0) { xs.push(i); }
```

```tsootr compile_fail E0310
mut xs = [1, 2];
val n = (0..2).filter(fn(i) => xs[i] > 0).fold(0, fn(a, i) { xs.push(i); a });
```

```tsootr compile_fail E0310
fn f(own xs: List<Str>) -> List<Str> {
    for i in (0..2).filter(fn(i) => xs[i] == "a") { return xs; }
    []
}
```

```tsootr compile_fail E0310
fn eat(own xs: List<Str>) -> Int => xs.len();
val xs = ["a"];
val n = (0..1).filter(fn(i) => xs[i] == "a").take(eat(xs)).count();
```

### R0452 A closure in a chain can't change variables around it `0d88d5c2`

```tsootr compile_fail E0305
mut n = 0;
val c = (0..2).filter(fn(i) { n += i; true }).count();
```

### R0453 In any other chain, the closures escape `c53bffee`

```tsootr compile_fail E0303
fn f(xs: List<Str>) -> Int { val it = (0..1).filter(fn(i) => xs[i] == "a"); it.count() }
```

```tsootr
fn size<I: Iterator>(own it: I) -> Int => it.count();
val xs = ["a"];
println(size((0..1).filter(fn(i) => xs[i] == "a")));
// Output: 1
```

```tsootr compile_fail E0302
fn size<I: Iterator>(own it: I) -> Int => it.count();
val xs = ["a"];
val n = size((0..1).filter(fn(i) => xs[i] == "a"));
println("{n} {xs}");
```

### R0454 A closure in a chain needs no `Send` `daffa7c1`

```tsootr
val r = SharedPtr.new([1, 2]);
println((0..2).map(fn(i) => r[i]).sum());
// Output: 3
```

### R0455 After `par()`, closures need `Send` `409f00b2`

Planned.

### R0456 An iterator can't replace the methods of `Iterator` `d7677b67`

```tsootr compile_fail E0605
struct Up { n: Int }
impl Iterator for Up {
    type Item = Int;
    fn next(mut self) -> Option<Int> => none;
    fn count(own self) -> Int => 7;
}
```

## Function types

### R0457 How a function type is written `d600fc40`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
type F = fn(mut List<Int>) -> ();
type G = fn(Str) -> Int fails A;
fn push(mut xs: List<Int>) -> () { xs.push(1); }
fn len(s: Str) -> Int fails A => s.len();
val f: F = push; val g: G = len;
mut xs = [0];
f(&xs);
println("{xs} {g("abc") catch 0}");
// Output: [0, 1] 3
```

```tsootr compile_fail E0002
fn f(g: fn(Int)) -> () {}
```

```tsootr compile_fail E1002
fn f(g: fn() -> () with Stdio) -> () { g(); }
```

### R0465 Behind a function type as a result, `with` belongs to the function `4063e791`

```tsootr
fn greeter(name: Str) -> fn() -> () with Stdio { println("made"); fn() => println("hi") }
fn twice() -> fn() -> fn() -> () with Stdio => fn() => fn() => println("deep");
fn main() -> () { greeter("Ada")(); twice()()(); }
// Output:
// made
// hi
// deep
```

```tsootr compile_fail E1002
fn f() -> List<fn() -> () with Stdio> => [];
```

### R0458 When a function fits a function type `c5345ae4`

```tsootr compile_fail E0201
fn len(s: Str) -> Int => s.len();
val f: fn(Int) -> Int = len;
```

```tsootr compile_fail E0201
fn len(s: Str) -> Int => s.len();
val f: fn(Str) -> Str = len;
```

Shown by the tests of R0460.

### R0459 The errors of a function fit the type `2fd94b29`

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad(s: Str) -> Int fails A => 1;
val f: fn(Str) -> Int = bad;
```

```tsootr
@derive(Error, Debug) @{ msg: "low" } struct Low {}
@derive(Error, Debug) @{ msg: "high" } struct High {}
fn either(n: Int) -> Int fails Low, High { if n == 0 { fail Low {} } if n == 1 { fail High {} } n }
fn high(n: Int) -> Int fails High { if n == 1 { fail High {} } n }
val wide: fn(Int) -> Int fails Error, Low = either;
val wider: fn(Int) -> Int fails Error, Low = high;
for i in 0..3 {
    println("{wide(i) catch { Low => -1, e => if "{e}" == "high" { -2 } else { -3 } }} {wider(i) catch { Low => -1, _ => -2 }}");
}
// Output:
// -1 0
// -2 -2
// 2 2
```

Shown by the tests of R0460.

### R0460 The conventions of a declared function `ed7cf993`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
struct Id(Int);
enum E { One(Str) }
fn len(s: Str) -> Int => s.len();
fn give(f: fn(own Str) -> Int) -> Int => f("abc");
fn lend(f: fn(mut Str) -> Int) -> Int { mut s = "ab"; f(&s) }
fn may(f: fn(Str) -> Int fails A) -> Int => f("a") catch 0;
fn tup(f: fn(own Int) -> Id) -> Int => f(4).0;
fn var(f: fn(own Str) -> E) -> Bool => f("x") is .One("x");
println("{give(len)} {lend(len)} {may(len)} {tup(Id)} {var(E.One)}");
// Output: 3 2 1 4 true
```

### R0461 When conventions match `79718b46`

```tsootr compile_fail E0201
fn take(own s: Str) -> Int => s.len();
val f: fn(Str) -> Int = take;
```

```tsootr compile_fail E0201
fn change(mut s: Str) -> Int => s.len();
val f: fn(Str) -> Int = change;
```

Shown by the tests of R0460.

### R0462 A function type can be generic over its errors `753c8ffb`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn call<T, U, E>(x: T, f: fn(T) -> U fails E) -> U fails E => try f(x);
fn bad(n: Int) -> Int fails A { fail A {}; }
println("{call(1, fn(n) => n + 1)} {call(1, bad) catch 9}");
// Output: 2 9
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn call<T, U, E>(x: T, f: fn(T) -> U fails E) -> U fails E => try f(x);
fn bad(n: Int) -> Int fails A { fail A {}; }
val x = call(1, bad);
```

### R0463 A function value has no names and no defaults `1e4d4ad4`

```tsootr
fn sum(a: Int, b: Int = 2) -> Int => a + b;
val f = sum;
println("{sum(1)} {f(1, 5)}");
// Output: 3 6
```

```tsootr compile_fail E0203
fn sum(a: Int, b: Int = 2) -> Int => a + b;
val f = sum;
println(f(1));
```

```tsootr compile_fail E0203
fn sum(a: Int, b: Int = 2) -> Int => a + b;
val f = sum;
println(f(a: 1, b: 2));
```
