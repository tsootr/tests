# Tests for the rules about [literals, numbers and operators](https://github.com/tsootr/lang/blob/main/docs/rules/21-numbers-and-operators.md)

The rules `R21xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Literals

### R2101 A whole number takes its type from the context `7c1a0886`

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

### R2102 A number with a fraction takes its type from the context `ab0562a7`

```tsootr compile_fail E0201
val a: Int = 3.0;
```

Shown by the tests of R2101.

### R2103 A whole number never becomes a float `6b367b52`

```tsootr compile_fail E0201
val a: Float = 3;
```

```tsootr compile_fail E0201
val a = 1.5 + 1;
```

### R2104 Literals of `Decimal` and `BigInt` `d0369aef`

Planned.

### R2105 A literal fits its type `04748d31`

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

```tsootr compile_fail E0219
val a = 106752d;
```

```tsootr compile_fail E0219
val a = 1e400;
```

```tsootr compile_fail E0219
val a: Float32 = 1e60;
```

```tsootr compile_fail E0219
val a: Float16 = 1e10;
```

```tsootr compile_fail E0219
val a: F8E4M3 = 500.0;
```

Shown by the tests of R2106.

### R2106 A minus sign belongs to the literal after it `5be65e8d`

```tsootr
val a: Int8 = -128;
val b: UInt = 18446744073709551615;
val c = -9223372036854775808;
println("{a} {b} {c}");
// Output: -128 18446744073709551615 -9223372036854775808
```

### R2107 The argument of a conversion has no context `8d7828d4`

```tsootr compile_fail E0219
val n = UInt(18446744073709551615);
```

### R2108 A literal becomes a type that is made from it `a3a11d93`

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

```tsootr
struct Mark(UInt8);
impl From<UInt8> for Mark { fn from(own b: UInt8) -> Mark => Mark(b); }
val m: Mark = b'a';
println(m.0);
// Output: 97
```

### R2109 A literal becomes the type inside an `Option` `bdb74e2d`

Shown by the tests of R2108.

### R2110 The items of a list or a map convert by the same rule `c69da3c8`

Shown by the tests of R2108.

### R2111 `From<Int>` and `From<Float>` come first `6bcc266b`

```tsootr
struct Id(Str);
impl From<Int> for Id { fn from(own n: Int) -> Id => Id("Int {n}"); }
impl From<Int8> for Id { fn from(own n: Int8) -> Id => Id("Int8 {n}"); }
struct Only(Int8);
impl From<Int8> for Only { fn from(own n: Int8) -> Only => Only(n); }
val (a, b): (Id, Only) = (1, 2);
println("{a.0} {b.0}");
// Output: Int 1 2
```

### R2112 A literal needs one way to convert `f89eedc2`

```tsootr compile_fail E0601
struct Id(Int);
impl From<Int8> for Id { fn from(own n: Int8) -> Id => Id(Int(n)); }
impl From<Int16> for Id { fn from(own n: Int16) -> Id => Id(Int(n)); }
val i: Id = 1;
```

### R2113 Only a literal converts by itself `13d361b9`

```tsootr compile_fail E0201
import std/fs.{Path};
val s = "a.txt";
val p: Path = s;
```

### R2114 A literal in a pattern never converts `ab859956`

```tsootr compile_fail E0201
struct Id(Int);
impl From<Int> for Id { fn from(own n: Int) -> Id => Id(n); }
match Id(1) { 1 => (), _ => () }
```

## Conversions

### R2115 No number is converted implicitly `fab02fb0`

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

### R2116 `T(x)` converts a number or panics `6575c5e5`

```tsootr
val n = 300;
println("{Float(n)} {Int16(n)} {Int(2.0)}");
// Output: 300.0 300 2
```

```tsootr
test "a conversion panics" { expect_panics(fn() { val n = 300; val _ = Int8(n); }); }
```

### R2117 `T.try_from(x)` converts a number or gives `none` `af5b4050`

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

### R2118 `T(x)` and `T.try_from(x)` drop the fraction of a float `bcf0331c`

```tsootr
println("{Int(2.9)} {Int(-2.9)} {Int.try_from(2.9)}");
// Output: 2 -2 some(2)
```

Shown by the tests of R2117.

### R2119 `truncate` keeps the lowest bits of an integer `d937d669`

Shown by the tests of R2117.

### R2120 `truncate` gives the nearest number for a float `3ef925e6`

Shown by the tests of R2117.

### R2121 Every number fits a float type `0ae7a6e8`

Shown by the tests of R2117.

### R2122 Only number types convert this way `715a042f`

```tsootr compile_fail E0604
val a = Int("1");
```

```tsootr compile_fail E0604
val a = Int.try_from("1");
```

```tsootr compile_fail E0604
val a = 1.truncate<Str>();
```

## Arithmetic

### R2123 Integer overflow panics `8c545cb5`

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

```tsootr
test "overflow panics" {
    val x: UInt8 = 200;
    val y: UInt8 = 100;
    expect_panics(fn() { val _ = x + y; }, "overflow");
}
```

### R2124 `+%`, `-%` and `*%` wrap around `9c568424`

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
val x: UInt8 = 200;
println(x +% 100);
val y: UInt8 = 0;
println(y -% 1);
println(x *% 2);
// Output:
// 44
// 255
// 144
```

