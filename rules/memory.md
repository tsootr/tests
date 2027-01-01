# Tests for the rules of [memory.md](https://github.com/tsootr/reference/blob/main/memory.md)

## Values

### 1. Every variable owns its value. `57569477`

```tsootr
val a = [1];
mut b = a.copy();
b.push(2);
println("{a} {b}");
fn grow(own xs: List<Int>) -> List<Int> { mut ys = xs; ys.push(9); ys }
val s = "x";
mut t = s;
t.push_str("y");
println("{grow(a.copy())} {a} {s} {t}");
// Output:
// [1] [1, 2]
// [1, 9] [1] x xy
```

### 2. A program can't take the address of a value, and there is no pointer arithmetic. `0cbdd882`

```tsootr compile_fail E0211
val x = 1;
val p = &x;
```

```tsootr compile_fail E0002
val x = 1;
println(*x);
```

### 3. Functions return owned values. `643f0b85`

```tsootr compile_fail E0303
struct User { tags: List<Str> }
fn tags(u: User) -> List<Str> => u.tags;
```

```tsootr compile_fail E0303
fn same(xs: List<Int>) -> List<Int> => xs;
```

```tsootr
fn same(xs: List<Int>) -> List<Int> => xs.copy();
println(same([1]));
// Output: [1]
```

## Plain types and copies

### 1. These types are Plain: the number types, Bool, Char, Duration, Time, (), tuples and … `e425a865`

```tsootr compile_fail E0604
fn plain<T: Plain>(x: T) -> () {}
plain("text");
```

```tsootr compile_fail E0604
@derive(Plain) struct G<T> { v: T }
fn plain<T: Plain>(x: T) -> () {}
plain(G { v: "text" });
```

```tsootr compile_fail E0609
@derive(Plain) struct P { name: Str }
```

```tsootr compile_fail E0609
struct P { x: Int }
impl Plain for P {}
```

```tsootr
@derive(Plain) struct P { x: Int, y: Float }
@derive(Plain) variant E { A, B(Int) }
@derive(Plain) struct G<T> { v: T }
fn plain<T: Plain>(x: T) -> () {}
val arr: [Int; 2] = [1, 2];
val o: Option<Int> = some(1);
plain(P { x: 1, y: 2.0 }); plain(E.B(1)); plain(E.A); plain(G { v: 1 }); plain(arr); plain(o); plain(1s);
plain(1); plain(2.5); plain(true); plain('c'); plain(()); plain((1, 'c'));
```

### 2. A value of a Plain type is copied implicitly wherever it is used. `c8103233`

```tsootr
@derive(Plain, Debug) struct P { x: Int }
fn take(own p: P) -> () {}
fn dup<T: Copy>(x: T) -> T => x.copy();
val p = P { x: 1 };
take(p);
take(p);
mut q = p;
q.x = 2;
println("{p.x} {q.x} {dup(p).x}");
// Output: 1 2 1
```

```tsootr
struct Grid { cells: List<Int>, best: [Int; 2], last: Int }
impl Grid {
    subscript(self, x: Int, y: Int) -> Int { yield self.cells[2 * y + x]; }
    fn set(mut self, n: Int) -> () { self.cells[0] = 9; self.best[1] = 9; self.last += n; }
    fn all(mut self) -> () {
        self.set(self.last);
        self.set(self.best[1]);
        self.set(self.cells[0]);
        self.set(self[1, 0]);
    }
}
fn both(mut a: Int, b: Int) -> () { a = 10 * b; }
mut g = Grid { cells: [1, 2], best: [3, 4], last: 5 };
g.all();
println(g.last);
mut n = 7;
both(&n, n);
println(n);
// Output:
// 30
// 70
```

Another value is lent, so it can't come from the variable that the call changes.

```tsootr compile_fail E0310
struct Log { name: List<Int>, lines: List<List<Int>> }
impl Log {
    fn add(mut self, line: List<Int>) -> () { self.lines.push(line.copy()); }
    fn begin(mut self) -> () { self.add(self.name); }
}
```

### 3. @derive(Plain) on a type larger than 64 bytes is rejected (lint large-plain). `5a20a037`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 4. Any other value is duplicated only by calling .copy(), which exists when the type … `6c1d460f`

```tsootr compile_fail E0302
@derive(Copy) struct Names { all: List<Str> }
val a = Names { all: ["x"] };
val b = a;
println(a.all.len() + b.all.len());
```

```tsootr
@derive(Copy) struct Names { all: List<Str> }
val a = Names { all: ["x"] };
val b = a.copy();
println(a.all.len() + b.all.len());
// Output: 2
```

```tsootr compile_fail E0604
import std/sync.{Mutex};
fn dup<T: Copy>(x: T) -> T => x.copy();
_ = dup(Mutex.new(1));
```

### 5. A Str, a Bytes, an Rc or an Arc is copied implicitly too, wherever a use needs ownership … `5f897bad`

```tsootr
fn take<T>(own x: T) -> () {}
val s = "text";
val r = SharedPtr.new([1]);
val a = SyncSharedPtr.new([1]);
val o = some("text");
val t = ("text", 1);
val b = "text".to_bytes();
take(s); take(r); take(a); take(o); take(t); take(b);
mut u = s;
u.push_str("!");
println("{s} {u} {r.count()} {a.count()} {o ?? ""} {t.0} {b.len()}");
// Output: text text! 1 1 text text 4
```

