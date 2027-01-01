# Tests for the rules of [attributes.md](https://github.com/tsootr/reference/blob/main/attributes.md)

## `comptime`

### 1. comptime expr evaluates expr during compilation. `649fce99`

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

```tsootr compile_fail E0410
fn f(n: Int) -> Int => comptime n + 1;
```

### 2. Any function can run during compilation if it requires no capability. `1cebaab2`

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

```tsootr compile_fail E1309
val TEXT: Str = comptime.embed_file("no such file.txt");
fn main() -> () { println(TEXT); }
```

Tested by `embed` in `bootstrap/crates/driver/tests/modules.rs`.

### 3. Compile-time evaluation has a step budget, set in tsootr.toml (cli). `71ebad7e`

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

### 4. comptime assert(cond, msg) is checked during compilation. `6cf17f05`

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

### 5. if comptime cond { … } else { … } compiles only the branch selected by cond. `edf2d3de`

```tsootr
fn word(comptime b: Bool) -> Str => if comptime b { "yes" } else { "no" };
fn at(comptime n: Int) -> Int {
    if comptime n > 0 { comptime assert(n > 0, "never for 0"); n } else { -1 }
}
test "one branch" { expect_eq(word(true) + word(false), "yesno"); expect_eq(at(0), -1); }
```

```tsootr compile_fail E0201
fn word(comptime b: Bool) -> Str => if comptime b { "yes" } else { 1 };
```

### 6. A panic during compilation, and an error that nothing handles, is a compile error that … `489cff2b`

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

### 7. A constant is read-only, and it is never destroyed. `1e11a74e`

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

```tsootr compile_fail E0120
val COUNT = 1;
fn main() -> () { COUNT = 2; }
```

### 8. A function declared with comptime fn can be called only by code that runs during … `48f1f38d`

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

### 9. A module-level val whose value needs itself, directly or through other constants, is an … `bc3dda20`

```tsootr
fn deep(comptime n: Int) -> Int { if comptime n == 0 { 0 } else { 1 + deep(comptime deep(comptime (n - 1))) } }
println(deep(50));
// Output: 50
```

```tsootr compile_fail E1305
fn first(comptime n: Int) -> Int { comptime assert(n > first(0), "too small"); n }
fn main() -> () { println(first(1)); }
```

