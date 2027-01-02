# Tests for the rules of [errors.md](https://github.com/tsootr/reference/blob/main/errors.md)

## Optional values

### 1. Option<T> is an enum with the variants some(T) and none. `ed776dfb`

```tsootr
fn f(o: Option<Int>) -> Int => match o { some(n) => n, none => 0 };
println("{f(some(2))} {f(none)}");
// Output: 2 0
```

```tsootr compile_fail E0202
fn f(o: Option<Int>) -> Int => match o { some(n) => n };
```

### 2. A value of type T converts to Option<T> where an Option<T> is expected, except as the … `47509816`

```tsootr
struct P { a: Option<Int> }
fn f(o: Option<Int>) -> Int => o ?? -1;
fn g() -> Option<Str> => "s";
mut x: Option<Int> = 3;
x = 4;
val p = P { a: 5 };
val l: List<Option<Int>> = [1, none];
println("{f(1)} {g() ?? ""} {x ?? 0} {p.a ?? 0} {l.len()}");
// Output: 1 s 4 5 2
```

```tsootr compile_fail E0201
fn f(mut o: Option<Int>) -> () { o = none; }
fn g() -> () { mut n = 1; f(&n); }
```

```tsootr compile_fail E0201
fn f(o: Option<Int>) -> Int => o;
```

```tsootr
fn text_or(s: Option<Str>) -> Str => s ?? "none";
fn shared_or(n: Option<SharedPtr<Int>>) -> SharedPtr<Int> => n ?? SharedPtr.new(0);
fn same(s: Option<Str>) -> Option<Str> => s;
fn text_of(own x: Str) -> Str => text_or(x);
fn shared_of(own x: SharedPtr<Int>) -> SharedPtr<Int> => shared_or(x);
fn same_of(own x: Str) -> Option<Str> => same(x);
val kept = SharedPtr.new(4);
val shared = shared_of(kept);
println("{text_of("a")} {same_of("b")} {shared} {shared.count()}");
discard(kept);
println("{shared.count()} {text_or(SharedPtr.new("c"))}");
// Output:
// a some(b) 4 2
// 1 c
```

### 3. a ?? b has the value of a when a is some, and evaluates b otherwise. `2a7245c9`

```tsootr
fn f(o: Option<Int>) -> Int { val n = o ?? return -1; n * 2 }
println("{some(1) ?? 2} {none ?? 2} {f(4)} {f(none)}");
// Output: 1 2 8 -1
```

```tsootr compile_fail E0201
val o = some(1);
val n = o ?? "a";
```

### 4. a?.f and a?.m() are none when a is none, and some of the field or result otherwise. `513e1a7a`

```tsootr
@derive(Copy) struct In { n: Int, o: Option<Int> }
impl In { fn twice(self) -> Int => self.n * 2; fn maybe(self) -> Option<Int> => self.o; }
@derive(Copy) struct Out { i: Option<In> }
fn f(o: Option<Out>) -> Str {
    val a: Option<Int> = o.copy()?.i?.n;
    val b: Option<Int> = o.copy()?.i?.twice();
    val c: Option<Int> = o.copy()?.i?.o;
    val d: Option<Int> = o.copy()?.i?.maybe();
    "{a:?} {b:?} {c:?} {d:?}"
}
println(f(Out { i: In { n: 2, o: 3 } }));
println(f(Out { i: In { n: 2, o: none } }));
println(f(Out { i: none }));
println(f(none));
// Output:
// some(2) some(4) some(3) some(3)
// some(2) some(4) none none
// none none none none
// none none none none
```

```tsootr
struct Loud { n: Int }
impl Drop for Loud with Stdio { fn drop(mut self) -> () { print("end{self.n} "); } }
struct P { x: Int }
impl P { fn add(self, y: Int) -> Int => self.x + y; }
fn loud(n: Int) -> Loud with Stdio => Loud { n };
fn maybe(n: Int) -> Option<P> => if n > 0 { some(P { x: n }) } else { none };
fn main() -> () with Stdio {
    for i in 0..2 {
        val p = maybe(i);
        println("{p?.add([loud(3)][0].n):?}");
        println("{maybe(i)?.add([loud(4), loud(5)][1].n + "ab{i}".len()) ?? -1}");
    }
    val q = maybe(1);
    println(isolate(fn() { _ = q?.add([loud(6).n][[1, 2][0]]); }).is_err());
}
// Output:
// none
// -1
// end3 some(4)
// end4 end5 9
// end6 true
```

