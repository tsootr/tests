# Tests for the rules about [the grammar](https://github.com/tsootr/lang/blob/main/docs/rules/27-grammar.md)

The rules `R27xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## The text

### R2701 A program follows the grammar `69e98eeb`

```tsootr compile_fail E0002
val = 1;
```

### R2702 A line break is a space `668c80dc`

```tsootr
val a
    =
    1
    + 2
    ;
if a
    == 3 { println("same") }
val b = 1 + 2; if b == 3 { println("same") }
// Output:
// same
// same
```

### R2742 A mark at the start of a file is ignored `7b1b2832`

Tested by `errors` in `bootstrap/crates/syntax/src/lexer/tests.rs`, `layout_of_the_input_does_not_matter` in `bootstrap/crates/fmt/tests/canonical.rs`.

### R2746 Code nests at most 200 levels deep `f6ae78d7`

Tested by `deep_nesting_is_an_error_not_a_crash` in `bootstrap/crates/syntax/tests/fuzz.rs`. For chains, tested by `R2746: a chain has at most 1000 parts` in `lang/src/syntax/syntax_test.tsr`.

### R2703 `//` begins a comment until the end of the line `da1b0a3f`

```tsootr
val a = 1; // + 1;
println(a);
// Output: 1
```

### R2704 `/*` and `*/` can be inside each other `8b01eeb7`

```tsootr
/* a /* b */ still a comment */
println(1 /* + 1 */);
// Output: 1
```

```tsootr compile_fail E0002
/* a /* b */
```

### R2705 `///` documents the declaration after it `ef17acdb`

```tsootr
//! A page about numbers.

/// The next number.
fn next(n: Int) -> Int => n + 1;
println(next(1));
// Output: 2
```

### R2744 `///` without a declaration after it has no effect `f6dec52c`

```tsootr
struct A { n: Int }
/// About nothing.
println(1);
// Output: 1
```

## Numbers

### R2706 A whole number has one of four forms `04f6097e`

```tsootr
println("{0xff} {0xFF} {0o17} {0b101} {007}");
// Output: 255 255 15 5 7
```

```tsootr compile_fail E0002
val a = 0XFF;
```

```tsootr compile_fail E0002
val a = 0x;
```

```tsootr compile_fail E0002
val a = 0b12;
```

### R2707 `_` separates digits `e113aff9`

```tsootr
println("{1_000} {0xFF_FF} {1_0.2_5}");
// Output: 1000 65535 10.25
```

```tsootr compile_fail E0002
val a = 1__0;
```

```tsootr compile_fail E0002
val a = 1_;
```

```tsootr compile_fail E0002
val a = 0x_F;
```

### R2708 A number with a fraction has digits on both sides `ff7cf760`

```tsootr
println("{1.5} {1e3} {1.5e-3} {2E2}");
// Output: 1.5 1000.0 0.0015 200.0
```

```tsootr compile_fail E0002
val a = 1.;
```

```tsootr compile_fail E0002
val a = .5;
```

```tsootr compile_fail E0201
val a: Int = 1e3;
```

### R2709 A decimal number with a unit is a `Duration` `a63fb443`

```tsootr
println("{1ns} {1us} {1ms} {1s} {1m} {1h} {1.5s}");
println(1d == 24h);
// Output:
// 1ns 1us 1ms 1s 1m 1h 1.5s
// true
```

```tsootr compile_fail E0002
val a = 5kg;
```

```tsootr compile_fail E0002
val a = 5 ms;
```

```tsootr compile_fail E0002
val a = 0x1s;
```

### R2743 A `Duration` is rounded to nanoseconds `ad95166e`

```tsootr
println("{0.4ns} {0.5ns} {1.5ns} {0.3us}");
// Output: 0s 1ns 2ns 300ns
```

## Texts

### R2710 A text in `"` ends on its line `06061fef`

```tsootr compile_fail E0002
println("a
b");
```

### R2711 The escapes in a text `e6f61e6f`

```tsootr
println("a\tb\n\\ \" \' \{ \} \u{41}\u{1F600}");
println("\0\r".len());
// Output:
// a	b
// \ " ' { } A😀
// 2
```

```tsootr compile_fail E0002
println("\q");
```

```tsootr compile_fail E0002
println("\u{110000}");
```

```tsootr compile_fail E0002
println("\u{D800}");
```

### R2712 `{…}` in a text inserts a value `372484e8`

```tsootr
val m = ["a": 1];
println("{m["a"] ?? 0} {{b}} \{c\} {"in {1 + 1}"}");
// Output: 1 {b} {c} in 2
```

