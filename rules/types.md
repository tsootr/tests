# Tests for the rules of [types.md](https://github.com/tsootr/reference/blob/main/types.md)

## Structs

### 1. A struct declares named fields name: Type, separated by commas. `ddefcedb`

```tsootr
fn next() -> Int with Stdio { println("default"); 7 }
struct P { x: Int, y: Int = 1 + 1, }
val p = P { x: 1 };
println("{p.x} {p.y} {P { x: 1, y: 5 }.y}");
struct Tags { all: List<Int> = [] }
mut a = Tags {};
a.all.push(1);
println(Tags {}.all.len());
// Output:
// 1 2 5
// 0
```

```tsootr compile_fail E1210
struct P { x: Int, x: Str }
```

### 2. A field, named or positional, is private to the module unless it is marked pub or … `e76a9e9c`

```tsootr
pub struct User { pub name: Str, age: Int }
pub fn user() -> User => User { name: "a", age: 1 };
println("{user().name} {user().age}");
// Output: a 1
```

```tsootr compile_fail E1202
import ~/users.{user};
println(user().age);
```

```tsootr compile_fail E1202
import ~/users.{user, User};
val User { name, age } = user();
```

```tsootr compile_fail E1202
import ~/users.{user};
mut u = user();
u.age = 2;
```

### 3. A struct literal T { field: value, … } gives every field that has no default, each at … `b871633e`

```tsootr
@derive(Debug) struct P { x: Int, y: Int, tags: List<Int> = [] }
val x = 1;
val p = P { x, y: 2, tags: [3] };
val q = P { y: 9, ..p };
println("{q:?}");
// Output: P { x: 1, y: 9, tags: [3] }
```

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val p = P { x: 1 };
```

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val p = P { x: 1, x: 2, y: 1 };
```

```tsootr compile_fail E0302
@derive(Copy) struct P { x: Int, tags: List<Int> }
val p = P { x: 1, tags: [] };
val q = P { x: 2, ..p };
println(p.tags.len() + q.tags.len());
```

### 4. Outside the struct's module, a literal can't be written when the struct has a private … `8753e83b`

```tsootr
pub struct User { pub name: Str, age: Int = 0 }
pub struct Open { pub name: Str }
```

```tsootr compile_fail E1202
import ~/users.{User};
val u = User { name: "a", age: 1 };
```

```tsootr compile_fail E1202
import ~/users.{User};
val u = User { name: "a" };
```

### 5. A tuple struct struct UserId(Int); has positional fields, read as .0, .1, …. `0e26ff46`

```tsootr
pub struct UserId(Int);
pub struct Pair(Int, Str);
@open pub struct Free(Int);
struct Marker;
pub fn id() -> UserId => UserId(1);
val p = Pair(1, "b");
val m = Marker;
println("{id().0} {p.0} {p.1}");
// Output: 1 1 b
```

```tsootr
struct Rgb(Int, Int, Int);
struct Named<T>(Str, T);
enum Shape { Dot(Rgb), Empty }
val Rgb(red, _, blue) = Rgb(1, 2, 3);
fn kind(c: Rgb) -> Str => match c {
    Rgb(0, ..) => "no red",
    Rgb(r, g, _) if r > g => "more red",
    Rgb(_, g, _) => "green {g}",
};
println("{red} {blue} {kind(Rgb(0, 1, 2))}, {kind(Rgb(2, 1, 0))}, {kind(Rgb(1, 5, 0))}");
val Named(name, items) = Named("xs", [1, 2]);
println("{name} {items}");
println(match Shape.Dot(Rgb(7, 8, 9)) { .Dot(Rgb(_, 8, z)) => z, _ => 0 });
mut c = Rgb(1, 2, 3);
match &c { Rgb(mut first, ..) => first = 9 }
println(c.0);
// Output:
// 1 3 no red, more red, green 5
// xs [1, 2]
// 9
// 9
```

```tsootr compile_fail E0210
struct Rgb(Int, Int, Int);
val Rgb(r, g) = Rgb(1, 2, 3);
```

```tsootr compile_fail E0202
struct Rgb(Int, Int, Int);
val n = match Rgb(1, 2, 3) { Rgb(1, ..) => 1 };
```

```tsootr compile_fail E0201
struct Point { x: Int, y: Int }
val Point(x, y) = Point { x: 1, y: 2 };
```

```tsootr compile_fail E0002
struct UserId(pub Int);
```

```tsootr compile_fail E1202
import ~/ids.{UserId};
val u = UserId(1);
```

```tsootr compile_fail E1202
import ~/ids.{id};
println(id().0);
```

### 6. A struct with one field is a distinct type from that field's type: no conversion between … `c88eb54b`

```tsootr
struct UserId(Int);
struct Name(Str);
impl From<Str> for Name { fn from(own s: Str) -> Name => Name(s); }
fn show(n: Name) -> Str => n.0;
val n: Name = "ann";
println("{n.0} {show("bob")}");
// Output: ann bob
```

```tsootr compile_fail E0201
struct UserId(Int);
val u: UserId = 5;
```

```tsootr compile_fail E0201
struct UserId(Int);
val n: Int = UserId(5);
```

```tsootr compile_fail E0201
struct Name(Str);
impl From<Str> for Name { fn from(own s: Str) -> Name => Name(s); }
val s = "ann".to_upper();
val n: Name = s;
```

### 7. @open on a pub or pub(pkg) struct gives every field, named or positional, the visibility … `dbb7159b`

```tsootr
@open pub struct P { x: Int }
@open pub struct T(Int);
```

```tsootr compile_fail E0201
import ~/shapes.{P, T};
val p = P { x: 1 };
val n: Int = p.x + T(2).0;
val s: Str = n;
```

### 8. Naming a field that the struct doesn't have, in a literal, a pattern or after ., is an … `c6d7715d`

```tsootr compile_fail E0204
struct P { x: Int }
val p = P { x: 1, z: 2 };
```

```tsootr compile_fail E0204
struct P { x: Int }
val P { z, .. } = P { x: 1 };
```

```tsootr compile_fail E0204
struct P { x: Int }
println(P { x: 1 }.z);
```

### 9. @open is an error (E1203) on a struct without pub or pub(pkg), on a struct with a field … `bc7dd665`

```tsootr compile_fail E1203
@open struct P { x: Int }
```

```tsootr compile_fail E1203
@open pub struct P { pub x: Int }
```

```tsootr compile_fail E1203
@open pub struct P { x: Int, invariant x > 0, }
```

## Enums

### 1. An enum declares variants, separated by commas. `2136cd7e`

```tsootr
@derive(Debug) enum Shape { Empty, Circle(r: Int), Rect(Int, Int), }
println("{Shape.Empty:?} {Shape.Circle(r: 1):?} {Shape.Rect(1, 2):?}");
// Output: Empty Circle(r: 1) Rect(1, 2)
```