### 5. In a function returning Option<U>, try a on an Option<T> yields the value, or returns … `127406fb`

```tsootr
fn f(o: Option<Int>) -> Option<Str> { val n = try o; "n{n}" }
println("{f(1):?} {f(none):?}");
// Output: some("n1") none
```

```tsootr compile_fail E0201
fn f(o: Option<Int>) -> Int { val n = try o; n }
```

## Failing functions

### 1. A function that can fail lists its error types in a fails clause. `7bc2a59e`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f(n: Int) -> Int fails A, B { if n == 0 { fail A {} } if n == 1 { fail B {} } n }
fn g(n: Int) -> Int fails B, A => try f(n);
val h: fn(Int) -> Int fails B, A = f;
for i in 0..3 { val a = g(i) catch { A => -1, B => -2 }; val b = h(i) catch 0; println(a + b); }
// Output:
// -1
// -2
// 4
```

### 2. The return type describes success only. `2265bf8b`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f(n: Int) -> () fails A { if n == 0 { fail A {} } }
fn g(n: Int) -> Int fails A { if n == 0 { fail A {} } n }
println("{Result.of(fn() => f(1)).is_ok()} {Result.of(fn() => f(0)).is_ok()} {Result.of(fn() => g(5)).is_ok()}");
// Output: true false true
```

### 3. fail e ends the function with the error e. `4648b066`

```tsootr
@derive(Error, Debug) @{ msg: "a{n}" } struct A { n: Int }
@derive(Error, Debug) @{ msg: "b{n}" } struct B { n: Int }
impl From<A> for B { fn from(own a: A) -> B => B { n: a.n + 10 }; }
fn f(n: Int) -> Int fails B { val x: Int = if n == 0 { fail A { n: 1 } } else { n }; if x == 1 { fail B { n: 2 } } x }
for i in 0..3 { println(f(i) catch { B { n } => n * 100 }); }
// Output:
// 1100
// 200
// 2
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> () fails B { fail A {}; }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
@derive(Error, Debug) @{ msg: "c" } struct C {}
impl From<A> for B { fn from(own a: A) -> B => B {}; }
impl From<A> for C { fn from(own a: A) -> C => C {}; }
fn f() -> () fails B, C { fail A {}; }
```

```tsootr
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn small() -> () fails Bad<UInt8>, Bad<Str> { fail Bad { value: 3 }; }
fn chosen() -> () fails Bad<Int>, Bad<UInt8> { fail Bad<UInt8> { value: 4 }; }
small() catch { Bad<UInt8> { value } => println(value), Bad<Str> { value } => println(value) };
chosen() catch { e => println("{e:?}") };
// Output:
// 3
// Bad { value: 4 }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn f() -> () fails Bad<Int>, Bad<UInt8> { fail Bad { value: 3 }; }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn f() -> () fails Bad<Str> { fail Bad { value: 3 }; }
```

### 4. fail .Variant(…) resolves the variant against the error set. `a8eabab0`

```tsootr
@derive(Error, Debug) variant A { @{ msg: "x" } X, @{ msg: "y{n}" } Y(n: Int), @{ msg: "z" } Z }
@derive(Error, Debug) variant B { @{ msg: "z" } Z, @{ msg: "w{0}" } W(Int) }
fn f(n: Int) -> () fails A, B { if n == 0 { fail .X; } if n == 1 { fail .Y(n: 4); } if n == 2 { fail .W(5); } fail A.Z; }
for i in 0..4 { f(i) catch e { print("{e} "); }; }
println("");
// Output: x y4 w5 z 
```

```tsootr compile_fail E0703
@derive(Error, Debug) variant A { @{ msg: "x" } X }
fn f() -> () fails A { fail .Q; }
```

```tsootr compile_fail E0703
@derive(Error, Debug) variant A { @{ msg: "x" } X }
@derive(Error, Debug) variant B { @{ msg: "x" } X }
fn f() -> () fails A, B { fail .X; }
```

### 5. A function without a fails clause can't fail. `bf3142e6`