```tsootr
struct Log { name: Str, last: Option<Str>, lines: List<Str> }
impl Log {
    subscript(self, i: Int) -> Str { yield self.lines[i]; }
    fn add(mut self, s: Str) -> () { self.name += "!"; self.lines.push(s); }
    fn maybe(mut self, s: Option<Str>) -> () { self.name = "gone"; self.lines.push(s ?? "-"); }
    fn show(mut self, s: Show) -> () { self.name = "gone"; self.lines.push("{s}"); }
    fn all(mut self) -> () {
        self.add(self.name);
        self.maybe(self.name);
        self.maybe(self.last);
        self.name = "new";
        self.show(self.name);
        self.add(self[0]);
        self.show(self[4]);
    }
}
fn both(mut a: Str, b: Str) -> () { a = "<"; a += b; }
mut log = Log { name: "a", last: "z", lines: [] };
log.all();
println("{log.lines} {log.name}");
mut s = "text";
both(&s, s);
println(s);
// Output:
// [a, a!, z, new, a, a] gone
// <text
```

```tsootr compile_fail E0302
@derive(Copy) struct User { name: Str }
fn take(own u: User) -> () {}
val u = User { name: "a" };
take(u);
take(u);
```

## Moves

### 1. Where ownership is needed (a binding, an own parameter, a struct field, a return value, … `062c44ac`

```tsootr
struct D(Str);
struct Holder { d: D }
fn take(own d: D) -> Str => d.0;
fn back(own d: D) -> D => d;
val a = D("a");
val b = a;
val h = Holder { d: b };
val c = back(h.d);
val f = fn[c]() => c.0;
println(f());
println(take(D("b")));
// Output:
// a
// b
```

```tsootr
fn length(own s: Str) -> Int => s.len();
val name = "abc".repeat(3);
scope {
    spawn { sleep(1ms); println(name); };
    println(length(name));
}
// Output:
// 9
// abcabcabc
```

```tsootr compile_fail E0310
fn count(own xs: List<Int>) -> Int => xs.len();
val xs = [1, 2];
scope {
    spawn { println(xs.len()); };
    println(count(xs));
}
```

### 2. A use that needs ownership and is not the last use of the variable is an error, unless … `3303e4b7`

```tsootr compile_fail E0302
fn take(own xs: List<Int>) -> () {}
val xs = [1];
take(xs);
println(xs.len());
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val d = D("a");
take(d);
println(d.0);
```

```tsootr
fn take(own s: Str) -> () {}
val s = "a";
take(s);
println(s);
// Output: a
```

### 3. In a loop, the uses of the next pass come after those of this one. `b651cf24`

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val d = D("a");
for i in 0..2 { take(d); }
```

```tsootr
struct D(Str);
fn take(own d: D) -> () with Stdio { print(d.0); }
val d = D("a");
for i in 0..2 { take(d); break; }
mut e = D("b");
for i in 0..2 { take(e); e = D("c"); }
println("");
// Output: abc
```

### 4. A value moved in one branch of an if or match counts as moved after it. `08141908`

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
fn f(own d: D, c: Bool) -> () {
    if c { take(d); }
    take(d);
}
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
fn f(own d: D, n: Int) -> Str {
    match n { 0 => take(d), _ => {} }
    d.0
}
```

```tsootr
struct D(Str);
fn take(own d: D) -> () {}
fn f(own d: D, c: Bool) -> () { if c { take(d); } else { take(d); } }
f(D("a"), true);
```

### 5. Only an owner can give a value away. `4c023e59`

```tsootr compile_fail E0303
struct D(Str);
fn take(own d: D) -> () {}
fn f(d: D) -> () { take(d); }
```

```tsootr compile_fail E0303
struct D(Str);
fn take(own d: D) -> () {}
fn f(mut d: D) -> () { take(d); }
```

```tsootr compile_fail E0303
struct D(Str);
fn take(own d: D) -> () {}
fn f(ds: List<D>) -> () { for d in ds { take(d); } }
```

```tsootr compile_fail E0303
struct D(Str);
fn take(own d: D) -> () {}
fn f(o: Option<D>) -> () { if o is some(d) { take(d); } }
```

```tsootr compile_fail E0303
struct D(Str);
fn f(own ds: List<D>) -> D => ds[0];
```

```tsootr compile_fail E0303
val NAMES: List<Str> = ["a"];
fn f() -> List<Str> => NAMES;
```

```tsootr compile_fail E0303
struct D(Str);
fn take(own d: D) -> () {}
fn run(f: fn() -> ()) -> () { f(); }
fn f(own d: D) -> () { run(fn() => take(d)); }
```

```tsootr compile_fail E0303
struct D(Str);
fn make() -> D => D("new");
fn f(mut d: D) -> D {
    val old = d;
    d = make();
    old
}
```

```tsootr
struct D(Str);
fn swap(mut d: D) -> D { val old = d; d = D("new"); old }
fn text(ss: List<Str>) -> Str => ss[0];
mut d = D("old");
val old = swap(&d);
println("{old.0} {d.0} {text(["a"])}");
// Output: old new a
```

### 6. A field of an owned struct or tuple can be moved on its own. `fc336876`

