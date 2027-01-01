# Tests for the rules about [memory](https://github.com/tsootr/lang/blob/main/docs/rules/README.md)

The rules `R03xx` and `R20xx`. An entry is found by the number of its rule. The word at its end is made from the text of the rule, without the lines `Why:` and `See:`. When the rule changes, the word doesn't fit any more, and the tests are looked at again.

## Values

### R0301 Every variable owns its value `c5d07690`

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

### R0302 A value has no address `cd6b73c5`

```tsootr compile_fail E0211
val x = 1;
val p = &x;
```

```tsootr compile_fail E0002
val x = 1;
println(*x);
```

### R0303 A function returns an owned value `1ead80bc`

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

```tsootr compile_fail E0303
fn f(xs: List<List<Int>>) -> List<Int> => xs[0];
```

## Copies

### R0304 The plain types `6cbdae00`

```tsootr compile_fail E0604
fn plain<T: Plain>(x: T) -> () {}
plain("text");
```

```tsootr
@derive(Plain) struct P { x: Int, y: Float }
@derive(Plain) enum E { A, B(Int) }
@derive(Plain) struct G<T> { v: T }
fn plain<T: Plain>(x: T) -> () {}
val arr: [Int; 2] = [1, 2];
val o: Option<Int> = some(1);
plain(P { x: 1, y: 2.0 }); plain(E.B(1)); plain(E.A); plain(G { v: 1 }); plain(arr); plain(o); plain(1s);
plain(1); plain(2.5); plain(true); plain('c'); plain(()); plain((1, 'c'));
```

### R0305 A plain type has only plain fields `c9a2a596`

```tsootr compile_fail E0609
@derive(Plain) struct P { name: Str }
```

### R0306 A plain type keeps no capability `cf4210ab`

```tsootr compile_fail E0609
capability trait Log { fn line(self) -> (); }
trait Go { fn go(self) -> (); }
@derive(Plain) struct P { x: Int }
impl Go for P with Log { fn go(self) -> () { Log.line(); } }
```

```tsootr
trait Go { fn go(self) -> Int; }
@derive(Plain) struct P { x: Int }
impl Go for P { fn go(self) -> Int => self.x; }
val p = P { x: 1 };
val q = p;
println(p.go() + q.go());
// Output: 2
```

### R0307 A generic type is plain when its fields are `63c5ec4f`

```tsootr compile_fail E0604
@derive(Plain) struct G<T> { v: T }
fn plain<T: Plain>(x: T) -> () {}
plain(G { v: "text" });
```

```tsootr
@derive(Plain) struct G<T> { v: T }
fn twice<T: Plain>(x: T) -> (T, T) => (x, x);
println(twice(G { v: 1 }).1.v);
// Output: 1
```

Shown by the tests of R0304.

### R0308 `Plain` can't be implemented by hand `29c7fc2a`

```tsootr compile_fail E0609
struct P { x: Int }
impl Plain for P {}
```

### R0309 A plain value is copied wherever it is used `5bc1fc6e`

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

### R0310 What is copied implicitly is copied before a call changes its origin `a57d8457`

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

```tsootr compile_fail E0310
struct Log { name: List<Int>, lines: List<List<Int>> }
impl Log {
    fn add(mut self, line: List<Int>) -> () { self.lines.push(line.copy()); }
    fn begin(mut self) -> () { self.add(self.name); }
}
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
fn joined(mut a: Str, b: Str) -> () { a = "<"; a += b; }
mut log = Log { name: "a", last: "z", lines: [] };
log.all();
println("{log.lines} {log.name}");
mut s = "text";
joined(&s, s);
println(s);
// Output:
// [a, a!, z, new, a, a] gone
// <text
```

### R0311 A plain type implements `Copy` `323bbc24`

Shown by the tests of R0309.

### R0312 A plain type has at most 64 bytes `143e4eee`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### R0313 Other values are copied only by `.copy()` `868dd620`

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

### R0314 A unique resource can't be copied `1f7acd99`

