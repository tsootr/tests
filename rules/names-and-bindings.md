# Tests for the rules about [names](https://github.com/tsootr/lang/blob/main/docs/rules/01-names.md)

The rules `R01xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Source files

### R0101 A source file is UTF-8 text `a3432893`

```tsootr
println("žluťoučký 日本 🎉".chars().count());
// Output: 14
```

Tested by `source_files` in `bootstrap/crates/driver/tests/cli.rs`, `modules` in `bootstrap/crates/driver/tests/modules.rs`.

### R0102 There is one layout `cae841df`

Tested by `fmt_formats_and_checks` in `bootstrap/crates/driver/tests/cli.rs`, `rules` in `bootstrap/crates/fmt/tests/rules.rs`, `layout_of_the_input_does_not_matter` in `bootstrap/crates/fmt/tests/canonical.rs`.

## Statements

### R0103 A statement ends with `;` `2f579c4c`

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

### R0104 A statement that ends with a block needs no `;` `9cd985b6`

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

### R0105 A declaration ends with `;` also after a block `6dc69039`

```tsootr compile_fail E0002
val y = if true { 2 } else { 3 }
println(y);
```

```tsootr compile_fail E0002
val y = match 1 { _ => 2 }
println(y);
```

### R0106 The value of a block is its last expression `deb44ea5`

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

### R0107 A block that ends with `;` has the value `()` `1b36f5ba`

```tsootr compile_fail E0201
fn f() -> Int { 1; }
```

Shown by the tests of R0106.

### R0108 Where `()` is expected, the last `;` may be left out `1644c9c2`

Shown by the tests of R0106.

### R0109 Commas separate the parts of a list `6f04369d`

```tsootr compile_fail E0002
struct P { a: Int b: Int }
```

```tsootr compile_fail E0002
enum E { A B }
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

Shown by the tests of R0110.

### R0110 A comma may follow the last part `a39803e0`

```tsootr
struct P { a: Int, b: Int, }
enum E { A, B(Int,), }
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

### R0111 The comma after an arm with a block is optional `a60690ef`

Shown by the tests of R0110.

## Identifiers

### R0112 An identifier has letters, digits and `_` `eeb0c9d0`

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

### R0113 The style of a name says what it names `ef1cba3a`

```tsootr
struct HttpClient { max_size: Int }
enum Kind { NotFound }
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
enum E { a_b }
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

Tested by `names` in `bootstrap/crates/driver/tests/modules.rs`.

### R0114 What a function declares is a variable `3091e03d`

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

### R0115 Four variants and the tags of templates are in lower case `e5bcd45d`

```tsootr
val (a, b) = (some(1), ok(2));
val c: Result<Int, Str> = b;
println("{a} {c is ok(2)}");
// Output: some(1) true
```

### R0116 A name that starts with `_` is unused on purpose `9b59d6fd`

```tsootr
val _unused = 1;
val _ = 2;
fn f(_b: Int) -> Int => 1;
val (x, _) = (3, 4);
println(f(1) + x);
// Output: 4
```

### R0117 `_` alone discards a value `d87143f8`

```tsootr compile_fail E0124
val _ = 1;
println(_);
```

```tsootr compile_fail E0124
fn other(a: Int, b: Int) -> () {}
other(1, _);
```

Shown by the tests of R0116.

### R0118 A reserved word isn't an identifier `00019c60`

```tsootr compile_fail E0002
struct Cmd { type: Int }
val type = 3;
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
enum E { type, B }
```

```tsootr compile_fail E0002
val type = 1;
```

```tsootr compile_fail E0002
struct match { n: Int }
```

### R0119 A reserved word can name a function, a method or a field `a893b4b0`

```tsootr
struct Cmd { type: Int }
impl Cmd { fn spawn(self) -> Int => self.type; }
enum Sign { Word(type: Int) }
val cmd = Cmd { type: 3 };
val Cmd { type: t } = cmd;
match Sign.Word(type: 4) { .Word(type: n) => println(n) }
println("{cmd.spawn()} {t}");
val maybe = some(cmd);
println("{maybe?.spawn():?} {maybe?.type:?}");
// Output:
// 4
// 3 3
// some(3) some(3)
```

