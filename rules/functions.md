# Tests for the rules of [functions.md](https://github.com/tsootr/reference/blob/main/functions.md)

## Declarations

### 1. A function declaration writes the type of every parameter and the return type, -> () … `5b84f7e6`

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

### 2. The clauses after the return type come in this order, each at most once: fails E1, E2, … `bf01d019`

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

### 3. A body is a block { … }, or => expr; for a single expression. `0e95157d`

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

```tsootr compile_fail E1903
fn a() -> Int;
```

```tsootr compile_fail E1903
struct P {}
impl P { fn a(self) -> Int; }
```

### 4. One name in a scope denotes one function: there is no overloading. `9f58906b`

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

### 5. Functions may be declared inside other functions. `baadf44d`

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

### 6. Recursion is allowed. `f2fff74b`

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

```tsootr compile_fail E0412
@tailrec
fn sum(n: Int) -> Int => if n == 0 { 0 } else { n + sum(n - 1) };
```

```tsootr compile_fail E0412
@tailrec
fn borrows(xs: List<Int>) -> Int => if xs.len() > 9 { 1 } else { borrows([1]) };
```

## Arguments

### 1. Positional arguments come first, then named arguments (name: value) in any order. `e161d232`

```tsootr
fn f(a: Int, b: Int, c: Int) -> Int => a * 100 + b * 10 + c;
println("{f(1, 2, 3)} {f(1, c: 3, b: 2)} {f(c: 3, a: 1, b: 2)}");
// Output: 123 123 123
```

```tsootr
variant E { Big(size: Int, most: Int) }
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
val x = f(a: 1, 2);
```

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val other = 2;
val x = f(a: 1, other);
```

```tsootr compile_fail E0203
fn f(a: Int, b: Int) -> Int => a + b;
val x = f(1, 2, a: 3);
```

### 2. A parameter with a default value may be left out. `06796db7`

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

```tsootr compile_fail E0605
trait Greet { fn hi(self, name: Str) -> Str; }
struct P {}
impl Greet for P { fn hi(self, name: Str = "you") -> Str => "hi {name}"; }
```

### 3. An argument for a mut parameter is written &place, and an argument for any other … `975af4c5`

```tsootr
fn add(mut n: Int, by: Int) -> () { n += by; }
struct P { n: Int }
mut n = 1; mut p = P { n: 5 }; mut xs = [1, 2];
add(&n, 2); add(&p.n, by: 3); add(&xs[1], 4);
println("{n} {p.n} {xs}");
// Output: 3 8 [1, 6]
```

```tsootr compile_fail E0211
fn add(mut n: Int) -> () { n += 1; }
mut n = 1;
add(n);
```

```tsootr compile_fail E0211
fn show(n: Int) -> () {}
mut n = 1;
show(&n);
```

```tsootr compile_fail E0211
fn add(mut n: Int) -> () { n += 1; }
add(&5);
```

```tsootr compile_fail E0120
fn add(mut n: Int) -> () { n += 1; }
val n = 1;
add(&n);
```

### 4. The lint unnamed-literal-arg (on by default) warns about a positional Bool or literal … `08ec4d30`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 5. A missing argument, an argument too many, a name that isn't a parameter, and a parameter … `6c9b5af6`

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

### 6. Only a function, a value of a function type, a tuple struct or a variant with fields can … `9903ae59`

```tsootr
struct Id(Int);
variant E { One(Int), Two }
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
variant E { One(Int), Two }
val x = E.Two(1);
```

## `comptime` parameters

### 1. A parameter marked comptime takes a value known during compilation: a literal, a … `9d85aa5c`

```tsootr
variant Mode { Up, Down }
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

### 2. The type of a comptime parameter is Int, Bool, an enum without data, or a fixed-size … `f172d819`

```tsootr
variant Mode { Up, Down }
fn f(comptime a: Int, comptime b: Bool, comptime c: Mode, comptime d: [Mode; 2]) -> Int => if b && c is .Up && d[1] is .Down { a } else { 0 };
println(f(3, true, .Up, [.Up, .Down]));
// Output: 3
```

```tsootr compile_fail E0411
fn f(comptime s: Str) -> Int => 1;
```

```tsootr compile_fail E0411
variant E { A(Int) }
fn f(comptime e: E) -> Int => 1;
```

```tsootr compile_fail E0411
fn f(comptime e: List<Int>) -> Int => 1;
```