```tsootr compile_fail E0604
import std/sync.{Mutex};
fn dup<T: Copy>(x: T) -> T => x.copy();
_ = dup(Mutex.new(1));
```

```tsootr compile_fail E0604
import std/fs.{File};
fn dup<T: Copy>(x: T) -> T => x.copy();
fn f(own x: File) -> File => dup(x);
```

```tsootr compile_fail E0604
import std/net.{TcpStream};
fn dup<T: Copy>(x: T) -> T => x.copy();
fn f(own x: TcpStream) -> TcpStream => dup(x);
```

```tsootr compile_fail E0604
fn dup<T: Copy>(x: T) -> T => x.copy();
scope { val t = spawn { 1 }; _ = dup(t); }
```

### R0315 Texts and shared values are copied implicitly `bd935962`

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
fn eat(own s: Str) -> () {}
val s = "a";
eat(s);
println(s);
// Output: a
```

### R0316 An `Option` or a tuple is copied implicitly like its parts `da911fdd`

Shown by the tests of R0315.

### R0317 An implicit copy shares what is on the heap `7691f66c`

Not testable: a program sees no difference, except in the time that it takes.

### R0318 A shared text is copied when an owner changes it `cfd34fb1`

Shown by the tests of R0315.

### R0319 No other type is copied implicitly `8d2436a1`

```tsootr compile_fail E0302
@derive(Copy) struct User { name: Str }
fn take(own u: User) -> () {}
val u = User { name: "a" };
take(u);
take(u);
```

Shown by the tests of R0304.

## Moves

### R0320 The last use of a variable moves its value `653ac453`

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

### R0321 A borrow that lasts counts as a use until it ends `b02ac5aa`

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

```tsootr
fn shout(own s: Str) -> Str => s + "!";
val s = "a";
val xs = ["b"];
for x in xs { println(shout(s) + x); }
println(s);
// Output:
// a!b
// a
```

```tsootr compile_fail E0310
fn eat(own xs: List<Int>) -> () {}
val xs = [1];
for x in xs { eat(xs); break; }
```

### R0322 An earlier use can't take a value that can be copied `1dde0aa6`

```tsootr compile_fail E0302
fn take(own xs: List<Int>) -> () {}
val xs = [1];
take(xs);
println(xs.len());
```

Shown by the tests of R0313.

```tsootr compile_fail E0302
capability trait Log { fn log(self, line: Str) -> (); }
struct Lines { name: Str, lines: List<Str> }
impl Log for Lines { fn log(self, line: Str) -> () {} }
val l = Lines { name: "b", lines: [] };
using Log = Lines { name: "c", ..l } { Log.log("d"); }
println(l.lines.len());
```

### R0323 A value that can't be copied is moved by its first owner `2241f26a`

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val d = D("a");
take(d);
println(d.0);
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val d = D("a");
defer println(d.0);
take(d);
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
fn f(own d: D, c: Bool) -> () {
    defer { take(d); }
    if c { take(d); }
}
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
fn main() -> () {
    fn inner(own d: D) -> Int { take(d); d.0.len() }
    println(inner(D("a")));
}
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val n = comptime { val d = D("a"); take(d); d.0.len() };
```

### R0324 In a loop, the next pass comes later `7f66a716`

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

```tsootr compile_fail E0302
fn take(own xs: List<Int>) -> () {}
val xs = [1];
for _ in 0..2 { take(xs); }
```