```tsootr compile_fail E0002
struct Cmd { type: Int }
fn f(c: Cmd) -> Int { val Cmd { type } = c; 1 }
```

```tsootr compile_fail E0002
fn match() -> Int => 1;
println(match());
```

```tsootr
struct Token { type: Int, match: Str }
impl Token {
    fn spawn(self) -> Int => self.type + 1;
    fn or(self, other: Int) -> Int => self.type + other;
}
val t = Token { type: 1, match: "m" };
println("{t.type} {t.match} {t.spawn()} {t.or(4)}");
val Token { type: kind, match: _ } = t;
println(kind);
// Output:
// 1 m 2 5
// 1
```

## Variables

### R0120 `val` and `mut` declare a variable `049d2a33`

Shown by the tests of R0121, R0123.

### R0121 A declaration has a value or a type `4e74de90`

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

```tsootr compile_fail E0304
fn f(c: Bool) -> Int { val a: Int; if c { a = 1; } a }
```

```tsootr compile_fail E0304
val a: Int;
println(a);
```

### R0122 A declaration without a value declares one name `56c8f1a1`

```tsootr compile_fail E0208
val (a, b): (Int, Int);
```

### R0123 Only what is declared as changing is assigned again `9137a37e`

```tsootr compile_fail E0120
val a = 1;
a = 2;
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
import std/os.{exit};
fn g() -> () { exit = 1; }
```

### R0124 A parameter with `mut` or `own` can be assigned `6f724409`

```tsootr
fn f(mut a: Int, own b: List<Int>) -> Int { a = 2; b = [1, 2]; b.len() }
mut n = 1;
val k = f(&n, []);
println("{n} {k}");
// Output: 2 2
```

### R0125 Nothing inside a `val` changes `2d470621`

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

### R0126 A type that guards its value changes it through a `val` `0d385c36`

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

### R0127 Nothing inside a constant changes `2d751f41`

```tsootr compile_fail E0120
val LIMITS: List<Int> = [1];
fn g() -> () { LIMITS.push(2); }
```

### R0128 Only a declared variable can be assigned `a2917173`

```tsootr
mut x = 1;
x = 2;
println(x);
// Output: 2
```

```tsootr compile_fail E0122
x = 1;
```

### R0129 Only a variable or a part of one can be assigned `1206c917`

```tsootr compile_fail E0120
fn f() -> Int => 1;
fn g() -> () { f() = 3; }
```

### R0130 A variable has the type of its value `e1044ce9`

Shown by the tests of R0131.

### R0131 Later uses complete a type `95e27ae9`

```tsootr
mut xs = [];
xs.push(1);
val n = 2;
val o = none;
val p: Option<Str> = o;
println("{xs} {n} {p:?}");
// Output: [1] 2 none
```

### R0132 A type that nothing decides is an error `2aef9ec9`

```tsootr compile_fail E0218
mut xs = [];
```