```tsootr
fn f() -> Int => 1;
val g: fn() -> Int fails Never = f;
val r: Result<Int, Never> = Result.of(f);
println("{g()} {r.get()}");
// Output: 1 1
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int { fail A {} }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn g() -> Int fails A => 1;
fn f() -> Int => try g();
```

### 6. Adding a type to the fails clause of a pub function is a breaking change (cli: tsootr … `2284d763`

Planned: `tsootr semver` isn't built yet.

## Calling a failing function

### 1. A call whose error set isn't Never is marked with try or handled with catch. `f7bfa7a7`

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn g() -> Int fails A => 1;
fn f() -> Int fails A => g() + 1;
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn g() -> () fails A {}
g();
```

### 2. try expr yields the value of expr on success. `de1a5c2e`

```tsootr
@derive(Error, Debug) @{ msg: "a{n}" } struct A { n: Int }
@derive(Error, Debug) @{ msg: "b{n}" } struct B { n: Int }
impl From<A> for B { fn from(own a: A) -> B => B { n: a.n + 1 }; }
fn g(n: Int) -> Int fails A { if n == 0 { fail A { n: 7 } } n }
fn f(n: Int) -> Int fails B with Stdio { val x = try g(n); println("after"); x * 2 }
println("{f(2) catch 0} {f(0) catch { e => e.n }}");
// Output:
// after
// 4 8
```

### 3. Every error type of expr is in the caller's error set, or converts to exactly one of its … `7431b6d5`

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn g() -> Int fails A, B => 1;
fn f() -> Int fails A => try g();
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
@derive(Error, Debug) @{ msg: "c" } struct C {}
impl From<A> for B { fn from(own a: A) -> B => B {}; }
impl From<A> for C { fn from(own a: A) -> C => C {}; }
fn g() -> Int fails A => 1;
fn f() -> Int fails B, C => try g();
```

### 4. A failing call passed directly as an argument to expect_ok, expect_err, expect_eq, … `7d729a7a`

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct A {}
fn f(n: Int) -> Int fails A { if n == 0 { fail A {} } n }
test "captured" {
    expect_ok(f(1));
    expect_err(f(0), A {});
    expect_eq(f(2), ok(2));
    expect_ne(f(2), ok(3));
    expect_match(f(0), err(A {}));
}
```

## `catch`

### 1. expr catch default yields default when expr fails. `b1c811cb`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f(n: Int) -> Int fails A { if n == 0 { fail A {} } n }
fn dflt() -> Int with Stdio { println("default"); 9 }
println("{f(1) catch 5} {f(0) catch 5}");
println(f(1) catch dflt());
println(f(0) catch dflt());
// Output:
// 1 5
// 1
// default
// 9
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val x = f() catch "s";
```

### 2. expr catch e { block } binds the error to e. `b238840f`

```tsootr
@derive(Error, Debug) @{ msg: "a{n}" } struct A { n: Int }
fn f(n: Int) -> Int fails A { if n == 0 { fail A { n: 3 } } n }
fn g(n: Int) -> Int { val x = f(n) catch e { return e.n * 10; }; x + 1 }
println("{f(0) catch e { val k = e.n; k + 1 }} {g(0)} {g(1)}");
// Output: 4 30 2
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val x: Int = f() catch e { println("{e}"); };
```

### 3. expr catch { arms } matches the error against arms, like match. `3226e4f9`

```tsootr
@derive(Error, Debug) @{ msg: "low {missing}" } struct Low { missing: Int }
@derive(Error, Debug) @{ msg: "old" } struct Old {}
@derive(Error, Debug) variant Db { @{ msg: "nf" } NotFound, @{ msg: "gone {n}" } Gone(n: Int) }
fn f(n: Int) -> Str fails Low, Old, Db {
    if n == 0 { fail Low { missing: 4 }; }
    if n == 1 { fail Old {}; }
    if n == 2 { fail .NotFound; }
    if n == 3 { fail .Gone(n: 6); }
    "fine"
}
for i in 0..5 {
    val a = f(i) catch { Low { missing } => "low{missing}", .NotFound => "nf", e => "other {e}" };
    val b = f(i) catch { e @ Low => "is {e.missing}", Old => "old", .Gone(n) => "gone{n}", Db => "db" };
    println("{a}, {b}");
}
// Output:
// low4, is 4
// other old, old
// nf, db
// other gone 6, gone6
// fine, fine
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> Int fails A => 1;
val x = f() catch { A => 1, B {} => 2 };
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val x = f() catch { .Nope => 1, _ => 2 };
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails Error => 1;
val x = f() catch { A {} => 1, _ => 2 };
```

