# Tests for the rules about [built-in types](https://github.com/tsootr/lang/blob/main/docs/rules/22-built-in-types.md)

The rules `R22xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Types

### R2201 The number types `409b30e1`

```tsootr
val a: Int8 = -128; val b: UInt8 = 255; val c: Int16 = -32768; val d: UInt16 = 65535;
val e: Int32 = -2147483648; val f: UInt32 = 4294967295; val g: UInt = 18446744073709551615;
val h: Int128 = -170141183460469231731687303715884105728; val i: UInt128 = 340282366920938463463374607431768211455;
val j: Float32 = 0.1; val k: Float16 = 1.5; val l: BFloat16 = 1.5; val m: F8E4M3 = 1.5; val n: F8E5M2 = 1.5;
println("{a} {b} {c} {d} {e} {f} {Int.MIN} {Int.MAX} {g}");
println("{h} {i}");
println("{j} {k} {l} {m} {n}");
// Output:
// -128 255 -32768 65535 -2147483648 4294967295 -9223372036854775808 9223372036854775807 18446744073709551615
// -170141183460469231731687303715884105728 340282366920938463463374607431768211455
// 0.1 1.5 1.5 1.5 1.5
```

```tsootr compile_fail E0219
val a: UInt8 = 256;
```

### R2202 Three types have a second name `d7016368`

```tsootr
val a: Int64 = 5; val b: Int = a;
val c: UInt64 = 6; val d: UInt = c;
val e: Byte = 7; val f: UInt8 = e;
println("{b} {d} {f}");
// Output: 5 6 7
```

### R2203 The other simple types `371c0ca9`

```tsootr
val c: Char = '🎉'; val d: Duration = 1s; val u: () = ();
val empty: Option<Never> = none;
println("{true} {c} {d / 1ns} {u} {empty is none}");
// Output: true 🎉 1000000000.0 () true
```

### R2204 There is no short form for `Option` `965ee6d5`

```tsootr compile_fail E0002
val x: Int? = 5;
```

### R2205 `Result` isn't plain `d529b17b`

```tsootr compile_fail E0302
val r: Result<Int, Int> = ok(1);
val a = r;
println(r is ok(1));
```

### R2206 The prelude needs no import `f1774a1e`

```tsootr
test "without an import" { val p: Path = "a/b"; expect_eq([1, 2].map(fn(n) => max(n, 2)), [2, 2]); expect_eq("{p}", "a/b"); }
```

### R2207 Only the standard library declares built-in items `e3c2c593`

```tsootr compile_fail E1901
@builtin pub struct Int;
```

### R2208 How a built-in item is declared `d33be8ba`

Not testable: only the standard library contains such declarations, and every program uses them.

## Functions that never return

### R2209 `panic`, `todo` and `unreachable` have the type `Never` `c5d85363`

```tsootr
fn half(n: Int) -> Int => if n % 2 == 0 { n / 2 } else { unreachable("odd") };
fn later() -> Int => todo("soon");
println(half(4));
test "they panic" {
    expect_panics(fn() { _ = half(3); }, "odd");
    expect_panics(fn() { _ = later(); }, "soon");
    expect_panics(fn() { panic("stop"); }, "stop");
    expect_panics(fn() { todo(); });
    expect_panics(fn() { unreachable(); });
}
// Output: 2
```

### R2210 A release build warns about `todo` `0e9dc16f`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

### R2211 `assert` panics when its condition is false `9894ccdc`

```tsootr
assert(1 < 2);
test "it panics" {
    expect_panics(fn() { assert(1 > 2, "too small"); }, "too small");
    expect_panics(fn() { assert(1 > 2); });
}
```

## Core traits

### R2212 The traits that the language uses `88b9452d`

```tsootr
struct Text(Str);
impl TryFrom<Int> for Text { type Error = Bad; fn try_from(own n: Int) -> Text fails Bad { if n < 0 { fail Bad {}; } Text("{n}") } }
impl Parse for Text { type Error = Bad; fn parse(s: Str) -> Text fails Bad => Text(s); }
impl Contains<Char> for Text { fn contains(self, c: Char) -> Bool => self.0.contains(c); }
@derive(Error, Debug) @{ msg: "bad" } struct Bad {}
val a = Text.try_from(5) catch { Bad {} => Text("none") };
val b = Text.try_from(-5) catch { Bad {} => Text("none") };
val c = "abc".parse<Text>() catch { Bad {} => Text("none") };
println("{a.0} {b.0} {c.0} {'b' in c}");
// Output: 5 none abc true
```

```tsootr compile_fail E0605
struct A;
impl Show for A {}
```

### R2213 Some traits require others `83582a73`

```tsootr compile_fail E0604
struct A(Int);
impl Hash for A { fn hash(self, mut h: Hasher) -> () {} }
```

### R2214 Equal values have equal hashes `5247385c`

Not testable: it is a duty of the program, which the compiler can't check.

### R2215 What the simple types implement `fca0936f`

```tsootr
fn all<T: Eq + Ord + Hash + Show + Debug + Plain + Default>(x: T) -> Str => "{T.default()}{x == x}";
fn number<T: Add<Output = T> + Sub + Mul + Div + Rem + Ord + Copy + Default>(x: T) -> Bool => x + x > x;
fn minus<T: Neg + Debug>(x: T) -> Str => "{-x:?}";
val b: UInt8 = 3; val f: Float32 = 1.5;
println("{all(1)} {all(b)} {all(true)} {all(1s)}");
println("{number(1)} {number(b)} {number(f)} {minus(4)} {minus(f)} {minus(2s)}");
// Output:
// 0true 0true falsetrue 0strue
// true true true -4 -1.5 -2s
```

```tsootr compile_fail E0604
fn minus<T: Neg>(x: T) -> () {}
val b: UInt8 = 3;
minus(b);
```

```tsootr compile_fail E0604
val b: UInt8 = 3;
println(-b);
```

```tsootr compile_fail E0604
println(true + false);
```

### R2216 A tuple or an array implements what its items do `946a64f9`

```tsootr
fn full<T: Eq + Ord + Hash + Show + Debug + Copy + Default>(x: T) -> Str => "{T.default()} {x} {x == x.copy()}";
val a: [Int; 2] = [1, 2];
println("{full(a)} {full((1, "a"))} {(1, 5) < (2, 0)}");
// Output: [0, 0] [1, 2] true (0, ) (1, a) true true
```

```tsootr compile_fail E0604
struct No;
println((1, No) == (1, No));
```

```tsootr compile_fail E0604
struct No;
val a: [No; 1] = [No];
println("{a:?}");
```

### R2217 `Never` implements every trait `ee7e5f9a`

```tsootr
fn all<T: Eq + Ord + Hash + Show + Debug + Copy + Default + Plain>(x: Option<T>) -> Bool => x is none;
val x: Option<Never> = none;
println(all(x));
// Output: true
```

## How values are shown

### R2218 `"{x}"` uses `Show`, and `"{x:?}"` uses `Debug` `12b22a37`

```tsootr compile_fail E0604
struct User { name: Str }
println("{User { name: "Ada" }:?}");
```

```tsootr
struct A;
impl Show for A { fn show(self) -> Str => "for users"; }
impl Debug for A { fn debug(self) -> Str => "for us"; }
println("{A}, {A:?}");
// Output: for users, for us
```

### R2219 How the values of the prelude are shown `5a7974f7`

```tsootr
val f: Float32 = 0.1;
val none_yet: Map<Str, Int> = [:];
val o: Option<Str> = some("x"); val r: Result<Int, Str> = err("e");
println("{42} {-7} {2.0} {1e-9} {0.1 + 0.2} {f} {true}");
println("{'a'} {'a':?} {"b"} {"b":?} {1500ms} {250ms} {123m} {()} {():?}");
println("{["a"]} {["a"]:?} {["k": "v"]} {["k": "v"]:?} {none_yet} {Set.of(["a"])} {Set.of(["a"]):?}");
println("{(1, "a")} {(1, "a"):?} {o} {o:?} {r} {r:?}");
// Output:
// 42 -7 2.0 1e-9 0.30000000000000004 0.1 true
// a 'a' b "b" 1.5s 250ms 2h3m () ()
// [a] ["a"] [k: v] ["k": "v"] [:] {a} {"a"}
// (1, a) (1, "a") some(x) some("x") err(e) err("e")
```

### R2220 `Debug` escapes what a reader can't see `9129c3fc`

```tsootr
println("{"a\n\t\r\0\\\u{1b}\u{7f}\u{85}é🎉'":?}");
println("{'\'':?} {'"':?} {"\"":?}");
// Output:
// "a\n\t\r\0\\\u{1b}\u{7f}\u{85}é🎉'"
// '\'' '"' "\""
```

### R2221 A secret is shown as `***` `861ce710`

Planned.

## Derives

### R2222 `@derive` writes an implementation `5f1caf19`

Shown by the tests of R2223 to R2232.

### R2223 The derived `Debug` of a struct `95057cbc`

```tsootr
@derive(Debug) struct User { name: Str, age: Int }
@derive(Debug) struct Pair(Int, Str);
@derive(Debug) struct Empty {}
@derive(Debug) struct Unit;
@derive(Debug) struct Zed { z: Int, a: Int = 2, type: Bool }
println("{User { age: 36, name: "Ada" }:?}");
println("{Pair(1, "a"):?}");
println("{Empty {}:?} {Unit {}:?}");
println("{Zed { type: true, z: 1 }:?}");
// Output:
// User { name: "Ada", age: 36 }
// Pair(1, "a")
// Empty {} Unit {}
// Zed { z: 1, a: 2, type: true }
```

### R2224 The derived `Debug` of an enum `da0f849c`

```tsootr
@derive(Debug) enum Shape { Dot, Circle(r: Int), Rect(Int, Int), Named(name: Str, at: (Int, Int)) }
println("{Shape.Dot:?}");
println("{Shape.Circle(r: 2):?}");
println("{Shape.Rect(3, 4):?}");
println("{Shape.Named(name: "a", at: (1, 2)):?}");
// Output:
// Dot
// Circle(r: 2)
// Rect(3, 4)
// Named(name: "a", at: (1, 2))
```

```tsootr
@derive(Debug, Show, Eq, Ord, Hash, Copy) enum Nothing {}
val a: Option<Nothing> = none;
println("{a:?} {a}");
// Output: none none
```

### R2225 Values inside use their own `Debug` `ab5faa63`

```tsootr
@derive(Debug) struct CreateUser { email: Str, admin: Bool }
@derive(Debug) enum UserCommand { Create(CreateUser), Remove }
@derive(Debug) enum Command { User(UserCommand) }
val email = "ada@example.com";
println("{Command.User(.Create(CreateUser { email: email, admin: true })):?}");
// Output: User(Create(CreateUser { email: "ada@example.com", admin: true }))
```

```tsootr
struct Money { cents: Int }
impl Show for Money { fn show(self) -> Str => "shown"; }
impl Debug for Money { fn debug(self) -> Str => "<{self.cents}>"; }
@derive(Debug) struct Order { price: Money, all: List<Money>, note: Option<Str>, sign: Char }
println("{Order { price: Money { cents: 5 }, all: [Money { cents: 6 }], note: some("a\nb"), sign: 'x' }:?}");
// Output: Order { price: <5>, all: [<6>], note: some("a\nb"), sign: 'x' }
```

```tsootr
@derive(Debug, Eq, Copy) enum Tree { Leaf, Node(SinglePtr<Tree>, Int, SinglePtr<Tree>) }
val t = Tree.Node(SinglePtr.new(.Leaf), 1, SinglePtr.new(.Node(SinglePtr.new(.Leaf), 2, SinglePtr.new(.Leaf))));
println("{t:?} {t == t.copy()}");
// Output: Node(Leaf, 1, Node(Leaf, 2, Leaf)) true
```

### R2226 `Show` is derived only for an enum without data `078e4efd`

```tsootr
@derive(Show) enum Level { Info, Warn }
println("{Level.Info} {Level.Warn} {Level.Info.show().len()}");
// Output: Info Warn 4
```

```tsootr compile_fail E0603
@derive(Show) enum Shape { Dot, Circle(r: Int) }
```

```tsootr compile_fail E0603
@derive(Show) struct Money { cents: Int }
```

```tsootr compile_fail E0603
@derive(Show) struct Empty {}
```

```tsootr
@derive(Show) enum Kind<T> { A, B }
println("{Kind<Int>.A}");
// Output: A
```

### R2227 Every field implements the derived trait `f95d3be2`

```tsootr compile_fail E0604
struct No {}
@derive(Eq) struct A { n: Int, no: No }
```

```tsootr compile_fail E0604
@derive(Eq) struct No {}
@derive(Eq, Ord) struct A { no: No }
```

```tsootr compile_fail E0604
@derive(Eq, Hash) struct A { x: Float }
```

```tsootr compile_fail E0604
struct No {}
@derive(Debug) enum A { X, Y(No) }
```

```tsootr compile_fail E0604
struct No {}
@derive(Copy) struct A { all: List<No> }
```

```tsootr compile_fail E0604
struct No {}
@derive(Default) struct A { no: No }
```

Shown by the tests of R2228.

### R2228 A derived `Default` uses the default of a field `3dbc36e8`

```tsootr
@derive(Eq, Ord, Hash, Debug, Copy) struct A { n: Int, s: Str }
@derive(Default, Debug) struct D { n: Int, s: Str, many: List<Int>, o: Option<Int>, b: Bool }
struct No { n: Int }
@derive(Default) struct Given { no: No = No { n: 7 }, n: Int }
val a = A { n: 1, s: "a" };
println(a == a.copy());
println(a < A { n: 1, s: "b" });
println(a < A { n: 0, s: "b" });
println("{D.default():?}");
println(Given.default().no.n + Given.default().n);
// Output:
// true
// true
// false
// D { n: 0, s: "", many: [], o: none, b: false }
// 7
```

### R2229 A derived `Default` of an enum `db3ee64f`

```tsootr
@derive(Default, Debug) enum Mode { Custom(Int), Fast, Slow }
@derive(Default, Debug) struct Conf { mode: Mode, n: Int }
println("{Mode.default():?} {Conf.default():?}");
// Output: Fast Conf { mode: Fast, n: 0 }
```

```tsootr compile_fail E0604
@derive(Default) enum Mode { Custom(Int), Named(name: Str) }
```

```tsootr compile_fail E0604
@derive(Default) enum Nothing {}
```

```tsootr compile_fail E0604
struct No {}
@derive(Default) enum Maybe<T> { Nope, Yes(T) }
fn made<T: Default>() -> T => T.default();
val a: Maybe<No> = made();
```

### R2230 A derive doesn't bring the traits that it requires `e5d3c18a`

```tsootr
struct A { n: Int, note: Str }
impl Eq for A { fn eq(self, other: Self) -> Bool => self.n == other.n; }
@derive(Eq, Ord) struct B(Int);
@derive(Hash) struct C(Int);
impl Eq for C { fn eq(self, other: Self) -> Bool => self.0 == other.0; }
@derive(Error) @{ msg: "no" } struct No {}
impl Debug for No { fn debug(self) -> Str => "by hand"; }
println(B(1) < B(2));
mut seen = Set.of([C(1), C(1), C(2)]);
println(seen.len());
println("{No {}} {No {}:?}");
// Output:
// true
// 2
// no by hand
```

```tsootr compile_fail E0604
@derive(Ord) struct A { n: Int }
```

```tsootr compile_fail E0604
@derive(Hash) struct A { n: Int }
```

```tsootr compile_fail E0604
@derive(Error) @{ msg: "no" } struct A {}
```

### R2231 A generic type has a derived trait when its arguments have it `a9c5182d`

```tsootr
@derive(Eq, Debug, Copy) struct Pair<T> { a: T, b: T }
struct No { n: Int }
@derive(Eq, Debug, Default) struct Row<comptime N: Int> { all: [Int; N] }
val p = Pair { a: 1, b: 2 };
println(p == p.copy());
println("{p:?}");
val no = Pair { a: No { n: 1 }, b: No { n: 2 } };
println(no.a.n + no.b.n);
val row = Row { all: [1, 2, 3] };
println("{row:?} {row == Row { all: [1, 2, 4] }} {Row<2>.default():?}");
// Output:
// true
// Pair { a: 1, b: 2 }
// 3
// Row { all: [1, 2, 3] } false Row { all: [0, 0] }
```

```tsootr compile_fail E0604
@derive(Eq) struct Pair<T> { a: T, b: T }
struct No {}
println(Pair { a: No {}, b: No {} } == Pair { a: No {}, b: No {} });
```

```tsootr compile_fail E0604
struct No {}
@derive(Eq) struct Id<T> { n: Int }
println(Id<No> { n: 1 } == Id<No> { n: 1 });
```

```tsootr
struct Heavy { all: List<Int> }
@derive(Plain) struct Id<T> { n: Int }
val a = Id<Heavy> { n: 1 };
val b = a;
println(a.n + b.n);
// Output: 2
```

```tsootr
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn f() -> () fails Bad<Int> { fail Bad { value: 3 }; }
f() catch { e => println("{e} {e:?}") };
// Output: bad 3 Bad { value: 3 }
```

```tsootr compile_fail E0604
@derive(Debug) struct No {}
@derive(Error, Debug) @{ msg: "bad" } struct Bad<T> { value: T }
fn f() -> () fails Bad<No> { fail Bad { value: No {} }; }
```

```tsootr compile_fail E0604
@derive(Show) enum No { A }
@derive(Error, Debug) @{ msg: "bad" } struct Bad<T> { value: T }
fn f() -> () fails Bad<No> { fail Bad { value: No.A }; }
```

### R2232 A field of an associated type needs a bound `5e9e01a8`

```tsootr compile_fail E0604
@derive(Debug) struct Next<I: Iterator> { item: Option<I.Item> }
```

```tsootr
@derive(Debug) struct Next<I: Iterator> where I.Item: Debug { item: Option<I.Item> }
```
