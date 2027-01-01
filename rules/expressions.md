# Tests for the rules of [expressions.md](https://github.com/tsootr/reference/blob/main/expressions.md)

## Blocks and values

### 1. if, match, loop, scope and blocks are expressions. `a337eb14`

```tsootr
val c = true;
val a = if c { 1 } else { 2 };
val b = match a { 1 => "one", _ => "more" };
val d = loop { break 4; };
val e = { val x = 2; x * 3 };
val f = scope { val t = spawn { 5 }; t.join() };
println("{a} {b} {d} {e} {f}");
// Output: 1 one 4 6 5
```

### 2. return, fail, break, continue and panic(…) have the type Never, which converts to every … `84d2ea5e`

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(n: Int) -> Int fails No {
    val x: Int = if n == 0 { return 10; } else { n };
    val y: Int = if n == 1 { fail No {} } else { x };
    mut last = 0;
    for i in 0..3 { val z: Int = if i == 1 { continue } else { i }; last = z; }
    val w: Str = loop { val s: Str = if last == 2 { break "w" } else { "" }; };
    if n == 9 { panic("nine") } else { y + w.len() }
}
println("{f(0) catch 0} {f(1) catch -1} {f(2) catch 0}");
// Output: 10 -1 3
```

## Order of evaluation

### 1. The parts of an expression are evaluated from left to right, each one completely before … `1a4caa74`

```tsootr
struct P { a: Int, b: Int }
impl P { fn sum(self, x: Int, y: Int) -> Int => self.a + x + y; }
fn n(x: Int) -> Int with Stdio { print("{x} "); x }
fn p() -> P with Stdio { print("p "); P { a: 0, b: 0 } }
fn main() -> () {
    _ = n(1) + n(2) * n(3) - n(4); println("");
    _ = [n(1), n(2)]; _ = (n(3), n(4)); println("");
    _ = P { b: n(1), a: n(2) }; println("");
    _ = p().sum(n(1), n(2)); println("");
    _ = n(1) < n(2); _ = "{n(3)}{n(4)}"; println("");
    mut k = 1;
    println(k + { k = 5; k } + k);
}
// Output:
// 1 2 3 4 
// 1 2 3 4 
// 1 2 
// p 1 2 
// 1 2 3 4 
// 11
```

### 2. Arguments and fields are evaluated in the order in which they are written, also when they … `58b3a9f4`

```tsootr
fn n(x: Int) -> Int with Stdio { print("{x} "); x }
fn f(a: Int, b: Int = 7, c: Int = 8) -> () {}
struct P { a: Int = one(), b: Int, c: Int = two() }
fn one() -> Int => 1;
fn two() -> Int => 2;
fn main() -> () {
    f(c: n(1), a: n(2));
    f(n(3), c: n(4), b: n(5));
    val p = P { b: n(6) };
    println("{p.a} {p.c}");
}
// Output: 1 2 3 4 5 6 1 2
```

### 3. &&, ||, ?? and ?. `f00f4354`

```tsootr
fn b(x: Bool) -> Bool with Stdio { print("b "); x }
fn n(x: Int) -> Int with Stdio { print("n "); x }
struct P { x: Int }
impl P { fn add(self, y: Int) -> Int => self.x + y; }
fn main() -> () {
    val some_p = some(P { x: 1 });
    val no_p: Option<P> = none;
    _ = false && b(true); _ = true || b(true); _ = some(1) ?? n(2); _ = no_p?.add(n(3));
    println("|");
    _ = true && b(true); _ = false || b(true); _ = none ?? n(2); _ = some_p?.add(n(3));
    println("|");
}
// Output:
// |
// b b n n |
```

### 4. An assignment evaluates the parts of the place on its left first, such as the i of xsi], … `ae92af40`

```tsootr
fn n(x: Int) -> Int with Stdio { print("{x} "); x }
fn main() -> () {
    mut xs = [0, 0, 0];
    xs[n(1)] = n(2);
    xs[n(0)] += n(3);
    mut x = 1;
    x += { x = 10; 5 };
    println("{xs} {x}");
}
// Output: 1 2 0 3 [3, 2, 0] 15
```

## `if`

### 1. The condition has type Bool. `8f17bd17`

```tsootr compile_fail E0201
if 1 { println("x"); }
```

```tsootr compile_fail E0201
val o = some(1);
if o { println("x"); }
```

### 2. The braces around each branch are required. `f0b8c95d`

```tsootr compile_fail E0002
val c = true;
if c println("x");
```

```tsootr compile_fail E0002
val c = true;
if c { println("x"); } else println("y");
```

### 3. When if is used as a value, else is required and both branches have the same type. `5b17fe06`

```tsootr compile_fail E0201
val c = true;
val x: Int = if c { 1 };
```

```tsootr compile_fail E0201
val c = true;
val x = if c { 1 } else { "a" };
```

## Pattern tests: `is`

### 1. expr is pattern has type Bool. `7e001f3c`

```tsootr
val o = some(3);
val b: Bool = o is some(3);
println("{b} {o is none} {[o is some(_), 1 is 2]}");
// Output: true false [true, false]
```

### 2. The variables bound by the pattern are in scope where the test is known to be true: the … `0850eed1`

```tsootr
fn f(o: Option<Int>) -> Int {
    if o is some(n) && n > 1 { return n; }
    guard o is some(m) else { return 0; }
    m + 100
}
println("{f(some(5))} {f(some(1))} {f(none)} {some(2) is some(k) && k == 2}");
// Output: 5 101 0 true
```

### 3. They are not in scope in an else branch, after ||, or after !. `2cd2eeb2`

```tsootr compile_fail E0121
val o = some(1);
if o is some(n) { println(n); } else { println(n); }
```

```tsootr compile_fail E0124
val o = some(1);
println(o is some(n) || n > 1);
```

```tsootr compile_fail E0124
val o = some(1);
if !(o is some(n)) { println(n); }
```

```tsootr compile_fail E0121
val o = some(1);
if o is some(n) { println(n); }
println(n);
```

### 4. The value is borrowed read-only. `14128b70`

```tsootr
struct P { o: Option<Int> }
mut p = P { o: some(1) };
if &p.o is some(mut n) { n += 5; }
if p.o is some(n) { println(n); }
// Output: 6
```

```tsootr compile_fail E0120
mut o = some([1]);
if o is some(n) { n.push(1); }
```

```tsootr compile_fail E0310
mut o = some([1]);
if &o is some(mut n) { o = none; n.push(1); }
```

## `guard`

### 1. guard condition else { … } runs the else block when the condition is false. `20c38af6`

```tsootr
fn f(n: Int) -> Str { guard n > 2 else { return "small"; } "large" }
println("{f(1)} {f(3)}");
// Output: small large
```

### 2. The else block leaves the enclosing block on every path, by return, fail, break, continue … `0b3982f7`

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(n: Int) -> Int fails No {
    guard n != 0 else { fail No {} }
    guard n != 1 else { if n > 5 { return 1; } else { return 2; } }
    for i in 0..5 { guard i > 0 else { continue; } guard i < 2 else { break; } }
    guard n != 9 else { panic("nine") }
    n
}
println("{f(0) catch -1} {f(1) catch 0} {f(3) catch 0}");
// Output: -1 2 3
```

