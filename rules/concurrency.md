# Tests for the rules about [tasks](https://github.com/tsootr/lang/blob/main/docs/rules/09-tasks.md)

The rules `R09xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Tasks and scopes

### R0901 `spawn` starts a task `f0e1a7fd`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn slow(n: Int) -> Int { n * 2 }
fn may(n: Int) -> Int fails A { if n == 0 { fail A {}; } n }
fn all() -> Int fails A {
    scope {
        val a: Task<Int, Never> = spawn slow(2);
        val b: Task<Int, A> = spawn may(3);
        val c = spawn { val x = 4; x + 1 };
        a.join() + try b.join() + c.join()
    }
}
println(all() catch 0);
// Output: 12
```

### R0902 The whole expression runs in the task `2e5dd569`

```tsootr
fn arg() -> Int { panic("in the task") }
fn take(n: Int) -> Int => n;
val r = isolate(fn() { scope { val t = spawn take(arg()); println("started"); t.join() } });
println(r.is_err());
// Output:
// started
// true
```

### R0903 A task is started in a `scope` `085380e5`

```tsootr compile_fail E0903
fn main() -> () { val t = spawn 1; }
```

```tsootr compile_fail E0903
fn f() -> () { _ = spawn { 1 }; }
```

### R0904 `scope as s` names the `Spawner` of the scope `6db0250b`

```tsootr
fn start(s: Spawner) -> () with Stdio { s.spawn { println("from a function"); }; }
scope as s { start(s); }
// Output: from a function
```

```tsootr
fn count(s: Spawner, n: SyncSharedPtr<List<Int>>) -> Int { val t = s.spawn { n.len() }; t.join() }
println(scope as s { count(s, SyncSharedPtr.new([1, 2])) });
// Output: 2
```

### R0905 A `Spawner` can't be kept `a0930d87`

```tsootr compile_fail E0903
struct Keep { s: Spawner }
```

```tsootr compile_fail E0903
fn f() -> () { val x = scope as s { s }; }
```

```tsootr compile_fail E0903
fn f(all: List<Spawner>) -> () {}
```

```tsootr compile_fail E0903
trait Start {}
impl Start for Spawner {}
fn f() -> () { scope as s { val x: Start = s; } }
```

### R0906 A scope ends after its tasks `f620694c`

Shown by the tests of R0907.

### R0907 The value of a scope is that of its block `41c5c8eb`

```tsootr
import std/sync.{Atomic};
val n = Atomic.new(0);
val a = scope { spawn { sleep(5ms); n.add(1) }; spawn { n.add(1) }; "value" };
println("{a} {n.load()}");
val u: () = scope { spawn { 5 } };
val w: () = scope { val t = spawn { 5 }; t };
println("{u:?} {w:?}");
// Output:
// value 2
// () ()
```

### R0908 `join` waits for a task `234380fa`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn may(n: Int) -> Int fails A with Clock { sleep(1ms); if n == 0 { fail A {}; } n }
val r = scope { val t = spawn may(0); val u = spawn may(5); val x = t.join() catch { A => -1 }; x + (u.join() catch 0) };
println(r);
// Output: 4
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn may() -> Int fails A => 1;
fn f() -> Int => scope { val t = spawn may(); t.join() };
```

### R0909 A `Task` can't leave its scope `48bae4ae`

```tsootr compile_fail E0903
fn f() -> Task<Int, Never> { panic("no") }
```

```tsootr compile_fail E0903
mut keep = none;
scope { keep = some(spawn { 1 }); }
```

```tsootr compile_fail E0903
struct Keep { t: Task<Int, Never> }
```

```tsootr compile_fail E0903
fn f(all: List<Task<Int, Never>>) -> () {}
```

```tsootr
fn joined(own t: Task<Int, Never>) -> Int => t.join();
println(scope { joined(spawn { 7 }) });
scope { _ = spawn { println(8) }; }
// Output:
// 7
// 8
```

### R0910 A task need not be joined `1c751edb`

```tsootr
import std/sync.{Atomic};
val n = Atomic.new(0);
scope { val t = spawn { sleep(2ms); n.add(1) }; }
println(n.load());
// Output: 1
```

### R0911 The body of a task is like that of a closure `156ae7ae`

```tsootr compile_fail E0207
for i in 0..3 { scope { spawn { break; }; } }
```

```tsootr compile_fail E0207
for i in 0..3 { scope { spawn { continue; }; } }
```

Shown by the tests of R0912.

```tsootr compile_fail E0207
o: loop { scope { spawn { break o; }; } }
```

### R0912 The block of a scope belongs to the function `f11db2b3`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn one() -> Int fails A { fail A {}; }
fn f(n: Int) -> Int {
    scope {
        val t = spawn { if n > 0 { return 5; } 6 };
        val got = t.join();
        if got == 6 { return 60; }
    }
    50
}
fn g() -> Int fails A { scope { try one(); } 1 }
mut k = 0;
for i in 0..5 { scope { if i == 2 { break; } } k = i; }
println("{f(0)} {f(1)} {g() catch -1} {k}");
// Output: 60 50 -1 1
```

