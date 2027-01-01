# Tests for the rules of [names-and-bindings.md](https://github.com/tsootr/reference/blob/main/names-and-bindings.md)

## Source files

### 1. A source file is UTF-8 text with the extension .tsr. `1ec5b057`

```tsootr
println("žluťoučký 日本 🎉".chars().count());
// Output: 14
```

Tested by `source_files` in `bootstrap/crates/driver/tests/cli.rs`, `modules` in `bootstrap/crates/driver/tests/modules.rs`.

### 2. The layout produced by tsootr fmt is the only accepted layout: 4-space indentation, a … `ace3d49a`

Tested by `fmt_formats_and_checks` in `bootstrap/crates/driver/tests/cli.rs`, `rules` in `bootstrap/crates/fmt/tests/rules.rs`, `layout_of_the_input_does_not_matter` in `bootstrap/crates/fmt/tests/canonical.rs`.

## Statements

### 1. Every statement ends with ;. `b089c546`

```tsootr
type T = Int;
val LIMIT: T = 3;
fn f(x: Int) -> Int => x * 2;
contract small(n: Int) = n < 10;
trait Named { fn name(self) -> Str; }
@derive(Error, Debug) @{ msg: "a" } struct Bad {}
fn g() -> Int fails Bad with Stdio {
    defer println("end");
    mut n = 0;
    loop {
        n += 1;
        if n == 2 { continue; }
        if n > LIMIT { break; }
    }
    n = f(n);
    return n;
}
println(g() catch 0);
// Output:
// end
// 8
```

```tsootr compile_fail E0002
val a = 1
val b = 2;
```

```tsootr compile_fail E0002
mut a = 1;
a = 2
println(a);
```

```tsootr compile_fail E0002
fn f() -> () { println(1) println(2); }
```

```tsootr compile_fail E0002
fn f() -> Int { return 1 }
fn g() -> Int { val x = 1; return x println(x); }
```

```tsootr compile_fail E0002
fn f() -> () { for i in 0..3 { continue println(i); } }
```

```tsootr compile_fail E0002
fn f() -> () { defer println(1) println(2); }
```

```tsootr compile_fail E0002
type T = Int
type U = Int;
```

```tsootr compile_fail E0002
trait Tt { fn f(self) -> Int fn g(self) -> Int; }
```

```tsootr compile_fail E0002
contract c(n: Int) = n > 0
fn f() -> () {}
```

### 2. A block-like expression used as a statement needs no ;: if, match, for, while, loop, … `0bc7c8cd`

```tsootr
fn f(x: Option<Int>) -> Int with Stdio {
    guard x is some(v) else { return 0; }
    if v > 1 { println("if"); }
    match v { 1 => println("one"), _ => println("more") }
    for i in 0..1 { println(i); }
    while false {}
    loop { break; }
    scope { println("scope"); }
    defer { println("defer"); }
    val y = if v > 1 { 2 } else { 3 };
    y
}
println(f(some(2)));
// Output:
// if
// more
// 0
// scope
// defer
// 2
```

```tsootr compile_fail E0002
val y = if true { 2 } else { 3 }
println(y);
```

```tsootr compile_fail E0002
val y = match 1 { _ => 2 }
println(y);
```

### 3. The value of a block is its last expression written without ;. `ee2c564c`

```tsootr
val a = { val x = 1; x + 1 };
val b = { val x = 1; println(x); };
fn unit() -> () { 5 }
fn f() -> Int { mut n = 1; n += 1; n }
unit();
println("{a} {b:?} {f()}");
// Output:
// 1
// 2 () 2
```

```tsootr compile_fail E0201
fn f() -> Int { 1; }
```

### 4. Commas separate struct fields, enum variants, arms of match, select and catch, arguments, … `bc511ca7`

