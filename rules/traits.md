# Tests for the rules about [traits](https://github.com/tsootr/lang/blob/main/docs/rules/06-traits.md)

The rules `R06xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Declaring a trait

### R0601 What a trait declares `d2026eab`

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

### R0602 A method of a trait can have a body `55576991`

Shown by the tests of R0601.

### R0603 What a trait declares has different names `768587e7`

```tsootr compile_fail E1210
trait Shape { fn area(self) -> Int; val area: Int; }
```

```tsootr compile_fail E1210
trait Shape { fn area(self) -> Int; }
struct Sq(Int);
impl Shape for Sq { fn area(self) -> Int => 1; fn area(self) -> Int => 2; }
```

### R0604 A trait can require other traits `131418af`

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

### R0605 An associated type can have bounds `ae2161d2`

```tsootr compile_fail E0604
trait Source { type Iter: Iterator; }
struct A;
impl Source for A { type Iter = Int; }
```

### R0606 A constant of a trait has a type, and may have a value `c9e6db57`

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

```tsootr
trait Bounded { val LIMIT: Int; val NAME: Str = "any"; }
struct First {}
struct Second {}
impl Bounded for First { val LIMIT: Int = 3; }
impl Bounded for Second { val LIMIT: Int = 4; val NAME: Str = "b"; }
println("{First.LIMIT} {First.NAME} {Second.LIMIT} {Second.NAME}");
// Output: 3 any 4 b
```

```tsootr compile_fail E0002
trait Limited { val LIMIT; }
```

```tsootr compile_fail E0002
trait Limited { val LIMIT: Int; }
struct A {}
impl Limited for A { val LIMIT = 3; }
```

```tsootr compile_fail E0605
trait Limited { val LIMIT: Int; }
struct A {}
impl Limited for A {}
```

### R0607 Contracts of a trait hold for every implementation `4f3a2620`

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

```tsootr
trait Store {
    fn size(self) -> Int;
    fn put(mut self, n: Int) -> () requires n > 0 ensures self.size() > 0;
}
struct First { n: Int }
impl Store for First { fn size(self) -> Int => self.n; fn put(mut self, n: Int) -> () { if n < 9 { self.n = n; } } }
struct B { xs: List<Int> }
impl Store for B { fn size(self) -> Int => self.xs.len(); fn put(mut self, n: Int) -> () { if n < 9 { self.xs.push(n); } } }

test "contracts" {
    mut a = First { n: 0 };
    a.put(1);
    expect_panics(fn() { mut z = First { n: 0 }; z.put(0); }, "requires `n > 0`");
    expect_panics(fn() { mut b = B { xs: [] }; b.put(0); }, "requires `n > 0`");
    expect_panics(fn() { mut z = First { n: 0 }; z.put(9); }, "ensures `self.size() > 0`");
    expect_panics(fn() { mut b = B { xs: [] }; b.put(9); }, "ensures `self.size() > 0`");
}
```

## Implementing a trait

### R0608 A type implements a trait only when it says so `d49959bb`

```tsootr compile_fail E0604
trait Named { fn name(self) -> Str; }
struct A;
impl A { fn name(self) -> Str => "a"; }
fn see<T: Named>(x: T) -> Str => x.name();
println(see(A));
```

### R0609 An `impl` gives everything that has no default `5020aa81`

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

### R0610 An `impl` gives nothing else `b2c18728`

```tsootr compile_fail E0605
trait T { fn f(self) -> Int; }
struct A;
impl T for A { fn f(self) -> Int => 1; fn g(self) -> Int => 1; }
```

### R0611 A method has the signature of the trait `3c9cb3ec`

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
@derive(Error, Debug) @{ msg: "no" } struct No {}
trait T { fn f(self) -> Int fails No; }
struct A;
impl T for A { fn f(self) -> Int => 1; }
```

Shown by the tests of R0612.

### R0612 The names of parameters may differ `4bd73eff`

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

### R0613 A constant has the type of the trait `108dfd1c`

```tsootr compile_fail E0605
trait Limited { val LIMIT: Int; }
struct A;
impl Limited for A { val LIMIT: Str = "a"; }
```

### R0614 `Self` and `Self.Item` stand for what the `impl` gives `f27bd19b`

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

### R0615 An associated type can't be made from itself `19e56631`

```tsootr compile_fail E0216
trait J { type A; type B; }
struct M { n: Int }
impl J for M { type A = Self.B; type B = List<Self.A>; }
```

### R0616 An `impl` can promise more, but not ask for more `ee30677e`

```tsootr compile_fail E1704
trait Half { fn half(self, n: Int) -> Int; }
struct A;
impl Half for A { fn half(self, n: Int) -> Int requires n > 1 => n / 2; }
```

