# Tests for the rules of [concurrency.md](https://github.com/tsootr/reference/blob/main/concurrency.md)

## Tasks and scopes

### 1. spawn expr and spawn { block } start a task and have the type Task<T, E>, where T is the … `b69f3f7b`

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

```tsootr
fn arg() -> Int { panic("in the task") }
fn take(n: Int) -> Int => n;
val r = isolate(fn() { scope { val t = spawn take(arg()); println("started"); t.join() } });
println(r.is_err());
// Output:
// started
// true
```

### 2. spawn is written inside a scope { … } block, or as s.spawn … where s is a Spawner … `49123be6`

```tsootr compile_fail E0903
fn main() -> () { val t = spawn 1; }
```

```tsootr compile_fail E0903
fn f() -> () { _ = spawn { 1 }; }
```

```tsootr
fn start(s: Spawner) -> () with Stdio { s.spawn { println("from a function"); }; }
scope as s { start(s); }
// Output: from a function
```

### 3. scope as s { … } names the scope's Spawner. `41d31e25`

```tsootr
fn start(s: Spawner, n: SyncSharedPtr<List<Int>>) -> Int { val t = s.spawn { n.len() }; t.join() }
println(scope as s { start(s, SyncSharedPtr.new([1, 2])) });
// Output: 2
```

```tsootr compile_fail E0903
struct Keep { s: Spawner }
```

```tsootr compile_fail E0903
fn f() -> () { val x = scope as s { s }; }
```

### 4. A scope is an expression; its value is the value of its block. `06260345`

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

### 5. task.join() waits for the task and returns its result, failing with its error set E. `d0840132`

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

### 6. A Task handle is second-class: it can't leave the scope it was started in. `2276247b`

```tsootr
import std/sync.{Atomic};
val n = Atomic.new(0);
scope { val t = spawn { sleep(2ms); n.add(1) }; }
println(n.load());
// Output: 1
```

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

### 7. The body of a task is a body of its own, like that of a closure: try and return in it end … `bb91e234`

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

```tsootr compile_fail E0207
for i in 0..3 { scope { spawn { break; }; } }
```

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

### 8. A scope that is left by an error or a panic of its own block cancels its tasks and waits … `4b50e907`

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

### 9. When every task waits for another one, and none of them waits for a time or for input or … `baccf24b`

Tested by `deadlocks` in `bootstrap/crates/comptime/tests/tasks.rs`.

## Captures

### 1. A task body captures the variables declared outside its scope that it uses: by shared … `58c72e2c`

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

### 2. A variable declared inside the scope may end before the task does, so a task never … `2ef39e15`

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

### 3. A task started with s.spawn outlives the function that starts it, so rule 2 holds for … `f661feca`

```tsootr
fn start(s: Spawner, own xs: List<Int>, n: Int) -> () with Stdio { s.spawn { println("{xs.len() + n}"); }; }
scope as s { start(s, [1, 2], 3); }
// Output: 5
```

```tsootr compile_fail E0303
fn start(s: Spawner, xs: List<Int>) -> () with Stdio { s.spawn { println("{xs.len()}"); }; }
```

### 4. A task can't change its copy of a value that is copied implicitly, because nobody would … `8afdd843`

```tsootr compile_fail E0305
scope { mut n = 1; spawn { n += 1; }; }
```

### 5. A Task or a Spawner is captured only by a task of the same scope, or of a scope inside it. `5ee11af0`

```tsootr
val r = scope { val a = spawn { 2 }; val b = spawn { a.join() * 5 }; b.join() };
println(r);
// Output: 10
```

```tsootr compile_fail E0903
fn f(s: Spawner) -> () { scope { val t = spawn { 1 }; s.spawn { _ = t.join(); }; } }
```

### 6. While a scope runs, a variable borrowed exclusively by a task isn't used by any other … `c05ed38e`

```tsootr compile_fail E0901
mut n = 0;
scope { spawn { n += 1; }; spawn { n += 1; }; }
```

```tsootr compile_fail E0901
mut xs = [0];
scope { for i in 0..3 { spawn { xs.push(i); }; } }
```

```tsootr compile_fail E0310
mut xs = [0];
scope { spawn { xs.push(1); }; println(xs.len()); }
```