```tsootr
struct P { a: Int, b: Int, }
variant E { A, B(Int,), }
@derive(Error, Debug) @{ msg: "x" } struct Bad {}
fn f(a: Int, b: Int,) -> Int fails Bad { a + b }
val p = P { a: 1, b: 2, };
val xs = [1, 2, 3,];
val m = ["a": 1, "b": 2,];
val s = match E.B(3) {
    .A => { 0 }
    .B(n) => { n }
};
val t = match E.A { .A => { 0 }, .B(n) => n, };
val r = f(p.a, p.b,) catch { Bad {} => 0, };
println("{xs.len()} {m.len()} {s} {t} {r}");
// Output: 3 2 3 0 3
```

```tsootr compile_fail E0002
struct P { a: Int b: Int }
```

```tsootr compile_fail E0002
variant E { A B }
```

```tsootr compile_fail E0002
val xs = [1 2];
```

```tsootr compile_fail E0002
fn f(a: Int, b: Int) -> Int => a;
println(f(1 2));
```

```tsootr compile_fail E0002
val s = match 1 { 1 => 2 _ => 3 };
```

```tsootr compile_fail E0002
struct P { a: Int, b: Int }
val p = P { a: 1 b: 2 };
```

## Identifiers

### 1. An identifier matches A-Za-z_]A-Za-z0-9_]*. `c1557ef8`

```tsootr
val _a1 = 1;
val b_2c = 2;
println(_a1 + b_2c);
// Output: 3
```

```tsootr compile_fail E0002
val 1a = 1;
```

```tsootr compile_fail E0002
val é = 1;
```

```tsootr compile_fail E0002
val a$b = 1;
```

### 2. Naming conventions are part of the language, and the compiler rejects a name in the wrong … `c0e7f03e`

```tsootr
struct HttpClient { max_size: Int }
variant Kind { NotFound }
trait HasName { fn full_name(self) -> Str; }
val MAX_SIZE_2: Int = 1;
fn get<T, Key>(a: T, b: Key) -> Int => MAX_SIZE_2;
val local_name = 2;
```

```tsootr compile_fail E0126
struct http_client {}
```

```tsootr compile_fail E0126
fn getIt() -> () {}
```

```tsootr compile_fail E0126
val maxSize = 1;
println(maxSize);
```

```tsootr compile_fail E0126
variant E { a_b }
```

```tsootr compile_fail E0126
trait has_name {}
```

```tsootr compile_fail E0126
struct P { aB: Int }
```

```tsootr compile_fail E0126
fn f<t>(a: t) -> () {}
```

```tsootr compile_fail E0126
fn f(aB: Int) -> () {}
```

```tsootr compile_fail E0126
fn f() -> Int { val MAX = 1; MAX }
```

```tsootr compile_fail E0126
fn f(comptime N: Int) -> Int => N;
```

```tsootr compile_fail E0126
comptime fn f(T: Type) -> Str => T.name();
```

```tsootr
struct P { x: Int }
impl P { val LIMIT: Int = 3; }
fn times(comptime n: Int, x: Int) -> Int => n * x;
comptime fn name_of(ty: Type) -> Str => ty.name();
println("{P.LIMIT} {times(2, 4)} {comptime name_of(P)}");
// Output: 3 8 P
```

Tested by `names` in `bootstrap/crates/driver/tests/modules.rs`.

### 3. A name starting with _ marks a binding that is intentionally unused. `a1b7bf31`

```tsootr
val _unused = 1;
val _ = 2;
fn f(_b: Int) -> Int => 1;
val (x, _) = (3, 4);
println(f(1) + x);
// Output: 4
```

```tsootr compile_fail E0124
val _ = 1;
println(_);
```

### 4. The reserved words of keywords can't be used as identifiers, except as the name of a … `9eefe488`

```tsootr
struct Cmd { type: Int }
impl Cmd { fn spawn(self) -> Int => self.type; }
variant Sign { Word(type: Int) }
val cmd = Cmd { type: 3 };
val Cmd { type: t } = cmd;
match Sign.Word(type: 4) { .Word(type: n) => println(n) }
println("{cmd.spawn()} {t}");
// Output:
// 4
// 3 3
```

```tsootr compile_fail E0002
struct Cmd { type: Int }
val type = 3;
```