```tsootr compile_fail E0206
fn f(n: Int) -> Int { guard n > 0 else { println("x"); } n }
```

```tsootr compile_fail E0206
fn f(n: Int) -> Int { guard n > 0 else { if n == 0 { return 1; } } n }
```

### 3. Variables bound by an is test in the condition are in scope after the guard, to the end … `70810b48`

```tsootr
fn f(o: Option<Int>, p: Option<Int>) -> Int { guard o is some(a) && p is some(b) else { return 0; } a + b }
println("{f(some(1), some(2))} {f(some(1), none)}");
// Output: 3 0
```

```tsootr compile_fail E0121
fn f(o: Option<Int>) -> Int { { guard o is some(a) else { return 0; } } a }
```

```tsootr compile_fail E0124
fn f(o: Option<Int>) -> Int { guard o is some(a) else { return a; } a }
```

## `match`

### 1. The arms of a match are exhaustive: every value of the scrutinee's type matches at least … `6cb7ab60`

```tsootr compile_fail E0202
fn f(o: Option<Int>) -> Int => match o { some(n) => n };
```

```tsootr compile_fail E0202
fn f(n: Int) -> Int => match n { 0 => 1, 1..=9 => 2 };
```

```tsootr compile_fail E0202
fn f(b: Bool) -> Int => match b { true => 1, b if !b => 2 };
```

