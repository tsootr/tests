# Tests for the rules about [structs, enums and methods](https://github.com/tsootr/lang/blob/main/docs/rules/05-types.md)

The rules `R05xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Structs

### R0501 A struct has named fields `552175a1`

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

### R0502 A field can have a default value `245580a8`

Shown by the tests of R0501.

### R0503 The fields of a struct have different names `5bd46783`

```tsootr compile_fail E1210
struct P { x: Int, x: Str }
```

### R0504 A field is private to its module `d878b33b`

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

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### R0505 A struct literal gives every field once `a9a47329`

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val p = P { x: 1 };
```

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val p = P { x: 1, x: 2, y: 1 };
```

Shown by the tests of R0506.

### R0506 A variable can stand for the field with its name `e1441352`

```tsootr
@derive(Debug) struct P { x: Int, y: Int, tags: List<Int> = [] }
val x = 1;
val p = P { x, y: 2, tags: [3] };
val q = P { y: 9, ..p };
println("{q:?}");
// Output: P { x: 1, y: 9, tags: [3] }
```

### R0507 A literal can take the other fields from a value `51e16e05`

```tsootr compile_fail E0302
@derive(Copy) struct P { x: Int, tags: List<Int> }
val p = P { x: 1, tags: [] };
val q = P { x: 2, ..p };
println(p.tags.len() + q.tags.len());
```

Shown by the tests of R0506.

### R0508 A struct with a private field is made in its module `b893828f`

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

### R0509 A tuple struct has positional fields `fa00b313`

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

```tsootr compile_fail E1202
import ~/ids.{UserId};
val u = UserId(1);
```

```tsootr compile_fail E1202
import ~/ids.{id};
println(id().0);
```

### R0510 A positional field has no visibility of its own `de31c00d`

```tsootr compile_fail E0002
struct UserId(pub Int);
```

Shown by the tests of R0509.

### R0511 A struct can have no fields `5b58c67f`

```tsootr
struct Marker;
val a = Marker;
fn take(m: Marker) -> Str => "taken";
println("{take(a)} {take(Marker)}");
// Output: taken taken
```

### R0512 A struct is a type of its own `bdf6e0c5`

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

### R0513 `@open` makes all fields as visible as the struct `b476d259`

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

### R0514 Where `@open` stands `458f406e`

```tsootr compile_fail E1203
@open struct P { x: Int }
```

```tsootr compile_fail E1203
@open pub struct P { pub x: Int }
```

```tsootr compile_fail E1203
@open pub struct P { x: Int, invariant x > 0, }
```

### R0515 Only fields that exist can be named `606ddbbc`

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

## Enums

### R0516 An enum has variants `27a8abd6`

```tsootr
@derive(Debug) enum Shape { Empty, Circle(r: Int), Rect(Int, Int), }
println("{Shape.Empty:?} {Shape.Circle(r: 1):?} {Shape.Rect(1, 2):?}");
// Output: Empty Circle(r: 1) Rect(1, 2)
```

```tsootr
enum Nothing {}
val none_of_them: Option<Nothing> = none;
println(none_of_them.is_none());
// Output: true
```

### R0517 How a variant is written `fc743dad`

```tsootr
enum Shape { Empty, Circle(r: Int) }
fn size(s: Shape) -> Int => match s { .Empty => 0, Circle(r) => r };
val s: Shape = .Circle(r: 3);
println("{size(s)} {size(Shape.Empty)} {size(.Circle(r: 4))}");
// Output: 3 0 4
```

```tsootr compile_fail E0218
enum Shape { Empty }
val s = .Empty;
```

### R0518 Only variants that exist can be named `8d096695`

```tsootr compile_fail E0204
enum Shape { Empty }
val s = Shape.Square;
```

### R0519 Variants have different names `1bddb4cf`

```tsootr compile_fail E1210
enum Shape { A, A }
```

```tsootr compile_fail E1210
enum Shape { A(x: Int, x: Int) }
```

### R0520 `@repr(Int)` stores each variant as a number `db593755`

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

```tsootr compile_fail E1301
@repr(Int)
enum WithData { A(Int) }
```

### R0521 The number of a variant `8767bdd6`

```tsootr
@repr(Int) enum Step { A, B, C = 7, D }
println("{Step.A.to_int()} {Step.B.to_int()} {Step.C.to_int()} {Step.D.to_int()}");
// Output: 0 1 7 8
```

```tsootr
@repr(Int) enum Side { Left = -2, Middle, Right = 2 }
println("{Side.Left.to_int()} {Side.Middle.to_int()} {Side.Right.to_int()}");
println("{Side.from_int(-2) is some(.Left)} {Side.from_int(3) is none}");
// Output:
// -2 -1 2
// true true
```

```tsootr compile_fail E0002
@repr(Int) enum Flags { A = 1 + 2 }
```

```tsootr compile_fail E0002
val LIMIT: Int = 5;
@repr(Int) enum Flags { A = LIMIT }
```

```tsootr compile_fail E0202
@repr(Int) enum Last { A = 9223372036854775807, B }
```

Shown by the tests of R0520.

### R0522 Variants have different numbers `1459367c`

```tsootr compile_fail E1210
@repr(Int)
enum Twice { A = 1, B = 0, C }
```

### R0523 Only `@repr(Int)` allows numbers `d14f2bfb`

```tsootr compile_fail E1301
enum Plain { A = 1 }
```

### R0524 A number can become a variant again `ea829d79`

Shown by the tests of R0520.

### R0525 A type can't contain itself `7a6bc7c6`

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

## Type aliases

### R0526 An alias is another name for a type `c0865901`

```tsootr
type Meters = Int;
type Rows = List<List<Meters>>;
val a: Meters = 3;
val b: Int = a;
val rows: Rows = [[b]];
println("{b} {rows}");
// Output: 3 [[3]]
```

### R0527 An alias can't refer to itself `32f90771`

```tsootr compile_fail E0216
type Tree = List<Tree>;
```

```tsootr compile_fail E0216
type One = Two;
type Two = List<One>;
```

## Methods

### R0528 Methods stand in `impl` blocks `8e11ac8d`

Shown by the tests of R0529.

### R0529 The blocks of a type are in its module `81c2be42`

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

### R0530 `self` is the first parameter of a method `cbe05e91`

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

```tsootr compile_fail E0124
struct C { n: Int }
impl C { fn up(by: Int, self) -> Int => self.n + by; }
```

```tsootr compile_fail E0124
fn get(self) -> Int => 1;
```

### R0531 A function without `self` is called on the type `c08f9408`

```tsootr compile_fail E0204
struct C { n: Int }
impl C { fn new(n: Int) -> C => C { n }; }
println(C { n: 1 }.new(2).n);
```

Shown by the tests of R0533.

### R0532 A method needs a value `afd219f6`

```tsootr compile_fail E0204
struct P { x: Int }
impl P { fn get(self) -> Int => self.x; }
println(P.get());
```

### R0533 The name of a struct without fields calls both `bcb19dac`

```tsootr
struct P { x: Int }
struct Marker;
impl P { fn make() -> P => P { x: 1 }; fn get(self) -> Int => self.x; }
impl Marker { fn a() -> Int => 1; fn b(self) -> Int => 2; }
println("{P.make().get()} {Marker.a()} {Marker.b()}");
// Output: 1 1 2
```

### R0534 An `impl` block can declare constants `45cf2a82`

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

### R0535 `Self` is the type of the block `a85d10ad`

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

### R0536 What the blocks of a type declare has different names `0b89c49b`

```tsootr compile_fail E1210
struct A;
impl A { fn f(self) -> Int => 1; fn f(self) -> Int => 2; }
```

```tsootr compile_fail E1210
struct A;
impl A { fn f(self) -> Int => 1; }
impl A { val f: Int = 1; }
```

### R0537 Blocks for other type arguments are separate `ec4d6405`

```tsootr
struct Id<T> { x: T }
impl Id<Int> { fn show_it(self) -> Str => "int"; }
impl Id<Str> { fn show_it(self) -> Str => "str"; }
println("{Id { x: 1 }.show_it()} {Id { x: "a" }.show_it()}");
// Output: int str
```

### R0538 A variant's name isn't used again `cfe34341`

```tsootr compile_fail E1210
enum E { New }
impl E { fn New() -> E => .New; }
```

### R0539 A method can have the name of a field or a variant `33f965a2`

```tsootr
struct P { size: Int }
impl P { fn size(self) -> Int => self.size * 10; }
val p = P { size: 1 };
val r: Result<Int, Str> = Result.ok(3);
println("{p.size} {p.size()} {r.ok() ?? 0}");
// Output: 1 10 3
```

## Layout

### R0540 The compiler chooses the layout `e08903fd`

Not testable: a program can't observe the order of fields or an address.

### R0541 `@repr(C)` and `@repr(packed)` fix the layout of a struct `88da7dec`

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

### R0542 The types with a fixed layout `f4b8f401`

Shown by the tests of R0541.

### R0543 `@repr(C)` lays out the fields like C `3f3f142f`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`.