```tsootr compile_fail E0002
struct Cmd { type: Int }
fn f(c: Cmd) -> Int { val Cmd { type } = c; 1 }
```

```tsootr compile_fail E0002
val match = 1;
```

```tsootr compile_fail E0002
struct scope {}
```

```tsootr compile_fail E0002
fn f(for: Int) -> () {}
```

```tsootr compile_fail E0002
fn match() -> Int => 1;
println(match());
```

## Bindings

### 1. A variable is declared with val (immutable) or mut (mutable). `703f319e`

```tsootr
val a: Int;
if true { a = 1; } else { a = 2; }
mut b = 1;
b += a;
println(b);
// Output: 2
```

```tsootr compile_fail E0218
val a;
a = 1;
```

```tsootr compile_fail E0208
val (a, b): (Int, Int);
```

```tsootr compile_fail E0304
fn f(c: Bool) -> Int { val a: Int; if c { a = 1; } a }
```

```tsootr compile_fail E0304
val a: Int;
println(a);
```

### 2. A val binding can't be reassigned, and nothing reachable from it can be changed (E0120). `539914aa`

```tsootr
import std/sync.{Atomic, Mutex};
struct P { n: Int }
val c = CheckedPtr.new(1);
c.update(fn(mut n) { n = 2; });
val a = Atomic.new(1);
a.store(5);
val m = Mutex.new(1);
m.lock(fn(mut n) { n = 7; });
println("{c.read(fn(n) => n)} {a.load()} {m.lock(fn(mut n) => n)}");
// Output: 2 5 7
```

```tsootr compile_fail E0120
val a = 1;
a = 2;
```

```tsootr compile_fail E0120
struct P { n: Int }
val p = P { n: 1 };
p.n = 2;
```

```tsootr compile_fail E0120
val xs = [1];
xs.push(2);
```

```tsootr compile_fail E0120
val xs = [[1]];
xs[0][0] = 2;
```

```tsootr compile_fail E0120
fn f(mut x: Int) -> () { x = 1; }
val a = 1;
f(&a);
```

### 3. x = e reassigns an existing variable. `33d68ad0`

```tsootr
mut x = 1;
x = 2;
println(x);
// Output: 2
```

```tsootr compile_fail E0122
x = 1;
```

### 4. These can't be reassigned: val bindings, imported names, constants, function names, for … `c3ea80a3`

```tsootr
fn f(mut a: Int, own b: List<Int>) -> Int { a = 2; b = [1, 2]; b.len() }
mut n = 1;
val k = f(&n, []);
println("{n} {k}");
// Output: 2 2
```

```tsootr compile_fail E0120
for i in 0..3 { i = 1; }
```

```tsootr compile_fail E0120
fn f(a: Int) -> () { a = 1; }
```

```tsootr compile_fail E0120
fn f() -> () {}
fn g() -> () { f = g; }
```

```tsootr compile_fail E0120
val LIMIT: Int = 1;
fn g() -> () { LIMIT = 2; }
```

```tsootr compile_fail E0120
val LIMITS: List<Int> = [1];
fn g() -> () { LIMITS.push(2); }
```

```tsootr compile_fail E0120
import std/os.{exit};
fn g() -> () { exit = 1; }
```

```tsootr compile_fail E0120
fn f() -> Int => 1;
fn g() -> () { f() = 3; }
```

### 5. The type of a variable is inferred from its initialiser when it isn't written. `e32026c0`

```tsootr
mut xs = [];
xs.push(1);
val n = 2;
val o = none;
val p: Option<Str> = o;
println("{xs} {n} {p:?}");
// Output: [1] 2 none
```

```tsootr compile_fail E0218
mut xs = [];
```

```tsootr compile_fail E0218
val x = none;
```

```tsootr compile_fail E0218
val f = fn(p) => p?.name;
```

```tsootr compile_fail E0218
fn f<T>() -> Int => 1;
println(f());
```