```tsootr
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn two(n: Int) -> () fails Bad<Int>, Bad<Str> { if n == 0 { fail Bad { value: 3 } } fail Bad { value: "ab" }; }
for i in 0..2 { two(i) catch { Bad<Str> { value } => println(value.len()), Bad<Int> { value } => println(value) }; }
fn one() -> () fails Bad<Int> { fail Bad { value: 7 }; }
one() catch { Bad { value } => println(value) };
// Output:
// 3
// 2
// 7
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn two(n: Int) -> () fails Bad<Int>, Bad<Str> { if n == 0 { fail Bad { value: 3 } } fail Bad { value: "ab" }; }
two(0) catch { Bad<Bool> { .. } => {}, _ => {} };
```

```tsootr compile_fail E0202
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn two(n: Int) -> () fails Bad<Int>, Bad<Str> { if n == 0 { fail Bad { value: 3 } } fail Bad { value: "ab" }; }
two(0) catch { Bad<Str> { value } => println(value) };
```

```tsootr compile_fail E0003
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> Int fails A, B => 1;
val x = f() catch { e if "{e}" == "a" => 1, _ => 2 };
```

### 4. The arms are exhaustive over the error set, and an arm that can never run is an error … `5e5402b2`

```tsootr compile_fail E0202
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> Int fails A, B => 1;
val x = f() catch { A => 1 };
```

```tsootr compile_fail E0202
@derive(Error, Debug) variant A { @{ msg: "x" } X, @{ msg: "y" } Y }
fn f() -> Int fails A => 1;
val x = f() catch { .X => 1 };
```

```tsootr compile_fail E0220
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val x = f() catch { A => 1, _ => 2 };
```

### 5. An arm may fail again, with an error of the enclosing function's error set. `720f749a`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f(n: Int) -> Int fails A { if n == 0 { fail A {} } n }
fn g(n: Int) -> Int fails B => f(n) catch { A => fail B {} };
println("{g(1) catch 0} {g(0) catch { e => "{e}".len() + 7 }}");
// Output: 1 8
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> Int fails A => 1;
fn g() -> Int fails A => f() catch { A => fail B {} };
```

### 6. expr catch {} ignores every error. `15c086d5`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> () fails A with Stdio { println("in"); fail A {}; }
f() catch {};
val u: () = f() catch {};
println("on");
// Output:
// in
// in
// on
```

```tsootr compile_fail E0202
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val x: Int = f() catch {};
```

### 7. A catch after an expression that can't fail never runs. `7e70e448`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`: the lint.

## Error polymorphism

### 1. A function type may carry a generic error set: f: fn(T) -> U fails E. `30e40d21`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn twice<T, E>(f: fn(Int) -> T fails E) -> T fails E { _ = try f(1); try f(2) }
fn g(n: Int) -> Int fails A { if n == 2 { fail A {} } n }
println("{twice(g) catch -1}");
// Output: -1
```

```tsootr compile_fail E0702
fn once<T, E>(f: fn(Int) -> T fails E) -> T => try f(1);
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

### 2. E is fixed by the argument at each call. `0a26d314`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn call<T, E>(f: fn() -> T fails E) -> T fails E => try f();
fn bad() -> Int fails A => 5;
val n = call(fn() => 3);
println("{n} {call(bad) catch 0}");
// Output: 3 5
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn call<T, E>(f: fn() -> T fails E) -> T fails E => try f();
fn bad() -> Int fails A => 5;
val n = call(bad);
```

### 3. A closure doesn't capture errors: its failures go to the code that calls it. `04faa1e5`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad(n: Int) -> Int fails A { if n > 1 { fail A {} } n }
fn f() -> Int fails A with Stdio {
    val g = fn(n: Int) => try bad(n);
    val x = g(2) catch 7;
    println("made {x}");
    try g(3)
}
println(f() catch -1);
// Output:
// made 7
// -1
```

## `Result`