### R0913 The body of a task or a closure isn't in the scope `c2b671c4`

```tsootr compile_fail E0903
scope { spawn { spawn { 1 }; }; }
```

```tsootr compile_fail E0903
fn call(f: fn() -> ()) -> () { f(); }
scope { call(fn() { spawn { 1 }; }); }
```

```tsootr
val inner = scope as s { val t = spawn { val u = scope { val v = spawn { 3 }; v.join() }; u + 1 }; t.join() };
println(inner);
// Output: 4
```

### R0914 An error in the block of a scope cancels its tasks `acc929f4`

```tsootr
import std/sync.{Atomic};
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn left(how: Int, done: Atomic<Int>) -> Int fails A with Clock {
    scope {
        spawn { sleep(20ms); done.add(1); };
        if how == 0 { fail A {}; }
        if how == 1 { return 1; }
        if how == 2 { panic("own block"); }
    }
    2
}
for how in 0..4 {
    val done = Atomic.new(0);
    _ = isolate(fn() => try left(how, done)) catch { _ => ok(0) };
    print("{done.load()} ");
}
println("");
// Output: 0 1 0 1 
```

### R0915 Leaving a scope early waits for its tasks `8deb1394`

Shown by the tests of R0914.

### R0916 A program in which every task waits for another ends `eb2f6f37`

Tested by `deadlocks` in `bootstrap/crates/comptime/tests/tasks.rs`.

## What a task uses

### R0917 A task takes a variable as it needs it `4c2ae4de`

```tsootr
val xs = [1, 2]; mut ys: List<Int> = []; val zs = [3];
fn take(own v: List<Int>) -> Int => v.len();
scope {
    spawn { _ = xs.len(); };
    spawn { _ = xs.len(); };
    spawn { ys.push(4); };
    spawn { _ = take(zs); };
}
println("{xs} {ys}");
// Output: [1, 2] [4]
```

```tsootr compile_fail E0302
fn take(own v: List<Int>) -> Int => v.len();
val zs = [3];
scope { spawn { _ = take(zs); }; }
println(zs);
```

```tsootr
struct F { n: Int }
fn use_up(own f: F) -> Int => f.n;
val f = F { n: 1 }; val g = F { n: 2 };
scope { spawn { val inner = scope { spawn { use_up(f) }.join() }; println(inner); }; }
scope { spawn use_up(g); }
// Output: 1
```

```tsootr compile_fail E0303
struct F { n: Int }
fn take(own f: F) -> Int => f.n;
val fs = [F { n: 1 }];
scope { spawn take(fs[0]); }
println(fs.len());
```

### R0918 A task borrows no variable of its scope `9611620e`

```tsootr
struct P { xs: List<Int> }
val ps = [P { xs: [1] }, P { xs: [2, 3] }];
val total = scope {
    val n = 5; val own_list = [1, 2, 3];
    val a = spawn { n + own_list.len() };
    a.join() + n
};
println(total);
scope { for p in ps { spawn { _ = p.xs.len(); }; } }
// Output: 13
```

```tsootr compile_fail E0302
scope { val xs = [1]; spawn { _ = xs.len(); }; println(xs); }
```

### R0919 A task can borrow a part of something outside the scope `99c8fd69`

Shown by the tests of R0918.

### R0920 A task of a `Spawner` borrows nothing of its function `dbe33a1c`

```tsootr
fn start(s: Spawner, own xs: List<Int>, n: Int) -> () with Stdio { s.spawn { println("{xs.len() + n}"); }; }
scope as s { start(s, [1, 2], 3); }
// Output: 5
```

```tsootr compile_fail E0303
fn start(s: Spawner, xs: List<Int>) -> () with Stdio { s.spawn { println("{xs.len()}"); }; }
```

### R0921 A task can't change its copy of a variable `65d9796b`

```tsootr compile_fail E0305
scope { mut n = 1; spawn { n += 1; }; }
```

```tsootr compile_fail E0305
scope { val s = 1; for i in 0..2 { mut n = s; spawn { scope { spawn { n += 1; }; } }; } }
```

### R0922 Only the tasks of a scope use its `Task` and `Spawner` `49bd9c89`

```tsootr
val r = scope { val a = spawn { 2 }; val b = spawn { a.join() * 5 }; b.join() };
println(r);
// Output: 10
```

```tsootr compile_fail E0903
fn f(s: Spawner) -> () { scope { val t = spawn { 1 }; s.spawn { _ = t.join(); }; } }
```

```tsootr compile_fail E0903
fn same<T>(own x: T) -> T => x;
fn f() -> () { scope as s { scope { val t = same(spawn { 1 }); s.spawn { _ = t.join(); }; } } }
```