```tsootr
trait Counts { fn count() -> Int; val MOST: Int; }
struct Page<T> { items: List<T> }
impl<T> Counts for Page<T> { fn count() -> Int => 1; val MOST: Int = 2; }
println("{Page<Int>.count()} {Page<Int>.MOST}");
// Output: 1 2
```

```tsootr compile_fail E0218
trait Counts { fn count() -> Int; val MOST: Int; }
struct Page<T> { items: List<T> }
impl<T> Counts for Page<T> { fn count() -> Int => 1; val MOST: Int = 2; }
println(Page.count());
```

```tsootr compile_fail E0218
trait Counts { fn count() -> Int; val MOST: Int; }
struct Page<T> { items: List<T> }
impl<T> Counts for Page<T> { fn count() -> Int => 1; val MOST: Int = 2; }
println(Page.MOST);
```

```tsootr compile_fail E0218
struct Page<T> { items: List<T> }
impl<T> Page<T> { val SIZE: Int = 3; }
println(Page.SIZE);
```

```tsootr compile_fail E0002
struct P { a }
```

## Scopes

### 1. A variable exists from the end of its declaration to the end of the enclosing block. `88ba2142`

```tsootr
val a = { val b = 1; b };
println(a);
// Output: 1
```

```tsootr compile_fail E0121
{ val b = 1; }
println(b);
```

```tsootr compile_fail E0121
if true { val b = 1; }
println(b);
```

```tsootr compile_fail E0121
println(b);
val b = 1;
```

```tsootr compile_fail E0121
val b = b + 1;
```

### 2. A name visible from an enclosing block of the same function can't be declared again … `4e7e3409`

```tsootr
if true { val x = 1; println(x); } else { val x = 2; println(x); }
for x in 0..1 { println(x); }
{ val x = 5; println(x); }
// Output:
// 1
// 0
// 5
```

```tsootr compile_fail E0123
val x = 1;
if true { val x = 2; }
```

```tsootr compile_fail E0123
val x = 1;
val x = 2;
```

```tsootr compile_fail E0123
fn f(x: Int) -> () { val x = 2; }
```

```tsootr compile_fail E0123
val x = 1;
for x in 0..2 {}
```

```tsootr compile_fail E0123
val x = 1;
val f = fn(x: Int) => x;
```

```tsootr compile_fail E0123
val x = 1;
match some(1) { some(x) => (), none => () }
```

```tsootr compile_fail E0123
val x = 1;
println(some(1) is some(x));
```

```tsootr compile_fail E0123
println(some((1, 2)) is some((a, a)));
```

```tsootr compile_fail E0123
val both = (1, 2) is (a, a) && a == 1;
```

### 3. A declaration may reuse the name of a prelude item. `7d1074c9`

```tsootr
val max = 3;
fn min(a: Int) -> Int => a;
println("{max} {min(4)}");
// Output: 3 4
```

```tsootr compile_fail E0205
{ val println = 2; println("a"); }
```

```tsootr compile_fail E0204
val log = 1;
log.info("a");
```

```tsootr compile_fail E0201
struct List {}
fn f(a: List<Int>) -> () {}
```

Tested by `names` in `bootstrap/crates/driver/tests/modules.rs`.

### 4. In a closure that doesn't escape, assigning to a mut variable of the enclosing function … `14f8e65e`

```tsootr
mut sum = 0;
[1, 2].iter().for_each(fn(x) { sum += x; });
println(sum);
// Output: 3
```

```tsootr compile_fail E0305
fn f() -> fn() -> () { mut n = 0; fn() { n += 1; } }
```

### 5. At the top level of a file, only val is allowed, and its initialiser is evaluated at … `869f910c`

```tsootr
val SIZE: Int = 2 * 3;
fn f() -> Int => SIZE;
println(f());
// Output: 6
```

```tsootr compile_fail E1302
val BAD: Int = [1][3];
fn f() -> Int => BAD;
```

Tested by `names` in `bootstrap/crates/driver/tests/modules.rs`.

### 6. A name is looked up in the enclosing blocks, from the innermost outwards, then among the … `3581a3ac`