### 1. Result<T, E> is an enum with the variants ok(T) and err(E), for storing an outcome as a … `b8c3146d`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
val rs: List<Result<Int, A>> = [ok(1), err(A {})];
for r in rs { println(match r { ok(n) => "ok{n}", err(e) => "err {e}" }); }
// Output:
// ok1
// err a
```

### 2. Result.of(fn() => f()) turns a failing call into a Result. `ee5a751e`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f(n: Int) -> Int fails A { if n == 0 { fail A {} } n }
val r: Result<Int, A> = Result.of(fn() => f(3));
val s = Result.of(fn() => f(0));
println("{r.get() catch 0} {s.get() catch 8}");
// Output: 3 8
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
val r: Result<Int, A> = ok(1);
val n = r.get();
```

### 3. When f can fail with several types of errors, E is their error set: Result<Int, … `46c6a9f9`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f(n: Int) -> Int fails A, B { if n == 0 { fail A {} } if n == 1 { fail B {} } n }
fn g(n: Int) -> Result<Int, A, B> => Result.of(fn() => f(n));
val made: Result<Int, A, B> = err(B {});
for i in 0..3 { print("{g(i).get() catch { A => -1, B => -2 }} "); }
println(made.is_err());
// Output: -1 -2 2 true
```

```tsootr compile_fail E0604
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f(r: Result<Int, A, Str>) -> () {}
```

### 4. An error set implements a trait when each of its types does, and when every method of the … `8fb11245`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
trait Rank { fn rank(self) -> Int; }
impl Rank for A { fn rank(self) -> Int => 1; }
impl Rank for B { fn rank(self) -> Int => 2; }
fn of<T: Rank>(x: T) -> Int => x.rank();
fn f(n: Int) -> Int fails A, B { if n == 0 { fail A {} } fail B {} }
for i in 0..2 { if Result.of(fn() => f(i)) is err(e) { println(of(e) * 10 + e.rank()); } }
// Output:
// 11
// 22
```

```tsootr compile_fail E0604
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
trait Rank { fn rank(self) -> Int; }
impl Rank for A { fn rank(self) -> Int => 1; }
fn of<T: Rank>(x: T) -> Int => x.rank();
fn f() -> Int fails A, B => 1;
if Result.of(fn() => f()) is err(e) { println(of(e)); }
```

```tsootr compile_fail E0604
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
trait Rank { val R: Int; fn rank(self) -> Int => 1; }
impl Rank for A { val R: Int = 1; }
impl Rank for B { val R: Int = 2; }
fn of<T: Rank>(x: T) -> Int => x.rank();
fn f() -> Int fails A, B => 1;
if Result.of(fn() => f()) is err(e) { println(of(e)); }
```