```tsootr compile_fail E0002
println("a } b");
```

```tsootr compile_fail E0002
println("{}");
```

### R2713 A format can follow the value `e77b26df`

```tsootr
println("{1.234:.1} {5:03} {5:>4}| {5:*<4}| {255:x} {"a":?}");
// Output: 1.2 005    5| 5***| ff "a"
```

```tsootr compile_fail E0217
println("{5:}");
```

```tsootr compile_fail E0217
println("{255:#x}");
```

### R2714 `"""` begins a text that can have several lines `2c87d57b`

```tsootr
val x = 1;
println("""a "q" {x}""");
println("""a
b""");
// Output:
// a "q" 1
// a
// b
```

### R2715 The indentation of such a text isn't part of it `3e7e7f7e`

```tsootr
val s = """
    a
      b

    c
    """;
println("{s:?}");
val t = """
    a
  """;
println("{t:?}");
val u = """
    a
    b""";
println("{u:?}");
// Output:
// "a\n  b\n\nc\n"
// "  a\n"
// "a\nb"
```

### R2745 A tab in the indentation counts as one character `6e5118bd`

```tsootr
val s = """
		a
  b
  """;
println("{s:?}");
// Output: "a\nb\n"
```

### R2741 A line break in a text is `\n` `c45cadaf`

Tested by `strings` in `bootstrap/crates/syntax/src/literal.rs`, `layout_of_the_input_does_not_matter` in `bootstrap/crates/fmt/tests/canonical.rs`.

### R2716 `r"…"` and `r"""…"""` contain no escapes and no values `a85aa829`

```tsootr
println(r"\d{3} \");
val s = r"""
    \n {x}
    """;
println("{s:?}");
// Output:
// \d{3} \
// "\\n {x}\n"
```

### R2717 `re"…"` is read like `r"…"` `8ddf0415`

No test yet: `std/regex` doesn't exist.

### R2718 A tag touches its text `86b58f68`

```tsootr compile_fail E0002
import std/term;
println(term "x");
```

## Characters and bytes

### R2719 A `Char` is one character in `'` `40b7839b`

```tsootr
println("{'a'} {'\n':?} {'\u{1F600}'} {'é'}");
// Output: a '\n' 😀 é
```

```tsootr compile_fail E0002
val a = 'ab';
```

```tsootr compile_fail E0002
val a = '';
```

### R2720 `b"…"` is a `Bytes`, and `b'…'` a `Byte` `6f191922`

```tsootr
println("{b"{x}".len()} {b'a'} {b'\n'}");
// Output: 3 97 10
```

```tsootr compile_fail E0002
val a = b"é";
```

### R2721 `\x` is one byte `baa1f8a8`

```tsootr
val b = b"a\xE0\\x\u{e9}";
println("{b:?} {b.len()} {b'\xE9'} {b'\u{41}'}");
println(match b { b"a\xE0" => 1, b"a\xE0\\x\xC3\xA9" => 2, _ => 3 });
// Output:
// Bytes(61e05c78c3a9) 6 233 65
// 2
```

```tsootr compile_fail E0002
val s = "\xE9";
```

```tsootr compile_fail E0002
val b = b"\xE";
```

```tsootr compile_fail E0002
val b = b'\u{e9}';
```

```tsootr compile_fail E0002
val a = b'\u{80}';
```

## Forms that could mean two things

### R2722 When `<` opens type arguments in an expression `3e94bda5`

```tsootr
fn both(a: Bool, b: Bool) -> Bool => a && b;
val (a, b, c, d) = (1, 2, 4, 3);
println(both((a < b), c > (d)));
println(List<Int>.new().len());
println(a < b && c > d);
// Output:
// true
// 0
// true
```

```tsootr compile_fail E0124
fn both(a: Bool, b: Bool) -> Bool => a && b;
val (a, b, c, d) = (1, 2, 4, 3);
println(both(a < b, c > (d)));
```

### R2723 `[` never opens type arguments `39a2e4d9`

```tsootr compile_fail E0002
val x: List[Int] = [1];
```

### R2724 A `{` after a condition opens the block `d1513263`

```tsootr compile_fail E0002
struct One { n: Int }
if true, b = One { n: 1 } {}
```

```tsootr
@derive(Eq)
struct P { x: Int }
val p = P { x: 1 };
if p == (P { x: 1 }) { println("same"); }
// Output: same
```

```tsootr compile_fail E0002
struct P { xs: List<Int> }
for a in P { xs: [1] }.xs { println(a); }
```

### R2725 A `{…}` before another `{` is a struct literal `baa78234`