```tsootr
struct D(Str);
struct Pair { a: D, b: D }
fn take(own d: D) -> () {}
fn whole(own p: Pair) -> Str => p.a.0 + p.b.0;
mut p = Pair { a: D("a"), b: D("b") };
take(p.a);
print("{p.b.0} ");
p.a = D("c");
println(whole(p));
val t = (D("x"), D("y"));
take(t.0);
println(t.1.0);
// Output:
// b cb
// y
```

```tsootr compile_fail E0301
struct D(Str);
struct Pair { a: D, b: D }
fn take(own d: D) -> () {}
fn whole(own p: Pair) -> () {}
val p = Pair { a: D("a"), b: D("b") };
take(p.a);
whole(p);
```

```tsootr compile_fail E0303
struct D(List<Int>);
impl Drop for D { fn drop(mut self) -> () {} }
fn f(own d: D) -> List<Int> => d.0;
```

## Moves out of patterns

### 1. A match, an is test or a destructuring binding borrows the value it looks at, and its … `e2cdb828`

```tsootr
struct D(Str);
val o = some(D("a"));
match o { some(d) => println(d.0), none => {} }
if o is some(d) { println(d.0); }
val t = (D("b"), 1);
val (d, n) = t;
println("{d.0} {n}");
println("{o is some(_)} {t.0.0}");
// Output:
// a
// a
// b 1
// true b
```

### 2. When that value is a temporary, or a variable that is owned and not used later, the parts … `379a57b3`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn take(own d: D) -> () with Stdio { println("take {d.0}"); }
fn both() -> (D, D) with Stdio => (D("a"), D("b"));
fn main() -> () {
    match both() { (a, b) => take(a) }
    println("then");
    val o = some(D("c"));
    match o { some(d) => take(d), none => {} }
    println("end");
}
// Output:
// take a
// drop a
// drop b
// then
// take c
// drop c
// end
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val o = some(D("c"));
match o { some(d) => take(d), none => {} }
println(o is none);
```

### 3. A guard only borrows the variables of its pattern: moving one is an error (E0303). `9acd3987`

```tsootr compile_fail E0303
struct D(Str);
fn eat(own d: D) -> Bool => true;
fn f(own o: Option<D>) -> () {
    match o { some(d) if eat(d) => {}, _ => {} }
}
```

```tsootr
struct D(Str);
fn take(own d: D) -> Str => d.0;
fn f(own o: Option<D>) -> Str => match o { some(d) if d.0 == "a" => take(d), some(d) => "other {d.0}", none => "" };
println(f(some(D("a"))) + " " + f(some(D("b"))));
// Output: a other b
```

## Parameter conventions

### 1. A mut argument is a place the caller may mutate: a mut variable, a mut or own parameter, … `a64fe707`

```tsootr
struct P { n: Int }
fn add(mut n: Int) -> () { n += 1; }
fn on(mut n: Int, own m: Int) -> Int { add(&n); add(&m); m }
mut p = P { n: 1 };
mut xs = [1, 2];
mut k = 5;
add(&p.n); add(&xs[1]);
println("{on(&k, 1)} {k} {p.n} {xs}");
// Output: 2 6 2 [1, 3]
```

```tsootr compile_fail E0211
fn add(mut n: Int) -> () { n += 1; }
mut n = 1;
add(n);
```

```tsootr compile_fail E0211
fn see(n: Int) -> () {}
mut n = 1;
see(&n);
```

```tsootr compile_fail E0211
fn add(mut n: Int) -> () { n += 1; }
add(&(1 + 2));
```

```tsootr compile_fail E0120
fn add(mut n: Int) -> () { n += 1; }
val n = 1;
add(&n);
```

```tsootr compile_fail E0201
fn clear(mut o: Option<Int>) -> () { o = none; }
mut n = 1;
clear(&n);
```

### 2. An own parameter is a variable the callee owns. `71c0961c`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn stays(own d: D) -> () with Stdio { d.0 = "b"; println("in"); }
fn moves(own d: D) -> D with Stdio { d = D("d"); d }
fn main() -> () {
    stays(D("a"));
    println("after");
    val e = moves(D("c"));
    println("end");
}
// Output:
// in
// drop b
// after
// drop c
// end
// drop d
```

### 3. & is written only before such an argument, in match &place and in &place is pattern. `c575400b`

```tsootr compile_fail E0211
val x = 1;
mut y = &x;
```

```tsootr
mut o = some(1);
match &o { some(mut n) => { n += 1; }, none => {} }
if &o is some(mut n) { n += 1; }
println(o ?? 0);
// Output: 3
```

### 4. A method receiver takes the convention of its self parameter; the & is implied. `e1f4056a`

```tsootr
struct C { n: Int }
impl C { fn up(mut self) -> () { self.n += 1; } fn get(self) -> Int => self.n; fn end(own self) -> Int => self.n; }
mut c = C { n: 1 };
c.up();
println("{c.get()} {c.end()}");
// Output: 2 2
```

```tsootr compile_fail E0120
val xs = [1];
xs.push(2);
```

```tsootr compile_fail E0120
fn f(xs: List<Int>) -> () { xs.push(1); }
```

### 5. An argument of a default parameter is borrowed also when it converts to a trait type, to … `36ab56ae`