### R0325 A value moved in one branch is moved after it `c70c20e4`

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

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn take(own d: D) -> () with Stdio { println("take"); }
fn f(own d: D, c: Bool) -> () with Stdio {
    if c { take(d); }
    println("after the `if`");
}
fn main() -> () {
    f(D("a"), true);
    f(D("b"), false);
}
// Output:
// take
// drop a
// after the `if`
// after the `if`
// drop b
```

### R0326 Only an owner can give a value away `77b8535e`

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

### R0327 A `mut` parameter can be moved out when it gets a new value `435a8ab4`

```tsootr
struct D(Str);
fn swap(mut d: D) -> D { val old = d; d = D("new"); old }
fn text(ss: List<Str>) -> Str => ss[0];
mut d = D("old");
val old = swap(&d);
println("{old.0} {d.0} {text(["a"])}");
// Output: old new a
```

```tsootr compile_fail E0303
struct D(Str);
fn f(mut d: D, c: Bool) -> D { val old = d; if c { d = D("new"); } old }
```

### R0328 The new value comes before anything that can panic `37c526e6`

```tsootr compile_fail E0303
struct D(Str);
fn make() -> D => D("new");
fn f(mut d: D) -> D {
    val old = d;
    d = make();
    old
}
```

### R0329 A field can be moved on its own `15e80bcb`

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

### R0330 A value with a moved field isn't usable as a whole `4c121eee`

```tsootr compile_fail E0301
struct D(Str);
struct Pair { a: D, b: D }
fn take(own d: D) -> () {}
fn whole(own p: Pair) -> () {}
val p = Pair { a: D("a"), b: D("b") };
take(p.a);
whole(p);
```

Shown by the tests of R0329.

### R0331 A field can't be moved out of a type with `Drop` `414c703e`

```tsootr compile_fail E0303
struct D(List<Int>);
impl Drop for D { fn drop(mut self) -> () {} }
fn f(own d: D) -> List<Int> => d.0;
```

### R0332 A pattern borrows the value it looks at `ee0928cc`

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

### R0333 A pattern moves the parts that are needed `ad70c333`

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

### R0334 The parts that a pattern doesn't move are destroyed later `fc103c3b`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
fn take(own d: D) -> () with Stdio { println("take {d.0}"); }
fn main() -> () {
    val p = (D("a"), D("b"));
    match p { (a, b) => take(a) }
    println("end");
}
// Output:
// take a
// drop a
// end
// drop b
```

Shown by the tests of R0333.

### R0335 A guard only borrows the variables of its pattern `8ce91d5c`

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
// A name with `mut` takes its part only when the guard is true.
fn g(own o: Option<D>) -> Str => match o { some(mut d) if d.0 == "a" => { d.0 += "!"; take(d) }, some(d) => take(d), none => "" };
println(f(some(D("a"))) + " " + f(some(D("b"))));
println(g(some(D("a"))) + " " + g(some(D("b"))));
// Output:
// a other b
// a! b
```

## Parameters

### R0336 A parameter borrows by default `2ccf1a95`

```tsootr compile_fail E0120
fn f(n: Int) -> () { n = 2; }
```

### R0337 A `mut` parameter changes the caller's variable `2116eea1`

```tsootr
fn set(mut n: Int) -> () { n = 5; }
mut n = 1;
set(&n);
println(n);
// Output: 5
```

### R0338 An `own` parameter takes the value `d8ab391d`

```tsootr
fn count(own xs: List<Int>) -> Int => xs.len();
val xs = [1, 2];
println(count(xs.copy()) + count(xs));
// Output: 4
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
val d = D("a");
take(d);
take(d);
```

### R0339 The argument of a `mut` parameter is a place that can change `9c5c795c`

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
add(&(1 + 2));
```

```tsootr compile_fail E0120
fn add(mut n: Int) -> () { n += 1; }
val n = 1;
add(&n);
```

```tsootr
fn up(mut n: Int) -> () { n += 1; }
fn f(own n: Int) -> Int { up(&n); n }
println(f(1));
// Output: 2
```

### R0340 `&` stands before the argument of a `mut` parameter, and only there `99b51ea0`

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

### R0341 A `mut` argument is never converted `8688c72c`

```tsootr compile_fail E0201
fn clear(mut o: Option<Int>) -> () { o = none; }
mut n = 1;
clear(&n);
```

### R0342 An `own` parameter is a variable of the function `52efb8ac`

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

### R0343 `&` has no other meaning `58ccc81b`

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

### R0344 A receiver has the convention of `self` `25a80147`

```tsootr
struct C { n: Int }
impl C { fn up(mut self) -> () { self.n += 1; } fn get(self) -> Int => self.n; fn end(own self) -> Int => self.n; }
mut c = C { n: 1 };
c.up();
println("{c.get()} {c.end()}");
// Output: 2 2
```