```tsootr compile_fail E1704
trait Half { fn half(self, n: Int) -> Int; }
struct A {}
impl Half for A { fn half(self, n: Int) -> Int requires n > 0 => n / 2; }
```

```tsootr
trait Half { fn half(self, n: Int) -> Int; }
struct A {}
impl Half for A { fn half(self, n: Int) -> Int ensures result * 2 == n => n / 2; }

test "contracts" {
    expect(A {}.half(4) == 2);
    expect_panics(fn() { _ = A {}.half(3); }, "result * 2 == n");
}
```

Shown by the tests of R0607.

## Constants

### R0617 A constant is read through a type `a689bafe`

Shown by the tests of R0606.

### R0618 A type's own constant hides the one of a trait `b5ed41e2`

Shown by the tests of R0606.

### R0619 Two traits with the same constant are ambiguous `4c7eb032`

```tsootr compile_fail E0601
trait One { val N: Int = 1; }
trait Two { val N: Int = 2; }
struct A;
impl One for A {}
impl Two for A {}
println(A.N);
```

## Coherence

### R0620 A type implements a trait at most once `c3c27ab1`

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

### R0621 A trait with other type arguments is another trait `9a1f5798`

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

### R0622 The bounds of an implementation count `bb2eb127`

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

### R0623 An implementation is with the trait or the type `e72c493d`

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

### R0624 An `impl` isn't for an associated type `afc4ce39`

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

### R0625 Only `Copy` has a method `copy` `552c438e`

```tsootr compile_fail E0602
struct A;
impl A { fn copy(self) -> A => A; }
```

```tsootr compile_fail E0602
trait T { fn copy(self) -> Int; }
```

### R0626 Only `Drop` has a method `drop` `9f0a97c5`

```tsootr compile_fail E0602
struct A;
impl A { fn drop(mut self) -> () {} }
```

```tsootr compile_fail E0602
trait T { fn drop(mut self) -> (); }
```

```tsootr compile_fail E0602
struct A;
impl Drop for A { fn drop(mut self) -> () {} }
mut a = A;
a.drop();
```

### R0627 Other things can be called `copy` and `drop` `18cc2c58`

```tsootr
fn copy(drop: Int) -> Int => drop + 1;
fn drop(copy: Int) -> Int => copy + 2;
val copied = copy(1);
println("{copied} {drop(1)}");
// Output: 2 3
```

## Which method a call runs

### R0628 The order of the search `bcd99b65`

Shown by the tests of R0632.

### R0629 A method of the type comes first `167e34e6`

```tsootr
trait Named { fn name(self) -> Str; }
struct A;
impl A { fn name(self) -> Str => "own"; }
impl Named for A { fn name(self) -> Str => "trait"; }
val xs: [Int; 3] = [3, 1, 2];
println("{A.name()} {Named.name(A)} {xs.contains(1)} {xs.len()}");
// Output: own trait true 3
```

### R0630 An array has the reading methods of a list `6fb17699`

```tsootr compile_fail E0204
mut xs: [Int; 2] = [1, 2];
xs.push(3);
```

```tsootr
val a: [Int; 3] = [3, 1, 2];
println("{a.contains(1)} {a.sorted()} {a.map(fn(x) => x + 1)}");
// Output: true [1, 2, 3] [4, 2, 3]
```

### R0631 A method of a trait needs the trait in scope `a116ec00`

Shown by the tests of R0632.

### R0632 An imported module brings its traits for their methods `120eab64`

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

### R0633 Two traits with the same method are ambiguous `93bef46c`

```tsootr compile_fail E0601
trait One { fn name(self) -> Str; }
trait Two { fn name(self) -> Str; }
struct A;
impl One for A { fn name(self) -> Str => "one"; }
impl Two for A { fn name(self) -> Str => "two"; }
println(A.name());
```

### R0634 `Trait.name(x)` calls the method of one trait `4042d8f5`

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

### R0635 Several implementations of one trait are chosen by types `141f4b48`

```tsootr compile_fail E0601
trait Convert<T> { fn convert(self) -> T; }
struct A;
impl Convert<Int> for A { fn convert(self) -> Int => 1; }
impl Convert<Str> for A { fn convert(self) -> Str => "s"; }
val x = A.convert();
```

Shown by the tests of R0634.

### R0636 A method that isn't found is an error `0b567f1a`

```tsootr compile_fail E0204
struct A;
A.nothing();
```

### R0637 An import never changes which method runs `d839ca8b`

Not testable: it follows from R0629 and R0633.

## Traits as types

### R0638 The name of a trait is a type `a846063e`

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

```tsootr
trait Form { fn area(self) -> Int; }
struct Square { a: Int }
struct Rect { a: Int, b: Int }
impl Form for Square { fn area(self) -> Int => self.a * self.a; }
impl Form for Rect { fn area(self) -> Int => self.a * self.b; }
val all: List<Form> = [Square { a: 2 }, Rect { a: 2, b: 5 }];
for s in all { println(s.area()); }
val dyn = 1;
println(dyn);
// Output:
// 4
// 10
// 1
```