```tsootr
mut ls = [[1], [2]];
scope { for mut l in ls { spawn { l.push(0); }; } }
println(ls);
// Output: [[1, 0], [2, 0]]
```

### 7. While a scope runs, a variable borrowed by a task isn't mutated by anyone. `4ca08f71`

```tsootr compile_fail E0310
mut xs = [0];
scope { spawn { _ = xs.len(); }; xs.push(1); }
```

```tsootr compile_fail E0901
mut xs = [0];
scope { spawn { _ = xs.len(); }; spawn { xs.push(1); }; }
```

## `Send`

### 1. A value that crosses into another task (captured by a task, passed to a function started … `8727fe5f`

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

### 2. Every type is Send except Rc<T>, Weak<T>, Cell<T>, and the types that contain one of them. `6085dbac`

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

### 3. Send is determined by the compiler from the fields; it can't be implemented by hand. `6ff7951b`

```tsootr compile_fail E0609
struct P { r: SharedPtr<Int> }
impl Send for P {}
```

### 4. A type parameter is Send only with the bound T: Send. `7bb34cfa`

```tsootr
fn run<T: Send>(own x: T) -> T => scope { val t = spawn { x }; t.join() };
println(run("a"));
// Output: a
```

```tsootr compile_fail E0902
fn run<T>(own x: T) -> T => scope { val t = spawn { x }; t.join() };
```

### 5. A function type is Send. `7327803f`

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

### 6. A default or mut parameter of a function type may have been given such a closure, so it … `12f157d1`

```tsootr
fn run(own f: fn() -> Int) -> Int => scope { val t = spawn { f() }; t.join() };
println(run(fn() => 4));
// Output: 4
```

```tsootr compile_fail E0902
fn run(f: fn() -> Int) -> Int => scope { val t = spawn { f() }; t.join() };
```

### 7. The type of a trait such as Shape used as a type doesn't say what is inside, so such a … `b26ef89e`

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

```tsootr compile_fail E0902
@derive(Error, Debug) @{ msg: "a" } struct A { r: SharedPtr<Int> }
fn f() -> () fails Error { fail A { r: SharedPtr.new(1) }; }
```

## Failure and cancellation

### 1. A task is *surely joined* when the block of its scope calls join() on it in a statement … `69c2b1d3`

```tsootr
@derive(Error, Debug) @{ msg: "a" } struct A {}
fn bad() -> Int fails A { fail A {}; }
fn sure() -> Int => scope { val t = spawn bad(); t.join() catch 7 };
println(sure());
// Output: 7
```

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

### 2. The errors of any other task belong to its scope: a scope can fail with them, as if try … `51ea121b`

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

### 3. A task started with a Spawner that the function received as a parameter handles its … `339f296f`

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

### 4. When every task has ended, the scope re-raises the first failure: a panic continues … `a3967b04`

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

### 5. A cancelled task stops at its next *suspension point*: an input or output operation, … `a5dcc23d`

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

### 6. When a task is cancelled during an input or output operation, a read that waits for data … `09c97293`

Tested by `cancelled` in `bootstrap/crates/driver/tests/network.rs`.

### 7. task.cancel() cancels one task. `9f6e20e4`

```tsootr
scope { val t = spawn { sleep(10s); println("never"); }; t.cancel(); }
println("on");
// Output: on
```

```tsootr compile_fail E0301
scope { val t = spawn { sleep(1ms); }; t.cancel(); t.join(); }
```

### 8. catch doesn't stop a panic. `e5ffc391`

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

## Timeouts and races

### 1. timeout(d) { block } is a scope with a deadline. `6978147e`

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

```tsootr compile_fail E1001
fn f() -> Int => timeout(1ms) { 5 } catch { TimedOut => 0 };
fn main() -> () { println(f()); }
```

### 2. A deadline nested in another can't end later than the outer one. `136a72c8`

```tsootr
fn f() -> Str with Clock {
    timeout(5ms) {
        timeout(10s) { sleep(20s); "slept" } catch { TimedOut => "inner" }
    } catch { TimedOut => "outer" }
}
println(f());
// Output: outer
```

### 3. race { spawn a; spawn b } returns the first successful result and cancels the other tasks. `04a31a37`

