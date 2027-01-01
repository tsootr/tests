# Tests for the rules about [errors](https://github.com/tsootr/lang/blob/main/docs/rules/07-errors.md)

The rules `R07xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Optional values

### R0701 An `Option` has a value or none `eccacd64`

```tsootr
fn f(o: Option<Int>) -> Int => match o { some(n) => n, none => 0 };
println("{f(some(2))} {f(none)}");
// Output: 2 0
```

```tsootr compile_fail E0202
fn f(o: Option<Int>) -> Int => match o { some(n) => n };
```

### R0702 A value becomes an `Option` where one is expected `af4afe12`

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

### R0703 `a ?? b` gives a value for `none` `59c975f1`

```tsootr
fn f(o: Option<Int>) -> Int { val n = o ?? return -1; n * 2 }
println("{some(1) ?? 2} {none ?? 2} {f(4)} {f(none)}");
// Output: 1 2 8 -1
```

```tsootr compile_fail E0201
val o = some(1);
val n = o ?? "a";
```

### R0704 `a?.f` reads through an `Option` `6845c36e`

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

### R0705 `?.` never nests an `Option` `cdd25e28`

```tsootr compile_fail E0201
struct In { n: Option<Int> }
fn f(i: Option<In>) -> Bool => i?.n is some(some(_));
```

Shown by the tests of R0704.

### R0706 `try` on an `Option` returns `none` `f408ad88`

```tsootr
fn f(o: Option<Int>) -> Option<Str> { val n = try o; "n{n}" }
println("{f(1):?} {f(none):?}");
// Output: some("n1") none
```

```tsootr compile_fail E0201
fn f(o: Option<Int>) -> Int { val n = try o; n }
```

```tsootr compile_fail E0201
val o = some(1);
val f = fn() => try o;
```

## Failing functions

### R0707 A function lists its errors in `fails` `8385502b`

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

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> () fails A, B, A {}
```

```tsootr
@derive(Error, Debug) @{ msg: "c" } struct C {}
fn two<E, F>(f: fn() -> () fails E, g: fn() -> () fails F) -> () fails E, F { try f(); try g(); }
fn c() -> () fails C { fail C {}; }
println(Result.of(fn() => two(c, c)).is_err());
// Output: true
```

### R0708 The return type describes success only `20723a8d`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f(n: Int) -> () fails A { if n == 0 { fail A {} } }
fn g(n: Int) -> Int fails A { if n == 0 { fail A {} } n }
println("{Result.of(fn() => f(1)).is_ok()} {Result.of(fn() => f(0)).is_ok()} {Result.of(fn() => g(5)).is_ok()}");
// Output: true false true
```

### R0709 `fail e` ends the function with an error `2410c6e4`

Shown by the tests of R0710.

### R0710 An error is in the error set, or converts to one type of it `106b6be3`

```tsootr
@derive(Error, Debug) @{ msg: "no {n}" } struct No { n: Int }
fn small(n: Int) -> Int fails No { if n > 1 { fail No { n }; } n }
println("{small(1) catch 0} {small(2) catch { e => e.n * 100 }}");
// Output: 1 200
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f() -> Int fails No { fail 1; }
```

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

```tsootr
@derive(Error, Debug) @{ msg: "p" } struct P {}
@derive(Error, Debug) @{ msg: "q" } struct Q {}
fn value(own r: Result<Int, P, Q>) -> Int fails P, Q => match r { ok(n) => n, err(e) => fail e };
println(value(err(Q {})) catch { P => 1, Q => 2 });
// Output: 2
```

### R0711 The error set decides the open type arguments of an error `ec0e94c3`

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

### R0712 `fail .Variant` finds the enum in the error set `9b580b6b`

```tsootr
@derive(Error, Debug) enum A { @{ msg: "x" } X, @{ msg: "y{n}" } Y(n: Int), @{ msg: "z" } Z }
@derive(Error, Debug) enum B { @{ msg: "z" } Z, @{ msg: "w{0}" } W(Int) }
fn f(n: Int) -> () fails A, B { if n == 0 { fail .X; } if n == 1 { fail .Y(n: 4); } if n == 2 { fail .W(5); } fail A.Z; }
for i in 0..4 { f(i) catch e { print("{e} "); }; }
println("");
// Output: x y4 w5 z 
```

```tsootr compile_fail E0703
@derive(Error, Debug) enum A { @{ msg: "x" } X }
fn f() -> () fails A { fail .Q; }
```

```tsootr compile_fail E0703
@derive(Error, Debug) enum A { @{ msg: "x" } X }
@derive(Error, Debug) enum B { @{ msg: "x" } X }
fn f() -> () fails A, B { fail .X; }
```

### R0713 A function without `fails` can't fail `627d7e1f`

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

### R0714 A new type in `fails` of a `pub` function breaks its users `120f928f`

Planned.

## Calling a failing function

### R0715 A call that can fail is marked `202331a0`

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

### R0716 `try` passes the error on `24a98bff`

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

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
fn g() -> Int { val x = { try f() } catch 2; x }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn g() -> Int fails A => 1;
fn f(n: Int = try g()) -> Int fails A => n;
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
struct S { n: Int = fail A {} }
```