### 2. A variant is written Type.Variant(…), or .Variant(…) where the expected type is known. `04b90660`

```tsootr
enum Shape { Empty, Circle(r: Int) }
fn size(s: Shape) -> Int => match s { .Empty => 0, Circle(r) => r };
val s: Shape = .Circle(r: 3);
println("{size(s)} {size(Shape.Empty)} {size(.Circle(r: 4))}");
// Output: 3 0 4
```

```tsootr compile_fail E0204
enum Shape { Empty }
val s = Shape.Square;
```

```tsootr compile_fail E1210
enum Shape { A, A }
```

```tsootr compile_fail E1210
enum Shape { A(x: Int, x: Int) }
```

### 3. With @repr(Int), an enum whose variants carry no data stores each variant as an integer, … `4b394dc9`

```tsootr
@derive(Eq, Debug)
@repr(Int)
enum Level { Off, Low = 10, High }

test "numbers of variants" {
    expect(Level.Off.to_int() == 0);
    expect(Level.High.to_int() == 11);
    expect(Level.from_int(10) == some(.Low));
    expect(Level.from_int(1) == none);
}
```

```tsootr compile_fail E1210
@repr(Int)
enum Twice { A = 1, B = 0, C }
```

```tsootr compile_fail E1301
enum Plain { A = 1 }
```

```tsootr compile_fail E1301
@repr(Int)
enum WithData { A(Int) }
```

### 4. A recursive struct or enum reaches itself only through a type that stores its value … `8a20c800`

```tsootr
enum Tree { Leaf, Node(SinglePtr<Tree>, Int, SinglePtr<Tree>), Many(List<Tree>), Named(Map<Str, Tree>) }
fn sum(t: Tree) -> Int => match t {
    .Leaf => 0,
    .Node(a, n, b) => sum(a) + n + sum(b),
    .Many(all) => all.map(sum).sum(),
    .Named(m) => m.len(),
};
println(sum(.Many([.Node(SinglePtr.new(.Leaf), 2, SinglePtr.new(.Leaf)), .Leaf])));
// Output: 2
```

```tsootr compile_fail E0216
enum Tree { Leaf, Node(Tree, Tree) }
```

```tsootr compile_fail E0216
struct Link { next: Option<(Int, Link)> }
```

```tsootr compile_fail E0216
struct Slot<T> { x: T }
struct A { s: Slot<[A; 2]> }
```

## Methods

### 1. Methods are declared in impl T { … }. `f60d6578`

```tsootr
pub struct P { x: Int }
impl P { fn a(self) -> Int => self.x; }
impl P { fn b(self) -> Int => self.a() + 1; }
println(P { x: 1 }.b());
// Output: 2
```

```tsootr compile_fail E0607
import ~/shapes.{P};
impl P { fn c(self) -> Int => 1; }
```

### 2. A method's first parameter is self, mut self or own self, with the conventions of memory. `58506653`

```tsootr
struct C { n: Int }
impl C {
    fn new(n: Int) -> C => C { n };
    fn get(self) -> Int => self.n;
    fn up(mut self) -> () { self.n += 1; }
    fn end(own self) -> C => self;
}
mut c = C.new(1);
c.up();
println(c.end().get());
// Output: 2
```

```tsootr compile_fail E0204
struct C { n: Int }
impl C { fn new(n: Int) -> C => C { n }; }
println(C { n: 1 }.new(2).n);
```

```tsootr compile_fail E0124
struct C { n: Int }
impl C { fn up(by: Int, self) -> Int => self.n + by; }
```

```tsootr compile_fail E0124
fn get(self) -> Int => 1;
```

### 3. An impl block may declare associated constants, always with their type: val NAME: T = … `ccbbaf73`

```tsootr
struct C;
impl C { val MAX: Int = 5; fn max(self) -> Int => C.MAX + Self.MAX; }
println("{C.MAX} {C.max()}");
// Output: 5 10
```

```tsootr compile_fail E0120
struct C;
impl C { val MAX: Int = 5; }
C.MAX = 6;
```

```tsootr compile_fail E0002
struct C;
impl C { val MAX = 5; }
```

### 4. In an impl block, Self denotes the implementing type. `61a6a28d`

```tsootr
struct Pair<T> { a: T }
impl<T> Pair<T> { fn new(own a: T) -> Self => Self { a }; }
val p: Pair<Int> = Pair.new(1);
println(p.a);
// Output: 1
```

```tsootr
struct Red;
impl Red {
    val CODE: Int = 7;
    fn code() -> Int => Self.CODE;
    fn both() -> List<Self> => [Self, Red];
}
println("{Red.code()} {Red.both().len()}");
// Output: 7 2
```

```tsootr compile_fail E0124
struct Point { x: Int }
impl Point { fn new() -> Self => Self; }
```

### 5. The methods, functions and constants in the impl T blocks of a type have different names, … `bd84c23c`

```tsootr compile_fail E1210
struct A;
impl A { fn f(self) -> Int => 1; fn f(self) -> Int => 2; }
```

```tsootr compile_fail E1210
struct A;
impl A { fn f(self) -> Int => 1; }
impl A { val f: Int = 1; }
```

```tsootr compile_fail E1210
enum E { New }
impl E { fn New() -> E => .New; }
```

```tsootr
struct Id<T> { x: T }
impl Id<Int> { fn show_it(self) -> Str => "int"; }
impl Id<Str> { fn show_it(self) -> Str => "str"; }
println("{Id { x: 1 }.show_it()} {Id { x: "a" }.show_it()}");
// Output: int str
```

### 6. A method may have the name of a field or of a variant: p.size is the field and p.size() … `e1d3b6f9`

```tsootr
struct P { size: Int }
impl P { fn size(self) -> Int => self.size * 10; }
val p = P { size: 1 };
val r: Result<Int, Str> = Result.ok(3);
println("{p.size} {p.size()} {r.ok() ?? 0}");
// Output: 1 10 3
```

## Layout

### 1. The compiler chooses the order of fields and the padding of a struct, and the … `7e3f28b8`

Not testable: a program can't observe the order of fields or an address.

### 2. @repr(C) and @repr(packed) fix the layout of a struct, for bytes that something else … `a8afebdf`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

```tsootr
@repr(C)
@derive(Plain, Eq, Debug)
struct UdpHeader { from: UInt16, to: UInt16, length: UInt16, checksum: UInt16 }
mut h = UdpHeader { from: 53, to: 4000, length: 8, checksum: 0 };
h.length += 4;
println("{h:?} {h == h}");
// Output: UdpHeader { from: 53, to: 4000, length: 12, checksum: 0 } true
```

