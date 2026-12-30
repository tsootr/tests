# Tests for the rules about [generics](https://github.com/tsootr/lang/blob/main/docs/rules/23-generics.md)

The rules `R23xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Type parameters

### R2301 What can have type parameters `0a1d4f61`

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

### R2302 The parameters of an item have different names `c89ef0e8`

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

### R2303 A bound can stand after the signature `19980c07`

Shown by the tests of R2304.

### R2304 A bound can say what an associated type is `039a3e69`

```tsootr
fn total<I: Iterator<Item = Int>>(own it: I) -> Int { mut n = 0; for x in it { val y: I.Item = x; n += y; } n }
fn shown<T>(x: T) -> Str where T: Show => "{x}";
println("{total([1, 2].iter())} {shown(3)}");
// Output: 3 3
```

```tsootr
fn sum_of<I: Iterator<Item = Int>>(own it: I) -> Int { mut n = 0; for x in it { n += x; } n }
fn both<A: Iterator<Item = Int>, B>(own a: A, own b: B) -> Int where B: Iterator<Item = Int> => sum_of(a) + sum_of(b);
println(both([1, 2].iter(), [3].iter()));
// Output: 6
```

```tsootr compile_fail E0604
fn total<I: Iterator<Item = Int>>(own it: I) -> Int { mut n = 0; for x in it { n += x; } n }
println(total(["a"].iter()));
```

### R2305 The trait of the bound declares this associated type `b987bda3`

```tsootr compile_fail E0124
trait More: Iterator { fn more(self) -> Int; }
fn f<I: More<Item = Int>>(i: I) -> () {}
```

### R2306 Other places can't say it `d5f9a2ad`

```tsootr compile_fail E0201
trait Ints: Iterator<Item = Int> {}
```

```tsootr compile_fail E0201
trait Source { type It: Iterator<Item = Int>; }
```

## Associated types

### R2307 The bound says which associated type is meant `4ee1cab1`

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

### R2308 Two bounds with the same associated type are ambiguous `d309c29f`

```tsootr compile_fail E0601
trait Join<R = Self> { type Out = Self; fn join(self, other: R) -> Self.Out; }
fn g<T: Join + Join<Int>>(t: T) -> () { _ = t.join(4); }
```

```tsootr
fn both<T: Add + Sub>(a: T, b: T) -> () {
    val sum = a + b;
    val rest = a - b;
}
both(1, 2);
```

```tsootr
fn twice<T: Add<Output = T> + Sub>(a: T) -> T => a + a;
assert(twice(2) == 4);
```

### R2309 `Money.Out` needs one answer `a32885ae`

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

### R2310 An associated type is a type of its own `b3bf5a5f`

```tsootr compile_fail E0201
fn f<T: Add>(a: T, b: T) -> T => a + b;
```

```tsootr
fn f<T: Add<Output = T>>(a: T, b: T) -> T => a + b;
fn g<T: Add>(a: T, b: T) -> T.Output => a + b;
fn show_all<I: Iterator>(own i: I) -> Str where I.Item: Debug { mut s = ""; for x in i { s = "{s}{x:?}"; } s }
println("{f(1, 2)} {g(3, 4)} {show_all(["a"].iter())}");
// Output: 3 7 "a"
```

## Defaults

### R2311 A type parameter of a trait can have a default `6546e87f`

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

```tsootr
trait Meet<R = Self> { type Out = Self; fn join(self, other: R) -> Self.Out; }
struct M { n: Int }
impl Meet for M { fn join(self, other: M) -> M => M { n: self.n + other.n }; }
impl Meet<Int> for M { type Out = Int; fn join(self, other: Int) -> Int => self.n * other; }
val m: M = M { n: 2 }.join(M { n: 3 });
println(m.n);
val n: Int = M { n: 2 }.join(5);
println(n);
// Output:
// 5
// 10
```

```tsootr
struct Money { cents: Int }
impl Add for Money { fn add(self, other: Money) -> Money => Money { cents: self.cents + other.cents }; }
println((Money { cents: 5 } + Money { cents: 7 }).cents);
// Output: 12
```

Shown by the tests of R2307.

### R2312 Only traits and functions have such defaults `fe841d6b`

```tsootr compile_fail E0002
struct A<T = Int> { x: T }
```

```tsootr compile_fail E0002
enum A<T = Int> { X(T) }
```

```tsootr compile_fail E0002
type A<T = Int> = List<T>;
```

### R2313 The default of a function is used last `5835b4b4`

Shown by the tests of R2314.

### R2314 A default can give a closure its types `8883c4be`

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

### R2315 A method of an `impl` has no defaults of its own `bfb6ff40`

```tsootr compile_fail E0605
trait Made { fn made<T: Default = Int>(self) -> T; }
impl Made for Int { fn made<T: Default = Str>(self) -> T => T.default(); }
```

## Type arguments

### R2316 Type arguments are inferred `08eeb1b6`

```tsootr
fn wrap<T>(own x: T) -> List<T> => [x];
val a = wrap(1);
val b = wrap<Str>("a");
println("{a} {b}");
// Output: [1] [a]
```

### R2317 A written type argument decides `3fd54894`

```tsootr compile_fail E0201
fn wrap<T>(own x: T) -> List<T> => [x];
wrap<Str>(1);
```

Shown by the tests of R2316.

### R2318 All type arguments are written, or none `6731459f`

```tsootr compile_fail E0201
fn both<T, U = Str>(t: T) -> () {}
both<Int>(1);
```

```tsootr compile_fail E0201
val n = Int<Str>.MAX;
```

### R2319 Only functions and types take type arguments `bb5a62ec`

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

### R2320 A value of type `T` can do what its bounds say `83bc8a0d`

```tsootr compile_fail E0604
fn f<T>(a: T, b: T) -> Bool => a == b;
```

```tsootr compile_fail E0204
fn f<T>(a: T) -> () { a.nothing(); }
```

```tsootr compile_fail E0204
fn f<T>(a: T) -> () { println(a.field); }
```

### R2321 A value of an associated type can do what its bounds say `12005db8`

```tsootr compile_fail E0604
fn f<I: Iterator>(own i: I) -> () { for x in i { println("{x:?}"); } }
```

Shown by the tests of R2310.

### R2322 Every type argument meets the bounds `94eaefb9`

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

### R2323 A type is checked also where it is only written `814be198`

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

### R2324 An alias needs no bounds `1dda6f7c`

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

```tsootr compile_fail E0604
struct A;
struct Shown<T: Show> { x: T }
type Many<T> = List<Option<Shown<T>>>;
fn f(x: Many<A>) -> () {}
```

```tsootr
struct A;
struct Shown<T: Show> { x: T }
type Of<T> = Shown<T>;
fn f<T: Show>(x: Shown<T>, y: Of<Int>) -> Str => "{x.x}{y.x}";
println(f(Shown { x: "a" }, Shown { x: 1 }));
// Output: a1
```

```tsootr
struct Cell2<T> { value: T }
type Row<T> = Cell2<List<T>>;
val a = Row { value: [1] };
val b = Row<Str> { value: [] };
println("{a.value} {b.value.len()}");
// Output: [1] 0
```

### R2325 Each list of type arguments has its own copy `103604e4`

Not testable: a program behaves the same however its generic code is compiled.

### R2326 What generics can't do `163b33d0`

```tsootr compile_fail E0002
struct A<F<_>> { x: Int }
```

```tsootr compile_fail E0002
fn f<...T>(x: Int) -> () {}
```

```tsootr compile_fail E0606
trait Named { fn name(self) -> Str; }
impl<T> Named for T { fn name(self) -> Str => "any"; }
impl Named for Int { fn name(self) -> Str => "int"; }
```

## Lengths

### R2327 A length is a `comptime` type parameter `ed866f93`

```tsootr compile_fail E0411
struct A<comptime S: Str> { x: Int }
```

```tsootr compile_fail E0411
fn f<comptime S: Bool>() -> () {}
```

Shown by the tests of R2328.

### R2328 What a length is used for `e85bc12a`

```tsootr
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn size<T, comptime N: Int>(xs: [T; N]) -> Int => N;
val g = Grid { cells: [1, 2, 3] };
println("{size(g.cells)} {size(["a"])}");
// Output: 3 1
```

### R2329 A length is inferred or written `59521595`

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

### R2330 What can be written as a length `73849083`

```tsootr
println([0; comptime 1 + 1]);
// Output: [0, 0]
```

```tsootr compile_fail E0410
val a: [Int; comptime 1 + 1] = [1, 2];
```

Shown by the tests of R2329.

### R2331 A length and a type don't stand for each other `796ba00d`

```tsootr compile_fail E0410
struct Grid<T, comptime N: Int> { cells: [T; T] }
```

```tsootr compile_fail E0201
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn f(g: Grid<2, 2>) -> () {}
```

```tsootr compile_fail E0201
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn f(g: Grid<Int, Int>) -> () {}
```

### R2332 A length isn't negative `bf62c80e`

```tsootr compile_fail E0410
fn f(xs: [Int; -1]) -> () {}
```

```tsootr compile_fail E0410
val a = [0; -4];
```

```tsootr compile_fail E1302
fn zeros(comptime n: Int) -> Int { val a = [0; n]; a.len() }
println(zeros(comptime 2 - 6));
```

### R2333 Different lengths make different types `ba73a32c`

```tsootr compile_fail E0201
struct Grid<T, comptime N: Int> { cells: [T; N] }
fn f(g: Grid<Int, 2>) -> () {}
f(Grid { cells: [1, 2, 3] });
```

### R2334 Lengths are equal when their values are `e90a0714`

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

### R2335 An expression with a parameter equals only itself `926cbb6b`

```tsootr compile_fail E0201
fn zeros(comptime n: Int) -> [Int; n] => [0; n];
fn f<comptime N: Int>() -> [Int; 4] => zeros(comptime N + 1);
```

### R2336 Types don't compute with a length `bfc2cc56`

```tsootr compile_fail E0410
fn f<T, comptime N: Int>(xs: [T; N * 2]) -> () {}
```

### R2337 A relation between lengths is checked in the body `369430c1`

```tsootr
fn pairs<comptime N: Int>(xs: [Int; N]) -> Int { comptime assert(N % 2 == 0); N / 2 }
println(pairs([1, 2, 3, 4]));
// Output: 2
```