```tsootr
@derive(Error, Debug) @{ msg: "e{n}" } struct A { n: Int }
fn late(n: Int, d: Duration) -> Int fails A with Clock { sleep(d); if n < 0 { fail A { n }; } n }
fn f(a: Int, b: Int) -> Int fails A with Clock => try race { spawn late(a, 1ms); spawn late(b, 100ms) };
println("{f(1, 2) catch 0} {f(-1, 2) catch 0} {f(-1, -2) catch { e => e.n * 10 }}");
// Output: 1 2 -10
```

```tsootr compile_fail E0904
val x = race { spawn { 1 }; println("x"); };
```

```tsootr compile_fail E0201
val x = race { spawn { 1 }; spawn { "a" } };
```

## Channels

### 1. channel<T>(capacity: n) returns a (Sender<T>, Receiver<T>) pair. `ec82b496`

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

### 2. tx.send(x) waits while the channel is full and fails with Closed when the receiver is … `3d34b9a1`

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

```tsootr compile_fail E0701
val (tx, rx) = channel<Int>(capacity: 1);
tx.send(1);
```

### 3. rx.recv() returns Option<T>; it is none once the channel is closed and empty. `354067c5`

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

### 4. Sender implements Copy; Receiver doesn't. `0e2ac412`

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

```tsootr compile_fail E0604
fn dup<T: Copy>(x: T) -> T => x.copy();
val (tx, rx) = channel<Int>(capacity: 4);
val r = dup(rx);
```

### 5. select { pattern = op => expr, … } waits for the first ready operation among its arms and … `4b0b5b0d`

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

```tsootr compile_fail E0904
val x = select { v = 5 => v };
```

```tsootr compile_fail E0701
val (tx, rx) = channel<Int>(capacity: 1);
select { _ = tx.send(1) => {} }
```

```tsootr compile_fail E1001
fn f(rx: Receiver<Int>) -> Int => select { _ = rx.recv() => 1, after(1ms) => 2 };
```

### 6. The channels, the values to send and the durations of a select are evaluated once, in … `74243515`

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

## Parallel loops

### 1. parallel for pattern in expr { body } runs the iterations as concurrent tasks and ends … `07223018`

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

```tsootr compile_fail E0207
parallel for i in 0..3 { if i == 1 { break; } }
```

```tsootr compile_fail E0207
parallel for i in 0..3 { if i == 1 { continue; } }
```

```tsootr compile_fail E0902
val r = SharedPtr.new(1);
parallel for i in 0..3 { _ = r.count(); }
```

### 2. In the body, values from outside the loop are read through shared borrows. `70c0b82b`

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
parallel for i in 0..3 { out[i] = out[i + 1]; }
```

### 3. parallel(chunk: n, workers: n) for … sets how many iterations a worker takes at a time, … `a2066b51`

```tsootr
mut a = [0; 20]; mut b = [0; 20]; mut c = [0; 20];
parallel for i in 0..20 { a[i] = i * i; }
parallel(chunk: 7) for i in 0..20 { b[i] = i * i; }
parallel(chunk: 3, workers: 2) for i in 0..20 { c[i] = i * i; }
println("{a == b} {b == c}");
// Output: true true
```

## Shared state

### 1. A value is shared between tasks through Arc<T>. `03fc8aec`

```tsootr
import std/sync.{Atomic, Mutex};
val list = SyncSharedPtr.new(Mutex.new([0])); val n = SyncSharedPtr.new(Atomic.new(0));
scope { for i in 1..4 { spawn { list.lock(fn(mut l) { l.push(i); }); n.add(i); }; } }
println("{list.lock(fn(l) => l.len())} {n.load()}");
// Output: 4 6
```

```tsootr compile_fail E0120
val a = SyncSharedPtr.new([1]);
a.push(2);
```

### 2. The locking types take a closure: the lock is held for the call only. `b148576a`

```tsootr
import std/sync.{Mutex};
val m = Mutex.new(1);
val was = m.lock(fn(mut n) { n += 1; n * 10 });
val inside = m.lock(fn(n) => m.try_lock(fn(k) => k) is none);
println("{was} {inside} {m.try_lock(fn(k) => k) ?? 0}");
// Output: 20 true 2
```