```tsootr
trait Named { fn name(self) -> Str; }
struct D(Str);
impl Named for D { fn name(self) -> Str => self.0; }
fn see(x: Named) -> Str => x.name();
fn maybe(x: Option<D>) -> Bool => x is some(_);
fn run(f: fn() -> Int fails Error) -> () {}
fn take(own d: D) -> Str => d.0;
val d = D("a");
print("{see(d)} {maybe(d)} ");
println(take(d));
val f: fn() -> Int = fn() => 1;
run(f);
println(f());
// Output:
// a true a
// 1
```

## Borrows

### 1. A borrow is the access a parameter, a for loop, a closure or a projection has to a value … `d1b8f347`

```tsootr
struct D { n: Int }
fn see(d: D) -> Int => d.n;
fn run(f: fn() -> Int) -> Int => f();
val ds = [D { n: 1 }, D { n: 2 }];
mut sum = 0;
for d in ds { sum += see(d); }
println("{sum} {run(fn() => ds.len())} {see(ds[0])} {ds.len()}");
// Output: 3 2 1 2
```

### 2. A borrow lasts at most for the call, the loop or the block that created it. `16af0cb0`

```tsootr compile_fail E0303
struct D(Str);
struct Keeper { d: D }
fn f(d: D) -> Keeper => Keeper { d };
```

```tsootr compile_fail E0303
struct D(Str);
fn f(d: D, mut all: List<D>) -> () { all.push(d); }
```

```tsootr compile_fail E0303
struct D(Str);
fn f(d: D) -> () { val e = d; }
```

```tsootr compile_fail E0303
struct D(List<Int>);
fn f(d: D) -> fn() -> Int => fn() => d.0.len();
```

## Projections

### 1. A field access v.f and an index vi] or vkey] produce a projection: a borrow of part of v. `f45c17a6`

```tsootr
struct P { xs: List<Int> }
fn add(mut n: Int) -> () { n += 1; }
mut p = P { xs: [1, 2] };
mut m = ["a": [1]];
add(&p.xs[0]);
p.xs[1] = 9;
println("{p.xs} {p.xs[0]} {m["a"] is some(_)}");
// Output: [2, 9] 2 true
```

### 2. A projection is used like a borrow: read, passed with & as a mut argument, iterated with … `ad4848a6`

```tsootr
struct P { n: Int, xs: List<Int> }
fn add(mut n: Int) -> () { n += 1; }
mut p = P { n: 1, xs: [1, 2] };
add(&p.n);
add(&p.xs[0]);
for mut x in p.xs { x *= 10; }
p.n = p.n + 5;
p.xs[1] = 7;
println("{p.n} {p.xs}");
// Output: 7 [20, 7]
```

### 3. The entry mk] of a map may be missing, so it is a borrow only where it is looked at: in … `5210e1e4`

```tsootr
struct D { name: Str, tags: List<Int> }
impl D { fn size(self) -> Int => self.tags.len(); }
mut m = ["a": D { name: "x", tags: [1] }];
match m["a"] { some(d) => println(d.name), none => {} }
if &m["a"] is some(mut d) { d.tags.push(2); }
match &m["a"] { some(mut d) => { d.tags.push(3); }, none => {} }
println("{m["a"]?.size() ?? 0} {m["a"]?.name ?? ""} {m["b"] is none}");
val n = ["k": [1]];
val copy = n["k"];
println("{copy ?? []} {n.len()}");
// Output:
// x
// 3 x true
// [1] 1
```

```tsootr compile_fail E0604
struct D { name: Str }
val m = ["a": D { name: "x" }];
val d = m["a"];
```

```tsootr compile_fail E0120
mut m = ["a": 1];
match m["a"] { o => { o = none; } }
```

```tsootr compile_fail E0310
struct D { name: Str }
mut m = ["a": D { name: "x" }];
if m["a"] is some(d) {
    m.clear();
    println(d.name);
}
```

### 4. A subscript declaration in an impl block defines a projection for a type, with yield in … `71027ce7`

```tsootr
struct Grid { cells: List<Int>, w: Int }
impl Grid { subscript(self, x: Int, y: Int) -> Int { yield self.cells[y * self.w + x]; } }
mut g = Grid { cells: [1, 2, 3, 4], w: 2 };
g[1, 1] = 9;
g[0, 0] += 1;
println("{g[1, 1]} {g.cells}");
// Output: 9 [2, 2, 3, 9]
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { yield self.n + i; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { yield 1; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { val x = self.n; yield x; } }
```

```tsootr compile_fail E0120
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { yield self.n; } }
val a = A { n: 1 };
a[0] = 2;
```

```tsootr
struct A { slots: List<Option<Int>>, names: Map<Str, Str> }
impl A {
    subscript(self, i: Int) -> Int { match self.slots[i] { some(n) => { yield n; } none => panic("empty") } }
    subscript(self, k: Str, i: Int) -> Str { if self.names[k] is some(v) { yield v; } else { panic("no {k}"); } }
}
mut a = A { slots: [none, some(1)], names: ["k": "v"] };
a[1] += 4;
a["k", 0].push_str("w");
println("{a.slots} {a[1]} {a.names}");
// Output: [none, some(5)] 5 [k: vw]
```

```tsootr compile_fail E0212
struct A { n: Option<Int> }
impl A { subscript(self, i: Int) -> Int { if self.n is some(mut v) { yield v; } else { panic(""); } } }
```