### 3. @repr(C) lays out the fields in declaration order, as a C compiler does. `0d0cb821`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`.

### 4. @repr(packed) lays out the fields in declaration order without padding. `685061d0`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `programs` in `bootstrap/crates/driver/tests/layout.rs`.

```tsootr
@repr(packed)
struct Tight { kind: Byte, size: UInt32 }
fn grow(mut n: UInt32) -> () { n *= 2; }
mut t = Tight { kind: 1, size: 21 };
grow(&t.size);
println("{t.kind} {t.size}");
// Output: 1 42
```

### 5. Every field of such a struct has a type with a fixed layout, and the struct has no type … `1c2900fd`

Tested by `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

```tsootr
@repr(C)
struct Block<comptime N: Int> { n: Byte, data: [UInt16; N] }
val b = Block { n: 2, data: [7, 8, 9] };
println("{b.data}");
// Output: [7, 8, 9]
```

```tsootr compile_fail E1301
@repr(C)
struct Pair { of: (Int, Int) }
```

```tsootr compile_fail E1301
@repr(packed)
struct Pair<T> { a: T, b: T }
```

```tsootr compile_fail E1301
@repr(C)
enum Color { Red, Green }
```

### 6. The bytes of the padding have no defined value. `207ed71f`

Not testable: it says what a program can't rely on.

### 7. Viewing bytes as values of a type (Buffer.view<U>) requires a type with a fixed layout … `c9c2a2e9`

Planned: with `std/gpu`.

## Traits

### 1. A trait declares methods, associated types, associated constants and contracts. `31f872b5`

```tsootr
trait Put { type Item; fn put(mut self, own x: Self.Item) -> Int; }
struct A { n: Int }
impl Put for A {
    type Item = Int;
    fn put(mut self, own x: Self.Item) -> Int { val z: Self.Item = 3; self.n += x * z; self.n }
}
fn next(a: A.Item) -> A.Item => a + 1;
mut a = A { n: 1 };
val q: A.Item = 5;
println("{a.put(2)} {next(q) * 2}");
// Output: 7 12
```

```tsootr
trait Shape {
    type Unit;
    val SIDES: Int;
    contract big(self) = self.area() > 10;
    fn area(self) -> Int;
    fn twice(self) -> Int => self.area() * 2;
}
struct Sq(Int);
impl Shape for Sq { type Unit = Int; val SIDES: Int = 4; fn area(self) -> Int => self.0 * self.0; }
println("{Sq(3).twice()} {Sq.SIDES} {Sq(3).big()} {Sq(4).big()}");
// Output: 18 4 false true
```

```tsootr compile_fail E0002
trait Shape { side: Int }
```

```tsootr compile_fail E1210
trait Shape { fn area(self) -> Int; val area: Int; }
```

```tsootr compile_fail E1210
trait Shape { fn area(self) -> Int; }
struct Sq(Int);
impl Shape for Sq { fn area(self) -> Int => 1; fn area(self) -> Int => 2; }
```

### 2. A type implements a trait only through impl Trait for Type { … }, which defines every … `5f19cc9d`

```tsootr compile_fail E0216
trait J { type A; type B; }
struct M { n: Int }
impl J for M { type A = Self.B; type B = List<Self.A>; }
```

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
trait Store { type Item; fn put(mut self, own x: Self.Item, n: Int = 2) -> Self.Item fails No; fn same<T: Copy>(self, x: T) -> T; }
struct A { n: Int }
impl Store for A {
    type Item = Int;
    fn put(mut self, own y: Int, k: Int) -> Int fails No { self.n = y * k; self.n }
    fn same<U: Copy>(self, x: U) -> U => x.copy();
}
mut a = A { n: 0 };
println("{try a.put(4)} {a.same(1)}");
// Output: 8 1
```

```tsootr compile_fail E0605
trait T { fn f(self) -> Int; }
struct A;
impl T for A {}
```

```tsootr compile_fail E0605
trait T { type X; }
struct A;
impl T for A {}
```

```tsootr compile_fail E0605
trait T { val N: Int; }
struct A;
impl T for A {}
```

```tsootr compile_fail E0605
trait T { fn f(self) -> Int; }
struct A;
impl T for A { fn f(self) -> Int => 1; fn g(self) -> Int => 1; }
```

```tsootr compile_fail E0605
trait T { fn f(self) -> Int; }
struct A;
impl T for A { fn f(mut self) -> Int => 1; }
```

```tsootr compile_fail E0605
trait T { fn f(self, x: Int) -> Int; }
struct A;
impl T for A { fn f(self, own x: Int) -> Int => 1; }
```

```tsootr compile_fail E0605
trait T { fn f(self) -> Int; }
struct A;
impl T for A { fn f(self) -> Str => ""; }
```

```tsootr compile_fail E0605
trait T { fn f<X>(self, x: X) -> Int; }
struct A;
impl T for A { fn f<X: Show>(self, x: X) -> Int => 1; }
```

```tsootr compile_fail E0605
trait T { fn f(self, n: Int) -> Int; }
struct A;
impl T for A { fn f(self, n: Int = 1) -> Int => n; }
```

```tsootr compile_fail E0605
@derive(Error, Debug) @{ msg: "no" } struct No {}
trait T { fn f(self) -> Int fails No; }
struct A;
impl T for A { fn f(self) -> Int => 1; }
```

### 3. A trait may require other traits, trait Entity: Eq + Hash + Show { … }; a type that … `e1235233`

```tsootr
trait Entity: Eq + Show { fn id(self) -> Int; }
@derive(Eq) struct A(Int);
impl Show for A { fn show(self) -> Str => "a{self.0}"; }
impl Entity for A { fn id(self) -> Int => self.0; }
fn see<E: Entity>(a: E, b: E) -> Str => "{a} {a == b}";
println(see(A(1), A(1)));
// Output: a1 true
```

```tsootr compile_fail E0604
trait Entity: Eq { fn id(self) -> Int; }
struct A(Int);
impl Entity for A { fn id(self) -> Int => self.0; }
```

```tsootr compile_fail E0604
trait Source { type Iter: Iterator; }
struct A;
impl Source for A { type Iter = Int; }
```

### 4. requires and ensures clauses on a trait method apply to every implementation. `6dce9ab2`

```tsootr
trait Half { fn half(self, n: Int) -> Int requires n > 0 ensures result < n; }
struct A;
impl Half for A { fn half(self, n: Int) -> Int ensures result * 2 == n => n / 2; }
test "clauses of a trait" {
    expect(A.half(4) == 2);
    expect_panics(fn() { _ = A.half(0); }, "requires `n > 0`");
    expect_panics(fn() { _ = A.half(3); }, "ensures `result * 2 == n`");
}
```