```tsootr compile_fail E0220
fn f(o: Option<Int>) -> Int => match o { some(n) => n, none => 0, _ => 1 };
```

```tsootr compile_fail E0220
fn f(n: Int) -> Int => match n { 1 => 1, 1 => 2, _ => 0 };
```

```tsootr compile_fail E0220
val n = 5;
match n { 0..=9 => {}, 3 => {}, _ => {} }
```

```tsootr compile_fail E0220
val c = 'c';
match c { 'a'..='m' => {}, 'n'..='z' => {}, 'f'..='p' => {}, _ => {} }
```

```tsootr
fn f(n: Int) -> Str => match n { 0..=9 => "a", 5..=10 => "b", 11 => "c", _ => "d" };
fn g(p: (Int, Bool)) -> Str => match p { (0..=9, true) => "a", (3, false) => "b", _ => "c" };
println("{f(9)} {f(10)} {f(11)} {f(12)} {g((3, true))} {g((3, false))}");
// Output: a b c d a b
```

```tsootr
val xs: [Int; 2] = [1, 2];
match xs { [a, b] => println(a + b) }
match xs { [0, ..] => println("zero"), [.., last] => println(last) }
// Output:
// 3
// 2
```

```tsootr compile_fail E0202
val xs: [Int; 2] = [1, 2];
match xs { [0, b] => {} }
```

```tsootr compile_fail E0201
val xs: [Int; 2] = [1, 2];
match xs { [a] => {}, _ => {} }
```

### 2. Arms are tried in order, and the first matching arm runs. `73facfd5`

```tsootr
fn f(n: Int) -> Str => match n { 0..=5 => "low", 3..=9 => "mid", _ => "high" };
println("{f(4)} {f(7)} {f(20)}");
// Output: low mid high
```

### 3. Variant names in patterns resolve against the type of the scrutinee, so they are written … `7c69a462`

```tsootr
variant Card { Visa(Int), Cash }
variant Pay { Visa(Str), Cash }
fn f(own c: Card, own p: Pay) -> Str => match (c, p) { (Visa(n), Visa(s)) => "{n}{s}", (Cash, _) => "cash", (_, .Cash) => "other" };
println("{f(.Visa(1), .Visa("a"))} {f(.Cash, .Cash)} {f(.Visa(1), .Cash)}");
// Output: 1a cash other
```

### 4. An arm body is an expression or a { … } block. `fe469102`

```tsootr
fn f(n: Int) -> Int => match n {
    0 => 5,
    1 => { val x = 2; x + 1 }
    2 => { 8 },
    _ => 9
};
println("{f(0)} {f(1)} {f(2)} {f(3)}");
// Output: 5 3 8 9
```

```tsootr compile_fail E0002
fn f(n: Int) -> Int => match n { 0 => 5 _ => 9 };
```

### 5. When match is used as a value, every arm has the same type. `8b90a421`

```tsootr compile_fail E0201
val n = 1;
val x = match n { 0 => 1, _ => "a" };
```

### 6. match borrows its value read-only. `02ad1f74`