### R0923 What one task changes, no other task uses `ca289c68`

```tsootr compile_fail E0901
mut n = 0;
scope { spawn { n += 1; }; spawn { n += 1; }; }
```

```tsootr compile_fail E0901
mut xs = [0];
scope { for i in 0..3 { spawn { xs.push(i); }; } }
```

```tsootr compile_fail E0901
mut xs = [0];
scope { spawn { _ = xs.len(); }; spawn { xs.push(1); }; }
```

```tsootr compile_fail E0901
mut n = 0;
scope { spawn { n += 1; }; spawn { println(n); }; }
```

```tsootr
mut ns = [[1], [2]];
match &ns {
    [mut a, mut b] => scope { spawn { a.push(3); }; spawn { b.push(4); }; },
    _ => {}
}
println(ns);
// Output: [[1, 3], [2, 4]]
```

```tsootr compile_fail E0901
mut ns = [[1], [2]];
match &ns {
    [mut a, ..] => scope { spawn { a.push(3); }; spawn { a.push(4); }; },
    _ => {}
}
```

```tsootr compile_fail E0901
mut n = 0;
_ = race { spawn { n += 1; 1 }; spawn { n } };
```

```tsootr compile_fail E0901
mut xs = [0];
scope { spawn { xs.push(1); }; scope { spawn { _ = xs.len(); }; } }
```

### R0924 What a task borrows, the scope doesn't change `7f770971`

```tsootr compile_fail E0310
mut xs = [0];
scope { spawn { xs.push(1); }; println(xs.len()); }
```

```tsootr compile_fail E0310
mut xs = [0];
scope { spawn { _ = xs.len(); }; xs.push(1); }
```

```tsootr compile_fail E0310
mut n = [0];
scope { spawn { n.push(1); }; println(n); }
```

### R0925 Tasks can change different items of a list `823ea729`

```tsootr
mut ls = [[1], [2]];
scope { for mut l in ls { spawn { l.push(0); }; } }
println(ls);
// Output: [[1, 0], [2, 0]]
```

## `Send`

### R0926 Only a `Send` value goes from one task to another `a8fec288`

```tsootr compile_fail E0902
val r = SharedPtr.new(1);
scope { spawn { _ = r.count(); }; }
```

```tsootr compile_fail E0902
fn f(own r: SharedPtr<Int>) -> () {}
scope { spawn f(SharedPtr.new(1).copy()); val t = spawn { SharedPtr.new(1) }; _ = t.join(); }
```

```tsootr compile_fail E0902
val (tx, rx) = channel<SharedPtr<Int>>(capacity: 1);
scope { spawn { tx.send(SharedPtr.new(1)) catch {}; }; }
```

```tsootr compile_fail E0902
struct P { r: SharedPtr<Int> }
val p = P { r: SharedPtr.new(1) };
scope { spawn { _ = p.r.count(); }; }
```

```tsootr
fn owners(own r: SharedPtr<Int>) -> Int => r.count();
println(scope { spawn { owners(SharedPtr.new(1)) }.join() });
val (rc_tx, rc_rx) = channel<SharedPtr<Int>>(capacity: 1);
rc_tx.send(SharedPtr.new(5)) catch {};
if rc_rx.recv() is some(r) { println(r); }
// Output:
// 1
// 5
```

### R0927 Most types are `Send` `f3ca30a3`

```tsootr
fn sent<T: Send>(x: T) -> Int => 1;
println(sent(1) + sent("a") + sent([1]) + sent(SyncSharedPtr.new([1])) + sent(some((1, "a"))) + sent(SinglePtr.new(1)));
// Output: 6
```

```tsootr compile_fail E0604
fn sent<T: Send>(x: T) -> Int => 1;
val x = sent(SharedPtr.new(1));
```

```tsootr compile_fail E0604
fn sent<T: Send>(x: T) -> Int => 1;
fn f(w: WeakPtr<Int>) -> Int => sent(w);
```

```tsootr compile_fail E0604
fn sent<T: Send>(x: T) -> Int => 1;
val x = sent(CheckedPtr.new(1));
```

```tsootr compile_fail E0604
fn sent<T: Send>(x: T) -> Int => 1;
val x = sent([some(SharedPtr.new(1))]);
```

### R0928 The compiler decides which types are `Send` `6c02dcf9`

```tsootr compile_fail E0609
struct P { r: SharedPtr<Int> }
impl Send for P {}
```

### R0929 A type parameter is `Send` only with a bound `150910c3`

```tsootr
fn run<T: Send>(own x: T) -> T => scope { val t = spawn { x }; t.join() };
println(run("a"));
// Output: a
```

```tsootr compile_fail E0902
fn run<T>(own x: T) -> T => scope { val t = spawn { x }; t.join() };
```

### R0930 A function type is `Send` `a4c4f056`

Shown by the tests of R0931, R0932.

### R0931 A closure that isn't `Send` can't be kept `7ff55f76`