```tsootr compile_fail E1704
trait Half { fn half(self, n: Int) -> Int; }
struct A;
impl Half for A { fn half(self, n: Int) -> Int requires n > 1 => n / 2; }
```

### 5. An associated constant of a trait is written with its type, val LIMIT: Int;, and may have … `c5923ddf`

```tsootr
trait Limited { val LIMIT: Int = 10; val NAME: Str; fn over(self) -> Int => Self.LIMIT + 1; }
struct A;
struct B;
struct C;
impl Limited for A { val NAME: Str = "a"; }
impl Limited for B { val LIMIT: Int = 20; val NAME: Str = "b"; }
impl Limited for C { val NAME: Str = "c"; }
impl C { val LIMIT: Int = 99; }
fn read<T: Limited>(x: T) -> Str => "{T.NAME}{T.LIMIT}";
println("{A.LIMIT} {B.LIMIT} {C.LIMIT} {read(A)} {read(B)} {read(C)} {B.over()}");
// Output: 10 20 99 a10 b20 c10 21
```

```tsootr compile_fail E0605
trait Limited { val LIMIT: Int; }
struct A;
impl Limited for A { val LIMIT: Str = "a"; }
```

```tsootr compile_fail E0601
trait One { val N: Int = 1; }
trait Two { val N: Int = 2; }
struct A;
impl One for A {}
impl Two for A {}
println(A.N);
```

## Coherence

### 1. A program has at most one implementation of a trait for a type (E0606). `ba922bf0`

```tsootr compile_fail E0606
trait T { fn f(self) -> Int; }
struct A;
impl T for A { fn f(self) -> Int => 1; }
impl T for A { fn f(self) -> Int => 2; }
```

```tsootr compile_fail E0606
@derive(Eq) struct A;
impl Eq for A { fn eq(self, other: A) -> Bool => true; }
```

```tsootr
struct A(Int);
impl From<Str> for A { fn from(own s: Str) -> A => A(s.len()); }
impl From<Int> for A { fn from(own n: Int) -> A => A(n); }
impl Sub for A { type Output = Int; fn sub(self, other: A) -> Int => self.0 - other.0; }
impl Sub<Int> for A { type Output = Int; fn sub(self, other: Int) -> Int => self.0 - other; }
println("{A.from("abc") - A.from(1)} {A(5) - 1}");
// Output: 2 4
```

```tsootr compile_fail E0606
struct A(Int);
impl Sub for A { type Output = Int; fn sub(self, other: A) -> Int => 1; }
impl Sub<A> for A { type Output = Int; fn sub(self, other: A) -> Int => 1; }
```

### 2. The bounds of an implementation count. `d667cdff`

```tsootr
trait Text { fn text(self) -> Str; }
struct Plain;
@derive(Eq) struct Same;
impl<T: Eq> Text for T { fn text(self) -> Str => "eq"; }
impl Text for Plain { fn text(self) -> Str => "plain"; }
println("{Plain.text()} {Same.text()} {1.text()}");
// Output: plain eq eq
```

```tsootr compile_fail E0606
trait Text { fn text(self) -> Str; }
@derive(Eq) struct Same;
impl<T: Eq> Text for T { fn text(self) -> Str => "eq"; }
impl Text for Same { fn text(self) -> Str => "same"; }
```

### 3. impl Trait for Type is written in the module that declares Trait or the module that … `b201c8db`

```tsootr
trait Mine { fn mine(self) -> Int; }
impl Mine for Int { fn mine(self) -> Int => self; }
struct A;
impl Show for A { fn show(self) -> Str => "a"; }
println("{1.mine()} {A}");
// Output: 1 a
```

```tsootr compile_fail E0607
impl Show for List<Int> { fn show(self) -> Str => "a"; }
```

### 4. The type of an impl block contains no associated type, such as A.Item or T.Item: which … `c4343ddd`

```tsootr
trait Put { type Item; fn put(self) -> Self.Item; }
struct A;
impl Put for A { type Item = Int; fn put(self) -> Int => 1; }
struct Holder<T>(T);
trait Give<T> { fn give(self) -> T; }
impl<T: Put> Give<T.Item> for Holder<T> { fn give(self) -> T.Item => self.0.put(); }
impl Give<A.Item> for Str { fn give(self) -> Int => self.len(); }
println("{Holder(A).give()} {"abc".give()}");
// Output: 1 3
```

```tsootr compile_fail E0124
trait Put { type Item; fn put(self) -> Self.Item; }
struct A;
impl Put for A { type Item = Int; fn put(self) -> Int => 1; }
trait Twice { fn twice(self) -> Int; }
impl Twice for A.Item { fn twice(self) -> Int => self * 2; }
```

```tsootr compile_fail E0124
trait Put { type Item; fn put(self) -> Self.Item; }
trait Twice { fn twice(self) -> Int; }
impl<T: Put> Twice for T.Item { fn twice(self) -> Int => 2; }
```

```tsootr compile_fail E0124
trait Put { type Item; fn put(self) -> Self.Item; }
struct A;
impl Put for A { type Item = Int; fn put(self) -> Int => 1; }
struct Wrapper<T>(T);
impl Wrapper<A.Item> { fn one(self) -> Int => self.0; }
```

## Reserved method names

### 1. Only impl Copy for T may define a method called copy, and only impl Drop for T a method … `a4f54882`

```tsootr compile_fail E0602
struct A;
impl A { fn copy(self) -> A => A; }
```

```tsootr compile_fail E0602
struct A;
impl A { fn drop(mut self) -> () {} }
```

```tsootr compile_fail E0602
trait T { fn copy(self) -> Int; }
```

```tsootr compile_fail E0602
trait T { fn drop(mut self) -> (); }
```

### 2. The reservation applies to methods only. `09cf0715`

```tsootr
fn copy(drop: Int) -> Int => drop + 1;
fn drop(copy: Int) -> Int => copy + 2;
val copied = copy(1);
println("{copied} {drop(1)}");
// Output: 2 3
```

### 3. drop is never called directly (memory). `61258fa7`

```tsootr compile_fail E0602
struct A;
impl Drop for A { fn drop(mut self) -> () {} }
mut a = A;
a.drop();
```

## Operators

### 1. An operator applies to a type only through its operator trait (Add, Sub, Mul, Div, Rem, … `a2348e20`

```tsootr
struct V(Int, Int);
impl Add for V { type Output = V; fn add(self, other: V) -> V => V(self.0 + other.0, self.1 + other.1); }
impl Mul<Int> for V { type Output = V; fn mul(self, k: Int) -> V => V(self.0 * k, self.1 * k); }
impl Neg for V { fn neg(self) -> V => V(-self.0, -self.1); }
val v = -(V(1, 2) + V(3, 4)) * 2;
println("{v.0} {v.1}");
// Output: -8 -12
```