```tsootr compile_fail E0212
struct A { m: Map<Int, Int> }
impl A { subscript(self, i: Int) -> Option<Int> { yield self.m[i]; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self) -> Int { yield self.n; } }
```

```tsootr compile_fail E0120
struct A { n: Int }
impl A { subscript(self, other: List<Int>) -> List<Int> { yield other; } }
mut a = A { n: 1 };
val xs = [1];
a[xs].push(2);
```

```tsootr compile_fail E0120
struct A { xs: SharedPtr<List<Int>> }
impl A { subscript(self, i: Int) -> Int { yield self.xs[i]; } }
mut a = A { xs: SharedPtr.new([1]) };
a[0] = 2;
```

```tsootr
struct Plane { cells: List<Int>, width: Int }
impl Plane { subscript (self, i: Int) -> Int { yield self.cells[i]; } }
impl Plane { subscript (self, x: Int, y: Int) -> Int { yield self.cells[y * self.width + x]; } }
mut p = Plane { cells: [1, 2, 3, 4], width: 2 };
p[1, 1] = 9;
println("{p[2]} {p[1, 1]} {p[3]}");
// Output: 3 9 9
```

```tsootr compile_fail E1210
struct A { n: Int }
impl A { subscript (self, i: Int) -> Int { yield self.n; } subscript (self, s: Str) -> Int { yield self.n; } }
```

### 5. A subscript runs exactly one yield on every path to its end; a path that panics needs … `c73c9d9b`

```tsootr
struct Key(Int);
impl Drop for Key with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
struct Shelf { items: List<Str> }
impl Shelf { subscript (self, key: Key) -> Str { yield self.items[key.0]; } }
val s = Shelf { items: ["zero", "one"] };
println(s[Key(1)]);
// Output:
// one
// drop 1
```

```tsootr
struct Tells { n: Int, after: CheckedPtr<Int> }
impl Tells { subscript (self, i: Int) -> Int { yield self.n; if i == 0 { return; } _ = self.after.replace(i); } }
val t = Tells { n: 3, after: CheckedPtr.new(7) };
println(t[0]);
println(t.after.replace(7));
println(t[1]);
println(t.after.replace(7));
// Output:
// 3
// 7
// 3
// 1
```

```tsootr compile_fail E0201
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { yield self.n; return 5; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { if i == 0 { return; } yield self.n; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { if i == 0 { yield self.n; } } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { yield self.n; yield self.n; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { val f = fn() { yield self.n; }; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { defer { yield self.n; } } }
```

```tsootr
struct A { slots: List<Option<Int>> }
impl A { subscript(self, i: Int) -> Option<Int> { yield self.slots[i]; } }
fn first(mut a: A) -> () {
    guard a[0] is some(n) else { return; }
    a.slots.push(some(n + 1));
}
mut a = A { slots: [some(1)] };
first(&a);
println(a.slots);
// Output: [some(1), some(2)]
```

```tsootr
type Log = SharedPtr<CheckedPtr<List<Str>>>;
struct A { n: Int, log: Log }
impl A {
    subscript(self, i: Int) -> Int {
        if i > 5 { panic("too large"); }
        self.log.update(fn(mut l) => l.push("before"));
        yield self.n;
        self.log.update(fn(mut l) => l.push("after"));
    }
}
fn use_it(n: Int, log: Log, bad: Bool) -> () {
    log.update(fn(mut l) => l.push("use"));
    if bad { panic("bad"); }
}
fn main() -> () {
    val log = SharedPtr.new(CheckedPtr.new(List<Str>.new()));
    val a = A { n: 1, log };
    use_it(a[0], log, false);
    match isolate(fn() { use_it(a[0], log, true); }) { ok(_) => {}, err(p) => println(p.message) }
    log.update(fn(mut l) => println(l));
}
// Output:
// bad
// [before, use, after, before, use, after]
```

## Exclusivity

### 1. While a value is borrowed mut, no other access to it, reading or writing, overlaps that … `9ff280a4`

```tsootr compile_fail E0310
fn both(mut a: List<Int>, b: List<Int>) -> () {}
mut xs = [1];
both(&xs, xs);
```

```tsootr compile_fail E0310
mut xs = [1];
for mut x in xs { x += xs.len(); }
```

### 2. While a value is borrowed read-only, it isn't mutated (E0310). `cd91ae63`

```tsootr compile_fail E0310
mut xs = [1];
for x in xs { xs.push(x); }
```

```tsootr
mut xs = [1];
for x in xs { println(x + xs.len()); }
xs.push(2);
println(xs);
// Output:
// 2
// [1, 2]
```

### 3. Passing the same variable to two mut parameters of one call is an error (E0311). `ce9f6143`

```tsootr compile_fail E0311
fn both(mut a: Int, mut b: Int) -> () {}
mut n = 1;
both(&n, &n);
```

### 4. Different fields of a struct are separate values: they may be borrowed independently. `2ae157d1`

```tsootr
struct P { a: Int, b: Int }
fn swap(mut a: Int, mut b: Int) -> () { val t = a; a = b; b = t; }
mut p = P { a: 1, b: 2 };
swap(&p.a, &p.b);
println("{p.a} {p.b}");
// Output: 2 1
```

```tsootr compile_fail E0311
fn both(mut a: Int, mut b: Int) -> () {}
mut xs = [1, 2];
both(&xs[0], &xs[1]);
```