```tsootr
capability trait A { fn a(self) -> Int; }
capability trait B { fn b(self) -> Int; }
struct One { n: Int }
struct Two {}
impl A for One { fn a(self) -> Int => self.n; }
impl B for Two { fn b(self) -> Int => 2; }
using A = One { n: 1 }, B = Two {} { println(A.a() + B.b()); }
using B = Two {}, A = One { n: 5 } { println(A.a() + B.b()); }
val n = using A = One { n: 3 } { A.a() };
println(n);
// Output:
// 3
// 7
// 3
```

### R2726 A statement that ends with a block ends there `1d056603`

```tsootr
fn f(c: Bool) -> Int with Stdio {
    if c { println("yes"); }
    -1
}
println(f(true));
println(scope { spawn { 3 }.join() });
// Output:
// yes
// -1
// 3
```

### R2727 `.Name` after an arm with a block is a new arm `a9484396`

```tsootr
enum E { A, B }
match E.B {
    .A => { println("a"); }
    .B => { println("b"); }
}
// Output: b
```

### R2728 The list after `fails` or `with` in a function type `be086097`

```tsootr
@derive(Error, Debug) @{ msg: "a" }
struct A {}
fn apply(f: fn(Int) -> Int fails A, n: Int) -> Int => f(n) catch 0;
println(apply(fn(x) => x, 4));
// Output: 4
```

### R2729 `break name` is a label if there is a loop with it `34c0756c`

```tsootr
val n = 5;
println(loop { break n; });
n2: loop { loop { break n2; } }
println("out");
// Output:
// 5
// out
```

### R2730 `fn` before `(` or `[` begins a closure `6517f105`

```tsootr
fn g() -> Int {
    fn h(x: Int) -> Int => x + 1;
    val c = fn(x: Int) => x * 2;
    h(1) + c(2)
}
println(g());
// Output: 6
```

### R2731 The body of a short closure goes as far as it can `5d7a69f3`

```tsootr
val f = fn(x: Int) => x + 1 == 3 || x > 10;
println("{f(2)} {f(3)} {f(11)}");
// Output: true false true
```

### R2732 `s.spawn` starts a task, and `s.spawn(…)` calls a method `d14c3799`

```tsootr
fn one() -> Int => 1;
fn start(s: Spawner) -> Int {
    val a = s.spawn one();
    val b = s.spawn { 5 };
    a.join() * 10 + b.join()
}
println(scope as s { start(s) });
// Output: 15
```

```tsootr
struct Cmd { n: Int }
impl Cmd { fn spawn(self) -> Int => self.n; }
println(Cmd { n: 4 }.spawn());
// Output: 4
```

### R2733 The clauses of a function have a fixed order `fcee5fd4`

```tsootr compile_fail E0002
fn f() -> Int with Stdio fails Error { 1 }
```

### R2734 `!` stands before a value or in `!=` `ba08b397`

```tsootr
val a = true;
println("{!a} {1 != 2}");
// Output: false true
```

```tsootr compile_fail E0002
val a = some(1);
println(a!);
```

```tsootr compile_fail E0002
fn f(x: Int?) -> () {}
```

### R2740 The parts of an import path `8e13bec6`

```tsootr compile_fail E1205
import github.com/acme/my-lib;
```

```tsootr compile_fail E1205
import a.b.{C};
```

```tsootr compile_fail E0002
import github . com/acme;
```

```tsootr compile_fail E0002
import my - lib;
```

## Words

### R2735 The reserved words `7d7aff73`

```tsootr compile_fail E0002
struct as { n: Int }
```

```tsootr compile_fail E0002
struct bench { n: Int }
```

```tsootr compile_fail E0002
struct break { n: Int }
```

```tsootr compile_fail E0002
struct capability { n: Int }
```

```tsootr compile_fail E0002
struct catch { n: Int }
```

```tsootr compile_fail E0002
struct comptime { n: Int }
```

```tsootr compile_fail E0002
struct continue { n: Int }
```

```tsootr compile_fail E0002
struct contract { n: Int }
```

```tsootr compile_fail E0002
struct defer { n: Int }
```

```tsootr compile_fail E0002
struct derive { n: Int }
```

```tsootr compile_fail E0002
struct else { n: Int }
```

```tsootr compile_fail E0002
struct enum { n: Int }
```

```tsootr compile_fail E0002
struct errdefer { n: Int }
```

```tsootr compile_fail E0002
struct fail { n: Int }
```

```tsootr compile_fail E0002
struct fails { n: Int }
```

```tsootr compile_fail E0002
struct false { n: Int }
```