```tsootr compile_fail E0002
struct V(Int);
val v = V(1) <+> V(2);
```

### 2. == and != always use Eq; <, <=, >, >= always use Ord. `9b323fb2`

```tsootr
struct Mod(Int);
impl Eq for Mod { fn eq(self, other: Mod) -> Bool => self.0 % 10 == other.0 % 10; }
struct Back(Int);
impl Eq for Back { fn eq(self, other: Back) -> Bool => self.0 == other.0; }
impl Ord for Back { fn cmp(self, other: Back) -> Ordering => other.0.cmp(self.0); }
println("{Mod(1) == Mod(11)} {Mod(1) != Mod(11)}");
println("{Back(1) < Back(2)} {Back(1) <= Back(1)} {Back(1) > Back(2)} {Back(1) >= Back(2)}");
// Output:
// true false
// false true true true
```

### 3. An operator applied to a type that doesn't implement its trait is an error (E0604). `536057ce`

```tsootr compile_fail E0604
struct A;
println(A == A);
```

```tsootr compile_fail E0604
struct A;
val b = A + A;
```

```tsootr compile_fail E0604
@derive(Eq) struct A(Int);
println(A(1) < A(2));
```

## Method resolution

### 1. A method of an impl T block of x's type is chosen first. `84fc33b9`

```tsootr
trait Named { fn name(self) -> Str; }
struct A;
impl A { fn name(self) -> Str => "own"; }
impl Named for A { fn name(self) -> Str => "trait"; }
val xs: [Int; 3] = [3, 1, 2];
println("{A.name()} {Named.name(A)} {xs.contains(1)} {xs.len()}");
// Output: own trait true 3
```

```tsootr compile_fail E0204
mut xs: [Int; 2] = [1, 2];
xs.push(3);
```

### 2. Otherwise, a method of a trait that the type implements and that is in scope is chosen: a … `fae5b18a`

```tsootr
pub trait Named { fn name(self) -> Str; }
impl Named for Int { fn name(self) -> Str => "int"; }
println("{1.name()} {SinglePtr.new(1).name()} {SharedPtr.new(1).name()}");
// Output: int int int
```

```tsootr compile_fail E0204
import ~/named;
println("a".name());
```

```tsootr compile_fail E0201
import ~/named;
val n: Int = 1.name();
```

```tsootr compile_fail E0204
import ~/named.{other};
println(1.name());
```

```tsootr compile_fail E0124
import ~/named;
fn f<T: Named>(x: T) -> () {}
```

### 3. When two or more such traits provide name and no impl T block does, the call is an error … `1976bc14`

```tsootr compile_fail E0601
trait One { fn name(self) -> Str; }
trait Two { fn name(self) -> Str; }
struct A;
impl One for A { fn name(self) -> Str => "one"; }
impl Two for A { fn name(self) -> Str => "two"; }
println(A.name());
```

```tsootr
trait One { fn name(self) -> Str; }
trait Two { fn name(self) -> Str; }
struct A;
impl One for A { fn name(self) -> Str => "one"; }
impl Two for A { fn name(self) -> Str => "two"; }
trait Convert<T> { fn convert(self) -> T; }
impl Convert<Int> for A { fn convert(self) -> Int => 1; }
impl Convert<Str> for A { fn convert(self) -> Str => "s"; }
fn both<T: Convert<Int> + Convert<Str>>(x: T) -> Str { val n: Int = x.convert(); val s: Str = x.convert(); "{n}{s}" }
val s: Str = A.convert();
println("{One.name(A)} {Two.name(A)} {s} {Convert<Int>.convert(A)} {both(A)}");
// Output: one two s 1 1s
```

```tsootr compile_fail E0601
trait Convert<T> { fn convert(self) -> T; }
struct A;
impl Convert<Int> for A { fn convert(self) -> Int => 1; }
impl Convert<Str> for A { fn convert(self) -> Str => "s"; }
val x = A.convert();
```

### 4. When neither the type nor a trait in scope provides name, the call is an error (E0204). `c4ca00d7`

```tsootr compile_fail E0204
struct A;
A.nothing();
```

### 5. T.name(args), with the name of a type before the dot, calls a function without self. `8a776afa`

```tsootr
struct P { x: Int }
struct Marker;
impl P { fn make() -> P => P { x: 1 }; fn get(self) -> Int => self.x; }
impl Marker { fn a() -> Int => 1; fn b(self) -> Int => 2; }
println("{P.make().get()} {Marker.a()} {Marker.b()}");
// Output: 1 1 2
```

```tsootr compile_fail E0204
struct P { x: Int }
impl P { fn get(self) -> Int => self.x; }
println(P.get());
```

## Dynamic dispatch

### 1. Where a type is expected, the name of a trait is a type, called a *trait type*: its … `95fcc6de`

```tsootr
trait Shape { fn area(self) -> Int; }
trait Named { fn name(self) -> Str; }
struct Sq(Int);
struct Dot;
impl Shape for Sq { fn area(self) -> Int => self.0 * self.0; }
impl Shape for Dot { fn area(self) -> Int => 0; }
impl Named for Sq { fn name(self) -> Str => "sq"; }
fn both(x: Shape + Named) -> Str => "{x.name()}{x.area()}";
val all: List<Shape> = [Sq(2), Dot];
println("{all.map(fn(s) => s.area()).sum()} {both(Sq(3))}");
// Output: 4 sq9
```

```tsootr compile_fail E0604
trait Shape { fn area(self) -> Int; }
trait Named { fn name(self) -> Str; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn both(x: Shape + Named) -> () {}
both(Dot);
```

```tsootr compile_fail E0201
trait Shape { fn area(self) -> Int; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn dots(ds: List<Dot>) -> () {}
val all: List<Shape> = [Dot];
dots(all);
```

### 2. A value of a type T: Shape converts to Shape where a Shape is expected. `44c28673`

```tsootr
trait Base { fn id(self) -> Int; }
trait Shape: Base { fn area(self) -> Int; }
struct Dot;
impl Base for Dot { fn id(self) -> Int => 7; }
impl Shape for Dot { fn area(self) -> Int => 0; }
fn base(b: Base) -> Int => b.id();
val s: Shape = Dot;
val all: List<Shape> = [Dot, Dot];
println("{base(s)} {all.len()}");
// Output: 7 2
```

```tsootr compile_fail E0201
trait Shape { fn area(self) -> Int; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn total(all: List<Shape>) -> () {}
val dots = [Dot];
total(dots);
```

```tsootr compile_fail E0201
trait Shape { fn area(self) -> Int; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn change(mut s: Shape) -> () {}
mut d = Dot;
change(&d);
```