### R0639 `A + B` is the type of what implements both `8e0a9026`

```tsootr compile_fail E0604
trait Shape { fn area(self) -> Int; }
trait Named { fn name(self) -> Str; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn both(x: Shape + Named) -> () {}
both(Dot);
```

```tsootr
trait A { fn a(self) -> Int; }
trait B { fn b(self) -> Int; }
struct S {}
impl A for S { fn a(self) -> Int => 1; }
impl B for S { fn b(self) -> Int => 2; }
fn sum(x: A + B) -> Int => x.a() + x.b();
println(sum(S {}));
// Output: 3
```

Shown by the tests of R0638.

### R0640 A trait type doesn't depend on its values `5e33c118`

```tsootr compile_fail E0201
trait Shape { fn area(self) -> Int; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn dots(ds: List<Dot>) -> () {}
val all: List<Shape> = [Dot];
dots(all);
```

### R0641 A value becomes a trait type where one is expected `f4dbae87`

```tsootr compile_fail E0201
trait Shape { fn area(self) -> Int; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn change(mut s: Shape) -> () {}
mut d = Dot;
change(&d);
```

Shown by the tests of R0642.

### R0642 A trait type becomes a smaller one `4eed0e33`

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

### R0643 No other value converts by itself `08af6123`

```tsootr compile_fail E0201
val n = 1;
val f: Float = n;
```

### R0644 What contains a value doesn't convert `1b37a573`

```tsootr compile_fail E0201
trait Shape { fn area(self) -> Int; }
struct Dot;
impl Shape for Dot { fn area(self) -> Int => 0; }
fn total(all: List<Shape>) -> () {}
val dots = [Dot];
total(dots);
```

### R0645 Every trait can be a type `6385e0e0`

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

### R0646 A method that returns `Self` gives the trait type `9fdf6f28`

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

### R0647 `Self` inside another type can't be returned `1954a9ca`

```tsootr compile_fail E0608
trait Shape { fn all(self) -> List<Self>; }
fn f(s: Shape) -> () { _ = s.all(); }
```

### R0648 `.copy()` on a trait type needs a trait that requires `Copy` `4c3bddf5`

```tsootr compile_fail E0204
trait Shape { fn area(self) -> Int; }
fn f(s: Shape) -> () { val t = s.copy(); }
```

```tsootr
trait Shape: Copy { fn area(self) -> Int; }
@derive(Copy) struct Sq(Int);
impl Shape for Sq { fn area(self) -> Int => self.0; }
val s: Shape = Sq(4);
val t = s.copy();
println("{s.area()} {t.area()}");
// Output: 4 4
```

### R0649 A trait type can say what an associated type is `d16efd9c`

```tsootr
fn sum(own it: Iterator<Item = Int>) -> Int { mut n = 0; for x in it { n += x; } n }
println(sum([1, 2].iter()));
// Output: 3
```

```tsootr compile_fail E0604
fn sum(own it: Iterator<Item = Int>) -> () {}
sum(["a"].iter());
```

```tsootr
fn first(mut it: Iterator<Item = Int>) -> Int => (it.next() ?? 0) + 1;
mut it: Iterator<Item = Int> = [7, 8].iter();
println(first(&it));
println(first(&it));
// Output:
// 8
// 9
```

```tsootr compile_fail E0201
mut it: Iterator<Item = Str> = ["a"].iter();
val n: Option<Int> = it.next();
```

### R0650 The trait itself declares this associated type `32c4ee34`

```tsootr compile_fail E0124
trait Sub2: Iterator { fn more(self) -> Int; }
fn f(own it: Sub2<Item = Int>) -> () {}
```

### R0651 An associated type that isn't given is unknown `2e043c47`

```tsootr compile_fail E0608
fn sum(own it: Iterator) -> () { for x in it {} }
```

```tsootr compile_fail E0608
fn first(own it: Iterator) -> () { mut i = it; _ = i.next(); }
```

### R0652 When a trait type meets its own bound `ee57af38`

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

### R0653 A trait type has no `Eq`, `Ord` or `Hash` `36123bb9`

```tsootr compile_fail E0604
trait Shape: Eq { fn area(self) -> Int; }
fn f(a: Shape, b: Shape) -> Bool => a == b;
```

### R0654 Generic code runs the default where it must `e3bfeabf`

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

### R0655 The constant of a trait type is the one of the trait `22aad9cf`

Shown by the tests of R0654.

### R0656 A trait type has no `impl` block `8b05da35`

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

### R0657 An `impl` for all types of a trait covers the trait type `2d622d5c`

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