```tsootr
fn first(l: List<Option<Int>>) -> Option<Str> { if try l.get(0) is some(n) { some("{n}") } else { some("-") } }
println("{first([some(4)]):?} {first([none]):?} {first([]):?}");
// Output: some("4") some("-") none
```

The lint is tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### R0717 An assertion about a result takes a failing call `9e3a7f5b`

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct First {}
fn fails_at(n: Int) -> Int fails First { if n == 0 { fail First {} } n }
test "captured" {
    expect_ok(fails_at(1));
    expect_err(fails_at(0), First {});
    expect_eq(fails_at(2), ok(2));
    expect_ne(fails_at(2), ok(3));
    expect_match(fails_at(0), err(First {}));
}
```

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

```tsootr compile_fail E0701
fn fails_or_not(n: Int) -> Int fails Utf8Error => n;
test "only the argument itself" { expect_ok(ok(fails_or_not(1))); }
```

### R0718 A closure passes no error to the function around it `a2a67625`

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

### R0719 A function that takes a failing function passes its errors on `aacfa71c`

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

### R0720 The argument decides whether such a call can fail `822d9ebe`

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

## `catch`

### R0721 `e catch default` gives a value for an error `3752e3de`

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

### R0722 `e catch name { … }` names the error `88a93379`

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

```tsootr
@derive(Error, Debug) @{ msg: "p" } struct P {}
@derive(Error, Debug) @{ msg: "q" } struct Q {}
fn two(n: Int) -> () fails P, Q { if n == 0 { fail P {} } fail Q {}; }
fn shown(e: Error) -> Str => "an error: {e}";
for i in 0..2 { two(i) catch e { println(shown(e)); }; }
// Output:
// an error: p
// an error: q
```

### R0723 `e catch { … }` matches the error `0f5e038d`

Shown by the tests of R0724.

### R0724 What an arm of `catch` can name `b398e031`

```tsootr
@derive(Error, Debug) @{ msg: "low {missing}" } struct Low { missing: Int }
@derive(Error, Debug) @{ msg: "old" } struct Old {}
@derive(Error, Debug) enum Db { @{ msg: "nf" } NotFound, @{ msg: "gone {n}" } Gone(n: Int) }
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

```tsootr
import std/math/stats;
import std/math/stats.{EmptyInput as Nothing};
val none_given: List<Float> = [];
println(stats.mean(none_given) catch { stats.EmptyInput => 1.0 });
println(stats.mean(none_given) catch { stats.EmptyInput {} => 2.0 });
println(stats.mean(none_given) catch { Nothing => 3.0 });
// Output:
// 1.0
// 2.0
// 3.0
```