```tsootr
struct P { a: Option<Int>, xs: List<Int> }
mut p = P { a: some(1), xs: [1] };
match &p { P { a: some(mut n), xs: mut ys } => { n += 1; ys.push(5); }, _ => {} }
match p { P { a, xs } => println("{a ?? 0} {xs}") }
// Output: 2 [1, 5]
```

```tsootr compile_fail E0120
val o = some(1);
match &o { some(mut n) => { n = 2; }, none => {} }
```

```tsootr compile_fail E0211
fn f() -> Option<Int> => some(1);
match &f() { some(mut n) => { n = 2; }, none => {} }
```

## Patterns

### 1. A pattern is *refutable* when some value of the type doesn't match it. `6ac1af95`

```tsootr compile_fail E0208
val some(x) = some(1);
```

```tsootr compile_fail E0208
for some(x) in [some(1)] { println(x); }
```

```tsootr
@derive(Error, Debug) variant Bad { @{ msg: "a" } A(n: Int), @{ msg: "b" } B }
fn f(n: Int) -> Int fails Bad { if n > 0 { fail .A(n: n); } fail .B }
val (a, _) = (1, 2);
for (i, x) in [(1, 2)] { println("{a} {i} {x}"); }
println("{f(3) catch { .A(n) => n, .B => 0 }} {f(0) catch { .A(n) => n, .B => 0 }}");
// Output:
// 1 1 2
// 3 0
```

```tsootr
struct Pair<T> { a: T, b: T }
val Pair { a, b } = Pair { a: 1, b: 2 };
println(a + b);
match Pair { a: "x", b: "y" } { Pair { a: "x", b: c } => println(c), _ => {} }
println(Pair { a: 1, b: 2 } is Pair<Int> { a: 1, .. });
// Output:
// 3
// y
// true
```

```tsootr compile_fail E0201
struct Pair<T> { a: T, b: T }
struct Other<T> { a: T }
val Other { a } = Pair { a: 1, b: 2 };
```

### 2. A name in a pattern is always a new variable, and matches every value. `f53a8503`

```tsootr
val x = 1;
fn f(n: Int) -> Int => match n { y => y + 1 };
println(f(x));
// Output: 2
```

```tsootr compile_fail E0221
val LOW: Int = 1;
fn f(n: Int) -> Bool => n is LOW;
fn g() -> Int => LOW;
```

```tsootr compile_fail E0221
val LOW: Int = 1;
fn f(n: Option<Int>) -> Int => match n { some(LOW) => 1, _ => 2 };
fn g() -> Int => LOW;
```

### 3. A name may stand for a different part of the value in each alternative, as s does in … `87ccf53e`

```tsootr
variant Line { Name(Str), Entry(Int, Str) }
fn take(own l: Line) -> Str => match l { Name(s) | Entry(_, s) => s };
@derive(Error, Debug) variant Bad { @{ msg: "a" } A(s: Str), @{ msg: "b" } B(n: Int, s: Str) }
fn f() -> Int fails Bad => fail .B(1, "four");
println("{take(.Name("x"))} {take(.Entry(1, "y"))} {f() catch { .A(s) | .B(_, s) => s.len() }}");
mut l = Line.Entry(1, "z");
match &l { Name(mut s) | Entry(_, mut s) => s += "!" }
println(take(l));
// Output:
// x y 4
// z!
```

```tsootr
variant Num { One(Int), Two(Int, Int) }
fn last(n: Num) -> Int { guard n is One(a) | Two(_, a) else { return 0; } a }
println("{last(.One(1))} {last(.Two(1, 2))}");
// Output: 1 2
```

```tsootr compile_fail E0604
variant Line { Name(Str), Entry(Int, Str) }
fn f(l: Line) -> Bool => l is Name(s) | Entry(_, s) && s == "";
```