```tsootr compile_fail E0201
val n = 1;
val f: Float = n;
```

### 3. Every trait can be used as a type. `a1a654cc`

```tsootr
trait Odd { fn plain(self) -> Int; fn with<T>(self, x: T) -> Int => 1; fn make() -> Int => 1; fn same(self, x: Self) -> Int => 1; }
struct A;
impl Odd for A { fn plain(self) -> Int => 5; }
fn f(o: Odd) -> Int => o.plain();
println(f(A));
// Output: 5
```

```tsootr compile_fail E0608
trait Odd { fn with<T>(self, x: T) -> Int; }
fn f(o: Odd) -> Int => o.with(1);
```

```tsootr compile_fail E0608
trait Odd { fn same(self, x: Self) -> Int; }
fn f(o: Odd, p: Odd) -> Int => o.same(p);
```

```tsootr compile_fail E0608
trait Odd { fn make() -> Int; }
fn f(o: Odd) -> Int => o.make();
```

### 4. A method called on a Shape that returns Self or Option<Self> gives a Shape or an … `9335d74d`

```tsootr
trait Shape: Copy { fn grown(self) -> Self; fn maybe(self) -> Option<Self>; fn area(self) -> Int; }
@derive(Copy) struct Sq(Int);
impl Shape for Sq { fn grown(self) -> Sq => Sq(self.0 + 1); fn maybe(self) -> Option<Sq> => some(Sq(9)); fn area(self) -> Int => self.0; }
fn f(s: Shape) -> Shape => s.grown();
val s: Shape = Sq(1);
val o: Option<Shape> = s.maybe();
val c: Shape = s.copy();
println("{f(s).area()} {match o { some(x) => x.area(), none => 0 }} {c.area()}");
// Output: 2 9 1
```

```tsootr compile_fail E0608
trait Shape { fn all(self) -> List<Self>; }
fn f(s: Shape) -> () { _ = s.all(); }
```

```tsootr compile_fail E0204
trait Shape { fn area(self) -> Int; }
fn f(s: Shape) -> () { val t = s.copy(); }
```

### 5. Iterator<Item = Int> says what an associated type of the trait is. `29c552c0`

```tsootr
fn sum(own it: Iterator<Item = Int>) -> Int { mut n = 0; for x in it { n += x; } n }
println(sum([1, 2].iter()));
// Output: 3
```

```tsootr compile_fail E0604
fn sum(own it: Iterator<Item = Int>) -> () {}
sum(["a"].iter());
```

```tsootr compile_fail E0608
fn sum(own it: Iterator) -> () { for x in it {} }
```

```tsootr compile_fail E0608
fn first(own it: Iterator) -> () { mut i = it; _ = i.next(); }
```

```tsootr compile_fail E0124
trait Sub2: Iterator { fn more(self) -> Int; }
fn f(own it: Sub2<Item = Int>) -> () {}
```

### 6. The type Shape satisfies the bound T: Shape when every method of Shape and of its … `24d4ecd6`

```tsootr
trait Shape { fn area(self) -> Int; fn with<T>(self, x: T) -> Int => 1; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 3; }
fn area<T: Shape>(x: T) -> Int => x.area();
val s: Shape = Dot;
println(area(s));
// Output: 3
```

```tsootr compile_fail E0604
trait Shape { fn same(self, x: Self) -> Int; }
fn area<T: Shape>(x: T) -> Int => 1;
fn f(s: Shape) -> Int => area(s);
```

```tsootr compile_fail E0604
trait Shape { val N: Int; }
fn area<T: Shape>(x: T) -> Int => 1;
fn f(s: Shape) -> Int => area(s);
```

```tsootr compile_fail E0604
trait Shape: Eq { fn area(self) -> Int; }
fn f(a: Shape, b: Shape) -> Bool => a == b;
```

### 7. In generic code, a method that can't be called on a value of a trait type runs its … `5d498b80`

```tsootr
trait Shape { val N: Int = 1; fn area(self) -> Int; fn with<T>(self, x: T) -> Str => "default {self.area()}"; }
struct Dot;
impl Shape for Dot { val N: Int = 2; fn area(self) -> Int => 3; fn with<T>(self, x: T) -> Str => "own"; }
fn see<T: Shape>(x: T) -> Str => "{x.with(1)} {T.N} {x.area()}";
val s: Shape = Dot;
println(see(Dot));
println(see(s));
// Output:
// own 2 3
// default 3 1 3
```

### 8. A trait type, also one named by a type alias, can't be the type of an impl block: neither … `f9611afa`

```tsootr compile_fail E0124
trait Shape { fn area(self) -> Int; }
trait Named { fn name(self) -> Str; }
impl Named for Shape { fn name(self) -> Str => ""; }
```

```tsootr compile_fail E0124
trait Shape { fn area(self) -> Int; }
impl Shape { fn twice(self) -> Int => 2; }
```

```tsootr compile_fail E0124
trait Shape { fn area(self) -> Int; }
type S = Shape;
impl S { fn twice(self) -> Int => 2; }
```

```tsootr
trait Shape { fn area(self) -> Int; }
trait Named { fn name(self) -> Str; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 3; }
impl<T: Shape> Named for T { fn name(self) -> Str => "shape {self.area()}"; }
println(Dot.name());
// Output: shape 3
```

```tsootr
trait Flat { fn area(self) -> Int; }
trait Titled { fn name(self) -> Str; fn twice(self) -> Str => "{self.name()}{self.name()}"; }
struct Tile;
impl Flat for Tile { fn area(self) -> Int => 3; }
impl<T: Flat> Titled for T { fn name(self) -> Str => "s{self.area()}"; }
fn title<T: Titled>(x: T) -> Str => x.name();
val all: List<Flat> = [Tile];
println("{all[0].name()} {all[0].twice()} {title(all[0])} {Titled.name(all[0])}");
// Output: s3 s3s3 s3 s3
```

```tsootr compile_fail E0204
trait Same { fn same(self, other: Self) -> Bool; }
trait Named { fn name(self) -> Str; }
impl<T: Same> Named for T { fn name(self) -> Str => ""; }
fn f(x: Same) -> Str => x.name();
```

## Generics

### 1. Functions, structs, enums, traits, impl blocks and type aliases may take type parameters: … `77445842`

```tsootr
struct Pair<A, B: Show> { a: A, b: B }
enum Maybe<T> { No, Yes(T) }
trait Conv<T> { fn conv(self) -> T; }
type Twice<T> = Pair<T, T>;
impl<A, B: Show> Pair<A, B> { fn text(self) -> Str => "{self.b}"; }
fn both<T: Show + Eq>(a: T, b: T) -> Str => "{a}{a == b}";
val p: Twice<Int> = Pair { a: 1, b: 2 };
println("{p.text()} {both(1, 1)}");
// Output: 2 1true
```