### R0345 A `mut self` method needs a receiver that can change `f454c8e3`

```tsootr compile_fail E0120
val xs = [1];
xs.push(2);
```

```tsootr compile_fail E0120
fn f(xs: List<Int>) -> () { xs.push(1); }
```

### R0346 A default argument is borrowed also when it is converted `45ae3e13`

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

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
fn maybe(d: Option<D>) -> () {}
val d = D("a");
maybe(some(d));
take(d);
```

```tsootr compile_fail E0301
struct D(Str);
fn take(own d: D) -> () {}
fn keep(own d: Option<D>) -> () {}
val d = D("a");
keep(d);
take(d);
```

```tsootr compile_fail E0310
struct D(Str);
fn both(a: Option<D>, mut b: D) -> () { b.0 = "b"; }
mut d = D("a");
both(d, &d);
```

## Borrows

### R0347 What borrows a value `03e7ace6`

Not testable: a definition.

### R0348 A borrow ends with the code that made it `5f084219`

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

### R0349 A borrow can't be stored `33b4ef8e`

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

```tsootr
fn run(f: fn() -> Int) -> Int => f();
fn f(xs: List<Int>) -> Int => run(fn() => xs.len());
println(f([1, 2]));
// Output: 2
```

### R0379 A call that borrows a value can't also take it `0e20dc49`

```tsootr compile_fail E0302
fn both(a: List<Int>, own b: List<Int>) -> () {}
val xs = [1];
both(xs, xs);
```

```tsootr compile_fail E0301
struct File { id: Int }
fn both(a: File, own b: File) -> () {}
val f = File { id: 1 };
both(f, f);
```

```tsootr
fn both(a: Str, own b: Str) -> Str => a + b;
val s = "a";
println(both(s, s));
// Output: aa
```

## Projections

### R0350 A field or an element is a borrow of a part `b2718b39`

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

### R0351 A projection is used like a borrow `a46da7da`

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

### R0352 The entry of a map is borrowed where it is only looked at `a052777c`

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

### R0353 The entry of a map can be changed in place `2dcb511c`

Shown by the tests of R0352.

### R0354 A map is borrowed as long as its entry is used `f1eb282f`

```tsootr compile_fail E0310
struct D { name: Str }
mut m = ["a": D { name: "x" }];
if m["a"] is some(d) {
    m.clear();
    println(d.name);
}
```

```tsootr compile_fail E0310
mut m = ["a": [1]];
if &m["a"] is some(mut v) { m.clear(); v.push(1); }
```

### R0355 Everywhere else the entry of a map is a copy `e284e034`

```tsootr compile_fail E0604
struct D { name: Str }
val m = ["a": D { name: "x" }];
val d = m["a"];
```

Shown by the tests of R0352.

### R0356 A name for the whole entry gets a copy `b53e18aa`

```tsootr compile_fail E0120
mut m = ["a": 1];
match m["a"] { o => { o = none; } }
```

```tsootr
mut m = ["a": 1];
match m["a"] { o => { m.clear(); println(o); } }
// Output: some(1)
```

### R0357 A `subscript` defines a projection `2b9c7cae`

```tsootr
struct Grid { cells: List<Int>, w: Int }
impl Grid { subscript(self, x: Int, y: Int) -> Int { yield self.cells[y * self.w + x]; } }
mut g = Grid { cells: [1, 2, 3, 4], w: 2 };
g[1, 1] = 9;
g[0, 0] += 1;
println("{g[1, 1]} {g.cells}");
// Output: 9 [2, 2, 3, 9]
```

### R0358 A `subscript` has a parameter besides `self` `eafe4d65`

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self) -> Int { yield self.n; } }
```

### R0359 The number of values chooses the `subscript` `e9c53b88`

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

### R0360 A `subscript` lends a part of a parameter `287cdb74`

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

```tsootr compile_fail E0212
struct A { m: Map<Int, Int> }
impl A { subscript(self, i: Int) -> Option<Int> { yield self.m[i]; } }
```