```tsootr
val LEVEL: Int = 1;
fn len(a: Int) -> Int => a + LEVEL;
fn f() -> Int { val level = 5; { len(level) } }
println(f());
// Output: 6
```

```tsootr compile_fail E0124
println(nothing);
```

```tsootr compile_fail E0124
fn f() -> () {}
fn g(a: f) -> () {}
```

```tsootr compile_fail E0124
fn g(a: Nope) -> () {}
```

```tsootr compile_fail E0124
val x = Int;
```

```tsootr compile_fail E0124
import std/fs.{File};
fn g() -> () { File = 1; }
```

```tsootr compile_fail E0124
struct P {}
fn g<T: P>(a: T) -> () {}
```

## Literals and numbers

### 1. An integer literal takes any integer type, Decimal or BigInt from context, and Int when … `461d0246`

```tsootr
val a: UInt8 = 200;
val d = 1;
val e: Float32 = 1.5;
val g = 0.5;
fn int(x: Int) -> () {}
fn float(x: Float) -> () {}
int(d);
float(g);
println("{a} {e}");
// Output: 200 1.5
```

```tsootr compile_fail E0201
val a: Float = 3;
```

```tsootr compile_fail E0201
val a: Int = 3.0;
```

```tsootr compile_fail E0201
val a = 1.5 + 1;
```

### 2. A literal that doesn't fit its type is a compile error (E0219). `51453e16`

```tsootr
val a: Int8 = -128;
val b: UInt = 18446744073709551615;
val c = -9223372036854775808;
println("{a} {b} {c}");
// Output: -128 18446744073709551615 -9223372036854775808
```

```tsootr compile_fail E0219
val a: Int8 = 128;
```

```tsootr compile_fail E0219
val a: Int8 = -129;
```

```tsootr compile_fail E0219
val a: UInt8 = -1;
```

```tsootr compile_fail E0219
val a = 9223372036854775808;
```

### 3. No numeric conversion is implicit. `39acadaa`

```tsootr
val n = 300;
println("{Float(n)} {Int16(n)} {Int(2.0)}");
// Output: 300.0 300 2
```

```tsootr
test "a conversion panics" { expect_panics(fn() { val n = 300; val _ = Int8(n); }); }
```

```tsootr compile_fail E0201
val a: Int = 1;
val b: Int64 = 2;
val c: Int32 = a;
```

```tsootr compile_fail E0201
val a = 1;
val b = 1.0 + a;
```

```tsootr compile_fail E0201
val a: Int8 = 1;
val b: Int = a;
```

```tsootr
val big = 300; val less = -1; val top: UInt = 18446744073709551615; val f = 1e30;
println("{UInt8.try_from(big)} {Int16.try_from(big)} {UInt.try_from(less)} {Int.try_from(top)} {Int128.try_from(top)}");
println("{Int.try_from(2.9)} {Int.try_from(f)} {Int.try_from(0.0 / 0.0)} {Float32.try_from(big)}");
println("{big.truncate<UInt8>()} {less.truncate<UInt>()} {top.truncate<Int>()} {top.truncate<Float>()}");
println("{(-2.9).truncate<Int>()} {f.truncate<Int>()} {(-f).truncate<Int8>()} {(-f).truncate<UInt8>()} {(0.0 / 0.0).truncate<Int>()}");
// Output:
// none some(300) none none some(18446744073709551615)
// some(2) none none some(300.0)
// 44 18446744073709551615 -1 1.8446744073709552e19
// -2 9223372036854775807 -128 0 0
```

```tsootr compile_fail E0604
val a = Int("1");
```

```tsootr compile_fail E0604
val a = Int.try_from("1");
```

```tsootr compile_fail E0604
val a = 1.truncate<Str>();
```

### 4. Integer overflow panics in every build mode. `02368649`

```tsootr
val a: UInt8 = 255;
val b: UInt8 = 0;
val c: UInt8 = 16;
println("{a +% 1} {b -% 1} {c *% 17}");
println("{-7 / 2} {-7 % 2} {7 / -2} {7 % -2}");
// Output:
// 0 255 16
// -3 -1 -3 1
```