### R0725 `Error` hides which error it holds `dc6d144d`

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails Error => 1;
val x = f() catch { A {} => 1, _ => 2 };
```

### R0726 The arms of `catch` cover every error `55f26b87`

```tsootr compile_fail E0202
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn two(n: Int) -> () fails Bad<Int>, Bad<Str> { if n == 0 { fail Bad { value: 3 } } fail Bad { value: "ab" }; }
two(0) catch { Bad<Str> { value } => println(value) };
```

```tsootr compile_fail E0202
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> Int fails A, B => 1;
val x = f() catch { A => 1 };
```

```tsootr compile_fail E0202
@derive(Error, Debug) enum A { @{ msg: "x" } X, @{ msg: "y" } Y }
fn f() -> Int fails A => 1;
val x = f() catch { .X => 1 };
```

### R0727 An arm of `catch` that can never run is an error `8eb78ade`

```tsootr compile_fail E0220
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val x = f() catch { A => 1, _ => 2 };
```

```tsootr compile_fail E0220
@derive(Error, Debug) @{ msg: "b" } struct B { n: Int }
fn f() -> Int fails B => 1;
val x = f() catch { B { n: 1 } | B { n: 1 } => 1, _ => 2 };
```

### R0728 No guard on a name for errors of several types `8569f085`

```tsootr compile_fail E0003
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B {}
fn f() -> Int fails A, B => 1;
val x = f() catch { e if "{e}" == "a" => 1, _ => 2 };
```

### R0729 An arm of `catch` can fail again `0a156e83`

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

### R0763 If there is never a value, the handler says the type `194dadec`

```tsootr
@derive(Error, Debug) @{ msg: "off" } struct Off {}
fn serve(n: Int) -> Never fails Off { loop { if n > 0 { fail Off {}; } } }
val code = serve(1) catch 3;
println(code + 1);
timeout(1ms) { loop { sleep(1ms); } } catch { TimedOut => println("late") };
// Output:
// 4
// late
```

```tsootr compile_fail E0201
@derive(Error, Debug) @{ msg: "off" } struct Off {}
fn serve() -> Never fails Off { fail Off {}; }
val code: Str = serve() catch 3;
```

### R0730 `e catch {}` ignores every error `cf2a1f88`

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

### R0731 A `catch` that nothing needs is reported `9e56e864`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`: the lint.

## `Result`

