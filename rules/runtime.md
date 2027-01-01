# Tests for the rules of [runtime.md](https://github.com/tsootr/reference/blob/main/runtime.md)

## Drop order (normative)

### 1. On scope exit, undo the scope in reverse order of the source: run each defer/errdefer … `ae2f9e75`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
val a = D("a");
defer println("defer 1");
val b = D("b");
defer println("defer 2");
if true { val c = D("c"); defer println("inner"); println("in"); }
println("end");
// Output:
// in
// inner
// drop c
// end
// defer 2
// drop b
// defer 1
// drop a
```

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(bad: Bool) -> Int fails No with Stdio {
    val a = D("a"); errdefer println("undo a"); val b = D("b"); defer println("always");
    if bad { fail No {}; }
    val c = D("c");
    1
}
println(f(false) catch 0);
println(f(true) catch 0);
// Output:
// drop c
// always
// drop b
// drop a
// 1
// always
// drop b
// undo a
// drop a
// 0
```

```tsootr
fn f_c(n: Int) -> Int with Stdio {
    val a = D("a");
    for i in 0..5 { val b = D("b{i}"); if i == 0 { continue; } if n == 1 { break; } if i == 2 { return i; } defer println("d{i}"); }
    val c = D("c");
    9
}
println(f_c(1));
println(f_c(2));
// Output:
// drop b0
// drop b1
// drop c
// drop a
// 9
// drop b0
// d1
// drop b1
// drop b2
// drop a
// 2
```

```tsootr
fn f_d(own a: D, b: D, own c: D) -> () with Stdio { val d = D("local"); println("body"); }
val b = D("b");
f_d(D("a"), b, D("c"));
println("end");
// Output:
// body
// drop local
// drop c
// drop a
// end
// drop b
```

```tsootr
scope { defer println("deferred"); val a = D("a"); spawn { val t = D("t"); println("task"); }.join(); println("joined"); }
val r: Result<Int, TaskPanicked> = isolate(fn() { val p = D("p"); defer println("undo"); panic("x"); });
println("end {r is err(_)}");
// Output:
// task
// drop t
// joined
// drop a
// deferred
// undo
// drop p
// end true
```

```tsootr
fn pair() -> (D, D) with Stdio => (D("a"), D("b"));
fn parts() -> () with Stdio {
    val (a, b) = pair();
    val _ = D("c");
    val W { d, .. } = W { e: D("e"), d: D("d") };
    println("parts {a.0}{b.0}{d.0}");
}
struct W { d: D, e: D }
parts();
val (a, b) = pair();
discard(b);
println("end");
// Output:
// parts abd
// drop d
// drop e
// drop c
// drop a
// drop b
// drop b
// end
// drop a
```

### 2. Moved-out locals are skipped (tracked statically, and with a drop flag only where control … `b4ac7eb5`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn take(own d: D) -> () with Stdio { println("took {d.0}"); }
fn f(go: Bool) -> () with Stdio { val a = D("a"); val b = D("b"); val c = D("c"); if go { take(b); } println("end"); }
f(true);
f(false);
// Output:
// took b
// drop b
// end
// drop c
// drop a
// end
// drop c
// drop b
// drop a
```

```tsootr
mut a = D("1");
a = D("2");
println("set");
discard(a);
println("gone");
a = D("3");
println("end");
// Output:
// drop 1
// set
// drop 2
// gone
// end
// drop 3
```

```tsootr
struct Two { x: D, y: D }
val t = Two { x: D("x"), y: D("y") };
val y = t.y;
val z = D("z");
println("end");
// Output:
// end
// drop z
// drop y
// drop x
```

```tsootr
for i in 0..3 { val a = D("a{i}"); if i == 1 { discard(a); println("early"); } else { println("late"); } }
// Output:
// late
// drop a0
// drop a1
// early
// late
// drop a2
```

```tsootr
fn pick(n: Int) -> () with Stdio {
    val a: D;
    if n > 0 { a = D("a{n}"); println("set"); } else { return; }
    println("end");
}
pick(0);
pick(1);
// Output:
// set
// end
// drop a1
```

```tsootr
mut w = (D("1"), D("2"));
w.0 = D("3");
println("end");
// Output:
// drop 1
// end
// drop 3
// drop 2
```

### 3. When a struct is dropped, its Drop.drop runs first (if implemented), then its fields **in … `9531bcf6`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
struct In { p: D, q: D }
impl Drop for In with Stdio { fn drop(mut self) -> () { println("in"); } }
struct Out { z: D, i: In, a: D }
impl Drop for Out with Stdio { fn drop(mut self) -> () { println("out"); } }
val o = Out { a: D("a"), z: D("z"), i: In { q: D("q"), p: D("p") } };
println("end");
// Output:
// end
// out
// drop z
// in
// drop p
// drop q
// drop a
```

```tsootr
val t = (D("1"), [D("2"), D("3")], D("4"));
val b = SinglePtr.new((D("5"), D("6")));
println("end");
// Output:
// end
// drop 5
// drop 6
// drop 1
// drop 2
// drop 3
// drop 4
```