```tsootr compile_fail E0201
val a = 1.5 +% 2.0;
```

```tsootr compile_fail E0201
mut a = 1.5;
a *%= 2.0;
```

### R2125 Division of an integer by zero panics `78400812`

Shown by the tests of R2123.

### R2126 `/` on integers rounds toward zero `35b29f4a`

Shown by the tests of R2124.

### R2127 The sign of `%` follows the dividend `5fd9269b`

Shown by the tests of R2124.

### R2128 `Int` and `Duration` aren't added `af747c65`

```tsootr compile_fail E0201
val a = 1 + 2s;
```

```tsootr compile_fail E0201
val a = 2s - 1;
```

### R2129 An integer times a `Duration` scales it `b175b947`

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
mut n = 2;
n *= 2s;
```

```tsootr compile_fail E0201
mut d = 5s;
d /= 2s;
```

### R2161 What can be computed with a `Duration` `30a73c87`

```tsootr
mut d = 5s;
println("{d + 1s} {d - 1s} {-d} {d % 2s} {-d % 2s}");
println("{d / 2s} {d * 3} {d * 1.5} {d / 2} {d / 0.5}");
d %= 2s;
d *= 1.5;
println(d);
// Output:
// 6s 4s -5s 1s -1s
// 2.5 15s 7.5s 2.5s 10s
// 1.5s
```

```tsootr compile_fail E0201
val x = 1.5;
val d = x * 2s;
```

```tsootr compile_fail E0201
val d = 1.5 * 2s;
```

```tsootr compile_fail E0201
val d = 5s % 2;
```

### R2130 `Float` follows IEEE 754 `af380378`

```tsootr
val zero = 0.0;
val nan = zero / zero;
println("{nan == nan} {nan != nan} {nan < 1.0} {nan >= 1.0} {1.0 > nan}");
println("{1.0 / zero} {-1.0 / zero} {0.1 + 0.2} {0.0 == -0.0}");
println("{nan.total_cmp(nan)} {nan.total_cmp(1.0)} {(-0.0).total_cmp(0.0)} {(1.0).total_cmp(2.0)}");
val small: Float32 = 0.1;
val s0: Float32 = 0.0;
println("{small + 0.2} {s0 / s0 == s0 / s0}");
// Output:
// false true false false false
// inf -inf 0.30000000000000004 true
// Equal Greater Less Less
// 0.3 false
```

### R2131 A comparison with `NaN` is false `4e667681`

Shown by the tests of R2130.

### R2132 In generic code, `NaN` comes after every number `3262cc08`

```tsootr
fn order<T: Ord>(a: T, b: T) -> Str => "{a < b} {a > b} {a == b}";
val not_a_number = 0.0 / 0.0;
println("{order(not_a_number, 1.0)}, {order(1.0, not_a_number)}, {[1.0, not_a_number, -1.0].sorted()}");
// Output: false true false, true false false, [-1.0, 1.0, NaN]
```

### R2133 `total_cmp` orders every float `e381067f`

```tsootr
mut xs = [2.0, 0.0 / 0.0, -1.0, 0.0, -0.0, 1.0 / 0.0];
xs.sort_by(fn(a, b) => a.total_cmp(b));
println(xs);
// Output: [-1.0, -0.0, 0.0, 2.0, inf, NaN]
```

### R2134 A float can't be a key `529a6f19`

```tsootr compile_fail E0604
val m = [1.5: "a"];
```

```tsootr compile_fail E0604
fn at<V: Copy>(m: Map<Float, V>, k: Float) -> Option<V> => m[k];
```

```tsootr compile_fail E0604
fn put(mut m: Map<Float, Int>) -> () { m[1.5] = 2; }
```

```tsootr compile_fail E0604
fn key<T: Hash>(x: T) -> () {}
key(1.5);
```

```tsootr compile_fail E0604
@derive(Eq, Hash) struct P { x: Float32 }
```

### R2135 `Decimal` has no `/` `e3c3fdc0`

Planned.

## Precedence

### R2136 The precedence of the operators `282f8aa7`

```tsootr
val flags = 6;
println(flags & 2 != 0);
println(flags | 1 == 7);
println(4 in 1 << 2..5);
// Output:
// true
// true
// true
```

```tsootr
val n = 2;
println(1 << n + 1);
println(1 | 6 ^ 7 & 3);
// Output:
// 8
// 5
```

```tsootr
val (a, b) = (true, false);
println(!a == b);
val x: Option<Int> = some(1);
println(!(x is none));
println(-1 & 3);
// Output:
// true
// true
// 3
```

```tsootr compile_fail E0201
val x: Option<Int> = some(1);
println(!x is none);
```

```tsootr
val (t, f) = (true, false);
println("{!t} {t && f} {t || f}");
println("{~5} {6 & 3} {6 | 3} {6 ^ 3} {1 << 4} {-16 >> 2}");
// Output:
// false false true
// -6 2 7 5 16 -4
```

### R2137 Operators without associativity don't chain `066b482d`

```tsootr compile_fail E0002
val a = 1;
println(a < 2 < 3);
```

```tsootr compile_fail E0002
val a = 1;
println(a == 1 == true);
```

```tsootr
val x = 3;
println(x in 1..=3);
// Output: true
```

### R2138 The place of a symbol decides its meaning `53064b31`

```tsootr
val (a, b) = (6, 3);
println("{a&b} {a & b}");
// Output: 2 2
```

### R2139 `&` between two operands is bitwise AND `f2c11792`

```tsootr
fn add(mut x: Int) -> () { x += 1; }