### 5. These checks are made during compilation, within one function. `10ac668f`

```tsootr
fn grow(mut xs: List<Int>, own n: Int) -> () { xs.push(n); }
mut xs = [1];
grow(&xs, xs.len());
println(xs);
// Output: [1, 1]
```

```tsootr compile_fail E0310
fn never_called() -> () {
    mut xs = [1];
    for x in xs { xs.clear(); }
}
```

## Destruction

### 1. When a variable goes out of scope and still owns its value, the value is destroyed. `7a027313`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn take(own d: D) -> () with Stdio { println("take {d.0}"); }
fn main() -> () {
    { val a = D("a"); println("block"); }
    val b = D("b");
    take(b);
    println("end");
}
// Output:
// block
// drop a
// take b
// drop b
// end
```

### 2. Local variables are destroyed in reverse order of declaration. `c24f3a5c`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn main() -> () {
    val a = D("a");
    val b = D("b");
    defer println("deferred");
    val c = D("c");
    println("end");
}
// Output:
// end
// drop c
// deferred
// drop b
// drop a
```

### 3. Destroying a struct runs its drop method, if it has one, and then destroys its fields in … `946ed6bc`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
struct Outer { b: D, a: D }
impl Drop for Outer with Stdio { fn drop(mut self) -> () { println("outer"); } }
fn main() -> () {
    { val o = Outer { a: D("a"), b: D("b") }; }
    val all = [D("1"), D("2"), D("3")];
}
// Output:
// outer
// drop b
// drop a
// drop 1
// drop 2
// drop 3
```

### 4. A value that isn't stored in a variable is destroyed after the call or operator that uses … `c13c3c3d`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn load(s: Str) -> D with Stdio => D(s);
fn show(d: D) -> Int with Stdio { println("show {d.0}"); 1 }
fn main() -> () {
    val n = show(load("a")) + show(load("b"));
    println("then");
    match some(load("c")) { some(d) => { _ = show(d); println("arm"); }, none => {} }
    for d in [load("d")] { println("loop"); }
    println("end");
}
// Output:
// show a
// drop a
// show b
// drop b
// then
// show c
// arm
// drop c
// loop
// drop d
// end
```

### 5. A panic unwinds the current task and destroys every value in scope (runtime). `a4d41e5d`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn inner(own b: D) -> () with Stdio { val c = D("c"); panic("oops"); }
fn main() -> () {
    match isolate(fn() { val a = D("a"); inner(D("b")); }) { ok(_) => {}, err(p) => println(p.message) }
}
// Output:
// drop c
// drop b
// drop a
// oops
```

### 6. Everything that exists when a panic starts is destroyed exactly once: also the finished … `dea8a0a2`

```tsootr
struct D { name: Str, breaks: Bool }
impl Drop for D with Stdio {
    fn drop(mut self) -> () { println("drop {self.name}"); if self.breaks { panic("in {self.name}"); } }
}
fn d(name: Str) -> D with Stdio => D { name, breaks: false };
fn b(name: Str) -> D with Stdio => D { name, breaks: true };
fn no() -> D { panic("no"); }
struct Two { one: D, two: D }
fn both(own one: D, own two: D) -> () {}
fn main() -> () {
    match isolate(fn() { val _x = Two { one: d("field"), two: no() }; }) { ok(_) => {}, err(e) => println(e.message) }
    match isolate(fn() { val _x = [d("item 1"), d("item 2"), no()]; }) { ok(_) => {}, err(e) => println(e.message) }
    match isolate(fn() { both(d("argument"), no()); }) { ok(_) => {}, err(e) => println(e.message) }
    match isolate(fn() { val _a = d("last"); val _x = Two { one: b("one"), two: d("two") }; }) { ok(_) => {}, err(e) => println(e.message) }
    match isolate(fn() { val _x = [d("1"), b("2"), d("3")]; }) { ok(_) => {}, err(e) => println(e.message) }
}
// Output:
// drop field
// no
// drop item 2
// drop item 1
// no
// drop argument
// no
// drop one
// drop two
// drop last
// in one
// drop 1
// drop 2
// drop 3
// in 2
```

### 7. A second panic while values are destroyed because of the first one ends the program at … `395572bf`

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`: the program `second_panic.tsr`, compiled and in the interpreter.

### 8. Destroying a value never uses up the stack, however deep the value is: a chain of a … `789137bc`

