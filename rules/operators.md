# Tests for the rules of [operators.md](https://github.com/tsootr/reference/blob/main/operators.md)

## Precedence

### 1. An operator without associativity doesn't chain: a < b < c and a == b == c are errors … `9b57ce35`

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

### 2. The bitwise operators bind more tightly than comparisons: flags & MASK != 0 means (flags … `3db09473`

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

### 3. Arithmetic binds more tightly than shifts: 1 << n + 1 means 1 << (n + 1). `8571edd6`

```tsootr
val n = 2;
println(1 << n + 1);
println(1 | 6 ^ 7 & 3);
// Output:
// 8
// 5
```

### 4. A prefix operator binds more tightly than every operator between two operands: !a == b … `514f703e`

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

## Logical operators

### 1. The operands and the result have type Bool. `dd838670`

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

### 2. a && b evaluates b only when a is true, and a || b evaluates b only when a is false. `85f15ef3`

```tsootr
fn said(b: Bool) -> Bool with Stdio { println("asked"); b }

println(false && said(true));
println(true || said(true));
println(true && said(false));
// Output:
// false
// true
// asked
// false
```

### 3. There is no &&= and no ||=. `75557aae`

```tsootr compile_fail E0002
mut a = true;
a &&= false;
```

```tsootr compile_fail E0002
mut a = true;
a ||= false;
```

### 4. and, or and not aren't operators. `8db3c0a8`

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

### 1. The operands are integers. `d6da6047`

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

### 2. Both operands of &, | and ^ have the same type, which is the type of the result. `3f0b4474`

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

### 3. The right operand of a shift is an Int, whatever the type of the left one. `dbc93bf3`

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

### 4. A shift by a negative number, or by at least as many bits as the type has, panics. `afd64e0a`

```tsootr
test "it panics" {
    val a: UInt8 = 1;
    val (n, minus) = (8, -1);
    expect_panics(fn() { val _ = a << n; }, "a shift by 8 bits");
    expect_panics(fn() { val _ = a >> minus; }, "a shift by -1 bits");
}
```

### 5. The bits that a shift moves out are lost, and this isn't an overflow: for a UInt8, … `4e7ff9b1`

```tsootr
val a: UInt8 = 0b1100_0001;
println(a << 1 == 0b1000_0010);
val b: Int8 = 64;
println(b << 1);
// Output:
// true
// -128
```

### 6. << fills with zeros. `ec99e56a`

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

### 7. Operations without a symbol, such as rotate_left and count_ones, are methods (std/math). `a0e09670`

```tsootr
println(1.rotate_left(3) + 7.count_ones());
// Output:
// 11
```

```tsootr compile_fail E0204
val a = 1;
println(a.bit_and(1));
```

## The two meanings of `&`

### 1. Between two operands, & is bitwise AND. `5d56fdc0`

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

### 2. The marker is allowed only before the argument of a mut parameter and before a value that … `9c4faabf`

```tsootr compile_fail E0211
mut x = 1;
val y = &x;
println(y);
```

## `|` in patterns

### 1. In a pattern, | separates alternatives. `589c9d12`

```tsootr
val x = 2;
println(x is 1 | 2);
println(1 | 2 is 3);
// Output:
// true
// true
```

### 2. || always ends a pattern: x is 1 | 2 || done means (x is 1 | 2) || done. `7e174684`

```tsootr
val (x, done) = (3, true);
println(x is 1 | 2 || done);
// Output:
// true
```

## `>>` and type arguments

### 1. Inside type arguments, >> closes two lists, as in List<List<Int>>. `6170fc2c`

```tsootr
val xs: List<List<Int>>= [[1]];
println(xs);
val (a, b, c) = (1, 8, 2);
println(a < b >> (c));
// Output:
// [[1]]
// true
```

## `~` in imports

### 1. At the start of an import path, ~ names the current package: import ~/users;. `8b90e409`

```tsootr
println(~0);
// Output:
// -1
```

## Arithmetic

### 1. Integer arithmetic that overflows panics. `b89d8e9a`

```tsootr
test "overflow panics" {
    val x: UInt8 = 200;
    val y: UInt8 = 100;
    expect_panics(fn() { val _ = x + y; }, "overflow");
}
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

### 2. Decimal has +, - and * but no /. `ac6ccd11`

Planned: `Decimal` is part of `std/math`, which isn't built yet.

### 3. Float follows IEEE 754, so NaN isn't equal to itself. `ae973b62`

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

```tsootr
mut xs = [2.0, 0.0 / 0.0, -1.0, 0.0, -0.0, 1.0 / 0.0];
xs.sort_by(fn(a, b) => a.total_cmp(b));
println(xs);
// Output: [-1.0, -0.0, 0.0, 2.0, inf, NaN]
```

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

```tsootr
fn order<T: Ord>(a: T, b: T) -> Str => "{a < b} {a > b} {a == b}";
val not_a_number = 0.0 / 0.0;
println("{order(not_a_number, 1.0)}, {order(1.0, not_a_number)}, {[1.0, not_a_number, -1.0].sorted()}");
// Output: false true false, true false false, [-1.0, 1.0, NaN]
```

## Assignment

### 1. An assignment is a statement and has no value: if x = 5 { … } is an error (E0002). `11442794`

```tsootr compile_fail E0002
mut x = 1;
println(x = 5);
```

### 2. x op= e means x = x op e, except that the place x is evaluated once (order of evaluation). `b032c3b6`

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

### 3. There is no ++ and no --. `c84b5ca7`

```tsootr compile_fail E0002
mut i = 1;
i++;
```

## Operators for your own types

### 1. A type gets + - * / %, unary -, == and !=, the comparisons, ] and in by implementing … `05b8f739`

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

```tsootr compile_fail E0605
struct No(Int);
impl Eq for No { fn eq(self, other: Self) -> Bool => true; fn ne(self, other: Self) -> Bool => true; }
```

### 2. No other operator can be implemented, the logical and bitwise ones included. `28e86482`

```tsootr compile_fail E0201
struct Flags(Int);
val a = Flags(1);
println((a & a).0);
```
