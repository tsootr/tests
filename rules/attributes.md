# Tests for the rules about [compile-time code and attributes](https://github.com/tsootr/lang/blob/main/docs/rules/13-compile-time.md)

The rules `R13xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## `comptime`

### R1301 `comptime e` is evaluated during compilation `aef59429`

```tsootr
val TABLE: List<Int> = squares(4);
fn squares(n: Int) -> List<Int> { mut out: List<Int> = []; for i in 0..n { out.push(i * i); } out }
fn times(comptime n: Int, x: Int) -> Int => (comptime { val twice = n * 2; twice }) * x;
fn room<comptime K: Int>(xs: [Int; K]) -> Int => comptime K + 1;
test "names of the module, parameters and own names" {
    expect_eq(TABLE, [0, 1, 4, 9]);
    expect_eq(times(3, 5), 30);
    expect_eq(room([1, 2]), 3);
    expect_eq(comptime squares(3).len(), 3);
}
```

```tsootr compile_fail E0207
fn f() -> Int { comptime { return 1; } }
```

```tsootr compile_fail E0207
fn f() -> () { loop { comptime { break; }; } }
```

### R1302 What compile-time code can name `c276d7b5`

```tsootr compile_fail E0410
fn f(n: Int) -> Int => comptime n + 1;
```

Shown by the tests of R1301.

### R1303 Any function without capabilities can run during compilation `b7e11bac`

```tsootr
fn pure(n: Int) -> Int => n * 7;
val SEVEN = pure(1);
test "both ways" { expect_eq(pure(1), SEVEN); }
```

```tsootr compile_fail E1001
fn loud() -> Int with Stdio { println("x"); 1 }
val LOUD = loud();
fn main() -> () { println(LOUD); }
```

```tsootr compile_fail E1001
comptime fn loud() -> Int with Stdio { 1 }
```

```tsootr compile_fail E1001
fn f() -> Int => comptime { println("x"); 1 };
```

### R1304 `comptime.embed_file` puts a file into the program `2d80e973`

```tsootr compile_fail E1309
val TEXT: Str = comptime.embed_file("no such file.txt");
fn main() -> () { println(TEXT); }
```

```tsootr compile_fail E1309
fn f(path: Str) -> Str => comptime.embed_file(path);
```

```tsootr compile_fail E0204
fn main() -> () { val x: Str = comptime.embed_text("a.txt"); }
```

Tested by `embed` in `bootstrap/crates/driver/tests/modules.rs`.

### R1305 Compile-time code has a budget of steps `00cb4130`

```tsootr compile_fail E1303
fn forever() -> Int { mut n = 0; loop { n = (n + 1) % 7; } }
val NEVER = forever();
fn main() -> () { println(NEVER); }
```

```tsootr compile_fail E1303
val LONG = "ab".repeat(100000000000);
fn main() -> () { println(LONG); }
```

```tsootr compile_fail E1303
fn doubled() -> Str { mut s = "ab"; loop { s += "{s}"; if s.len() < 0 { break; } } s }
val LONG = doubled();
fn main() -> () { println(LONG); }
```

### R1306 `comptime assert` is checked during compilation `1bf9e7ff`

```tsootr
fn first(comptime n: Int) -> Int { comptime assert(n > 0, "N must be positive"); n }
comptime assert(1 + 1 == 2, "maths");
println(first(3));
// Output: 3
```

```tsootr compile_fail E1302
fn first(comptime n: Int) -> Int { comptime assert(n > 0, "N must be positive"); n }
fn main() -> () { println(first(0)); }
```

### R1307 `if comptime` compiles one branch `2d087cac`

```tsootr
fn word(comptime b: Bool) -> Str => if comptime b { "yes" } else { "no" };
fn at(comptime n: Int) -> Int {
    if comptime n > 0 { comptime assert(n > 0, "never for 0"); n } else { -1 }
}
test "one branch" { expect_eq(word(true) + word(false), "yesno"); expect_eq(at(0), -1); }
```

### R1308 Both branches of `if comptime` are checked `ca85688c`

```tsootr compile_fail E0201
fn word(comptime b: Bool) -> Str => if comptime b { "yes" } else { 1 };
```

### R1309 A panic during compilation is an error `b51b6cab`

```tsootr compile_fail E1302
fn half(n: Int) -> Int { if n % 2 == 1 { panic("odd") } n / 2 }
val HALF = half(3);
fn main() -> () { println(HALF); }
```

```tsootr compile_fail E1302
fn main() -> () { println(comptime try "x".parse<Int>()); }
```

```tsootr compile_fail E1302
val BAD = try "x".parse<Int>();
fn main() -> () { println(BAD); }
```

```tsootr
val PARSED = try "80".parse<Int>();
fn parsed() -> Int => PARSED;
test "an error that doesn't happen" { expect_eq(parsed() + comptime try "1".parse<Int>(), 81); }
```

### R1310 A constant can't change `cc19719a`

```tsootr compile_fail E0120
val COUNT = 1;
fn main() -> () { COUNT = 2; }
```

### R1311 What a constant can't contain `d65108b2`

```tsootr compile_fail E1304
val SHARED = SharedPtr.new(1);
fn main() -> () { println(SHARED); }
```

```tsootr compile_fail E1304
struct Noisy {}
impl Drop for Noisy { fn drop(mut self) -> () {} }
val NOISY = Noisy {};
fn main() -> () { _ = NOISY; }
```

```tsootr compile_fail E1304
fn main() -> () { val c: CheckedPtr<Int> = comptime CheckedPtr.new(1); _ = c; }
```

```tsootr compile_fail E1304
val KIND: Type = Int;
fn main() -> () { _ = KIND; }
```

### R1312 A constant isn't too deep `b58885da`

```tsootr compile_fail E1304
struct Node { inside: List<Node> }
fn chain(n: Int) -> Node {
    mut a = Node { inside: [] };
    for _ in 0..n { a = Node { inside: [a] }; }
    a
}
val DEEP = chain(2000);
fn main() -> () { _ = DEEP.inside.len(); }
```

### R1313 A `comptime fn` runs only during compilation `edcdad4e`

```tsootr
comptime fn twice(n: Int) -> Int => n * 2;
comptime fn four(n: Int) -> Int => twice(twice(n));
val FOUR = four(1);
test "during compilation" { expect_eq(FOUR + comptime twice(3), 10); }
```

```tsootr compile_fail E1307
comptime fn twice(n: Int) -> Int => n * 2;
fn main() -> () { println(twice(2)); }
```

### R1314 A constant doesn't need itself `e7b1809b`

```tsootr compile_fail E1305
fn first(comptime n: Int) -> Int { comptime assert(n > first(0), "too small"); n }
fn main() -> () { println(first(1)); }
```

```tsootr compile_fail E1305
val A = B + 1;
val B = A + 1;
fn main() -> () { println(A); }
```

```tsootr compile_fail E1305
val C: Int = next();
fn next() -> Int => C + 1;
fn main() -> () { println(C); }
```

### R1315 `comptime` expressions aren't too deep `6dfc3f30`

```tsootr
fn deep(comptime n: Int) -> Int { if comptime n == 0 { 0 } else { 1 + deep(comptime deep(comptime (n - 1))) } }
println(deep(50));
// Output: 50
```

```tsootr
fn down(comptime n: Int) -> Int { if comptime n == 0 { 0 } else { 1 + down(comptime (n - 1)) } }
println(down(50));
// Output: 50
```

## Reflection

### R1316 The name of a type is a value of `Type` `1a9d71c8`

```tsootr
struct User { id: Int }
trait Named {}
comptime fn name_of(t: Type) -> Str => "{t} {t.kind():?}";
comptime fn of_copy<T>() -> Str => name_of(T);
println(comptime [name_of(User), name_of(Int), name_of(List<Str>), name_of(Named)]);
println(comptime of_copy<User>());
// Output:
// [User Struct, Int Primitive, List<Str> Struct, Named Trait]
// User Struct
```

```tsootr compile_fail E0201
comptime fn name_of(t: Type) -> Str => t.name();
fn main() -> () { println(comptime name_of(List)); }
```

### R1317 Types are values only during compilation `1bc375cc`

```tsootr compile_fail E1307
struct User { id: Int }
fn main() -> () { val t: Type = User; println(t.name()); }
```

```tsootr compile_fail E1307
fn fields(t: Type) -> Int => t.fields().len();
fn main() -> () { val f = fields; }
```

```tsootr compile_fail E1307
struct User { id: Int }
fn count(t: Type) -> Int => t.fields().len();
fn main() -> () { println(count(User)); }
```

### R1318 What a `Type` can tell `b0b3727d`

```tsootr
trait Drawn {}
@open @derive(Debug)
pub struct P2<T> { x: T, y: T }
impl Drawn for P2<Int> {}
enum Dir { Up, Down(n: Int) }
comptime fn kinds() -> List<TypeKind> => [kind(P2<Int>), kind(Dir), kind(Drawn), kind(Bool), kind(Duration)];
struct Mixed { a: (Int, Str), b: [Int; 2], c: fn(Int) -> Int }
comptime fn of_fields(t: Type) -> List<TypeKind> => t.fields().map(fn(f) => f.ty.kind());
comptime fn kind(t: Type) -> TypeKind => t.kind();
comptime fn about(t: Type) -> Str => "{t} {t.name()} {t.fields().len()} {t.variants().len()} {t.args()} {t.package()} {t.attributes()} {t.implements(Drawn)}";
comptime fn same(a: Type, b: Type) -> Bool => a == b;
println(comptime kinds());
println(comptime of_fields(Mixed));
println(comptime about(P2<Int>));
println(comptime about(P2<Str>));
println(comptime about(Dir));
println(comptime [same(P2<Int>, P2<Int>), same(P2<Int>, P2<Str>)]);
// Output:
// [Struct, Enum, Trait, Primitive, Primitive]
// [Tuple, Array, Function]
// P2<Int> P2 2 0 [Int] myapp [open, derive] true
// P2<Str> P2 2 0 [Str] myapp [open, derive] false
// Dir Dir 0 2 [] myapp [] false
// [true, false]
```

### R1319 What is a primitive type `4730bf74`

Shown by the tests of R1318.

### R1320 A `Type` can be compared and shown `bba97637`

Shown by the tests of R1318.

### R1321 What a `Field` can tell `1598bf75`

```tsootr
struct Port { pub number: Int = 8080, name: Str }
struct Pair2(Int, Str);
enum Shape { Dot, Circle(r: Int), Rect(Int, Int) }
comptime fn about(t: Type) -> List<Str> => t.fields().map(fn(f) => "{f.name} {f.ty} {f.is_pub} {f.has_default}");
comptime fn variants(t: Type) -> List<Str> => t.variants().map(fn(v) => "{v.name} {v.fields.len()}");
println(comptime about(Port));
println(comptime about(Pair2));
println(comptime variants(Shape));
trait Patterns { fn sum(self) -> Int; }
derive Patterns(ty: Type) -> Impl {
    val arms = ty.variants().map(fn(v) => quote { {v.pattern()} => {if v.fields.len() == 2 { quote { _0 + _1 } } else { quote { 0 } }}, });
    quote { impl Patterns for {ty} { fn sum(self) -> Int { match self { {arms} } } } }
}
@derive(Patterns) enum Sums { Dot, Rect(Int, Int) }
trait Made { fn number() -> Int; }
derive Made(ty: Type) -> Impl { val code = ty.fields()[0].default(); quote { impl Made for {ty} { fn number() -> Int => {code}; } } }
@derive(Made) struct Defaults { n: Int = 40 + 2 }
println("{Sums.Rect(1, 2).sum()} {Sums.Dot.sum()} {Defaults.number()}");
// Output:
// [number Int true true, name Str false false]
// [0 Int false false, 1 Str false false]
// [Dot 0, Circle 1, Rect 2]
// 3 0 42
```

### R1322 `f.default()` gives the code of a default value `79db6a87`

```tsootr compile_fail E1302
derive Unmade(ty: Type) -> Impl { val c = ty.fields()[0].default(); quote {} }
@derive(Unmade) struct A { n: Int }
```

Shown by the tests of R1321.

### R1323 What a `Variant` can tell `356d792e`

Shown by the tests of R1321.

### R1324 `doc()` gives the text of the documentation `4cb297bf`

```tsootr
/// First line.
///   Indented.
struct Documented {
    /// The name.
    name: Str,
    plain: Int,
}
/// Kinds.
enum Kind2 {
    /// One of them.
    One,
}
comptime fn docs(t: Type) -> List<Str> {
    mut out = [t.doc()];
    for f in t.fields() { out.push(f.doc()); }
    for v in t.variants() { out.push(v.doc()); }
    out
}
test "docs" {
    expect_eq(comptime docs(Documented), ["First line.\n  Indented.", "The name.", ""]);
    expect_eq(comptime docs(Kind2), ["Kinds.", "One of them."]);
}
```

## Derives

### R1325 `derive` declares a derive `c853deef`

```tsootr
trait Tag { fn tag() -> Str; }
derive Tag(ty: Type) -> Impl { val n = ty.name(); quote { impl Tag for {ty} { fn tag() -> Str => {n}; } } }
derive Eq(ty: Type) -> Impl { quote { impl {ty} { fn own_derive() -> Int => 1; } } }
@derive(Tag, Eq, Debug)
struct A {}
println("{A.tag()} {A.own_derive()} {A {}:?}");
// Output: A 1 A {}
```

```tsootr compile_fail E0002
derive Arrow(ty: Type) -> Impl => quote { impl {ty} {} };
@derive(Arrow)
struct A {}
```

### R1326 The names of derives are only in `@derive` `0677df28`

```tsootr compile_fail E0124
trait Tag { fn tag() -> Str; }
@derive(Tag)
struct A {}
```

```tsootr compile_fail E0124
derive OnlyDerive(ty: Type) -> Impl { quote {} }
fn f<T: OnlyDerive>(x: T) -> () {}
```

Shown by the tests of R1325.

```tsootr compile_fail E0124
@derive(Debug, List<Int>)
struct A {}
```

### R1327 The derives of the standard library need no import `183e25e3`

Shown by the tests of R1325.

### R1328 `@derive(A, B)` runs each derive for a type `45326d5f`

```tsootr
derive Counted(ty: Type) -> Impl {
    val n = ty.fields().len() + ty.variants().len();
    val kind = "{ty.kind():?}";
    val name = ident("About{ty.name()}");
    quote { impl {name} for Told { fn about(self) -> Str => {"{kind} {n}"}; } }
}
struct Told {}
trait AboutA { fn about(self) -> Str; }
trait AboutB { fn about(self) -> Str; }
trait AboutC { fn about(self) -> Str; }
@derive(Counted) struct A { x: Int }
@derive(Counted) enum B { X, Y }
@derive(Counted) trait C {}
println("{AboutA.about(Told {})}, {AboutB.about(Told {})}, {AboutC.about(Told {})}");
// Output: Struct 1, Enum 2, Trait 0
```

```tsootr compile_fail E1301
@derive(Debug, Debug) struct A {}
```

### R1329 A derive gives only `impl` blocks `fd8cbe73`

```tsootr compile_fail E1306
derive Loose(ty: Type) -> Impl { quote { fn x() -> Int => 1; } }
@derive(Loose)
struct A {}
```

```tsootr compile_fail E1306
derive More(ty: Type) -> Impl { quote { struct Other {} } }
@derive(More)
struct A {}
```

### R1330 The code of a derive is checked like written code `58f04e62`

```tsootr compile_fail E0201
derive Wrong(ty: Type) -> Impl { quote { impl {ty} { fn x() -> Int => "a"; } } }
@derive(Wrong)
struct A {}
```

### R1331 Names in the code of a derive `5bf42129`

```tsootr
val PLACE = 3;
derive Placed(ty: Type) -> Impl { quote { impl {ty} { fn place() -> Int => PLACE; } } }
@derive(Placed)
struct A {}
fn place() -> Int => PLACE;
println(A.place());
// Output: 3
```

### R1332 A derive doesn't see the code of other derives `bc2f3208`

```tsootr
trait Tag { fn tag() -> Str; }
derive Tag(ty: Type) -> Impl { quote { impl Tag for {ty} { fn tag() -> Str => "x"; } } }
@derive(Tag, Debug, Copy) struct A {}
struct B {}
impl Tag for B { fn tag() -> Str => "written"; }
comptime fn tagged(t: Type) -> Bool => t.implements(Tag);
comptime fn shown(t: Type) -> Bool => t.implements(Debug);
trait Seen { fn seen() -> List<Bool>; }
derive Seen(ty: Type) -> Impl {
    val all = [tagged(A), shown(A), tagged(B), shown(B)];
    quote { impl Seen for {ty} { fn seen() -> List<Bool> => {all}; } }
}
@derive(Seen) struct C {}
println(C.seen());
// Output: [false, true, true, false]
```

```tsootr compile_fail E0204
trait Tag { fn tag() -> Str; }
derive Tag(ty: Type) -> Impl { quote { impl Tag for {ty} { fn tag() -> Str => "x"; } } }
derive Uses(ty: Type) -> Impl { val t = A.tag(); quote {} }
@derive(Tag) struct A {}
@derive(Uses) struct B {}
```

### R1333 A derive for a generic type gets its parameters `3136c098`

```tsootr
trait Columns { fn count() -> Int; }
impl Columns for Int { fn count() -> Int => 1; }
derive Columns(ty: Type) -> Impl { val n = ty.fields().len(); quote { impl Columns for {ty} { fn count() -> Int => {n}; } } }
trait Wide { fn wide() -> Str; }
derive Wide(ty: Type) -> Impl { val n = ty.name(); quote { impl<A> Wide for {ident(n)}<A> { fn wide() -> Str => "any"; } } }
@derive(Columns, Wide)
struct Page<T> { items: List<T>, next: Int }
struct Plain {}
println("{Page<Int>.count()} {Page<Plain>.wide()}");
// Output: 2 any
```

```tsootr compile_fail E0604
trait Columns { fn count() -> Int; }
derive Columns(ty: Type) -> Impl { quote { impl Columns for {ty} { fn count() -> Int => 1; } } }
@derive(Columns)
struct Page<T> { items: List<T> }
struct Plain {}
fn count<T: Columns>() -> Int => T.count();
fn main() -> () { println(count<Page<Plain>>()); }
```

### R1334 `tsootr expand` shows the code of the derives `d13c33b6`

Tested by `built_in_derives` in `bootstrap/crates/driver/tests/expand.rs`.

## Code in a `quote`

### R1335 `quote { … }` is code as a value `4379062d`

```tsootr
comptime fn code(n: Int) -> Code => quote { fn number() -> Int => {n}; };
comptime fn block(ty: Type, own body: Code) -> Impl => quote { impl {ty} { {body} } };
derive Number(ty: Type) -> Impl { block(ty, code(5)) }
@derive(Number)
struct A {}
println(A.number());
// Output: 5
```

### R1336 The code in a `quote` isn't checked there `44dd4df1`

```tsootr compile_fail E1306
derive Broken(ty: Type) -> Impl { quote { impl {ty} { fn () } } }
@derive(Broken)
struct A {}
```

```tsootr
derive Odd(ty: Type) -> Impl { val _ = quote { these words ( mean [ nothing ] ) }; quote {} }
@derive(Odd)
struct A {}
```

```tsootr compile_fail E0002
derive Odd(ty: Type) -> Impl { quote { ( ] } }
```

### R1337 `{` without a space inserts a value `7a414b80`

```tsootr
derive Braces(ty: Type) -> Impl { val n = 4; quote { impl {ty} { fn n() -> Int { {n} } fn m() -> Int { val n = 1; n } } } }
@derive(Braces)
struct A {}
println("{A.n()} {A.m()}");
// Output: 4 1
```

```tsootr
derive Named(ty: Type) -> Impl { quote { impl {ty} { fn name() -> Str { val ty = "inner"; "{ty}" } } } }
@derive(Named) struct Outer {}
println(Outer.name());
// Output: inner
```

### R1338 What an inserted value becomes `2ea19298`

Tested by `derives` in `bootstrap/crates/comptime/tests/derives.rs`.

```tsootr compile_fail E1302
derive Closure(ty: Type) -> Impl { val f = fn(x: Int) => x; quote { impl {ty} { fn f() -> Int => {f}; } } }
@derive(Closure)
struct A {}
```

```tsootr compile_fail E1302
derive Mapped(ty: Type) -> Impl { val m = ["a": 1]; quote { impl {ty} { fn f() -> Int => {m}.len(); } } }
@derive(Mapped)
struct A {}
```

### R1339 `ident(text)` makes a name `04735062`

```tsootr
derive Texts(ty: Type) -> Impl { quote { impl {ty} { fn text() -> Str => {"name"}; fn field(self) -> Int => self.{ident("name")}; } } }
@derive(Texts)
struct A { name: Int }
println("{A.text()} {A { name: 2 }.field()}");
// Output: name 2
```

```tsootr compile_fail E1302
derive Bad(ty: Type) -> Impl { quote { impl {ty} { fn {ident("a b")}() -> Int => 1; } } }
@derive(Bad)
struct A {}
```

### R1340 `quote` runs only during compilation `7a2419a2`

```tsootr
comptime fn getter(f: Field) -> Code => quote { fn {ident("get_" + f.name)}(self) -> {f.ty} => self.{ident(f.name)}.copy(); };
derive Getters(ty: Type) -> Impl { val all = ty.fields().map(fn(f) => getter(f)); quote { impl {ty} { {all} } } }
@derive(Getters)
struct A { id: Int, name: Str }
val a = A { id: 1, name: "n" };
println("{a.get_id()} {a.get_name()}");
// Output: 1 n
```

```tsootr compile_fail E1307
fn main() -> () { val q = quote { 1 }; }
```

## Attributes

### R1341 An attribute stands before what it describes `6042f5b4`

```tsootr
@inline
fn f(n: Int) -> Int => n;
@derive(Tag) @tag(1)
struct A { @tag(2) x: Int }
@derive(Tag)
enum B { @tag(3) C(@tag(4) x: Int) }
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { quote {} }
println(f(1));
// Output: 1
```

```tsootr compile_fail E1301
fn f(@deprecated("no") n: Int) -> Int => n;
```

### R1342 The forms of an attribute `2210f4c9`

```tsootr
@{ inline, must_use, deprecated: "use h" }
fn g() -> Int => 1;
@inline @must_use
fn h() -> Int => 2;
@derive(Error, Debug)
enum E { @msg("one") One, @{ msg: "two", code: "second" } Two }
println("{E.One} {E.Two.code()} {h()}");
// Output: one second 2
```

### R1343 An attribute is written once on a declaration `57a6301d`

```tsootr compile_fail E1301
@inline
@inline
fn f() -> () {}
```

```tsootr compile_fail E1301
@{ inline, inline: never }
fn f() -> () {}
```

### R1344 The value of an attribute is a constant `3426dcb0`

```tsootr
trait Tag { fn tag() -> Int; }
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { val n = ty.attr("tag"); quote { impl Tag for {ty} { fn tag() -> Int => {n}; } } }
val BASE = 40;
fn plus(n: Int) -> Int => n + BASE;
@derive(Tag) @tag(plus(2)) struct A {}
println(A.tag());
// Output: 42
```

```tsootr compile_fail E1001
derive Tag(ty: Type) -> Impl attrs { tag: Bool = false } { quote {} }
@derive(Tag) @tag(env.var("A") is none) struct A {}
```

### R1345 An attribute that nothing reads is an error `99b37fef`

```tsootr compile_fail E1301
@inlin
fn f() -> () {}
```

### R1346 A wrong or missing value of an attribute is an error `d1b90c6f`

```tsootr compile_fail E1301
@derive(Error, Debug)
struct Failed {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @msg(1)
struct Failed {}
```

### R1347 The attributes that the compiler reads `fe122031`

```tsootr compile_fail E1301
@tailrec
struct A {}
```

### R1348 `@inline` and `@cold` are advice `9113af21`

Not testable: it says that a program behaves the same.

### R1349 The result of a `@must_use` function is used `2bdd4aba`

```tsootr
@must_use
fn accepted(n: Int) -> Bool => n > 0;

test "a result that isn't needed" { _ = accepted(1); }
```

```tsootr compile_fail E0222
@must_use
fn accepted(n: Int) -> Bool => n > 0;

fn main() -> () { accepted(1); }
```

### R1350 A use of something deprecated is reported `045dcf06`

```tsootr
@deprecated("use `second`") fn first(n: Int) -> Int => n;
fn second(n: Int) -> Int => n;
println(first(1) + second(2));
// Output: 3
```

Tested by `attributes_of_the_compiler` in `bootstrap/crates/types/tests/bodies.rs`.

### R1351 `@internal` stands only on something `pub` `d30ab80c`

```tsootr compile_fail E1301
@internal
fn hidden() -> () {}
```

### R1352 An attribute that isn't built yet is an error `cb254c7a`

```tsootr compile_fail E0003
@secret
struct Key { bytes: [Byte; 32] }
```

### R1364 A function for a GPU has a mark `7c912a6c`

Planned.

## Attributes of derives

### R1353 A derive names its attributes in `attrs` `8712ae3d`

Tested by `derives` in `bootstrap/crates/comptime/tests/derives.rs`, `derive_errors` in `bootstrap/crates/comptime/tests/derives.rs`.

```tsootr compile_fail E1301
derive Tag(ty: Type) -> Impl attrs { tag: Str } { quote {} }
@derive(Tag)
enum E { @tag("a") A, B }
```

### R1354 The attributes of a derive are for its types `b79427eb`

```tsootr
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { quote {} }
@derive(Tag) @tag(1)
struct A { @tag(2) x: Int }
@derive(Tag)
enum B { @tag(3) C(@tag(4) x: Int) }
```

```tsootr compile_fail E1301
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { quote {} }
@tag(1)
struct A {}
```

### R1355 How the value of an attribute is written `f75f1ecf`

Tested by `derives` in `bootstrap/crates/comptime/tests/derives.rs`, `derive_errors` in `bootstrap/crates/comptime/tests/derives.rs`.

### R1356 `attr` reads an attribute `8e53715e`

```tsootr
trait Values { fn values() -> List<Int>; }
derive Values(ty: Type) -> Impl attrs { n: Int = 5 } {
    mut all = [ty.attr("n")];
    for f in ty.fields() { all.push(f.attr("n")); all.push(if f.has_attr("n") { 1 } else { 0 }); }
    for v in ty.variants() { all.push(v.attr("n")); }
    quote { impl Values for {ty} { fn values() -> List<Int> => {all}; } }
}
@derive(Values) @n(1) struct A { @n(2) x: Int, y: Int }
@derive(Values) enum B { @n(3) C, D }
println("{A.values()} {B.values()}");
// Output: [1, 2, 1, 5, 0] [5, 3, 5]
```

### R1357 Only the body of the derive reads its attributes `e1bec4e7`

```tsootr compile_fail E1301
comptime fn helper(f: Field) -> Int => f.attr("n");
```

```tsootr compile_fail E1301
derive Values(ty: Type) -> Impl attrs { n: Int = 5 } { val x = ty.attr("m"); quote {} }
```

```tsootr compile_fail E1301
derive Values(ty: Type) -> Impl attrs { n: Int = 5 } { val name = "n"; val x = ty.attr(name); quote {} }
```

## Template literals

### R1358 A tag before a text makes a template literal `f371c7de`

```tsootr
import std/term;
println(term"a {1}".width());
// Output: 3
```

```tsootr compile_fail E0124
fn main() -> () { val x = nothing"x"; }
```

```tsootr compile_fail E0604
struct Plain {}
fn main() -> () { val x = Plain"x"; }
```

### R1359 The text of a template is checked during compilation `3f50b689`

Tested by `templates` in `bootstrap/crates/comptime/tests/templates.rs`, `template_errors` in `bootstrap/crates/comptime/tests/templates.rs`.

### R1360 The values of a template have the type of its format `d45c8545`

Tested by `templates` in `bootstrap/crates/comptime/tests/templates.rs`, `template_errors` in `bootstrap/crates/comptime/tests/templates.rs`.

### R1361 A value with a format becomes text `3f921a5a`

Shown by the tests of R1360.

### R1362 `build` makes the value of the literal `53525e20`

Tested by `templates` in `bootstrap/crates/comptime/tests/templates.rs`.

### R1363 A template literal isn't a `Str` `12633806`

```tsootr compile_fail E0201
import std/term;
fn main() -> () { val s: Str = term"x"; }
```

```tsootr compile_fail E0201
import std/term.{Styled};
fn show(s: Styled) -> () {}
fn main() -> () { val s = "x"; show(s); }
```