mut x = 6;
add(&x);
println(x & 3);
mut o = some(1);
if &o is some(mut n) { n += 1; }
println(o);
// Output:
// 3
// some(2)
```

```tsootr compile_fail E0211
mut x = 1;
val y = &x;
println(y);
```

### R2140 `|` in a pattern separates alternatives `2c4e63db`

```tsootr
val x = 2;
println(x is 1 | 2);
println(1 | 2 is 3);
// Output:
// true
// true
```

### R2141 `||` ends a pattern `55c36b2b`

```tsootr
val (x, done) = (3, true);
println(x is 1 | 2 || done);
// Output:
// true
```

### R2142 `>>` in type arguments closes two lists `7ef7b66d`

```tsootr
val xs: List<List<Int>>= [[1]];
println(xs);
val (a, b, c) = (1, 8, 2);
println(a < b >> (c));
// Output:
// [[1]]
// true
```

### R2143 `~` in an import names the current package `6fed2442`

```tsootr
println(~0);
// Output:
// -1
```

## Logical operators

### R2144 `!`, `&&` and `||` work on `Bool` `3e0e1367`

```tsootr compile_fail E0201
val n = 1;
println(n && true);
```

```tsootr compile_fail E0201
val n = 1;
println(true || n);
```

```tsootr compile_fail E0201
val n = 1;
println(!n);
```

### R2145 There is no `&&=` and no `||=` `c9079948`

```tsootr compile_fail E0002
mut a = true;
a &&= false;
```

```tsootr compile_fail E0002
mut a = true;
a ||= false;
```

### R2146 `and`, `or` and `not` aren't operators `5e15c2f0`

```tsootr compile_fail E0001
val (a, b) = (true, false);
println(a and b);
```

```tsootr compile_fail E0001
val (a, b) = (true, false);
println(a or b);
```

```tsootr compile_fail E0001
val (a, b) = (true, false);
println(not a);
```

```tsootr compile_fail E0001
val (a, b) = (true, false);
println(not (a));
```

```tsootr
val or = 1;
println(some(or).or(none));
println(or + 1);
// Output:
// some(1)
// 2
```

## Bitwise operators

### R2147 The bitwise operators work on integers `f1ad147c`

```tsootr compile_fail E0201
val a = true;
println(a & a);
```

```tsootr compile_fail E0201
val a = true;
println(~a);
```

```tsootr compile_fail E0201
val a = 1.5;
println(a | a);
```

```tsootr compile_fail E0201
val a = "a";
println(a << 1);
```

```tsootr compile_fail E0204
val a = 6.bit_and(3);
```

### R2148 `&`, `|` and `^` need two operands of one type `ebd4d609`

```tsootr compile_fail E0201
val a: UInt8 = 1;
val b: UInt16 = 1;
println(a | b);
```

```tsootr
val a: UInt8 = 1;
println(~a);
println(a ^ 255);
// Output:
// 254
// 254
```

### R2149 A shift is by an `Int` `c30bd23c`

```tsootr compile_fail E0201
val a: UInt8 = 1;
val n: UInt8 = 1;
println(a << n);
```

```tsootr
val a: UInt8 = 1;
val n: Int = 7;
println(a << n);
// Output:
// 128
```

### R2150 A shift by too many bits panics `34538ffd`

```tsootr
test "it panics" {
    val a: UInt8 = 1;
    val (n, minus) = (8, -1);
    expect_panics(fn() { val _ = a << n; }, "a shift by 8 bits");
    expect_panics(fn() { val _ = a >> minus; }, "a shift by -1 bits");
}
```

### R2151 The bits that a shift moves out are lost `cd6cea4c`

```tsootr
val a: UInt8 = 0b1100_0001;
println(a << 1 == 0b1000_0010);
val b: Int8 = 64;
println(b << 1);
// Output:
// true
// -128
```

### R2152 What a shift fills in `a342d5f7`

```tsootr
val a: UInt8 = 128;
val b: Int8 = -128;
println(a >> 7);
println(b >> 7);
println(-8 >> 1);
// Output:
// 1
// -1
// -4
```

### R2153 Other operations on bits are methods `1a9a47d9`

```tsootr
println(1.rotate_left(3) + 7.count_ones());
// Output:
// 11
```

```tsootr compile_fail E0204
val a = 1;
println(a.bit_and(1));
```

## Assignment

### R2154 An assignment has no value `447d7f0c`

```tsootr compile_fail E0002
mut x = 1;
println(x = 5);
```

### R2155 `x op= e` means `x = x op e` `4132da5d`

```tsootr
fn at() -> Int with Stdio { println("at"); 0 }