```tsootr compile_fail E0212
struct N { n: Int }
struct A { n: Int }
impl A {
    subscript(self, lent: N) -> N { yield lent; }
    subscript(self, i: Int, j: Int) -> Int { val mine = N { n: i }; yield self[mine].n; }
}
```

### R0361 A name of a pattern stands for the part that it names `ccdf3e6c`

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

```tsootr
struct Maybe { o: Option<List<Int>> }
impl Maybe { subscript(self, i: Int) -> Int { match self.o { some(xs) => { yield xs[i]; } none => panic("") } } }
mut a = Maybe { o: some([1, 2]) };
a[0] = 9;
println(a.o);
// Output: some([9, 2])
```

### R0362 What a `subscript` lends can change when its base can `e7522d34`

```tsootr compile_fail E0120
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { yield self.n; } }
val a = A { n: 1 };
a[0] = 2;
```

Reading with `mut self` needs a value that can change too.

```tsootr
struct A { xs: List<Int>, reads: Int }
impl A { subscript(mut self, i: Int) -> Int { yield self.xs[i]; self.reads += 1; } }
mut a = A { xs: [1, 2], reads: 0 };
println(a[0] + a[1]);
println(a.reads);
// Output:
// 3
// 2
```

```tsootr compile_fail E0120
struct A { xs: List<Int>, reads: Int }
impl A { subscript(mut self, i: Int) -> Int { yield self.xs[i]; self.reads += 1; } }
val a = A { xs: [1, 2], reads: 0 };
println(a[0]);
```

```tsootr compile_fail E0120
struct A { xs: List<Int>, reads: Int }
impl A { subscript(mut self, i: Int) -> Int { yield self.xs[i]; self.reads += 1; } }
fn first(a: A) -> Int => a[0];
```

```tsootr compile_fail E0310
struct A { xs: List<List<Int>>, reads: Int }
impl A { subscript(mut self, i: Int) -> List<Int> { yield self.xs[i]; self.xs.push([i]); } }
fn sum(a: List<Int>, b: List<Int>) -> Int => a[0] + b[0];
mut a = A { xs: [[1], [2]], reads: 0 };
println(sum(a.xs[0], a[1]));
```

### R0363 A `subscript` lends no right that it doesn't have `4357b4de`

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

### R0364 A `subscript` yields exactly once `1ac08006`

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

Shown by the tests of R0367.

### R0365 What a `subscript` borrows exists until the access ends `29664901`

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

### R0366 An access that only gives copies ends early `a10c80c0`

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

### R0367 The code after `yield` runs when the access ends `49e0ee6b`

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

### R0368 `return` in a `subscript` gives no value `b3a97eb4`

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