### 5. An error set also implements Eq when each of its types does. `be8aada0`

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct A { n: Int }
@derive(Error, Debug, Eq) @{ msg: "b" } struct B { n: Int }
fn f(n: Int) -> Int fails A, B { if n < 5 { fail A { n } } fail B { n } }
fn r(n: Int) -> Result<Int, A, B> => Result.of(fn() => f(n));
println("{r(1) == r(1)} {r(1) == r(2)} {r(1) == r(6)} {r(6) == r(6)}");
// Output: true false false true
```

## Error types

### 1. A type can be used in a fails clause when it implements Error (E0604). `56d36047`

```tsootr
struct A { n: Int }
impl Show for A { fn show(self) -> Str => "number {self.n}"; }
impl Debug for A { fn debug(self) -> Str => "A!"; }
impl Error for A {}
fn f() -> () fails A { fail A { n: 3 }; }
fn g<E>(own e: E) -> () fails E { fail e; }
f() catch e { println("{e} {e:?} {e.source() is none} {e.code()}"); };
g(A { n: 4 }) catch e { println("{e}"); };
// Output:
// number 3 A! true a
// number 4
```

```tsootr compile_fail E0604
struct A {}
fn f() -> () fails A {}
```

```tsootr compile_fail E0604
fn f() -> () fails Error { fail 5; }
```

```tsootr compile_fail E0604
fail "text";
```

```tsootr compile_fail E0604
val f = fn() => fail "text";
```

### 2. @derive(Error) implements Error, and Show with the message, from the attributes below. `56a9a4b1`

```tsootr
@derive(Error, Debug) @{ msg: "io {n}" } struct Io { n: Int }
@derive(Error, Debug) variant Load {
    @{ msg: "no {0}, {b:?}", code: "gone" } Missing(Str, b: Str),
    @{ msg: "can't read", source: cause } Read(cause: Io),
}
fn io() -> () fails Io { fail Io { n: 5 }; }
fn load(n: Int) -> () fails Load { if n == 0 { fail .Missing("x", b: "y"); } try io(); }
for i in 0..2 {
    load(i) catch e { println("{e} | {e.code()} | {if e.source() is some(s) { "{s} {s.code()}" } else { "-" }}"); };
}
// Output:
// no x, "y" | gone | -
// can't read | read | io 5 io
```

```tsootr compile_fail E0604
@derive(Error) @{ msg: "a" } struct A {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a {n + 1}" } struct A { n: Int }
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a", code: "c{n}" } struct A { n: Int }
```

```tsootr compile_fail E0604
struct N {}
@derive(Error) @{ msg: "a {n}" } struct A { n: N }
impl Debug for A { fn debug(self) -> Str => "A"; }
```

```tsootr compile_fail E0604
@derive(Error, Debug) @{ msg: "a", source: n } struct A { n: Int }
```

### 3. An unknown attribute, a missing required attribute or a value of the wrong type is an … `e6b7afc7`

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a", colour: "red" } struct A {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B { @source cause: A }
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ code: "a" } struct A {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: 5 } struct A {}
```

### 4. Error is also a type: fails Error accepts every error type, with a context chain and a … `43264eea`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f(n: Int) -> Int fails Error { if n == 0 { fail A {} } if n == 1 { fail B {} } n }
fn g(n: Int) -> Int fails Error => try f(n) context "reading {n}";
fn h(n: Int) -> Int fails Error => try g(n) context "starting";
fn chain(e: Error) -> Str {
    mut out = "{e}";
    mut next = e.source();
    while next is some(c) { out += " < {c}"; next = c.source(); }
    out
}
for i in 0..3 { println(match Result.of(fn() => h(i)) { ok(n) => "{n}", err(e) => chain(e) }); }
// Output:
// starting < reading 0 < a
// starting < reading 1 < b
// 2
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
fn g() -> Int fails A => try f() context "more";
```

```tsootr compile_fail E0201
fn g(o: Option<Int>) -> Option<Int> => some(try o context "more");
```

### 5. The lint pub-error-type warns about a pub function of a library that fails Error. `e887b847`

Tested by `a_library_names_its_errors` in `bootstrap/crates/driver/tests/cli.rs`.

## HTTP responses

### 1. @derive(Problem) implements IntoResponse for an error type, as an … `a438b491`

```tsootr
import std/net/http.{Problem, Request, Response, Router, TestClient};
@derive(Error, Problem, Debug)
variant Bad {
    @{ msg: "no order {id}", status: 404 } Missing(id: Int),
    @{ msg: "disk {0} broke" } Disk(Int),
}
@derive(Error, Problem, Debug) @{ msg: "stock is low", status: 409, code: "low" } struct Low {}
fn show(req: Request) -> Response fails Bad, Low {
    val id = req.param_int("id") catch 0;
    if id == 0 { fail Low {}; }
    if id == 1 { fail Bad.Disk(3); }
    fail Bad.Missing(id: id);
}
val app = TestClient.new(Router.new().get("/orders/:id", show)).with_header("X-Request-Id", "7f3a");
for path in ["/orders/7", "/orders/0", "/orders/1"] {
    val r = app.get(path);
    println("{r.status.code()} {r.headers.get("Content-Type") ?? ""}");
    println(r.text());
}
// Output:
// 404 application/problem+json
// {"type":"about:blank","title":"no order 7","status":404,"code":"missing","id":7}
// 409 application/problem+json
// {"type":"about:blank","title":"stock is low","status":409,"code":"low"}
// 500 application/problem+json
// {"type":"about:blank","title":"internal error","status":500,"code":"disk","request_id":"7f3a"}
```

### 2. The response's title is the message, code is code(), and type is the code appended to the … `0ea0d8a4`

```tsootr
import std/net/http.{Problem, Request, Response, Router, TestClient};
@derive(Error, Problem, Debug) @{ msg: "stock is low", status: 409, code: "low" } struct Low {}
fn show(req: Request) -> Response fails Low { fail Low {}; }
val plain = Router.new().get("/", show);
println(TestClient.new(plain).get("/").text());
val based = Router.new().get("/", show).problem_base("https://e.com/errors/");
println(TestClient.new(based).get("/").text());
// Output:
// {"type":"about:blank","title":"stock is low","status":409,"code":"low"}
// {"type":"https://e.com/errors/low","title":"stock is low","status":409,"code":"low"}
```

### 3. The other fields of the error become members of the JSON object, encoded as with … `44763a97`

```tsootr
import std/net/http.{Problem, Request, Response, Router, TestClient};
@derive(Error, Debug) @{ msg: "io" } struct Io {}
@derive(Error, Problem, Debug)
@{ msg: "rejected", status: 422, private: [secret], source: cause }
struct Rejected { field: Str, limit: Int, secret: Str, cause: Io }
fn show(req: Request) -> Response fails Rejected {
    fail Rejected { field: "name", limit: 5, secret: "x", cause: Io {} };
}
val app = TestClient.new(Router.new().get("/", show));
println(app.get("/").text());
// Output: {"type":"about:blank","title":"rejected","status":422,"code":"rejected","field":"name","limit":5}
```

### 4. For a status of 500 or above, the response holds only the title "internal error", the … `1920cc77`

```tsootr
import std/net/http.{Problem, Request, Response, Router, TestClient};
@derive(Error, Problem, Debug) @{ msg: "disk {number} broke", status: 503 } struct Disk { number: Int }
fn show(req: Request) -> Response fails Disk { fail Disk { number: 3 }; }
val app = TestClient.new(Router.new().get("/", show));
println(app.with_header("X-Request-Id", "7f3a").get("/").text());
// Without a usable id in the request, there is a new one each time.
val (a, b) = (app.get("/").text(), app.with_header("X-Request-Id", "no good").get("/").text());
println(a);
println(b);
// Output:
// {"type":"about:blank","title":"internal error","status":503,"code":"disk","request_id":"7f3a"}
// {"type":"about:blank","title":"internal error","status":503,"code":"disk","request_id":"00000000000000000000000000000001"}
// {"type":"about:blank","title":"internal error","status":503,"code":"disk","request_id":"00000000000000000000000000000002"}
```

## Panics

### 1. A panic ends the current task by unwinding: each active function is left in turn, running … `fac5cdcc`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn inner() -> () with Stdio { val d = D("inner"); defer println("defer inner"); panic("stop"); }
fn outer() -> () with Stdio { val d = D("outer"); defer println("defer outer"); inner(); println("never"); }
val r = isolate(fn() => outer());
println(r.is_err());
// Output:
// defer inner
// drop inner
// defer outer
// drop outer
// true
```

### 2. These panic: an index out of bounds, integer overflow, integer division by zero, … `d2e4a1a9`

```tsootr
val at = 2;
val small: Byte = [1, 2][0];
println("{[9, 3, 5, 7][at]} {["a", "b"][1]} {[[1, 2], [3]][1].len()} {small}");
test "outside" { expect_panics(fn() { _ = [1, 2][5]; }, "index 5 is out of bounds for length 2"); }
// Output: 5 b 1 1
```

```tsootr
fn idx(i: Int) -> Int { val xs = [1]; xs[i] }
fn add(a: UInt8) -> UInt8 => a + 1;
fn div(a: Int) -> Int => 1 / a;
fn half(n: Int) -> Int requires n > 1 => n / 2;
test "what panics" {
    expect_panics(fn() { _ = idx(1); });
    expect_panics(fn() { _ = add(255); });
    expect_panics(fn() { _ = div(0); });
    expect_panics(fn() { panic("x"); }, "x");
    expect_panics(fn() { unreachable(); });
    expect_panics(fn() { todo(); });
    expect_panics(fn() { assert(1 == 2); });
    expect_panics(fn() { _ = half(1); });
}
```

### 3. A panic propagates to the enclosing scope, which cancels the other tasks and re-raises it … `3cf6909c`

```tsootr
val r = isolate(fn() {
    scope {
        spawn { panic("task"); };
        spawn { sleep(60s); println("never"); };
    }
    println("never");
});
println(match r { ok(_) => "ok", err(p) => p.message });
// Output: task
```

### 4. A panic in main's task ends the process with exit status 101 (runtime). `f740bd4e`

Tested by `build_writes_a_program` in `bootstrap/crates/driver/tests/cli.rs`.