### R0732 A `Result` stores a success or a failure `1f2e8387`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
val rs: List<Result<Int, A>> = [ok(1), err(A {})];
for r in rs { println(match r { ok(n) => "ok{n}", err(e) => "err {e}" }); }
// Output:
// ok1
// err a
```

### R0733 `Result.of(f)` calls `f` and stores what happened `ca167d71`

```tsootr
fn double(n: Int) -> Int => n * 2;
val r = Result.of(fn() => double(4));
println(r.is_ok());
// Output: true
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
val r = Result.of(fn() { val g = fn() => f(); 1 });
```

Shown by the tests of R0734.

### R0734 `r.get()` is a failing call again `75569928`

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

### R0735 A `Result` can have several types of errors `6e22a7c4`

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

### R0736 An error set has the traits that all its types have `df11f0ca`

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

### R0737 An error set can be compared when its types can `3f9b26af`

```tsootr
@derive(Error, Debug, Eq) @{ msg: "a" } struct A { n: Int }
@derive(Error, Debug, Eq) @{ msg: "b" } struct B { n: Int }
fn f(n: Int) -> Int fails A, B { if n < 5 { fail A { n } } fail B { n } }
fn r(n: Int) -> Result<Int, A, B> => Result.of(fn() => f(n));
println("{r(1) == r(1)} {r(1) == r(2)} {r(1) == r(6)} {r(6) == r(6)}");
// Output: true false false true
```

## Error types

### R0738 A type in `fails` implements `Error` `11b39c4c`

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

### R0739 `fail` and `try` give only errors `3e753a1e`

```tsootr compile_fail E0604
fn f() -> () fails Error { fail 5; }
```

```tsootr compile_fail E0604
fail "text";
```

```tsootr compile_fail E0604
val f = fn() => fail "text";
```

### R0740 What an error can say `795172be`

```tsootr
@derive(Debug) enum Db { NoRow, Closed }
impl Show for Db { fn show(self) -> Str => "database"; }
impl Error for Db {}
println("{Db.NoRow.code()} {Db.Closed.code()}");
// Output: no_row closed
```

Shown by the tests of R0738, R0741.

### R0741 `@derive(Error)` writes `Error` and `Show` from attributes `99ed17cb`

```tsootr
@derive(Error, Debug) @{ msg: "io {n}" } struct Io { n: Int }
@derive(Error, Debug) enum Load {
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

```tsootr
@derive(Error, Debug) @{ msg: "net" } struct Net {}
@derive(Error, Debug) @{ msg: "fetch {0}", source: 0 } struct Fetch(Net);
fn fetch() -> () fails Fetch { fail Net {}; }
fetch() catch e { println(e); };
// Output: fetch net
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "io" } struct Io {}
@derive(Error, Debug) @{ msg: "load", source: cause } struct Load { cause: Io, n: Int }
fn f() -> () fails Load { fail Io {}; }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "io" } struct Io {}
@derive(Error, Debug) enum Load { @{ msg: "a", source: 0 } A(Io), @{ msg: "b", source: 0 } B(Io) }
fn f() -> () fails Load { fail Io {}; }
```

### R0742 `@derive(Error)` doesn't write `Debug` `561250d7`

```tsootr compile_fail E0604
@derive(Error) @{ msg: "a" } struct A {}
```

### R0743 `msg` shows only fields `ad5619b2`

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a {n + 1}" } struct A { n: Int }
```

### R0744 A field in `msg` can be shown `8e1287d2`

```tsootr compile_fail E0604
struct N {}
@derive(Error) @{ msg: "a {n}" } struct A { n: N }
impl Debug for A { fn debug(self) -> Str => "A"; }
```

Shown by the tests of R0741.

### R0745 `code` is a text without values `643dcbf7`

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a", code: "c{n}" } struct A { n: Int }
```

Shown by the tests of R0741.

### R0746 The field of `source` is an error itself `0682a258`

```tsootr compile_fail E0604
@derive(Error, Debug) @{ msg: "a", source: n } struct A { n: Int }
```

### R0747 The attributes of an error stand on the struct or the variant `c4bba374`

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a" } struct A {}
@derive(Error, Debug) @{ msg: "b" } struct B { @source cause: A }
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a" } enum E { @{ msg: "b" } X }
```

### R0748 The attributes of an error are checked `3bd3595d`

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: "a", colour: "red" } struct A {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ code: "a" } struct A {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @{ msg: 5 } struct A {}
```

### R0749 `fails Error` accepts every error `92245980`

Shown by the tests of R0750.

### R0750 `context` says what the program was doing `121f52cf`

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

```tsootr
@derive(Error, Debug) @{ msg: "low" } struct Low {}
fn read(n: Int) -> Int fails Low { if n == 0 { fail Low {}; } n }
fn name(n: Int) -> Str fails Low { if n == 1 { fail Low {}; } "file {n}" }
fn open(n: Int, m: Int) -> Int fails Error => (try read(n) context "opening {name(m)}") catch 7;
for m in 0..2 { println(match Result.of(fn() => open(0, m)) { ok(n) => "{n}", err(e) => "{e}" }); }
// Output:
// opening file 0
// 7
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails Error => fail A {};
fn g() -> Int fails Error => try f() context "after {f()}";
```

### R0751 `context` needs `Error` as the only error `1ce26a4a`

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f() -> Int fails A => 1;
fn g() -> Int fails A => try f() context "more";
```

### R0752 `context` isn't for an `Option` `3f2125d9`

```tsootr compile_fail E0201
fn g(o: Option<Int>) -> Option<Int> => some(try o context "more");
```

### R0753 A library names its errors `f75a3817`

Tested by `a_library_names_its_errors` in `bootstrap/crates/driver/tests/cli.rs`.

## Errors as HTTP responses

### R0754 `@derive(Problem)` makes a response of an error `4a8f0d11`

```tsootr
import std/http.{Problem, Request, Response, Router, TestClient};
@derive(Error, Problem, Debug)
enum Bad {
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

### R0755 What a problem contains `8f23f1ab`

```tsootr
import std/http.{Problem, Request, Response, Router, TestClient};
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

Shown by the tests of R0754.

### R0756 A problem leaves out what is private `af890133`

```tsootr
import std/http.{Problem, Request, Response, Router, TestClient};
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

### R0757 A problem of the server says nothing about it `952f2d59`

```tsootr
import std/http.{Problem, Request, Response, Router, TestClient};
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

Shown by the tests of R0754.

## Panics

### R0758 A panic leaves every function of its task `2ef46324`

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

### R0759 What panics `ce0881d5`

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

### R0760 A panic in a task leaves its `scope` `5fbfbe11`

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

### R0761 `isolate` stops a panic `edf772ec`

```tsootr
val fine = isolate(fn() => 5);
val stopped = isolate(fn() -> Int { panic("no") });
println("{fine is ok(5)} {match stopped { ok(_) => "", err(p) => p.message }}");
// Output: true no
```

### R0762 A panic in `main` ends the process `89c449ec`

Tested by `build_writes_a_program` in `bootstrap/crates/driver/tests/cli.rs`.