```tsootr compile_fail E1210
fn f<T, T>(a: T) -> () {}
```

```tsootr compile_fail E1210
fn f<T>(comptime T: Int, a: T) -> () {}
```

```tsootr compile_fail E1210
struct A<T> { x: T }
impl<T> A<T> { fn f<T>(self, y: T) -> () {} }
```

### 2. Bounds may also be written in a where clause after the signature. `3373a1f5`

```tsootr
trait Join<R = Self> { type Out = Self; fn join(self, other: R) -> Self.Out; }
struct M { n: Int }
impl Join for M { fn join(self, other: M) -> M => M { n: self.n + other.n }; }
impl Join<Int> for M { type Out = Int; fn join(self, other: Int) -> Self.Out => self.n * other; }
fn f<T: Join<Int>, U: Join>(t: T, u: U) -> (T.Out, U.Out) => (t.join(4), u.join(u));
val (a, b) = f(M { n: 2 }, M { n: 3 });
println("{a} {b.n}");
// Output: 8 6
```

```tsootr compile_fail E0601
trait Join<R = Self> { type Out = Self; fn join(self, other: R) -> Self.Out; }
fn g<T: Join + Join<Int>>(t: T) -> () { _ = t.join(4); }
```

```tsootr
fn total<I: Iterator<Item = Int>>(own it: I) -> Int { mut n = 0; for x in it { val y: I.Item = x; n += y; } n }
fn shown<T>(x: T) -> Str where T: Show => "{x}";
println("{total([1, 2].iter())} {shown(3)}");
// Output: 3 3
```

```tsootr compile_fail E0124
trait More: Iterator { fn more(self) -> Int; }
fn f<I: More<Item = Int>>(i: I) -> () {}
```

```tsootr compile_fail E0201
trait Ints: Iterator<Item = Int> {}
```

```tsootr
trait Weigh { type Out; fn weigh(self) -> Self.Out; }
trait Label { type Out; fn label(self) -> Self.Out; }
struct Money { n: Int }
impl Weigh for Money { type Out = Int; fn weigh(self) -> Self.Out => self.n; }
impl Label for Money { type Out = Str; fn label(self) -> Self.Out => "{self.n}"; }
fn label<T: Label>(t: T) -> T.Out => t.label();
val m = Money { n: 4 };
println("{m.weigh() + 1} {label(m)}!");
// Output: 5 4!
```

```tsootr compile_fail E0601
trait Weigh { type Out; }
trait Label { type Out; }
struct Money { n: Int }
impl Weigh for Money { type Out = Int; }
impl Label for Money { type Out = Str; }
fn f(x: Money.Out) -> () {}
```

```tsootr compile_fail E0124
struct Money { n: Int }
fn f(x: Money.Out) -> () {}
```

```tsootr compile_fail E0201
trait Source { type It: Iterator<Item = Int>; }
```

### 3. A type parameter of a trait may have a default, trait Add<R = Self>, and so may an … `e9be4202`

```tsootr
trait Join<R = Self> { type Output = Self; fn join(self, r: R) -> Self.Output; }
struct A(Int);
impl Join for A { fn join(self, r: A) -> A => A(self.0 + r.0); }
impl Join<Int> for A { type Output = Str; fn join(self, r: Int) -> Str => "{self.0}{r}"; }
val a: A = A(1).join(A(2));
val s: Str = A(1).join(5);
println("{a.0} {s}");
// Output: 3 15
```

```tsootr compile_fail E0002
struct A<T = Int> { x: T }
```

```tsootr compile_fail E0002
enum A<T = Int> { X(T) }
```

```tsootr compile_fail E0002
type A<T = Int> = List<T>;
```

### 4. A type parameter of a function may have a default too: fn get<Args = (Request,), H: … `9ab22409`

```tsootr
trait Handler<Args> { fn run(self) -> Str; }
impl Handler<(Int,)> for fn(Int) -> Int { fn run(self) -> Str => "one {self(1)}"; }
impl Handler<(Str,)> for fn(Str) -> Int { fn run(self) -> Str => "text {self("abc")}"; }
fn go<Args = (Int,), H: Handler<Args>>(h: H) -> Str => h.run();
fn list<T: Debug = Int>() -> List<T> => [];
println("{go(fn(n) => n + 1)} {go(fn(s: Str) => s.len())}");
mut xs = list();
println(xs.len());
// Output:
// one 2 text 3
// 0
```

```tsootr compile_fail E0201
fn both<T, U = Str>(t: T) -> () {}
both<Int>(1);
```

```tsootr compile_fail E0605
trait Made { fn made<T: Default = Int>(self) -> T; }
impl Made for Int { fn made<T: Default = Str>(self) -> T => T.default(); }
```

### 5. A type argument is inferred from the arguments when it isn't written. `7dddc193`

```tsootr
fn wrap<T>(own x: T) -> List<T> => [x];
val a = wrap(1);
val b = wrap<Str>("a");
println("{a} {b}");
// Output: [1] [a]
```

```tsootr compile_fail E0201
fn wrap<T>(own x: T) -> List<T> => [x];
wrap<Str>(1);
```

```tsootr compile_fail E0201
val n = 5;
val m = n<Int>;
```

```tsootr compile_fail E0201
enum Box2<T> { Full(T), Empty }
val b = Box2.Full<Int>(3);
```

```tsootr
enum Box2<T> { Full(T), Empty }
val b = Box2<Int>.Full(3);
println(b is .Full(3));
// Output: true
```

### 6. Inside a generic item, a value of type T supports only the operations of T's bounds. `907bcb3f`

```tsootr compile_fail E0604
fn f<T>(a: T, b: T) -> Bool => a == b;
```

```tsootr compile_fail E0204
fn f<T>(a: T) -> () { a.nothing(); }
```

```tsootr compile_fail E0204
fn f<T>(a: T) -> () { println(a.field); }
```

```tsootr compile_fail E0201
fn f<T: Add>(a: T, b: T) -> T => a + b;
```

```tsootr compile_fail E0604
fn f<I: Iterator>(own i: I) -> () { for x in i { println("{x:?}"); } }
```

```tsootr
fn f<T: Add<Output = T>>(a: T, b: T) -> T => a + b;
fn g<T: Add>(a: T, b: T) -> T.Output => a + b;
fn show_all<I: Iterator>(own i: I) -> Str where I.Item: Debug { mut s = ""; for x in i { s = "{s}{x:?}"; } s }
println("{f(1, 2)} {g(3, 4)} {show_all(["a"].iter())}");
// Output: 3 7 "a"
```

### 7. At each use of a generic item, every type argument implements the traits its bounds and … `a6d9679e`