```tsootr
fn down(comptime n: Int) -> Int { if comptime n == 0 { 0 } else { 1 + down(comptime (n - 1)) } }
println(down(50));
// Output: 50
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

## Reflection

### 1. In compile-time code, where a value of type Type is expected, the name of a type is one: … `d4efb3d0`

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

```tsootr compile_fail E1307
struct User { id: Int }
fn main() -> () { val t: Type = User; println(t.name()); }
```

```tsootr compile_fail E1307
fn fields(t: Type) -> Int => t.fields().len();
fn main() -> () { val f = fields; }
```

### 2. A type offers: `087d6083`

```tsootr
trait Drawn {}
@derive(Debug)
export struct P2<T> { x: T, y: T }
impl Drawn for P2<Int> {}
variant Dir { Up, Down(n: Int) }
comptime fn kinds() -> List<TypeKind> => [kind(P2<Int>), kind(Dir), kind(Drawn), kind(Bool), kind(Duration)];
struct Mixed { a: (Int, Str), b: [Int; 2], c: fn(Int) -> Int }
comptime fn of_fields(t: Type) -> List<TypeKind> => t.fields().map(fn(f) => f.ty.kind());
comptime fn kind(t: Type) -> TypeKind => t.kind();
comptime fn about(t: Type) -> Str => "{t} {t.name()} {t.fields().len()} {t.cases().len()} {t.args()} {t.package()} {t.attributes()} {t.implements(Drawn)}";
comptime fn same(a: Type, b: Type) -> Bool => a == b;
println(comptime kinds());
println(comptime of_fields(Mixed));
println(comptime about(P2<Int>));
println(comptime about(P2<Str>));
println(comptime about(Dir));
println(comptime [same(P2<Int>, P2<Int>), same(P2<Int>, P2<Str>)]);
// Output:
// [Struct, Variant, Trait, Primitive, Primitive]
// [Tuple, Array, Function]
// P2<Int> P2 2 0 [Int] myapp [derive] true
// P2<Str> P2 2 0 [Str] myapp [derive] false
// Dir Dir 0 2 [] myapp [] false
// [true, false]
```

### 3. A Field has name: Str, ty: Type, is_pub: Bool and has_default: Bool. `a45b5270`

```tsootr
export struct Port { number: Int = 8080, name: Str }
export opaque struct Pair2(Int, Str);
variant Shape { Dot, Circle(r: Int), Rect(Int, Int) }
comptime fn about(t: Type) -> List<Str> => t.fields().map(fn(f) => "{f.name} {f.ty} {f.is_open} {f.has_default}");
comptime fn cases(t: Type) -> List<Str> => t.cases().map(fn(v) => "{v.name} {v.fields.len()}");
println(comptime about(Port));
println(comptime about(Pair2));
println(comptime cases(Shape));
trait Patterns { fn sum(self) -> Int; }
derive Patterns(ty: Type) -> Impl {
    val arms = ty.cases().map(fn(v) => quote { {v.pattern()} => {if v.fields.len() == 2 { quote { _0 + _1 } } else { quote { 0 } }}, });
    quote { impl Patterns for {ty} { fn sum(self) -> Int { match self { {arms} } } } }
}
@derive(Patterns) variant Sums { Dot, Rect(Int, Int) }
trait Made { fn number() -> Int; }
derive Made(ty: Type) -> Impl { val code = ty.fields()[0].default(); quote { impl Made for {ty} { fn number() -> Int => {code}; } } }
@derive(Made) struct Defaults { n: Int = 40 + 2 }
println("{Sums.Rect(1, 2).sum()} {Sums.Dot.sum()} {Defaults.number()}");
// Output:
// [number Int true true, name Str true false]
// [0 Int false false, 1 Str false false]
// [Dot 0, Circle 1, Rect 2]
// 3 0 42
```

```tsootr compile_fail E1302
derive Unmade(ty: Type) -> Impl { val c = ty.fields()[0].default(); quote {} }
@derive(Unmade) struct A { n: Int }
```

### 4. A type, a field and a variant offer fn doc(self) -> Str: the text of the /// lines above … `085c3b05`

```tsootr
/// First line.
///   Indented.
struct Documented {
    /// The name.
    name: Str,
    plain: Int,
}
/// Kinds.
variant Kind2 {
    /// One of them.
    One,
}
comptime fn docs(t: Type) -> List<Str> {
    mut out = [t.doc()];
    for f in t.fields() { out.push(f.doc()); }
    for v in t.cases() { out.push(v.doc()); }
    out
}
test "docs" {
    expect_eq(comptime docs(Documented), ["First line.\n  Indented.", "The name.", ""]);
    expect_eq(comptime docs(Kind2), ["Kinds.", "One of them."]);
}
```

### 5. Reflection is available only during compilation. `08c46300`

```tsootr compile_fail E1307
struct User { id: Int }
fn count(t: Type) -> Int => t.fields().len();
fn main() -> () { println(count(User)); }
```

## Derives

### 1. derive Name(ty: Type) -> Impl { … } declares a derive. `847c9403`

```tsootr
trait Tag { fn tag() -> Str; }
derive Tag(ty: Type) -> Impl { val n = ty.name(); quote { impl Tag for {ty} { fn tag() -> Str => {n}; } } }
derive Eq(ty: Type) -> Impl { quote { impl {ty} { fn own_derive() -> Int => 1; } } }
@derive(Tag, Eq, Debug)
struct A {}
println("{A.tag()} {A.own_derive()} {A {}:?}");
// Output: A 1 A {}
```

```tsootr compile_fail E0124
trait Tag { fn tag() -> Str; }
@derive(Tag)
struct A {}
```

```tsootr compile_fail E0124
derive OnlyDerive(ty: Type) -> Impl { quote {} }
fn f<T: OnlyDerive>(x: T) -> () {}
```

```tsootr compile_fail E0002
derive Arrow(ty: Type) -> Impl => quote { impl {ty} {} };
@derive(Arrow)
struct A {}
```

### 2. quote { … } is a value of type Code. `eabe7c46`

```tsootr
comptime fn code(n: Int) -> Code => quote { fn number() -> Int => {n}; };
comptime fn block(ty: Type, own body: Code) -> Impl => quote { impl {ty} { {body} } };
derive Number(ty: Type) -> Impl { block(ty, code(5)) }
@derive(Number)
struct A {}
println(A.number());
// Output: 5
```

```tsootr compile_fail E1306
derive Loose(ty: Type) -> Impl { quote { fn x() -> Int => 1; } }
@derive(Loose)
struct A {}
```

```tsootr compile_fail E1306
derive Broken(ty: Type) -> Impl { quote { impl {ty} { fn () } } }
@derive(Broken)
struct A {}
```

### 3. @derive(Name, …) on a struct, enum or trait runs each listed derive. `c5d8432a`

```tsootr
derive Counted(ty: Type) -> Impl {
    val n = ty.fields().len() + ty.cases().len();
    val kind = "{ty.kind():?}";
    val name = ident("About{ty.name()}");
    quote { impl {name} for Told { fn about(self) -> Str => {"{kind} {n}"}; } }
}
struct Told {}
trait AboutA { fn about(self) -> Str; }
trait AboutB { fn about(self) -> Str; }
trait AboutC { fn about(self) -> Str; }
@derive(Counted) struct A { x: Int }
@derive(Counted) variant B { X, Y }
@derive(Counted) trait C {}
println("{AboutA.about(Told {})}, {AboutB.about(Told {})}, {AboutC.about(Told {})}");
// Output: Struct 1, Variant 2, Trait 0
```

### 4. The code a derive generates is type-checked like written code. `dd0e5e82`

```tsootr
val PLACE = 3;
derive Placed(ty: Type) -> Impl { quote { impl {ty} { fn place() -> Int => PLACE; } } }
@derive(Placed)
struct A {}
fn place() -> Int => PLACE;
println(A.place());
// Output: 3
```

```tsootr compile_fail E0201
derive Wrong(ty: Type) -> Impl { quote { impl {ty} { fn x() -> Int => "a"; } } }
@derive(Wrong)
struct A {}
```

### 5. A derive can add impl blocks and associated items only. `6cef439d`

```tsootr compile_fail E1306
derive More(ty: Type) -> Impl { quote { struct Other {} } }
@derive(More)
struct A {}
```

### 6. Code that a derive runs doesn't see the impl blocks that other derives written in Tsootr … `b62f1502`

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

### 7. When the type has type parameters, the compiler adds them, with their bounds, to each … `e90aea13`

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

### 8. tsootr expand file prints the code generated by each derive (cli). `322ade30`

Tested by `built_in_derives` in `bootstrap/crates/driver/tests/expand.rs`.

## Code in a `quote`

### 1. The tokens between the braces of a quote are kept as they are written, and aren't checked … `bd021d67`

```tsootr
derive Odd(ty: Type) -> Impl { val _ = quote { these words ( mean [ nothing ] ) }; quote {} }
@derive(Odd)
struct A {}
```

```tsootr compile_fail E0002
derive Odd(ty: Type) -> Impl { quote { ( ] } }
```

### 2. A { with no space after it starts an insertion: {T}, {f.name}. `7a4f1475`

```tsootr
derive Braces(ty: Type) -> Impl { val n = 4; quote { impl {ty} { fn n() -> Int { {n} } fn m() -> Int { val n = 1; n } } } }
@derive(Braces)
struct A {}
println("{A.n()} {A.m()}");
// Output: 4 1
```

### 3. What is inserted depends on the type of the value: `8b97ae98`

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

### 4. A Str is inserted as a string literal. `158ee34f`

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

### 5. quote runs only during compilation (E1307). `dbda1c04`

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

### 1. An attribute annotates the declaration on the next line: an item, an enum variant, a … `78279c69`

```tsootr
@inline
fn f(n: Int) -> Int => n;
@derive(Tag) @tag(1)
struct A { @tag(2) x: Int }
@derive(Tag)
variant B { @tag(3) C(@tag(4) x: Int) }
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { quote {} }
println(f(1));
// Output: 1
```

```tsootr compile_fail E1301
fn f(@deprecated("no") n: Int) -> Int => n;
```

### 2. An attribute is written @name, @name(value) or @name(a, b: c). `6907ea36`

```tsootr
@{ inline, must_use, deprecated: "use h" }
fn g() -> Int => 1;
@inline @must_use
fn h() -> Int => 2;
@derive(Error, Debug)
variant E { @msg("one") One, @{ msg: "two", code: "second" } Two }
println("{E.One} {E.Two.code()} {h()}");
// Output: one second 2
```

### 3. One declaration has at most one attribute of each name (E1301). `1495e51f`

```tsootr compile_fail E1301
@inline
@inline
fn f() -> () {}
```

```tsootr compile_fail E1301
@{ inline, inline: never }
fn f() -> () {}
```

### 4. An attribute value is a constant. `8599271c`

```tsootr
trait Tag { fn tag() -> Int; }
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { val n = ty.attr("tag"); quote { impl Tag for {ty} { fn tag() -> Int => {n}; } } }
val BASE = 40;
fn plus(n: Int) -> Int => n + BASE;
@derive(Tag) @tag(plus(2)) struct A {}
println(A.tag());
// Output: 42
```

### 5. An attribute that neither the compiler nor a derive listed on the type reads is an error … `9ab9dc88`

```tsootr compile_fail E1301
@inlin
fn f() -> () {}
```

```tsootr compile_fail E1301
@derive(Error, Debug)
struct Failed {}
```

```tsootr compile_fail E1301
@derive(Error, Debug) @msg(1)
struct Failed {}
```

```tsootr compile_fail E1301
@tailrec
struct A {}
```

### 6. A function with @must_use returns something that a caller must not overlook, such as … `1608267d`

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

### 7. A use of something with @deprecated("text") gives the warning deprecated with the text. `7414687a`

Tested by `attributes_of_the_compiler` in `bootstrap/crates/types/tests/bodies.rs`.

### 8. @internal stands on a pub item: it is public for technical reasons only, and tsootr doc … `1f8bd21d`

```tsootr compile_fail E1301
@internal
fn hidden() -> () {}
```

### 9. An attribute of the compiler that isn't built yet is an error (E0003), so that a program … `7792bbaf`

```tsootr compile_fail E0003
@secret
struct Key { bytes: [Byte; 32] }
```

## Attributes read by derives

### 1. A derive declares the attributes it reads in an attrs { name: Type = default, … } clause. `af9cd345`

Tested by `derives` in `bootstrap/crates/comptime/tests/derives.rs`, `derive_errors` in `bootstrap/crates/comptime/tests/derives.rs`.

```tsootr compile_fail E1301
derive Tag(ty: Type) -> Impl attrs { tag: Str } { quote {} }
@derive(Tag)
variant E { @tag("a") A, B }
```

### 2. An attribute declared by a derive is valid only on a type that lists the derive, and on … `01623588`

```tsootr
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { quote {} }
@derive(Tag) @tag(1)
struct A { @tag(2) x: Int }
@derive(Tag)
variant B { @tag(3) C(@tag(4) x: Int) }
```

```tsootr compile_fail E1301
derive Tag(ty: Type) -> Impl attrs { tag: Int = 0 } { quote {} }
@tag(1)
struct A {}
```

### 3. The declared type says how the value is written. `d76a6e7f`

Tested by `derives` in `bootstrap/crates/comptime/tests/derives.rs`, `derive_errors` in `bootstrap/crates/comptime/tests/derives.rs`.

### 4. T.attr(name), v.attr(name) and f.attr(name) read the value of an attribute on a type, a … `fc837699`

```tsootr
trait Values { fn values() -> List<Int>; }
derive Values(ty: Type) -> Impl attrs { n: Int = 5 } {
    mut all = [ty.attr("n")];
    for f in ty.fields() { all.push(f.attr("n")); all.push(if f.has_attr("n") { 1 } else { 0 }); }
    for v in ty.cases() { all.push(v.attr("n")); }
    quote { impl Values for {ty} { fn values() -> List<Int> => {all}; } }
}
@derive(Values) @n(1) struct A { @n(2) x: Int, y: Int }
@derive(Values) variant B { @n(3) C, D }
println("{A.values()} {B.values()}");
// Output: [1, 2, 1, 5, 0] [5, 3, 5]
```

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

### 1. A template literal is a string literal preceded by a tag: sql"…", html"…". `da8b4975`

```tsootr
import std/term;
println(term"a {1}".width());
// Output: 3
```

```tsootr compile_fail E0124
fn main() -> () { val x = nothing"x"; }
```

### 2. The format's parse runs during compilation, with the text, and the place, the static type … `3316798c`

Tested by `templates` in `bootstrap/crates/comptime/tests/templates.rs`, `template_errors` in `bootstrap/crates/comptime/tests/templates.rs`.

### 3. Each {value} becomes a value of the format's type Value. `573a5c28`

Tested by `templates` in `bootstrap/crates/comptime/tests/templates.rs`, `template_errors` in `bootstrap/crates/comptime/tests/templates.rs`.

### 4. The format's build runs when the program runs, with the plan and the values, which are … `4db58d6e`

Tested by `templates` in `bootstrap/crates/comptime/tests/templates.rs`.

### 5. A template literal is never a Str, and a Str is never accepted where the format's output … `454e209c`

```tsootr compile_fail E0201
import std/term;
fn main() -> () { val s: Str = term"x"; }
```

```tsootr compile_fail E0201
import std/term.{Styled};
fn show(s: Styled) -> () {}
fn main() -> () { val s = "x"; show(s); }
```