### R0369 `yield` stands in the `subscript` itself `e018167b`

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { val f = fn() { yield self.n; }; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { defer { yield self.n; } } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { fn g() -> () { yield 1; } yield self.n; } }
```

```tsootr compile_fail E0212
struct A { n: Int }
impl A { subscript(self, i: Int) -> Int { scope { spawn { yield self.n; }; } } }
```

## Exclusivity

### R0370 What is borrowed to change has no other access `9218df54`

```tsootr compile_fail E0310
fn both(mut a: List<Int>, b: List<Int>) -> () {}
mut xs = [1];
both(&xs, xs);
```

```tsootr compile_fail E0310
mut xs = [1];
for mut x in xs { x += xs.len(); }
```

Shown by the tests of R0310.

### R0371 What is borrowed to read doesn't change `b47a3a98`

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

### R0372 A call can't get the same variable twice to change it `f4968e43`

```tsootr compile_fail E0311
fn both(mut a: Int, mut b: Int) -> () {}
mut n = 1;
both(&n, &n);
```

### R0373 Different fields are different values `6db91318`

```tsootr
struct P { a: Int, b: Int }
fn swap(mut a: Int, mut b: Int) -> () { val t = a; a = b; b = t; }
mut p = P { a: 1, b: 2 };
swap(&p.a, &p.b);
println("{p.a} {p.b}");
// Output: 2 1
```

### R0374 Two elements of a collection count as the same value `3925b2f8`

```tsootr compile_fail E0311
fn both(mut a: Int, mut b: Int) -> () {}
mut xs = [1, 2];
both(&xs[0], &xs[1]);
```

```tsootr
fn swap_names(mut a: Str, mut b: Str) -> () { val old = a; a = b; b = old; }
mut xs = ["one", "two", "three"];
match &xs { [mut first, .., mut last] => { swap_names(&first, &last); first += "!"; last += "?"; } _ => {} }
println(xs);
// Output: [three!, two, one?]
```

```tsootr compile_fail E0310
mut xs = [["a"], ["b"]];
match &xs { [mut a, mut b] => { xs[0].push("c"); a.push("d"); b.push("e"); } _ => {} }
```

```tsootr compile_fail E0310
mut xs = [["a"], ["b"]];
match &xs { [all @ [mut a, ..], ..] => { a = "c"; println(all); a = "d"; } _ => {} }
```

### R0375 Exclusivity is checked within one function `4960fc0a`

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

```tsootr
fn longer(mut xs: List<Int>) -> () { xs.push(1); }
mut xs = [1];
mut ys = [2];
for x in xs { longer(&ys); }
println(ys);
// Output: [2, 1]
```

## Initialisation

### R0376 A variable has a value before every use `3d251ba4`

```tsootr compile_fail E0304
val x: Int;
println(x);
```

```tsootr compile_fail E0304
fn f(c: Bool) -> Int { val x: Int; if c { x = 1; } x }
```

### R0377 A declaration without a value is assigned once `995d639a`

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

### R0378 No type has an implicit zero value `0bf4631a`

```tsootr compile_fail E0210
struct P { x: Int, y: Int }
val p = P { x: 1 };
```

```tsootr compile_fail E0304
mut n: Int;
n += 1;
```

## Destruction

### R2001 A value is destroyed when its owner goes out of scope `8bf67dfd`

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

### R2002 A moved value is destroyed by its new owner `8cda0a59`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
struct Holder { d: D }
fn main() -> () {
    mut all = List<Holder>.new();
    { val d = D("a"); all.push(Holder { d }); println("block"); }
    println("end");
}
// Output:
// block
// end
// drop a
```

Shown by the tests of R2001.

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

### R2003 Variables are destroyed in reverse order `462968e8`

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

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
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

### R2059 A pattern in a declaration counts as one variable `6abcc590`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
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

### R2004 `defer` takes part in the order `bd85b6bc`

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

### R2005 A struct is destroyed before its fields `4fa94baa`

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

### R2060 A variant is destroyed before its fields `d7f32695`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
enum E { No, One(D), Two(b: D, a: D) }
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
enum E2 { A(D), B }
impl Drop for E2 with Stdio { fn drop(mut self) -> () { println("enum"); } }
val a = E2.A(D("x"));
val b = E2.B;
println("end");
// Output:
// end
// enum
// enum
// drop x
```

### R2006 A list is destroyed from front to back `e5f9a332`

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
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

### R2061 Sets and maps are destroyed in the order of iteration `42e27cfa`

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

### R2007 A temporary value is destroyed after the call that uses it `f8a0d6c2`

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

### R2008 What a pattern or a loop looks at stays until its code is done `0b33594d`

Shown by the tests of R2007.

### R2009 A panic destroys what is in scope `a2891f77`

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

### R2010 A panic destroys everything exactly once `d779d76b`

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

### R2011 A panic in `drop` doesn't stop the destruction `655ce6ee`

Shown by the tests of R2010.

### R2012 A second panic ends the program `80b59a77`

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`: the program `second_panic.tsr`, compiled and in the interpreter.

### R2013 A panic that is stopped inside `drop` isn't a second one `ab92a915`

```tsootr
struct D(Str);
impl Drop for D with Stdio {
    fn drop(mut self) -> () {
        match isolate(fn() -> () { panic("inner"); }) { ok(_) => {}, err(p) => println(p.message) }
    }
}
fn main() -> () {
    match isolate(fn() -> () { val _d = D("a"); panic("outer"); }) { ok(_) => {}, err(p) => println(p.message) }
}
// Output:
// inner
// outer
```