### R0544 `@repr(packed)` leaves no space between fields `4ac4ab69`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `programs` in `bootstrap/crates/driver/tests/layout.rs`.

### R0545 A packed field is used like every other `f5045acd`

```tsootr
@repr(packed)
struct Tight { kind: Byte, size: UInt32 }
fn grow(mut n: UInt32) -> () { n *= 2; }
mut t = Tight { kind: 1, size: 21 };
grow(&t.size);
println("{t.kind} {t.size}");
// Output: 1 42
```

### R0546 The fields of a fixed layout have fixed layouts `967c5651`

Tested by `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

```tsootr compile_fail E1301
@repr(C)
struct Pair { of: (Int, Int) }
```

### R0547 A struct with a fixed layout has no type parameters `49fd6030`

```tsootr
@repr(C)
struct Block<comptime N: Int> { n: Byte, data: [UInt16; N] }
val b = Block { n: 2, data: [7, 8, 9] };
println("{b.data}");
// Output: [7, 8, 9]
```

```tsootr compile_fail E1301
@repr(packed)
struct Pair<T> { a: T, b: T }
```

### R0548 An enum has no fixed layout `13c275f3`

```tsootr compile_fail E1301
@repr(C)
enum Color { Red, Green }
```

### R0549 The size of a struct can't depend on itself `9d72648a`

Shown by the tests of R0546.

### R0550 The space between fields has no defined value `629c80fd`

Not testable: it says what a program can't rely on.

### R0551 Bytes can be viewed as values of a type `66ddf01f`

Planned.