```tsootr
val r = SharedPtr.new([1, 2]);
fn call(f: fn() -> Int) -> Int => f();
val f = fn() => r.len();
println("{f()} {call(f)}");
// Output: 2 2
```

```tsootr compile_fail E0902
struct Keep { f: fn() -> Int }
fn g() -> () { val r = SharedPtr.new([1]); val k = Keep { f: fn() => r.len() }; }
```

```tsootr compile_fail E0902
fn g() -> () { val r = SharedPtr.new([1]); val fs = [fn() => r.len()]; }
```

```tsootr compile_fail E0902
fn keep(own f: fn() -> Int) -> () {}
fn g() -> () { val r = SharedPtr.new([1]); keep(fn() => r.len()); }
```

### R0932 A task can use a function parameter only with `own` `6624e4e7`

```tsootr
fn run(own f: fn() -> Int) -> Int => scope { val t = spawn { f() }; t.join() };
println(run(fn() => 4));
// Output: 4
```

```tsootr compile_fail E0902
fn run(f: fn() -> Int) -> Int => scope { val t = spawn { f() }; t.join() };
```

### R0933 A trait type is `Send` when the trait requires it `e0cc5a07`

```tsootr
trait Shape: Send { fn area(self) -> Int; }
struct Sq(Int);
impl Shape for Sq { fn area(self) -> Int => self.0; }
fn run(own s: Shape) -> Int => scope { val t = spawn { s.area() }; t.join() };
println(run(Sq(3)));
// Output: 3
```

```tsootr compile_fail E0902
trait Shape { fn area(self) -> Int; }
fn run(own s: Shape) -> Int => scope { val t = spawn { s.area() }; t.join() };
```

### R0934 An `Error` is always `Send` `052e9baf`

```tsootr compile_fail E0902
@derive(Error, Debug) @{ msg: "a" } struct A { r: SharedPtr<Int> }
fn f() -> () fails Error { fail A { r: SharedPtr.new(1) }; }
```

## Errors in tasks

### R0935 When a task is surely joined `e4c04ebd`

Shown by the tests of R0936, R0937.

```tsootr
@derive(Error, Debug) @{ msg: "odd" } struct Odd {}
fn odd_fails(n: Int) -> Int fails Odd { if n % 2 == 1 { fail Odd {}; } n }
scope {
    val t = spawn odd_fails(1);
    parallel for i in 0..2 { return; }
    if true { timeout(1s) { return; } catch {}; }
    println(t.join() catch 0);
}
// Output: 0
```

### R0936 The errors of a task that is surely joined go to its `join` `6cb7ebc8`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
fn sure() -> Int => scope { val t = spawn bad(); t.join() catch 7 };
println(sure());
// Output: 7
```

### R0937 The errors of the other tasks go to the scope `42b3ab1c`

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
fn f(b: Bool) -> Int { scope { val t = spawn bad(); if b { _ = t.join() catch 7; } } 1 }
```

```tsootr compile_fail E0702
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
fn f(b: Bool) -> Int { scope { val t = spawn bad(); if b { return 1; } _ = t.join() catch 7; } 1 }
```

Shown by the tests of R0938, R0940.

### R0938 A failed task cancels the rest of its scope `66d6ca62`

```tsootr
import std/sync.{Atomic};
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> () fails A { fail A {}; }
fn f(n: Atomic<Int>) -> () fails A with Clock {
    scope {
        spawn bad();
        spawn { sleep(10s); n.add(1); };
        sleep(10s);
        n.add(1);
    }
}
val n = Atomic.new(0);
println("{Result.of(fn() => f(n)).is_err()} {n.load()}");
val r = isolate(fn() { scope { spawn { panic("one"); }; spawn { sleep(10s); n.add(1); }; } });
println("{r.is_err()} {n.load()}");
// Output:
// true 0
// true 0
```

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct Early {}
fn stops() -> Int fails Early => fail Early {};
struct F { n: Int }
fn grow(mut f: F) -> () { f.n += 1; }
mut f = F { n: 1 };
scope {
    errdefer println("cancelled");
    val n = (0..3).filter(fn(i) => i < f.n).count();
    println(n);
    spawn { _ = try stops(); };
    sleep(10s);
} catch { _ => grow(&f) };
println(f.n);
// Output:
// 1
// cancelled
// 2
```

### R0939 A failed task cleans up first `9ba5a942`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
capability trait Names { fn name(self) -> Str; }
struct Kept(Str);
impl Drop for Kept with Stdio, Clock {
    fn drop(mut self) -> () { println("drop {self.0}"); sleep(1ms); println("dropped {self.0}"); }
}
impl Names for Kept { fn name(self) -> Str => self.0; }
fn keeps(s: Str, panics: Bool) -> () fails A with Stdio, Clock {
    scope {
        using Names = Kept(s) {
            spawn { sleep(1ms); println(Names.name()); if panics { panic("bad"); } fail A {}; };
        }
    }
}
_ = Result.of(fn() => keeps("error", false));
_ = isolate(fn() => Result.of(fn() => keeps("panic", true)));
// Output:
// error
// drop error
// dropped error
// panic
// drop panic
// dropped panic
```