### R2014 Destroying a value never uses up the stack `6d3d0e74`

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

### R2015 Only `impl Drop for T` gives a type a `drop` method `c52b5285`

```tsootr compile_fail E0602
struct D(Str);
impl D { fn drop(mut self) -> () {} }
```

```tsootr compile_fail E0602
trait T { fn drop(self) -> (); }
```

### R2016 `drop` can't fail `e06cf418`

```tsootr compile_fail E0605
@derive(Error, Debug) @{ msg: "no" } struct No {}
struct D(Str);
impl Drop for D { fn drop(mut self) -> () fails No { fail No {} } }
```

```tsootr compile_fail E0605
struct D(Str);
impl Drop for D { fn drop(self) -> () {} }
```

### R2017 A `drop` that needs a capability names it on the block `dc348ecc`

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

### R2018 `drop` runs exactly once for each value `56100c72`

Shown by the tests of R2020.

### R2019 `drop` can't be called `e5f2cd01`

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

### R2020 `discard` destroys a value early `75b1fe14`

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

## `defer`

### R2021 `defer` runs when its scope is left `34225295`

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

```tsootr
fn main() -> () { { defer println("inner"); println("a"); } println("b"); }
// Output:
// a
// inner
// b
```

```tsootr
struct D(Str);
fn f(own a: D, own b: D) -> () with Stdio {
    defer println(a.0);
    val old = a;
    a = b;
    println(old.0);
}
fn main() -> () { f(D("a"), D("b")); }
// Output:
// a
// b
```

### R2022 Nothing leaves a `defer` `2a283b20`

```tsootr compile_fail E0207
fn f(n: Int) -> () { defer { if n == 0 { return; } } }
```

```tsootr compile_fail E0207
@derive(Error, Debug) @{ msg: "no" } struct No {}
fn g() -> () fails No { fail No {}; }
fn f() -> () fails No { defer try g(); }
```

```tsootr compile_fail E0207
@derive(Error, Debug) enum Bad { @{ msg: "no" } No }
fn f(b: Bool) -> () fails Bad { defer { if b { fail .No; } }; }
```

```tsootr compile_fail E0207
fn f(o: Option<Int>) -> Option<Int> { defer { _ = try o; } some(1) }
```

### R2023 `errdefer` runs only after an error `65ccaad6`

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

### R2024 Deferred actions run in reverse order `baa0f58a`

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

### R2025 A deferred action sees the variables before it `e685b533`

Shown by the tests of R2024.

## Shared values

### R2026 `SharedPtr` and `SyncSharedPtr` share a value `0f8c86c9`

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

### R2027 A shared value can't change `cfbd763c`

```tsootr compile_fail E0120
mut a = SharedPtr.new([1]);
a.push(2);
```

```tsootr compile_fail E0120
mut a = SyncSharedPtr.new([1]);
a.push(2);
```

```tsootr compile_fail E0120
struct P { n: Int }
mut r = SharedPtr.new(P { n: 1 });
r.n = 2;
```

### R2028 A shared value changes only through a type that guards it `bd859bec`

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

### R2058 `make_mut` changes the value of one owner `483b2a86`

```tsootr
mut a = SharedPtr.new([1]);
a.make_mut(fn(mut xs) => xs.push(2));
val b = a;
a.make_mut(fn(mut xs) => xs.push(3));
mut c = SyncSharedPtr.new([1]);
val d = c;
c.make_mut(fn(mut xs) => xs.push(2));
println("{a.len()} {b.len()} {c.len()} {d.len()}");
// Output: 3 2 2 1
```

```tsootr compile_fail E0120
val a = SharedPtr.new([1]);
a.make_mut(fn(mut xs) => xs.push(2));
```

```tsootr compile_fail E0604
struct D(Str);
mut a = SharedPtr.new(D("a"));
a.make_mut(fn(mut d) => { d.0 = "b"; });
```

### R2029 `SharedPtr` isn't `Send` `b5f15d7f`