```tsootr compile_fail E0002
struct fn { n: Int }
```

```tsootr compile_fail E0002
struct for { n: Int }
```

```tsootr compile_fail E0002
struct fuzz { n: Int }
```

```tsootr compile_fail E0002
struct guard { n: Int }
```

```tsootr compile_fail E0002
struct if { n: Int }
```

```tsootr compile_fail E0002
struct impl { n: Int }
```

```tsootr compile_fail E0002
struct import { n: Int }
```

```tsootr compile_fail E0002
struct in { n: Int }
```

```tsootr compile_fail E0002
struct is { n: Int }
```

```tsootr compile_fail E0002
struct loop { n: Int }
```

```tsootr compile_fail E0002
struct match { n: Int }
```

```tsootr compile_fail E0002
struct mut { n: Int }
```

```tsootr compile_fail E0002
struct none { n: Int }
```

```tsootr compile_fail E0002
struct own { n: Int }
```

```tsootr compile_fail E0002
struct parallel { n: Int }
```

```tsootr compile_fail E0002
struct pub { n: Int }
```

```tsootr compile_fail E0002
struct quote { n: Int }
```

```tsootr compile_fail E0002
struct return { n: Int }
```

```tsootr compile_fail E0002
struct scope { n: Int }
```

```tsootr compile_fail E0002
struct select { n: Int }
```

```tsootr compile_fail E0002
struct self { n: Int }
```

```tsootr compile_fail E0002
struct Self { n: Int }
```

```tsootr compile_fail E0002
struct spawn { n: Int }
```

```tsootr compile_fail E0002
struct struct { n: Int }
```

```tsootr compile_fail E0002
struct subscript { n: Int }
```

```tsootr compile_fail E0002
struct test { n: Int }
```

```tsootr compile_fail E0002
struct trait { n: Int }
```

```tsootr compile_fail E0002
struct true { n: Int }
```

```tsootr compile_fail E0002
struct try { n: Int }
```

```tsootr compile_fail E0002
struct type { n: Int }
```

```tsootr compile_fail E0002
struct using { n: Int }
```

```tsootr compile_fail E0002
struct val { n: Int }
```

```tsootr compile_fail E0002
struct where { n: Int }
```

```tsootr compile_fail E0002
struct while { n: Int }
```

```tsootr compile_fail E0002
struct with { n: Int }
```

```tsootr compile_fail E0002
struct yield { n: Int }
```

### R2736 Some words are special in one place only `2b5b0dd9`

```tsootr
val requires = 1; val invariant = 2; val group = 3; val timeout = 4; val any = 6; val after = 7;
val default = 8; val pkg = 9; val old = 10; val result = 11; val context = 12; val measure = 13;
println(requires + context);
fn race(n: Int) -> Int => n;
println(race(3));
// Output:
// 13
// 3
```

### R2737 Words of other languages are ordinary names `6187a0aa`

```tsootr
fn not(and: Bool) -> Bool => !and;
val or = not(true);
println(or);
// Output: false
```

```tsootr
val class = 1; val gen = 2; val let = 3; val async = 4;
println(class + gen + let + async);
fn await(n: Int) -> Int => n;
println(await(3));
// Output:
// 10
// 3
```

### R2738 A form of another language is an error that helps `cbe3f3d9`

```tsootr compile_fail E0001
trait Shape {}
fn f(s: dyn Shape) -> () {}
```

```tsootr compile_fail E0001
val a = true and false;
```

```tsootr compile_fail E0001
val a = not true;
```

```tsootr compile_fail E0001
let x = 1;
```

```tsootr compile_fail E0001
if let some(x) = some(1) {}
```

```tsootr compile_fail E0001
static X = 1;
```

```tsootr compile_fail E0001
struct A {}
impl A { static fn f() -> Int => 1; }
```

```tsootr compile_fail E0001
class A {}
```

```tsootr compile_fail E0001
struct A extends B {}
```

```tsootr compile_fail E0001
async { println(1); }
```

```tsootr compile_fail E0001
fn f() -> Int => 1;
val x = f().await;
```

```tsootr compile_fail E0001
actor A {}
```

```tsootr compile_fail E0001
effect A {}
```

```tsootr compile_fail E0001
macro a() {}
```

```tsootr compile_fail E0001
gen fn f() -> Int => 1;
```

```tsootr compile_fail E0001
unsafe { println(1); }
```

```tsootr compile_fail E0001
fn f(inout x: Int) -> () {}
```

### R2739 `bench` and `fuzz` aren't checked yet `df4c442b`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.