### R0940 The scope passes on the first failure `b43f24c7`

```tsootr
import std/sync.{Atomic};
@derive(Error, Debug) @{ msg: "e{n}" } struct A { n: Int }
fn bad(n: Int) -> () fails A { fail A { n }; }
fn both(ended: Atomic<Int>) -> () fails A with Clock {
    val (up, is_up) = channel<Int>(capacity: 1);
    scope {
        spawn { defer ended.add(1); up.send(1) catch {}; sleep(10s); };
        spawn { _ = is_up.recv(); try bad(1); };
    }
}
val ended = Atomic.new(0);
println(match Result.of(fn() => both(ended)) { ok(_) => "fine", err(e) => "{e} {ended.load()}" });
scope { spawn bad(2); } catch { e => println("caught {e}") };
val r = isolate(fn() { scope { spawn { panic("why"); }; } });
println(match r { ok(_) => "fine", err(p) => p.message });
// Output:
// e1 1
// caught e2
// why
```

```tsootr
struct D(Str);
impl Drop for D with Stdio { fn drop(mut self) -> () { println("drop {self.0}"); } }
@derive(Error, Debug) @{ msg: "bad" } struct Bad {}
fn late() -> () fails Bad with Clock { sleep(10ms); fail Bad {}; }
fn at_end() -> D fails Bad with Stdio, Clock { scope { spawn late(); D("a") } }
fn early() -> D fails Bad with Stdio, Clock { scope { spawn late(); return D("b"); } }
fn in_loop() -> D fails Bad with Stdio, Clock { loop { scope { spawn late(); break D("c"); } } }
fn main() -> () with Stdio, Clock {
    for f in [at_end, early, in_loop] { println("{Result.of(f).is_ok()}"); }
}
// Output:
// drop a
// false
// drop b
// false
// drop c
// false
```

### R0941 A task of a `Spawner` deals with its errors itself `6b09046f`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
fn f(s: Spawner) -> Int { val t = s.spawn { try bad() }; t.join() catch 3 }
println(scope as s { f(s) });
// Output: 3
```

```tsootr compile_fail E0701
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
fn f(s: Spawner) -> () { s.spawn { try bad() }; }
```

## Cancelling

### R0942 `t.cancel()` cancels a task `f73a2141`

```tsootr
scope { val t = spawn { sleep(10s); println("never"); }; t.cancel(); }
println("on");
// Output: on
```

```tsootr compile_fail E0301
scope { val t = spawn { sleep(1ms); }; t.cancel(); t.join(); }
```

### R0943 A cancelled task stops where it waits `21d2b11d`

```tsootr
import std/sync.{Atomic};
struct D(SyncSharedPtr<Atomic<Int>>);
impl Drop for D with Clock { fn drop(mut self) -> () { sleep(1ms); self.0.add(10); } }
val log = SyncSharedPtr.new(Atomic.new(0));
val (up, is_up) = channel<Int>(capacity: 1);
scope {
    val t = spawn {
        val d = D(log);
        defer log.add(1);
        up.send(1) catch {};
        _ = isolate(fn() { sleep(10s); });
        log.add(100);
    };
    _ = is_up.recv();
    t.cancel();
}
println(log.load());
scope {
    val t = spawn { loop { check_cancel(); } };
    t.cancel();
}
println("stopped");
// Output:
// 11
// stopped
```

### R0944 A cancelled task cleans up `47fa585f`

Shown by the tests of R0943.

### R0945 A cleanup is never cut off `9bd8b585`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct Broken {}
struct Slow(Str);
impl Drop for Slow with Stdio, Clock {
    fn drop(mut self) -> () { println("drop {self.0}"); sleep(1ms); println("dropped {self.0}"); }
}
fn inner() -> () fails Broken with Stdio, Clock { scope { spawn broken(); sleep(10s); println("never"); } }
fn broken() -> () fails Broken { fail Broken {}; }
// Cancelled during the `defer`; the variable is destroyed afterwards.
scope {
    val t = spawn {
        {
            val x = Slow("a");
            defer { sleep(20ms); println("deferred"); }
        }
        println("never");
    };
    sleep(5ms);
    t.cancel();
}
// A scope in a `defer` stops its own block.
scope {
    val t = spawn {
        defer { inner() catch { _ => println("inner failed") }; sleep(1ms); println("deferred"); }
        sleep(10s);
    };
    sleep(5ms);
    t.cancel();
}
// The block of a scope whose task failed.
fn block() -> () fails Broken with Stdio, Clock {
    scope {
        spawn { sleep(5ms); try broken(); };
        { val x = Slow("b"); defer { sleep(20ms); println("deferred"); } }
        println("never");
    }
}
block() catch { _ => println("failed") };
// Output:
// deferred
// drop a
// dropped a
// inner failed
// deferred
// deferred
// drop b
// dropped b
// failed
```