```tsootr compile_fail E0209
variant Num { One(Int), Two(Int, Int) }
mut n = Num.One(1);
if &n is One(mut a) | Two(_, mut a) { a += 1; }
```

## Loops

### 1. for pattern in expr iterates over a value whose type implements Iterable (std/iter). `a6541e09`

```tsootr
struct Count(Int);
struct Up { at: Int, end: Int }
impl Iterable for Count { type Iter = Up; fn iter(self) -> Up => Up { at: 0, end: self.0 }; }
impl Iterator for Up { type Item = Int; fn next(mut self) -> Option<Int> { if self.at == self.end { return none; } self.at += 1; some(self.at) } }
for x in Count(3) { print("{x} "); }
for c in "ab".chars() { print("{c} "); }
println("");
// Output: 1 2 3 a b 
```

```tsootr compile_fail E0604
for x in 5 { println("x"); }
```

### 2. for x in coll borrows coll read-only for the whole loop, and mutating coll in the body is … `9e35cdc5`

```tsootr compile_fail E0310
mut xs = [1, 2];
for x in xs { xs.push(x); }
```

```tsootr
mut xs = [1, 2];
mut arr: [Int; 2] = [3, 4];
mut m = ["a": 1];
for mut x in xs { x *= 2; }
for mut x in arr { x += 1; }
for mut (k, v) in m { v += 5; }
println("{xs} {arr} {m}");
// Output: [2, 4] [4, 5] [a: 6]
```

```tsootr compile_fail E0120
val xs = [1, 2];
for mut x in xs { x *= 2; }
```

```tsootr
struct D { n: Int }
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.n}"); } }
for d in own [D { n: 1 }, D { n: 2 }, D { n: 3 }] { println("got {d.n}"); if d.n == 2 { break; } }
println("end");
// Output:
// got 1
// drop 1
// got 2
// drop 2
// drop 3
// end
```

```tsootr
for mut s in own ["a", "b"] { s += "!"; print(s); }
for mut n in 0..3 { n *= 2; print("{n}"); }
println("");
// Output: a!b!024
```

### 3. A loop over a map gives each key with its value: for (key, value) in map. `f23dc1e3`

```tsootr
struct D { n: Int }
mut m = ["a": D { n: 1 }];
for (k, v) in m { print("{k}{v.n} "); }
for mut (k, v) in m { v.n = 7; }
for (k, v) in m { print("{k}{v.n} "); }
for entry in ["b": 2] { println("{entry.0}{entry.1}"); }
// Output: a1 a7 b2
```

```tsootr compile_fail E0120
mut m = ["a": 1];
for mut (k, v) in m { k = "b"; }
```

```tsootr compile_fail E0604
struct D { n: Int }
val m = ["a": D { n: 1 }];
for entry in m { println(entry.0); }
```

```tsootr compile_fail E0120
mut m = ["a": 1];
for mut entry in m { entry.1 = 2; }
```

### 4. A loop variable can't be reassigned. `ab59534d`

```tsootr compile_fail E0120
for x in [1] { x = 2; }
```

```tsootr compile_fail E0120
for i in 0..3 { i += 1; }
```

### 5. while condition { … } tests a Bool before each pass. `e845917a`

```tsootr
mut n = 0;
while n < 3 { n += 1; }
loop { n += 1; if n > 5 { break; } }
fn f() -> Int { mut k = 0; loop { k += 1; if k == 4 { return k; } } }
println("{n} {f()}");
// Output: 6 4
```

```tsootr compile_fail E0201
while 1 { println("x"); }
```

### 6. for and while have the value (). `42477233`

```tsootr
val a: () = for x in [1] {};
val b: () = while false {};
val c: Int = loop { break 1; };
fn never(stop: Bool) -> Int { if stop { return 1; } loop { panic("x"); } }
println("{a:?} {b:?} {c} {never(true)}");
// Output: () () 1 1
```

```tsootr compile_fail E0201
val a: Int = for x in [1] {};
```