### 4. Enums drop the active variant's fields in declaration order. `573cb8f0`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
variant E { No, One(D), Two(b: D, a: D) }
fn f(own e: E) -> () with Stdio { println("f"); }
f(.No);
f(.One(D("1")));
f(.Two(a: D("a"), b: D("b")));
val o = some(D("o"));
mut r: Result<D, D> = err(D("e"));
r = ok(D("k"));
println("end");
// Output:
// f
// f
// drop 1
// f
// drop b
// drop a
// drop e
// end
// drop k
// drop o
```

```tsootr
variant E2 { A(D), B }
impl Drop for E2 with Stdio { fn drop(mut self) -> () { println("variant"); } }
val a = E2.A(D("x"));
val b = E2.B;
println("end");
// Output:
// end
// variant
// variant
// drop x
```

### 5. List drops its elements front to back, and Map/Set in iteration order. `e6bc3816`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
val a = [D("1"), D("2"), D("3")];
val m = [2: D("two"), 1: D("one"), 3: D("three")];
println("end");
// Output:
// end
// drop two
// drop one
// drop three
// drop 1
// drop 2
// drop 3
```

```tsootr
struct K(Int);
impl Eq for K { fn eq(self, other: Self) -> Bool => self.0 == other.0; }
impl Hash for K { fn hash(self, mut h: Hasher) -> () { self.0.hash(&h); } }
impl Drop for K with Stdio { fn drop(mut self) -> () { println("key {self.0}"); } }
val s = Set.of([K(3), K(1), K(2)]);
val m = [K(9): D("nine"), K(8): D("eight")];
println("end");
// Output:
// end
// key 9
// key 8
// drop nine
// drop eight
// key 3
// key 1
// key 2
```

```tsootr
mut m = [1: D("1"), 2: D("2"), 3: D("3")];
m.remove(1);
println("removed");
m[1] = D("new");
m[2] = D("two");
println("end");
// Output:
// drop 1
// removed
// drop 2
// end
// drop two
// drop 3
// drop new
```

```tsootr
mut a = [D("1"), D("2"), D("3"), D("4")];
a.pop();
println("popped");
a.truncate(1);
println("cut");
a.clear();
println("end");
// Output:
// drop 4
// popped
// drop 2
// drop 3
// cut
// drop 1
// end
```

```tsootr
for d in own [D("1"), D("2"), D("3")] { println(d.0); if d.0 == "2" { break; } }
println("end");
// Output:
// 1
// drop 1
// 2
// drop 2
// drop 3
// end
```

```tsootr
val a: [D; 3] = [D("1"), D("2"), D("3")];
fn no() -> List<D> => [];
val e = no();
val nest = [[D("4")], [D("5"), D("6")]];
println("end");
// Output:
// end
// drop 4
// drop 5
// drop 6
// drop 1
// drop 2
// drop 3
```

### 6. A temporary is dropped after the call or operator that uses it (memory). `6b57d640`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn made(s: Str) -> D with Stdio => D(s);
fn len(d: D) -> Int => d.0.len();
println(len(made("abc")));
val n = made("x").0.len() + made("yy").0.len();
println(n);
made("alone");
val _ = made("ignored");
println("end");
// Output:
// drop abc
// 3
// drop x
// drop yy
// 3
// drop alone
// end
// drop ignored
```

```tsootr
fn both(a: D, b: D) -> Int with Stdio { println("both"); 1 }
val n = both(made("1"), made("2")) + both(made("3"), D("4"));
println("end {n}");
if made("c").0 == "c" { println("then"); }
match made("m").0.len() { 1 => println("one"), _ => {} }
println("last");
// Output:
// both
// drop 2
// drop 1
// both
// drop 4
// drop 3
// end 2
// drop c
// then
// drop m
// one
// last
```

```tsootr
fn opt(s: Str) -> Option<D> with Stdio => some(D(s));
match made("m") { D { .. } => println("in match"), }
if opt("i") is some(d) { println("has {d.0}"); }
println("after");
for c in made("ab").0.chars() { println("{c}"); }
println("end");
// Output:
// in match
// drop m
// has i
// drop i
// after
// drop ab
// a
// b
// end
```

```tsootr
fn f() -> Int with Stdio { guard opt("g") is some(d) else { return 0; } println("rest {d.0}"); 1 }
println(f());
val s = "{D("shown").0} text";
println(s);
val x = { val t = D("t"); t.0.len() };
println(x);
// Output:
// rest g
// drop g
// 1
// drop shown
// shown text
// drop t
// 1
```

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn failing(d: D) -> Int fails No { fail No {}; }
fn two(a: D, b: Int) -> Int => b;
fn g() -> Int fails No with Stdio { val r = two(made("1"), try failing(made("2"))); println("never"); r }
println(g() catch 5);
// Output:
// drop 2
// drop 1
// 5
```

```tsootr
fn say(n: Int) -> Int with Stdio { println("say {n}"); n }
struct W { d: D, n: Int }
fn w(s: Str) -> W with Stdio => W { d: D(s), n: 7 };
println(w("a").d.0.len() + say(1));
println(w("b").n + say(2));
println(w("c").n == say(3));
println(say(w("d").n));
if w("e").d.0.len() == 1 && say(4) == 4 { println("then"); }
match w("f").d.0.len() { _ => println("arm") }
match w("g").d { D { .. } => println("arm") }
println([D("h"), D("i")][1].0.len() + say(5));
// Output:
// drop a
// say 1
// 2
// say 2
// drop b
// 9
// say 3
// drop c
// false
// say 7
// drop d
// 7
// drop e
// say 4
// then
// drop f
// arm
// arm
// drop g
// drop h
// drop i
// say 5
// 6
```