### 3. comptime takes the place of a convention: a parameter can't be both comptime and mut or … `15ac9ce9`

```tsootr compile_fail E0002
fn f(comptime mut n: Int) -> Int => n;
```

```tsootr compile_fail E0002
fn f(own comptime n: Int) -> Int => n;
```

### 4. Inside the function, a comptime parameter is a constant and may be used where a constant … `31f2ff00`

```tsootr
fn zeros(comptime n: Int) -> [Int; n] => [0; n];
fn len<comptime N: Int>(a: [Int; N]) -> Int => N;
fn f(comptime n: Int) -> Int { val a: [Int; n] = [1; n]; len<n>(a) + len(a) }
println("{zeros(3)} {f(2)}");
// Output: [0, 0, 0] 4
```

### 5. The compiler produces one copy of the function for each distinct combination of comptime … `f021642b`

Not testable: how often the compiler copies a function doesn't change what a program does. Its copies are tested by the rules around this one.

### 6. comptime assert(cond, msg) in the body is checked for each copy; a failure is a compile … `21d473a6`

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

### 1. A closure is written fn(params) -> R fails E { … } (full form) or fn(params) => expr … `ffd40fd1`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
val f = fn(n: Int) -> Int fails A { if n == 0 { fail A {}; } n * 2 };
val g = fn(n: Int) => n + 1;
val h = fn(a: Int, b: Int) { a * b };
println("{f(2) catch 0} {f(0) catch -1} {g(1)} {h(2, 3)}");
// Output: 4 -1 2 6
```

### 2. In the full form, every type is written as in a declaration; the fails clause is optional. `01e6f8a3`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn risky(n: Int) -> Int fails A { if n == 0 { fail A {}; } n }
val f: fn(Int) -> Int = fn(n) => n + 1;
val g = fn(n: Int) => try risky(n);
println("{f(1)} {g(0) catch 5} {[1, 2].map(fn(n) => "{n}!")}");
// Output: 2 5 [1!, 2!]
```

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

### 3. Parameters of a closure use the conventions of declarations: fn(mut v) => …, fn(own job) … `833bfac5`

```tsootr
fn change(mut n: Int, f: fn(mut Int) -> ()) -> () { f(&n); }
fn give(own s: Str, f: fn(own Str) -> Str) -> Str => f(s);
mut n = 1;
change(&n, fn(mut v) { v += 4; });
change(&n, fn(v) { _ = v + 1; });
println("{n} {give("a", fn(own s) => s)} {give("b", fn(s) => s)}");
// Output: 5 a b
```

```tsootr compile_fail E0120
fn change(mut n: Int, f: fn(mut Int) -> ()) -> () { f(&n); }
mut n = 1;
change(&n, fn(v) { v += 4; });
```

```tsootr compile_fail E0201
fn read(f: fn(Int) -> ()) -> () { f(1); }
read(fn(mut v) { v += 4; });
```

```tsootr compile_fail E0201
fn read(f: fn(Str) -> ()) -> () { f("a"); }
read(fn(own v) { _ = v; });
```

### 4. A parameter may be a pattern that matches every value (E0208): fn((key, value)) => …. `eb5fc3dd`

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

### 5. A closure has no with clause. `20096a76`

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

### 6. In expression position, fn( and fn start a closure; fn name starts a nested declaration. `2ae2eaa7`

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

```tsootr compile_fail E0124
fn outer(n: Int) -> Int { fn add(x: Int) -> Int => x + n; add(1) }
```

## Captures

### 1. A closure is *non-escaping* when it is passed directly as an argument to a parameter that … `4bb8ac97`