### R0946 Giving back a lock always works `a7f89416`

```tsootr
import std/sync.{Mutex};
val m = Mutex.new(1);
scope {
    val t = spawn { m.lock(fn(mut n) { n += 1; sleep(10s); n += 100; }); };
    sleep(5ms);
    t.cancel();
}
println(m.try_lock(fn(n) => n) ?? -1);
// Output: 2
```

### R0947 Nothing stops a cancellation `b4b56849`

Shown by the tests of R0943.

### R0948 A cancellation loses no data `15436562`

Tested by `cancelled` in `bootstrap/crates/driver/tests/network.rs`.

### R0949 `catch` doesn't stop a panic `cf09c2d0`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn f(n: Int) -> Int fails A { if n == 0 { panic("through") } if n == 1 { fail A {}; } n }
val r = isolate(fn() { f(0) catch { _ => 5 } });
println(match r { ok(n) => "ok {n}", err(p) => "panic {p.message}" });
println("{f(1) catch { _ => 5 }} {isolate(fn() => 3).is_ok()}");
// Output:
// panic through
// 5 true
```

## Time limits and races

### R0950 `timeout(d) { … }` is a scope with a time limit `e1d6943e`

```tsootr
import std/sync.{Atomic};
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
val n = Atomic.new(0);
fn f(d: Duration, work: Duration, n: Atomic<Int>) -> Int fails TimedOut with Clock { try timeout(d) { sleep(work); n.add(1); 5 } }
fn g() -> Int fails TimedOut, A with Clock => try timeout(10s) { try bad() };
println("{f(1ms, 10s, n) catch { TimedOut => -1 }} {n.load()} {f(10s, 1ms, n) catch { TimedOut => -1 }}");
println(g() catch { A => -2, TimedOut => -1 });
val r = SharedPtr.new([1, 2]);
println(timeout(10s) { r.len() } catch { TimedOut => 0 });
// Output:
// -1 0 5
// -2
// 2
```

### R0951 The block of a `timeout` is a body of its own `7228107e`

```tsootr
fn f() -> Int with Clock { val x = timeout(1s) { return 5; } catch { TimedOut => 0 }; x + 1 }
println(f());
// Output: 6
```

Shown by the tests of R0950.

```tsootr compile_fail E0301
struct F { n: Int }
fn take(own f: F) -> Int => f.n;
val f = F { n: 1 };
_ = timeout(1s) { take(f) } catch 0;
println(f.n);
```

### R0952 `timeout` requires `Clock` `830ab7d4`

```tsootr compile_fail E1001
fn f() -> Int => timeout(1ms) { 5 } catch { TimedOut => 0 };
fn main() -> () { println(f()); }
```

### R0953 A time limit inside another isn't later `c13ff008`

```tsootr
fn f() -> Str with Clock {
    timeout(5ms) {
        timeout(10s) { sleep(20s); "slept" } catch { TimedOut => "inner" }
    } catch { TimedOut => "outer" }
}
println(f());
// Output: outer
```

### R0954 `race { … }` gives the first success `2f7c5628`

```tsootr
@derive(Error, Debug) @{ msg: "e{n}" } struct A { n: Int }
fn late(n: Int, d: Duration) -> Int fails A with Clock { sleep(d); if n < 0 { fail A { n }; } n }
fn f(a: Int, b: Int) -> Int fails A with Clock => try race { spawn late(a, 1ms); spawn late(b, 100ms) };
println("{f(1, 2) catch 0} {f(-1, 2) catch 0} {f(-1, -2) catch { e => e.n * 10 }}");
// Output: 1 2 -10
```

```tsootr
race { spawn { 1 }; spawn { sleep(10s); 2 } };
println("done");
// Output: done
```

### R0955 A `race` contains only `spawn` `0cf1edd7`

```tsootr compile_fail E0904
val x = race { spawn { 1 }; println("x"); };
```

```tsootr compile_fail E0904
val x: Int = race { };
```

### R0956 The tasks of a `race` have the same type `d5b6f3d5`

```tsootr compile_fail E0201
val x = race { spawn { 1 }; spawn { "a" } };
```

```tsootr
val shown: Show = race { spawn { 1 }; spawn { sleep(1s); 2 } };
println(shown);
// Output: 1
```

```tsootr compile_fail E0201
val x: Show = race { spawn { 1 }; spawn { "a" } };
```

## Channels

### R0957 `channel<T>(capacity: n)` gives both ends of a channel `af68cc10`

```tsootr
val (tx, rx): (Sender<Int>, Receiver<Int>) = channel<Int>(capacity: 2);
try_all(tx, rx);
fn try_all(tx: Sender<Int>, rx: Receiver<Int>) -> () with Stdio {
    tx.send(1) catch {}; tx.send(2) catch {};
    println("{rx.recv() ?? 0} {rx.recv() ?? 0}");
}
import std/sync.{Atomic};
val sent = Atomic.new(false);
val (a, b) = channel<Int>(capacity: 0);
scope {
    spawn { a.send(1) catch {}; sent.store(true); };
    sleep(5ms);
    println(sent.load());
    println(b.recv() ?? 0);
}
println(sent.load());
// Output:
// 1 2
// false
// 1
// true
```

### R0958 `send` waits while the channel is full `042c0b44`

```tsootr
import std/sync.{Atomic};
val (tx, rx) = channel<Int>(capacity: 1);
val sent = Atomic.new(0);
scope {
    spawn { for i in 0..3 { tx.send(i) catch {}; sent.add(1); } };
    sleep(5ms);
    println(sent.load() < 2);
    _ = rx.recv(); _ = rx.recv(); _ = rx.recv();
}
println(sent.load());
fn gone() -> Str {
    val (tx, rx) = channel<Int>(capacity: 1);
    drop_it(rx);
    match Result.of(fn() => tx.send(1)) { ok(_) => "sent", err(Closed {}) => "closed" }
}
fn drop_it(own rx: Receiver<Int>) -> () {}
println(gone());
// Output:
// true
// 3
// closed
```

Shown by the tests of R0957.

### R0959 `send` fails without a receiver `210c84c9`

```tsootr compile_fail E0701
val (tx, rx) = channel<Int>(capacity: 1);
tx.send(1);
```

Shown by the tests of R0958.

### R0960 `recv` gives `none` at the end `6c0286a2`

```tsootr
val (tx, rx) = channel<Int>(capacity: 4);
for i in 0..3 { tx.send(i) catch {}; }
tx.close();
println("{rx.recv():?}");
for x in rx { print("{x} "); }
println("{rx.recv():?}");
// Output:
// some(0)
// 1 2 none
```

### R0961 When a channel closes `642401b8`

```tsootr
fn total() -> Int {
    val (tx, rx) = channel<Int>(capacity: 4);
    scope {
        for i in 0..3 { val own_tx = tx.copy(); spawn { own_tx.send(i) catch {}; }; }
        close(tx);
        mut sum = 0;
        for x in rx { sum += x; }
        sum
    }
}
fn close(own tx: Sender<Int>) -> () {}
println(total());
// Output: 3
```

Shown by the tests of R0960.

### R0962 A `Sender` can be copied, a `Receiver` can't `ea7dd64b`

```tsootr compile_fail E0604
fn dup<T: Copy>(x: T) -> T => x.copy();
val (tx, rx) = channel<Int>(capacity: 4);
val r = dup(rx);
```

Shown by the tests of R0961.

### R0963 `select` runs the first arm that is ready `d83ad037`

```tsootr
fn wait(a: Receiver<Int>, b: Receiver<Str>) -> Str with Clock {
    select { n = a.recv() => "a{n ?? 0}", s = b.recv() => "b{s ?? ""}", after(2ms) => "late" }
}
fn now(a: Receiver<Int>) -> Str => select { v = a.recv() => "{v:?}", default => "nothing" };
fn give(tx: Sender<Int>) -> Str => select { _ = tx.send(1) catch {} => "sent", default => "full" };
val (ta, ra) = channel<Int>(capacity: 1); val (tb, rb) = channel<Str>(capacity: 1);
println(wait(ra, rb));
println("{now(ra)} {give(ta)} {give(ta)} {wait(ra, rb)}");
tb.send("x") catch {};
println(wait(ra, rb));
ta.close();
println(now(ra));
// Output:
// late
// nothing sent full a1
// bx
// none
```

### R0964 What an arm of `select` waits for `fe60d416`

```tsootr compile_fail E0904
val x = select { v = 5 => v };
```

```tsootr compile_fail E0904
select { }
```

```tsootr compile_fail E0904
val x = select { default => 1, default => 2 };
```

Shown by the tests of R0963.

### R0965 A `send` in `select` deals with its error `a9fb05ec`

```tsootr compile_fail E0701
val (tx, rx) = channel<Int>(capacity: 1);
select { _ = tx.send(1) => {} }
```

### R0966 `after` requires `Clock` `6a5ff943`

```tsootr compile_fail E1001
fn f(rx: Receiver<Int>) -> Int => select { _ = rx.recv() => 1, after(1ms) => 2 };
```

### R0967 `select` evaluates each part once `633c36a3`

```tsootr
struct D(Int);
impl Drop for D with Stdio { fn drop(mut self) -> () { print("drop{self.0} "); } }
fn show<T>(s: Str, own x: T) -> T with Stdio { print("{s} "); x }
val (ta, ra) = channel<D>(capacity: 0); val (tb, rb) = channel<Int>(capacity: 1);
tb.send(4) catch {};
select {
    _ = show("a", ta.copy()).send(show("value", D(1))) catch {} => println("sent"),
    v = rb.recv() => println("got {v ?? 0}"),
    after(show("time", 10s)) => println("late"),
}
// Output:
// a value time got 4
// drop1 
```

```tsootr compile_fail E0301
struct F { n: Int }
val (tx, rx) = channel<F>(capacity: 1);
val f = F { n: 1 };
select { _ = tx.send(f) catch {} => {}, default => println(f.n) }
```

### R0977 The pattern in an arm of `select` always matches `6dfa4c51`

```tsootr compile_fail E0208
val (tx, rx) = channel<Int>(capacity: 1);
val x = select { some(n) = rx.recv() => n };
```

### R0978 The arms of a `select` have one type `f5fab966`

```tsootr compile_fail E0201
val (tx, rx) = channel<Int>(capacity: 1);
val x = select { n = rx.recv() => 1, default => "a" };
```

## Parallel loops

### R0968 `parallel for` runs its iterations as tasks `20bdc28b`

```tsootr
import std/sync.{Atomic};
@derive(Error, Debug) @{ msg: "e" } struct A {}
val n = Atomic.new(0);
parallel for i in 0..10 { if i % 2 == 0 { return; } n.add(i); }
println(n.load());
fn f() -> () fails A { parallel for i in 0..4 { if i == 2 { fail A {}; } } }
println(Result.of(fn() => f()).is_err());
// Output:
// 25
// true
```

### R0969 An iteration is like the body of a task `c675f27b`

```tsootr compile_fail E0207
parallel for i in 0..3 { if i == 1 { break; } }
```

```tsootr compile_fail E0207
parallel for i in 0..3 { if i == 1 { continue; } }
```

Shown by the tests of R0968.

### R0970 What a parallel loop uses is `Send` `c13aaf7e`

```tsootr compile_fail E0902
val r = SharedPtr.new(1);
parallel for i in 0..3 { _ = r.count(); }
```

### R0971 An iteration changes only its own item `57fc580f`

```tsootr
val k = 10;
mut out = [0; 4]; mut xs = [1, 2, 3]; mut ys = [0, 0, 0];
parallel for i in 0..4 { out[i] = i * k; }
parallel for mut x in xs { x += k; }
parallel for (i, x) in xs.enumerate() { ys[i] = x * 2; }
println("{out} {xs} {ys}");
// Output: [0, 10, 20, 30] [11, 12, 13] [22, 24, 26]
```

```tsootr compile_fail E0901
mut n = 0;
parallel for i in 0..4 { n += i; }
```

```tsootr compile_fail E0901
mut out = [0; 4];
parallel for i in 0..4 { out[0] = i; }
```

```tsootr compile_fail E0901
mut out = [0; 4];
parallel for x in [1, 2] { out[x] = 1; }
```

### R0972 A loop that changes `out[i]` uses `out` for nothing else `53eb90f2`

```tsootr compile_fail E0901
mut out = [0; 4];
parallel for i in 0..3 { out[i] = out[i + 1]; }
```

### R0973 `chunk` and `workers` don't change the result `afcf0b26`

```tsootr
mut a = [0; 20]; mut b = [0; 20]; mut c = [0; 20];
parallel for i in 0..20 { a[i] = i * i; }
parallel(chunk: 7) for i in 0..20 { b[i] = i * i; }
parallel(chunk: 3, workers: 2) for i in 0..20 { c[i] = i * i; }
println("{a == b} {b == c}");
// Output: true true
```

```tsootr compile_fail E0203
parallel(chunk: 1, chunk: 2) for i in 0..3 { }
```

```tsootr
mut d = [0; 5];
parallel(chunk: 0, workers: -1) for i in 0..5 { d[i] = i; }
println(d);
// Output: [0, 1, 2, 3, 4]
```

## Shared values

### R0974 Tasks share a value through a `SyncSharedPtr` `871847d2`

```tsootr compile_fail E0120
val a = SyncSharedPtr.new([1]);
a.push(2);
```

Shown by the tests of R0975.

### R0975 A shared value is changed through a lock or an `Atomic` `de163973`

```tsootr
import std/sync.{Atomic, Mutex};
val list = SyncSharedPtr.new(Mutex.new([0])); val n = SyncSharedPtr.new(Atomic.new(0));
scope { for i in 1..4 { spawn { list.lock(fn(mut l) { l.push(i); }); n.add(i); }; } }
println("{list.lock(fn(l) => l.len())} {n.load()}");
// Output: 4 6
```

### R0976 A lock is held for one call `67d0476b`

```tsootr
import std/sync.{Mutex};
val m = Mutex.new(1);
val was = m.lock(fn(mut n) { n += 1; n * 10 });
val inside = m.lock(fn(n) => m.try_lock(fn(k) => k) is none);
println("{was} {inside} {m.try_lock(fn(k) => k) ?? 0}");
// Output: 20 true 2
```