```tsootr compile_fail E0201
val c: Int = loop { break "a"; };
```

## `break`, `continue` and labels

### 1. break leaves the innermost loop; continue starts its next pass. `458731c1`

```tsootr
for i in 0..2 { for j in 0..5 { if j == 1 { continue; } if j == 3 { break; } print("{i}{j} "); } }
println("");
// Output: 00 02 10 12 
```

```tsootr compile_fail E0207
break;
```

```tsootr compile_fail E0207
fn f() -> () { continue; }
```

```tsootr compile_fail E0207
outer: loop { defer { loop { break outer; } }; break; }
```

```tsootr
for i in 0..2 { defer { for j in 0..9 { if j == 1 { break; } print("{i}{j} "); } }; }
println("");
// Output: 00 10 
```

### 2. A label is written as name: immediately before for, while or loop. `ffc545f0`

```tsootr
outer: for i in 0..3 { for j in 0..3 { if j == 1 { continue outer; } print("{i}{j} "); } }
mut n = 0;
up: while true { loop { n += 1; if n > 3 { break up; } } }
val v = find: loop { loop { break find 7; } };
println("{n} {v}");
// Output: 00 10 20 4 7
```

```tsootr compile_fail E0002
val v = here: { 1 };
```

### 3. break name and continue name refer to the loop with that label, which encloses them in … `5839622f`

```tsootr
fn f() -> Int { a: for i in 0..9 { b: for j in 0..9 { if j == 2 { continue a; } if i == 2 { break a; } if j == 1 { break b; } } return i; } -1 }
println(f());
// Output: 0
```

```tsootr compile_fail E0123
a: for i in 0..3 { a: for j in 0..3 { break a; } }
```

```tsootr compile_fail E0124
a: for i in 0..3 { break a; }
for i in 0..3 { continue a; }
```

```tsootr compile_fail E0124
for i in 0..3 { break nowhere; }
```

### 4. A label isn't visible inside a closure or a nested function: break name in a closure is … `4ab14f6a`

```tsootr compile_fail E0215
outer: for i in 0..3 { val f = fn() { break outer; }; f(); }
```

```tsootr compile_fail E0215
outer: for i in 0..3 { fn f() -> () { continue outer; } f(); }
```

### 5. break value and break name value give a value to a loop. `541989f2`

```tsootr
val a = loop { break 5; };
val b = out: loop { for i in 0..3 { if i == 2 { break out i * 10; } } };
println("{a} {b}");
// Output: 5 20
```

```tsootr compile_fail E0207
for i in 0..3 { break 1; }
```

```tsootr compile_fail E0207
while true { break 1; }
```

```tsootr compile_fail E0207
out: for i in 0..3 { loop { break out 1; } }
```

### 6. In break name value, the value starts with a name, a literal or a keyword. `1e0a8a2a`

```tsootr
val t = true;
val a = out: loop { break out !t; };
val b = out: loop { break out "s"; };
val c = out: loop { break out if t { 1 } else { 2 }; };
val d = out: loop { break out a; };
val outer = 5;
val e = loop { break outer - 1; };
println("{a} {b} {c} {d} {e}");
// Output: false s 1 false 4
```

### 7. A label that no break or continue uses triggers the warning unused-label. `f257a13e`

Tested by `lints` in `bootstrap/crates/driver/tests/cli.rs`.

## `return`

### 1. return without a value returns (). `9004aa9b`

```tsootr compile_fail E0207
fn f() -> Str { val n: Int = comptime { if 1 < 2 { return "a"; } 6 }; "{n + 1}" }
```

```tsootr compile_fail E0207
val X: Int = { if 1 < 2 { return 5; } 6 };
fn g(a: Int = { return 8; }) -> () {}
```

```tsootr
fn f(n: Int) -> () { if n == 1 { return; } }
fn g(n: Int) -> Int { if n == 1 { return 5; } n }
f(1);
println("{g(1)} {g(2)}");
// Output: 5 2
```