```tsootr
fn call(f: fn() -> ()) -> () { f(); }
mut n = 0;
call(fn() { n += 1; });
println(n);
// Output: 1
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

### 2. A non-escaping closure borrows the variables it uses: read-only, or exclusively when it … `e15177a6`

```tsootr
fn call(f: fn() -> ()) -> () { f(); f(); }
fn add(mut xs: List<Int>) -> () { xs.push(1); }
mut xs: List<Int> = [];
val s = "read";
call(fn() { add(&xs); _ = s.len(); });
println("{xs} {s}");
// Output: [1, 1] read
```

```tsootr compile_fail E0120
fn call(f: fn() -> ()) -> () { f(); }
val n = 0;
call(fn() { n += 1; });
```

```tsootr compile_fail E0310
fn both(mut a: List<Int>, f: fn() -> ()) -> () { f(); }
mut xs = [1];
both(&xs, fn() { xs.push(1); });
```

### 3. An escaping closure copies the values it uses whose types are copied implicitly and moves … `7343dbad`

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

### 4. A capture list fnname = expr, other replaces the inferred captures: each entry captures … `62f4dd18`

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

```tsootr compile_fail E0123
val a = 1;
val f = fn[a, a = 2]() => a;
```

### 5. A closure is Send when all its captures are Send. `e50ab2b8`

```tsootr
val n = 1;
val f: fn() -> Int = fn() => n;
val t = scope { spawn { f() }.join() };
println(t);
// Output: 1
```

```tsootr compile_fail E0902
fn make() -> fn() -> Int { val r = SharedPtr.new([1]); fn() => r.len() }
```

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

### 1. A *chain* is an iterator with adapters of Iterator called directly on it, one after … `85b0d28a`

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

### 2. A closure written as the argument of an adapter in such a chain borrows the variables it … `8fae7b0a`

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

```tsootr
mut xs = ["a"];
val first = (0..1).map(fn(i) => xs[i].copy()).collect();
xs.push("b");
println("{first} {xs}");
// Output: [a] [a, b]
```

### 3. Such a closure can't change variables of the enclosing function (E0305), because an … `3a978f4c`

```tsootr compile_fail E0305
mut n = 0;
val c = (0..2).filter(fn(i) { n += i; true }).count();
```

### 4. A chain written as the argument of zip or chain is a part of the chain around it. `96274c5b`

```tsootr
val xs = ["a", "b"]; val ys = [7, 8];
println((0..2).map(fn(i) => xs[i].copy()).zip((0..2).filter(fn(i) => ys[i] > 7)).collect());
println((0..1).chain((0..2).filter(fn(i) => ys[i] > 7)).map(fn(i) => xs[i].copy()).collect());
// Output:
// [(a, 1)]
// [a, b]
```

### 5. A chain that is stored in a variable, returned or given to another function isn't used up … `45533717`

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

### 6. The closures of a chain may use values that aren't Send, because no function value is … `346a9420`

```tsootr
val r = SharedPtr.new([1, 2]);
println((0..2).map(fn(i) => r[i]).sum());
// Output: 3
```

```tsootr compile_fail E0902
val r = SharedPtr.new([1, 2]);
val it = (0..2).map(fn(i) => r[i]);
```

### 7. An implementation of Iterator gives only Item and next. `521dae9c`

```tsootr compile_fail E0605
struct Up { n: Int }
impl Iterator for Up {
    type Item = Int;
    fn next(mut self) -> Option<Int> => none;
    fn count(own self) -> Int => 7;
}
```

## Function types

### 1. A function type is written fn(T1, T2) -> R, with the return type always present. `8cf71055`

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

### 2. A function or closure converts to a function type when its parameter conventions and … `12096f04`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
struct Id(Int);
variant E { One(Str) }
fn len(s: Str) -> Int => s.len();
fn give(f: fn(own Str) -> Int) -> Int => f("abc");
fn lend(f: fn(mut Str) -> Int) -> Int { mut s = "ab"; f(&s) }
fn may(f: fn(Str) -> Int fails A) -> Int => f("a") catch 0;
fn tup(f: fn(own Int) -> Id) -> Int => f(4).0;
fn var(f: fn(own Str) -> E) -> Bool => f("x") is .One("x");
println("{give(len)} {lend(len)} {may(len)} {tup(Id)} {var(E.One)}");
// Output: 3 2 1 4 true
```

```tsootr compile_fail E0201
fn take(own s: Str) -> Int => s.len();
val f: fn(Str) -> Int = take;
```

```tsootr compile_fail E0201
fn change(mut s: Str) -> Int => s.len();
val f: fn(Str) -> Int = change;
```

```tsootr compile_fail E0201
fn len(s: Str) -> Int => s.len();
val f: fn(Int) -> Int = len;
```

```tsootr compile_fail E0201
fn len(s: Str) -> Int => s.len();
val f: fn(Str) -> Str = len;
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad(s: Str) -> Int fails A => 1;
val f: fn(Str) -> Int = bad;
```

### 3. A parameter of function type may be generic over the error set, fn(T) -> U fails E; the … `90a7f92e`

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