mut xs = [6];
xs[at()] <<= 2;
println(xs);
xs[0] >>= 1;
xs[0] |= 1;
xs[0] &= 9;
xs[0] ^= 2;
println(xs);
// Output:
// at
// [24]
// [11]
```

### R2156 There is no `++` and no `--` `13ece0c6`

```tsootr compile_fail E0002
mut i = 1;
i++;
```

## Operators for other types

### R2157 A type gets an operator by implementing its trait `695cd4ac`

```tsootr
@derive(Eq, Debug) struct V { x: Int, y: Int }
impl Add for V { fn add(self, other: V) -> V => V { x: self.x + other.x, y: self.y + other.y }; }
impl Sub for V { fn sub(self, other: V) -> V => V { x: self.x - other.x, y: self.y - other.y }; }
impl Mul<Int> for V { fn mul(self, other: Int) -> V => V { x: self.x * other, y: self.y * other }; }
impl Div<Int> for V { type Output = Int; fn div(self, other: Int) -> Int => self.x / other; }
impl Rem<Int> for V { type Output = Bool; fn rem(self, other: Int) -> Bool => self.x % other == 0; }
impl Neg for V { fn neg(self) -> V => V { x: -self.x, y: -self.y }; }
impl Index<Str> for V { type Output = Int; fn index(self, key: Str) -> Int => if key == "x" { self.x } else { self.y }; }
impl Contains<Int> for V { fn contains(self, x: Int) -> Bool => x == self.x || x == self.y; }
val (a, b) = (V { x: 6, y: 2 }, V { x: 1, y: 5 });
println("{a + b:?} {a - b:?} {a * 3:?} {a / 4} {a % 3} {-a:?}");
println("{a == b} {a != b} {a["x"]} {a["y"]} {2 in a} {!(9 in a)}");
mut c = a.x;
mut v = V { x: 1, y: 1 };
v += b;
v -= V { x: 1, y: 1 };
v *= 2;
println("{v:?} {v + b * 2 == V { x: 4, y: 20 }}");
// Output:
// V { x: 7, y: 7 } V { x: 5, y: -3 } V { x: 18, y: 6 } 1 true V { x: -6, y: -2 }
// false true 6 2 true true
// V { x: 2, y: 10 } true
```

```tsootr compile_fail E0604
struct No(Int);
val a = No(1) + No(2);
```

```tsootr compile_fail E0604
struct No(Int);
val a = No(1) == No(2);
```

```tsootr compile_fail E0604
@derive(Eq) struct No(Int);
val a = No(1) < No(2);
```

```tsootr compile_fail E0604
struct No(Int);
val a = -No(1);
```

```tsootr compile_fail E0604
struct No(Int);
val a = No(1)[0];
```

```tsootr compile_fail E0604
struct No(Int);
val a = 1 in No(1);
```

```tsootr
struct Vec2(Int, Int);
impl Add for Vec2 { type Output = Vec2; fn add(self, other: Vec2) -> Vec2 => Vec2(self.0 + other.0, self.1 + other.1); }
impl Mul<Int> for Vec2 { type Output = Vec2; fn mul(self, k: Int) -> Vec2 => Vec2(self.0 * k, self.1 * k); }
impl Neg for Vec2 { fn neg(self) -> Vec2 => Vec2(-self.0, -self.1); }
val v = -(Vec2(1, 2) + Vec2(3, 4)) * 2;
println("{v.0} {v.1}");
// Output: -8 -12
```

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

### R2158 `!=` comes with `Eq` `91fc939c`

```tsootr compile_fail E0605
struct No(Int);
impl Eq for No { fn eq(self, other: Self) -> Bool => true; fn ne(self, other: Self) -> Bool => true; }
```

Shown by the tests of R2159.

### R2159 The comparisons come with `Ord` `0aa473d8`

```tsootr
struct Level(Int);
impl Eq for Level { fn eq(self, other: Self) -> Bool => self.0 == other.0; }
impl Ord for Level { fn cmp(self, other: Self) -> Ordering => self.0.cmp(other.0); }
println("{Level(1) < Level(2)} {Level(1) <= Level(1)} {Level(1) > Level(2)} {Level(1) >= Level(2)}");
println("{Level(1) != Level(1)} {Level(3).max(Level(2)).0}");
// Output:
// true true false false
// false 3
```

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

### R2160 No other operator can be implemented `1bc6b453`

```tsootr compile_fail E0201
struct Flags(Int);
val a = Flags(1);
println((a & a).0);
```

```tsootr compile_fail E0002
struct V(Int);
val v = V(1) <+> V(2);
```