```tsootr
struct Node { next: Option<SinglePtr<Node>> }
struct Inner { all: List<Inner> }
fn main() -> () {
    mut a = Node { next: none };
    for _ in 0..200000 { a = Node { next: some(SinglePtr.new(a)) }; }
    mut b = Inner { all: [] };
    for _ in 0..200000 { b = Inner { all: [b] }; }
    discard(a);
    discard(b);
    println("end");
}
// Output: end
```

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`: compiled programs, with `long_chains.tsr`.

## `drop`

### 1. A type gets a drop method only through impl Drop for T, whose drop(mut self) -> () can't … `160bd337`

```tsootr compile_fail E0602
struct D(Str);
impl D { fn drop(mut self) -> () {} }
```

```tsootr compile_fail E0605
@derive(Error, Debug) @{ msg: "no" } struct No {}
struct D(Str);
impl Drop for D { fn drop(mut self) -> () fails No { fail No {} } }
```

```tsootr
capability trait Log { fn line(self, s: Str) -> (); }
struct Named(Str);
impl Log for Named with Stdio { fn line(self, s: Str) -> () { println("{self.0}: {s}"); } }
struct D(Str);
impl Drop for D with Log { fn drop(mut self) -> () { Log.line(self.0); } }
fn make() -> D with Log => D("d");
fn main() -> () {
    using Log = Named("one") {
        val d = make();
        using Log = Named("two") { Log.line("in"); discard(d); }
    }
}
// Output:
// two: in
// one: d
```

### 2. drop runs exactly once per value. `da01244e`

```tsootr compile_fail E0602
struct D(Str);
impl Drop for D { fn drop(mut self) -> () {} }
mut d = D("a");
d.drop();
```

```tsootr compile_fail E0602
struct D(Str);
impl Drop for D { fn drop(mut self) -> () {} }
mut d = D("a");
Drop.drop(&d);
```

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn main() -> () {
    val a = D("a");
    discard(a);
    println("end");
}
// Output:
// drop a
// end
```

## `defer` and `errdefer`

### 1. defer statement; or defer { … } runs when the enclosing scope exits: by reaching its end, … `3a5603b3`

```tsootr compile_fail E0207
fn f(n: Int) -> () { defer { if n == 0 { return; } } }
```

```tsootr compile_fail E0207
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn g() -> () fails No { fail No {}; }
fn f() -> () fails No { defer try g(); }
```

```tsootr compile_fail E0207
@derive(Error, Debug) variant Bad { @{ msg: "no" } No }
fn f(b: Bool) -> () fails Bad { defer { if b { fail .No; } }; }
```

```tsootr compile_fail E0207
fn f(o: Option<Int>) -> Option<Int> { defer { _ = try o; } some(1) }
```

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(n: Int) -> () fails No with Stdio {
    for i in 0..2 {
        defer print("{n}{i} ");
        if n == 0 { return; }
        if n == 1 { break; }
        if n == 2 { continue; }
        if n == 3 { fail No {}; }
        if n == 4 { try f(3); }
        if n == 5 { panic("oops"); }
    }
}
fn main() -> () {
    for n in 0..7 {
        match isolate(fn() { f(n) catch {}; }) { ok(_) => {}, err(_) => {} }
        println("");
    }
}
// Output:
// 00 
// 10 
// 20 21 
// 30 
// 30 40 
// 50 
// 60 61 
```

### 2. errdefer runs only when the scope exits through an error: fail, or propagation by try. `ccb22223`

```tsootr
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn f(n: Int) -> Int fails No with Stdio {
    errdefer println("undo {n}");
    if n == 0 { return 1; }
    if n == 1 { fail No {}; }
    if n == 2 { _ = try f(1); }
    if n == 3 { panic("oops"); }
    n
}
fn main() -> () {
    for n in 0..5 {
        match isolate(fn() { _ = f(n) catch 0; }) { ok(_) => {}, err(_) => {} }
        println("end {n}");
    }
}
// Output:
// end 0
// undo 1
// end 1
// undo 1
// undo 2
// end 2
// end 3
// end 4
```

### 3. Deferred actions run in reverse order of their defer statements. `1ee91f92`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn f(stop: Bool) -> () with Stdio {
    val a = D("a");
    defer println("first {a.0}");
    val b = D("b");
    defer { println("second {b.0}"); }
    if stop { panic("oops"); }
}
fn main() -> () {
    f(false);
    match isolate(fn() => f(true)) { ok(_) => {}, err(p) => println(p.message) }
}
// Output:
// second b
// drop b
// first a
// drop a
// second b
// drop b
// first a
// drop a
// oops
```

## Initialisation

### 1. A variable is assigned before every use (E0304). `23bb5bc3`

```tsootr compile_fail E0304
val x: Int;
println(x);
```

```tsootr compile_fail E0304
fn f(c: Bool) -> Int { val x: Int; if c { x = 1; } x }
```

```tsootr compile_fail E0304
val x: Int;
x = 1;
x = 2;
println(x);
```

```tsootr
fn f(c: Bool) -> Int { val x: Int; if c { x = 1; } else { x = 2; } x }
println(f(true) + f(false));
// Output: 3
```