```tsootr compile_fail E0604
struct A {}
fn top<T: Ord>(a: T) -> Bool => a <= a;
fn main() -> () { val f = top; println(f(A {})); }
```

```tsootr compile_fail E0604
struct A {}
fn main() -> () { println("{some(A {}).map(println):?}"); }
```

```tsootr
fn most<T: Ord + Copy>(xs: List<T>) -> T { mut m = xs[0].copy(); for x in xs { if x > m { m = x.copy(); } } m }
fn call<A, B>(f: fn(A) -> B, a: A) -> B => f(a);
val f = most;
println(f([1, 3, 2]));
println(call(most, ["a", "c"]));
println([[1], [2, 5]].map(most));
val g: fn(List<Float>) -> Float = most;
println(g([1.5]));
// Output:
// 3
// c
// [1, 5]
// 1.5
```

```tsootr compile_fail E0604
struct A;
fn f<T: Show>(x: T) -> () {}
f(A);
```

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
val s = Shown { x: A };
```

```tsootr compile_fail E0604
struct A;
enum Maybe<T: Show> { No, Yes(T) }
val s = Maybe.Yes(A);
```

```tsootr compile_fail E0604
struct A;
struct Tup<T: Show>(T);
val s = Tup(A);
```

```tsootr compile_fail E0604
fn f<I: Iterator<Item = Int>>(own i: I) -> () {}
f(["a"].iter());
```

```tsootr compile_fail E0604
struct A;
fn f<T>(x: T) -> () where T: Show {}
f(A);
```

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
fn f(x: Shown<A>) -> () {}
```

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
struct Holds { all: List<Shown<A>> }
```

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
fn f<T>(x: Shown<T>) -> () {}
```

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
val none_yet: List<Shown<A>> = [];
```

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
type Twice<T> = Shown<T>;
fn f(x: Twice<A>) -> () {}
```

```tsootr compile_fail E0604
struct A;
type Only<T: Show> = List<T>;
fn f(x: Only<A>) -> () {}
```

```tsootr
struct A;
struct Shown<T: Show> { x: T }
type Of<T> = Shown<T>;
fn f<T: Show>(x: Shown<T>, y: Of<Int>) -> Str => "{x.x}{y.x}";
println(f(Shown { x: "a" }, Shown { x: 1 }));
// Output: a1
```

### 8. A generic item is compiled once for each distinct list of type arguments … `4f2d0786`

Not testable: a program behaves the same however its generic code is compiled.

### 9. These are not part of the language: type parameters that take parameters, specialisation, … `392491e2`

```tsootr compile_fail E0002
struct A<F<_>> { x: Int }
```

```tsootr compile_fail E0002
fn f<...T>(x: Int) -> () {}
```

```tsootr compile_fail E0411
struct A<comptime S: Str> { x: Int }
```

```tsootr compile_fail E0411
fn f<comptime S: Bool>() -> () {}
```

```tsootr compile_fail E0606
trait Named { fn name(self) -> Str; }
impl<T> Named for T { fn name(self) -> Str => "any"; }
impl Named for Int { fn name(self) -> Str => "int"; }
```

## Length parameters

### 1. A parameter comptime N: Int in a type parameter list is a length. `c5ea3444`

```tsootr
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn size<T, comptime N: Int>(xs: [T; N]) -> Int => N;
val g = Grid { cells: [1, 2, 3] };
println("{size(g.cells)} {size(["a"])}");
// Output: 3 1
```

```tsootr compile_fail E0410
struct Grid<T, comptime N: Int> { cells: [T; T] }
```

### 2. A length is inferred from the argument types, or written as a type argument: Grid<Int, … `c70b5700`

```tsootr
val W: Int = 4;
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn size<comptime N: Int>() -> Int => N;
fn pass<comptime N: Int>(xs: [Int; N]) -> Int => size<N>();
val g: Grid<Int, 2> = Grid { cells: [1, 2] };
fn named() -> Int => size<W>();
println("{size<2>()} {named()} {pass([1, 2, 3])} {g.cells.len()}");
// Output: 2 4 3 2
```

### 3. A length where the parameter is a type, and a type where it is a length are errors … `7302e738`

```tsootr compile_fail E0201
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn f(g: Grid<2, 2>) -> () {}
```

```tsootr compile_fail E0201
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn f(g: Grid<Int, Int>) -> () {}
```

```tsootr compile_fail E0410
fn f(xs: [Int; -1]) -> () {}
```

```tsootr compile_fail E0201
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn f(g: Grid<Int, 2>) -> () {}
f(Grid { cells: [1, 2, 3] });
```

```tsootr compile_fail E0410
val a = [0; -4];
```

```tsootr compile_fail E1302
fn zeros(comptime n: Int) -> Int { val a = [0; n]; a.len() }
println(zeros(comptime 2 - 6));
```

### 4. Lengths are equal when their values are. `3116d805`

```tsootr
val WIDTH: Int = 3;
fn fill<comptime N: Int>(xs: [Int; N]) -> [Int; N] => xs;
fn zeros(comptime n: Int) -> [Int; n] => [0; n];
fn f() -> Str {
    val a: [Int; 4] = zeros(comptime WIDTH + 1);
    val b: [Int; WIDTH] = [1, 2, 3];
    val c: [Int; 3] = fill(b);
    "{a.len()} {c.len()}"
}
println(f());
// Output: 4 3
```

The type of a constant, too, contains the value:

```tsootr
struct Box<T> { v: T }
fn sevens(comptime n: Int) -> [Int; n] => [7; n];
val A = [0; comptime 3 - 1];
val B = Box { v: [some([1; comptime 1 + 0]); comptime 1 + 1] };
val C = sevens(comptime A.len() + 1);
fn main() -> () with Stdio {
    val a: [Int; 2] = A;
    println("{A} {a == A} {B.v:?} {C}");
}
// Output: [0, 0] true [some([1]), some([1])] [7, 7, 7]
```

```tsootr compile_fail E0201
fn zeros(comptime n: Int) -> [Int; n] => [0; n];
fn f<comptime N: Int>() -> [Int; 4] => zeros(comptime N + 1);
```

### 5. Types can't compute with a length: T; N * 2] is not a type (E0410). `6ae9434a`

```tsootr compile_fail E0410
fn f<T, comptime N: Int>(xs: [T; N * 2]) -> () {}
```

```tsootr
fn pairs<comptime N: Int>(xs: [Int; N]) -> Int { comptime assert(N % 2 == 0); N / 2 }
println(pairs([1, 2, 3, 4]));
// Output: 2
```

### 6. Each length used produces a separate copy, like each type argument. `e0d4c720`

Not testable: a program behaves the same however its generic code is compiled.