```tsootr compile_fail E0201
fn g() -> Int { return "a"; }
```

```tsootr compile_fail E0201
fn g() -> Int { return; }
```

### 2. In a function that fails, fail e ends the function with the error e (errors). `640b652c`

```tsootr
@derive(Error, Debug) @{ msg: "no {n}" } struct No { n: Int }
fn f(n: Int) -> Int fails No { if n > 1 { fail No { n }; } n }
println("{f(1) catch 0} {f(2) catch { e => e.n * 100 }}");
// Output: 1 200
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f() -> Int fails No { fail 1; }
```

## Arrays of one value

### 1. value; count] is an array with count items. `8b3be6f3`

```tsootr
fn next(mut n: Int) -> Int { n += 1; n }
mut n = 0;
val a = [next(&n); 3];
mut b = [["x"]; 2];
b[0].push("y");
println("{a} {n} {b:?}");
// Output: [1, 1, 1] 1 [["x", "y"], ["x"]]
```

```tsootr compile_fail E0604
struct Task { name: Str }
val a = [Task { name: "a" }; 2];
```

### 2. In none; count], where none itself is written, every item is none, and the type doesn't … `efceffef`

```tsootr
struct Task { name: Str }
mut tasks: [Option<Task>; 3] = [none; 3];
tasks[1] = some(Task { name: "shell" });
for t in tasks { println(t is some(_)); }
// Output:
// false
// true
// false
```

```tsootr compile_fail E0604
struct Task { name: Str }
val empty: Option<Task> = none;
val tasks = [empty; 3];
```

## Indexing and bounds checks

### 1. xsi] on a list, an array or Bytes panics when i is outside 0..len. `3eff9b97`

```tsootr
fn at(i: Int) -> Int { val xs = [1, 2, 3]; xs[i] }
fn arr(i: Int) -> Int { val xs: [Int; 2] = [1, 2]; xs[i] }
fn byte(i: Int) -> Int { val b = "ab".to_bytes(); Int(b[i]) }
val m = ["a": 1];
println("{at(2)} {arr(1)} {byte(0)} {m["a"] ?? 0} {m["b"] is none}");
test "indices outside" {
    expect_panics(fn() { _ = at(3); }, "index");
    expect_panics(fn() { _ = at(-1); }, "index");
    expect_panics(fn() { _ = arr(2); }, "index");
    expect_panics(fn() { _ = byte(2); }, "index");
}
// Output: 3 2 97 1 true
```

### 2. Every check is performed unless the compiler proves it unnecessary. `37736ecd`

Planned: with the optimiser, stage O of the [plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/plans/core-self-hosting-os.md).

### 3. There is no unchecked index. `4b328fcc`

Planned: `--report=bounds` comes with the optimiser, stage O of the [plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/plans/core-self-hosting-os.md).

### 4. xs[a..b] on a list or an array is a new List with copies of the elements in the range, … `4e477f66`

```tsootr
val xs = [1, 2, 3, 4]; val arr: [Int; 3] = [5, 6, 7];
println("{xs[1..3]} {xs[2..]} {xs[..1]} {xs[..]} {xs[..=1]} {arr[1..]} {"abc"[1..]}");
test "outside" { expect_panics(fn() { val ys = [1]; _ = ys[0..2]; }, "out of bounds"); }
// Output: [2, 3] [3, 4] [1] [1, 2, 3, 4] [1, 2] [6, 7] bc
```

```tsootr compile_fail E0604
struct A {}
val xs = [A {}];
val ys = xs[0..1];
```

```tsootr compile_fail E0201
val r = 1..;
```

```tsootr compile_fail E0201
val r = ..3;
```

```tsootr compile_fail E0120
mut xs = [3, 2, 1];
xs[0..2].sort();
```

```tsootr compile_fail E0120
mut xs = [3, 2, 1];
xs[0..2] = [1, 2];
```