### 2. No type has an implicit zero value. `9e42eeeb`

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val p = P { x: 1 };
```

```tsootr compile_fail E0304
mut n: Int;
n += 1;
```

## Shared ownership

### 1. Rc<T> and Arc<T> give shared access to a value on the heap. `d8074e35`

```tsootr
val a = SharedPtr.new([1, 2]);
val b = a;
println("{a.len()} {b.len()} {a.count()}");
val c = SyncSharedPtr.new([1]);
val d = c;
println("{c.count()} {d.len()}");
// Output:
// 2 2 2
// 2 1
```

```tsootr compile_fail E0120
mut a = SharedPtr.new([1]);
a.push(2);
```

```tsootr compile_fail E0120
mut a = SyncSharedPtr.new([1]);
a.push(2);
```

### 2. Shared mutation goes through a type that enforces exclusivity while the program runs: … `279cb84e`

```tsootr
import std/sync.{Atomic, Mutex};
val c = SharedPtr.new(CheckedPtr.new(1));
val d = c;
d.update(fn(mut x) => x = 5);
val m = SyncSharedPtr.new(Mutex.new([1]));
val n = m;
n.lock(fn(mut xs) => xs.push(2));
val a = SyncSharedPtr.new(Atomic.new(1));
_ = a.add(2);
c.update(fn(mut x) => print("{x} "));
println("{m.lock(fn(mut xs) => xs.len())} {a.load()}");
// Output: 5 2 3
```

### 3. Rc<T> isn't Send; Arc<T> is Send when T is (concurrency). `60c7b293`

```tsootr compile_fail E0604
fn send<T: Send>(x: T) -> () {}
send(SharedPtr.new(1));
```

```tsootr compile_fail E0604
fn send<T: Send>(x: T) -> () {}
send(SyncSharedPtr.new(SharedPtr.new(1)));
```

```tsootr
fn send<T: Send>(x: T) -> () {}
send(SyncSharedPtr.new(1));
```

## Reading through `Box`, `Rc` and `Arc`

### 1. Where a value of type T is only read, a Box<T>, Rc<T> or Arc<T> is accepted, and the … `dd83a19a`

```tsootr
trait Shape { fn area(self) -> Int; }
struct Sq { side: Int }
impl Shape for Sq { fn area(self) -> Int => self.side * self.side; }
fn area(s: Shape) -> Int => s.area();
fn side(s: Sq) -> Int => s.side;
fn maybe(s: Option<Str>) -> Str => s ?? "none";
val b = SinglePtr.new(Sq { side: 2 });
val r = SharedPtr.new([1, 2]);
val a = SyncSharedPtr.new(3);
println("{area(b)} {side(b)} {b.side} {b.area()} {maybe(SharedPtr.new("x"))}");
println("{r[1]} {a + 1} {r.len()} {a == 3}");
for x in r { print("{x} "); }
match b { Sq { side } => println(side) }
// Output:
// 4 2 2 4 x
// 2 4 2 true
// 1 2 2
```

### 2. A pattern that only names the value (x, _) matches the Box, Rc or Arc itself. `812d3799`

```tsootr
variant E { Num(Int), Add(SinglePtr<E>, SinglePtr<E>) }
fn eval(e: E) -> Int => match e {
    .Num(n) => n,
    .Add(.Num(a), rest) => a + eval(rest),
    .Add(a, b) => eval(a) + eval(b),
};
println(eval(.Add(SinglePtr.new(.Num(1)), SinglePtr.new(.Num(2)))));
val r = SharedPtr.new(5);
match r { x => println(x.count()) }
// Output:
// 3
// 1
```

### 3. A method that Box, Rc or Arc has itself, such as copy, is chosen before one of the value … `20fa6dbd`

```tsootr
val r = SharedPtr.new([1]);
val s: SharedPtr<List<Int>> = r.copy();
println(r.count());
// Output: 2
```

### 4. The value in a Box can be changed in place, when the Box can: b.field = v, f(&b), or a … `dff4a432`

```tsootr
struct P { n: Int }
impl P { fn up(mut self) -> () { self.n += 1; } }
fn add(mut p: P) -> () { p.n += 10; }
mut b = SinglePtr.new(P { n: 1 });
b.n = 2;
b.up();
add(&b);
println(b.n);
// Output: 13
```

```tsootr compile_fail E0120
struct P { n: Int }
val b = SinglePtr.new(P { n: 1 });
b.n = 2;
```

```tsootr compile_fail E0120
struct P { n: Int }
mut r = SharedPtr.new(P { n: 1 });
r.n = 2;
```

### 5. The value can't be moved out this way (E0303), so an own parameter of type T doesn't … `e2af60b6`

```tsootr compile_fail E0303
struct P { xs: List<Int> }
fn take(own xs: List<Int>) -> () {}
fn f(own b: SinglePtr<P>) -> () { take(b.xs); }
```

```tsootr compile_fail E0201
fn take(own xs: List<Int>) -> () {}
take(SinglePtr.new([1]));
```

```tsootr
fn take(own xs: List<Int>) -> Int => xs.len();
println(take(SinglePtr.new([1]).into_inner()));
// Output: 1
```

### 6. When the type that a place expects isn't known yet, as for a parameter x: T of a generic … `2c5a64a4`

```tsootr
fn same<T>(own x: T) -> T => x;
fn count<T>(x: T) -> List<T> => [];
val r = SharedPtr.new(1);
println(same(r).count());
val xs: List<SharedPtr<Int>> = count(r);
println(xs.len());
// Output:
// 2
// 0
```

## Functions that don't allocate

### 1. A function with @no_alloc can't allocate, also not through the functions that it calls … `2e869dd1`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### 2. Every request for memory counts, also one that happens only sometimes, such as push on a … `1b0ac994`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### 3. A panic doesn't count from the moment it begins: its report, the values in the report of … `7e420390`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`, `contracts_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### 4. A closure that the function makes, or a function whose value it uses, counts as if it was … `b09e7857`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### 5. A method on a value of a trait type or of a capability can be called only if its declaration in the … `f292f8bc`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`, `unknown_functions_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### 6. The attribute stands on a function or a method with a body, or on a method of a trait. `59cb43a5`

Tested by `wrong_places` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### 7. Each copy of a generic function is checked by itself. `701b565b`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### 8. The answer doesn't depend on an optimisation: a call that would never happen counts, … `51d1b103`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.