```tsootr
fn id(n: Int) -> Int => n;
test "panics" {
    expect_panics(fn() { val _ = id(Int.MAX) + 1; });
    expect_panics(fn() { val _ = id(Int.MIN) - 1; });
    expect_panics(fn() { val _ = id(Int.MAX) * 2; });
    expect_panics(fn() { val _ = 1 / id(0); });
    expect_panics(fn() { val _ = 1 % id(0); });
}
```

### 5. Int and Duration don't combine with + or -. `252deb05`

```tsootr
println(3 * 2s == 6s);
println(2s * 3 == 6s);
println(2s + 1s == 3s);
// Output:
// true
// true
// true
```

```tsootr compile_fail E0201
val a = 1 + 2s;
```

```tsootr compile_fail E0201
val a = 2s - 1;
```

### 6. A literal also takes a type T from context when T implements From for the type of the … `c3669982`

```tsootr
import std/fs.{Path};
struct Id(Int);
impl From<Int> for Id { fn from(own n: Int) -> Id => Id(n); }
struct Flag(Bool);
impl From<Bool> for Flag { fn from(own n: Bool) -> Flag => Flag(n); }
struct Wait(Duration);
impl From<Duration> for Wait { fn from(own n: Duration) -> Wait => Wait(n); }
struct Letter(Char);
impl From<Char> for Letter { fn from(own n: Char) -> Letter => Letter(n); }
struct Small(UInt8);
impl From<UInt8> for Small { fn from(own n: UInt8) -> Small => Small(n); }
struct Ids(List<Id>);
impl From<List<Id>> for Ids { fn from(own n: List<Id>) -> Ids => Ids(n); }
struct Table(Map<Str, Id>);
impl From<Map<Str, Id>> for Table { fn from(own n: Map<Str, Id>) -> Table => Table(n); }
val n = 1;
val p: Path = "a.txt";
val q: Path = "a{n}.txt";
val i: Id = -4;
val o: Option<Id> = 5;
val f: Flag = true;
val w: Wait = 2s;
val l: Letter = 'x';
val s: Small = 9;
val ids: Ids = [1, 2];
val t: Table = ["a": 1];
println("{p} {q} {i.0} {o is some(_)} {f.0} {w.0 == 2s} {l.0} {s.0} {ids.0.len()} {t.0.len()}");
// Output: a.txt a1.txt -4 true true true x 9 2 1
```

```tsootr compile_fail E0601
struct Id(Int);
impl From<Int8> for Id { fn from(own n: Int8) -> Id => Id(Int(n)); }
impl From<Int16> for Id { fn from(own n: Int16) -> Id => Id(Int(n)); }
val i: Id = 1;
```

```tsootr compile_fail E0201
import std/fs.{Path};
val s = "a.txt";
val p: Path = s;
```

```tsootr compile_fail E0201
struct Id(Int);
impl From<Int> for Id { fn from(own n: Int) -> Id => Id(n); }
match Id(1) { 1 => (), _ => () }
```

## The entry point

### 1. A program's entry point is the function main. `11b9de8d`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct Bad {}
fn main(args: List<Str>) -> () fails Bad { println(args.len()); }
// Output: 0
```

```tsootr compile_fail E0125
fn main() -> Int => 1;
```

```tsootr compile_fail E0125
fn main(a: Int) -> () {}
```

```tsootr compile_fail E0125
fn main<T>() -> () {}
```

```tsootr compile_fail E0125
fn main(args: List<Str>, b: Int) -> () {}
```

```tsootr compile_fail E0125
comptime fn main() -> () {}
```

Tested by `arguments_environment_and_exit` in `bootstrap/crates/driver/tests/cli.rs`.

### 2. main holds the capabilities that its with clause names, or every standard one without a … `617dfcbe`

```tsootr
fn main() -> () {
    println(env.var("NO_SUCH_VARIABLE_1") is none);
    println(fs.exists("no/such/file"));
}
// Output:
// true
// false
```