```tsootr compile_fail E0604
fn send<T: Send>(x: T) -> () {}
send(SharedPtr.new(1));
```

### R2030 `SyncSharedPtr<T>` is `Send` when `T` is `bfbed2eb`

```tsootr compile_fail E0604
fn send<T: Send>(x: T) -> () {}
send(SyncSharedPtr.new(SharedPtr.new(1)));
```

```tsootr
fn send<T: Send>(x: T) -> () {}
send(SyncSharedPtr.new(1));
```

## Reading through `SinglePtr`, `SharedPtr` and `SyncSharedPtr`

### R2031 A wrapper is read like the value inside `1afd95c6`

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

### R2032 The value inside may also be converted `a85134ca`

```tsootr compile_fail E0201
fn set(mut o: Option<Str>) -> () { o = none; }
mut r = SharedPtr.new("x");
set(&r);
```

Shown by the tests of R2031.

### R2033 A pattern that is only a name matches the wrapper `e44eed89`

```tsootr
enum E { Num(Int), Add(SinglePtr<E>, SinglePtr<E>) }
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

### R2034 Each part of a pattern is read through `58342c08`

Shown by the tests of R2033.

### R2035 A method of the wrapper comes first `58204585`

```tsootr
val r = SharedPtr.new([1]);
val s: SharedPtr<List<Int>> = r.copy();
println(r.count());
// Output: 2
```

### R2036 The value in a `SinglePtr` can be changed in place `d279d6bd`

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

```tsootr
struct Lists { xs: List<Int> }
mut b = SinglePtr.new(Lists { xs: [1] });
b.xs.push(2);
println(b.xs);
// Output: [1, 2]
```

### R2037 A value can't be moved out through a wrapper `eda35ef3`

```tsootr compile_fail E0303
struct P { xs: List<Int> }
fn take(own xs: List<Int>) -> () {}
fn f(own b: SinglePtr<P>) -> () { take(b.xs); }
```

### R2038 An `own` parameter doesn't accept a wrapper `206e32f7`

```tsootr compile_fail E0201
fn take(own xs: List<Int>) -> () {}
take(SinglePtr.new([1]));
```

### R2039 `into_inner` takes the value out of a `SinglePtr` `4647e2b8`

```tsootr
fn take(own xs: List<Int>) -> Int => xs.len();
println(take(SinglePtr.new([1]).into_inner()));
// Output: 1
```

### R2040 A type that isn't known yet gets the wrapper `518703d7`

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

### R2041 A function with `@no_alloc` can't ask for memory `8bec5604`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### R2042 The functions that it calls need no mark `1aa599a6`

Shown by the tests of R2041.

### R2043 The error shows the way to the allocation `f083b247`

Shown by the tests of R2041.

### R2044 Every request for memory counts `fa838410`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### R2045 Giving memory back doesn't count `0ec95ef4`

Shown by the tests of R2044.

### R2046 An implicit copy doesn't count `b78985e2`

Shown by the tests of R2044.

### R2047 A panic doesn't count from the moment it begins `3d059782`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`, `contracts_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### R2048 The text for a panic counts `765bfc36`

Shown by the tests of R2047.

### R2049 A closure counts as called `055b8413`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### R2050 A function value from elsewhere doesn't count `b9f99a3b`

Shown by the tests of R2049.

### R2051 A method that isn't known needs the mark in its trait `4e07b440`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`, `unknown_functions_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### R2052 The mark in a trait holds for every implementation `12c5821a`

Shown by the tests of R2051.

### R2053 A C function can't be called `0388b658`

Shown by the tests of R2051.

### R2054 Where `@no_alloc` stands `5ab23ff8`

Tested by `wrong_places` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### R2055 Each copy of a generic function is checked by itself `970991c1`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.

### R2056 Only functions that the program can reach are checked `61f694a1`

Shown by the tests of R2055.

### R2057 The answer doesn't depend on an optimisation `9d44867d`

Tested by `refused` in `bootstrap/crates/driver/tests/no_alloc.rs`, `accepted` in `bootstrap/crates/driver/tests/no_alloc.rs`.