```tsootr compile_fail E0218
val x = none;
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

### R0133 Some uses need the type at once `8bf96b78`

```tsootr compile_fail E0218
val f = fn(p) => p?.name;
```

```tsootr
val f = fn(p: Str) => p.len();
println(f("abc"));
// Output: 3
```

### R0152 The parts of an expression are looked at from left to right `f1861a2c`

```tsootr
fn app<A, B>(x: A, f: fn(A) -> B) -> B => f(x);
println(app("abc", fn(x) => x.len()));
// Output: 3
```

```tsootr compile_fail E0218
fn app<A, B>(f: fn(A) -> B, x: A) -> B => f(x);
println(app(fn(x) => x.len(), "abc"));
```

```tsootr
fn last<A, B>(f: fn(A) -> B, x: A) -> B => f(x);
println(last(fn(x: Str) => x.len(), "abc"));
// Output: 3
```

```tsootr compile_fail E0201
val xs = [1, 2.5];
```

```tsootr compile_fail E0201
val n = 1;
_ = if true { [52] } else { n };
```

### R0153 A result that nothing uses can be `()` `7c48a4bd`

```tsootr
fn make<T: Default>() -> T => T.default();
make();
println("made");
// Output: made
```

```tsootr compile_fail E0218
fn none_of<T>() -> List<T> => [];
none_of();
```

### R0134 Signatures and fields write their types `73136efa`

```tsootr compile_fail E0002
struct P { a }
```

## Scopes

### R0135 A variable exists until the end of its block `a6ba9ca8`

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

### R0136 A visible name of the function can't be declared again `5a66a19a`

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

```tsootr
val _x = 1;
val _x = 2;
if true { val _x = 3; println(_x); }
println(_x);
// Output:
// 3
// 2
```

### R0137 Blocks beside each other can use the same name `332de065`

```tsootr
if true { val x = 1; println(x); } else { val x = 2; println(x); }
for x in 0..1 { println(x); }
{ val x = 5; println(x); }
// Output:
// 1
// 0
// 5
```

### R0138 A declaration can hide a name of the prelude `c4cfa5e4`

```tsootr
val max = 3;
fn min(a: Int) -> Int => a;
println("{max} {min(4)}");
// Output: 3 4
```

Tested by `names` in `bootstrap/crates/driver/tests/modules.rs`.

### R0139 An error says what a name hides `3925ae5d`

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

### R0140 Outside functions there is only `val` `e205821a`

Tested by `names` in `bootstrap/crates/driver/tests/modules.rs`.

### R0141 The value of a constant is computed at compile time `4dd8b41a`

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

### R0142 Where a name is looked up `6d95355a`

```tsootr
val LEVEL: Int = 1;
fn len(a: Int) -> Int => a + LEVEL;
fn f() -> Int { val level = 5; { len(level) } }
println(f());
// Output: 6
```

### R0143 A name that isn't found is an error `ef96889a`

```tsootr compile_fail E0124
println(nothing);
```

```tsootr compile_fail E0124
fn g(a: Nope) -> () {}
```

### R0144 A name must refer to the right kind of thing `005250f1`

```tsootr compile_fail E0124
fn f() -> () {}
fn g(a: f) -> () {}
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

## The entry point

### R0145 A program starts with `main` `19187c02`

Tested by `arguments_environment_and_exit` in `bootstrap/crates/driver/tests/cli.rs`.

### R0146 `main` returns nothing `5f7258b6`

```tsootr compile_fail E0125
fn main() -> Int => 1;
```

```tsootr no_run
fn main() -> Never { loop {} }
```

### R0147 `main` may fail `b23c7b7c`

Shown by the tests of R0148.

### R0148 `main` takes nothing or the arguments `03c75624`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct Bad {}
fn main(args: List<Str>) -> () fails Bad { println(args.len()); }
// Output: 0
```

```tsootr compile_fail E0125
fn main(a: Int) -> () {}
```

```tsootr compile_fail E0125
fn main(args: List<Str>, b: Int) -> () {}
```

### R0149 `main` is an ordinary function `a0dbad96`

```tsootr compile_fail E0125
fn main<T>() -> () {}
```

```tsootr compile_fail E0125
comptime fn main() -> () {}
```

### R0150 `main` holds the capabilities of the program `87259d75`

```tsootr
fn main() -> () {
    println(env.var("NO_SUCH_VARIABLE_1") is none);
    println(fs.exists("no/such/file"));
}
// Output:
// true
// false
```

### R0151 `main` names only standard capabilities `54d838a7`

```tsootr compile_fail E0125
capability trait Db { fn n(self) -> Int; }
fn main() -> () with Db { _ = Db.n(); }
```

```tsootr compile_fail E0125
capability trait Paper { fn put(self) -> (); }
fn main() -> () with Paper {}
```
