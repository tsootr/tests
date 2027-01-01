# Tests for the rules of [capabilities.md](https://github.com/tsootr/reference/blob/main/capabilities.md)

## Declaring a capability

### 1. A capability is a trait declared with capability trait Name { … }. `930f5609`

```tsootr
capability trait Greeter { fn name(self) -> Str; fn greet(self) -> Str => "hello {self.name()}"; }
struct Ada {}
impl Greeter for Ada { fn name(self) -> Str => "Ada"; }
fn hello() -> Str with Greeter => Greeter.greet();
println(using Greeter = Ada {} { hello() });
// Output: hello Ada
```

```tsootr compile_fail E0124
trait Plain2 { fn name(self) -> Str; }
fn hello() -> () with Plain2 {}
```

```tsootr compile_fail E0124
trait Plain2 { fn name(self) -> Str; }
struct N {}
impl Plain2 for N { fn name(self) -> Str => "n"; }
using Plain2 = N {} {}
```

```tsootr compile_fail E0124
trait Plain2 { fn name(self) -> Str; }
struct N {}
impl Drop for N with Plain2 { fn drop(mut self) -> () {} }
```

```tsootr compile_fail E0605
capability trait Greeter { fn name(self) -> Str; }
struct Ada {}
impl Greeter for Ada {}
```

### 2. Inside code that holds capability C, the name C denotes the implementation currently … `67281381`

```tsootr
capability trait Num { fn get(self) -> Int; }
struct N { n: Int }
impl Num for N { fn get(self) -> Int => self.n; }
fn get() -> Int with Num => Num.get();
using Num = N { n: 1 } { println(Num.get()); using Num = N { n: 2 } { println(get()); } }
// Output:
// 1
// 2
```

```tsootr compile_fail E1001
capability trait Num { fn get(self) -> Int; }
fn get() -> Int => Num.get();
```

### 3. Std stands for every standard capability: Clock, Net, Fs, Env, Rand, Log, Stdio, Process, … `c80c38ac`

```tsootr
fn all() -> () with Std { println(fs.exists("no/such/file")); println(env.var("NO_SUCH_VARIABLE_1") is none); }
fn named() -> () with Clock, Net, Fs, Env, Rand, Log, Stdio, Process, Metrics {}
fn one() -> () with Std { println("all"); all(); named(); }
one();
// Output:
// all
// false
// true
```

## Requiring capabilities

### 1. A function or method that calls code requiring capability C declares with C in its … `ce840778`

```tsootr
capability trait Num { fn get(self) -> Int; }
struct N { n: Int }
impl Num for N { fn get(self) -> Int => self.n; }
struct P {}
impl P { fn a(self) -> Int with Num => Num.get(); fn b(self) -> Int { using Num = N { n: 4 } { self.a() } } }
println(P {}.b());
// Output: 4
```

```tsootr compile_fail E1001
fn a() -> () with Stdio { println("a"); }
fn b() -> () { a(); }
```

```tsootr compile_fail E1001
struct P {}
impl P { fn a(self) -> () { println("a"); } }
```

### 2. The check is transitive: a function requires every capability required by the functions … `1191aa09`

```tsootr
capability trait Num { fn get(self) -> Int; }
capability trait Other { fn get(self) -> Int; }
struct N { n: Int }
impl Num for N { fn get(self) -> Int => self.n; }
impl Other for N { fn get(self) -> Int => self.n * 10; }
fn a() -> Int with Num, Other => Num.get() + Other.get();
fn b() -> Int with Other { using Num = N { n: 1 } { a() } }
println(using Other = N { n: 2 } { b() });
// Output: 21
```

```tsootr compile_fail E1001
capability trait Num { fn get(self) -> Int; }
fn a() -> Int with Num => Num.get();
fn b() -> Int with Num => a();
fn c() -> Int => b();
```

### 3. A function without a with clause requires no capability. `304d68d7`

```tsootr
fn show(f: fn() -> ()) -> () { f(); }
show(fn() { println("through a value"); });
// Output: through a value
```

```tsootr compile_fail E1001
fn f() -> Bool => fs.exists("a");
```

```tsootr compile_fail E1001
fn f() -> Bool => env.var("A") is none;
```

```tsootr compile_fail E1001
fn f() -> () { sleep(1ms); }
```

### 4. The lowercase module aliases fs, net, env, rand and log are part of the prelude: every … `76760dd5`

```tsootr
fn f() -> Bool with Fs => fs.exists("no/such/file") || Fs.exists("no/such/file");
println(f());
// Output: false
```

## Providing capabilities

### 1. using C = expr { block } runs block with expr as the implementation of C. `8002cf34`

```tsootr
capability trait A { fn a(self) -> Int; }
capability trait B { fn b(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
impl B for N { fn b(self) -> Int => self.n; }
println(using A = N { n: 1 }, B = N { n: 2 } { A.a() * 10 + B.b() });
// Output: 12
```

```tsootr compile_fail E0604
capability trait A { fn a(self) -> Int; }
using A = 3 {}
```

```tsootr compile_fail E0124
using Nothing = 3 {}
```

```tsootr compile_fail E0124
using Std = 3 {}
```

### 2. Inside the block, every call made, directly or indirectly, sees the new implementation, … `30e03b30`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
fn deep(n: Int) -> Int with A => if n == 0 { A.a() } else { deep(n - 1) };
fn inner() -> Int with A { using A = N { n: 7 } { deep(3) } }
using A = N { n: 1 } { println("{deep(3)} {inner()} {deep(0)}"); }
// Output: 1 7 1
```

### 3. expr may use the implementation that was current before the block, which lets a using … `1569e20f`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
struct More { of: A }
impl A for More { fn a(self) -> Int => self.of.a() + 1; }
fn wrapped() -> Int with A { val now = A.a(); using A = N { n: now * 2 } { A.a() } }
using A = N { n: 4 } { println(wrapped()); using A = N { n: A.a() + 1 } { println(A.a()); } }
// Output:
// 8
// 5
```

### 4. When expr names a variable, the block uses the variable itself, which stays usable after … `35c1834d`

```tsootr
import std/sync.{Atomic};
capability trait A { fn a(self) -> Int; }
struct N { n: Atomic<Int> }
impl A for N { fn a(self) -> Int { self.n.store(self.n.load() + 1); self.n.load() } }
fn keep(own n: N) -> fn() -> Int { using A = n { fn() => A.a() } }
fn main() -> () {
    val n = N { n: Atomic.new(0) };
    using A = n { val _ = A.a(); val _ = A.a(); }
    println(n.n.load());
    val f = keep(N { n: Atomic.new(5) });
    println("{f()} {f()}");
}
// Output:
// 2
// 6 7
```

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: List<Int> }
impl A for N { fn a(self) -> Int => self.n.len(); }
fn moved(own n: N) -> () { val f = using A = n { fn() => A.a() }; val m = n; assert(f() + m.n.len() >= 0); }
struct M { n: Int }
impl A for M { fn a(self) -> Int => self.n; }
fn copied(own n: M) -> Int { val f = using A = n { fn() => A.a() }; val m = n; f() + m.n }
test "moved" {
    expect_panics(fn() { moved(N { n: [1] }); });
    expect_eq(copied(M { n: 2 }), 4);
}
```

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`: the variable, with `using_and_moves.tsr`.

### 5. When expr names a value that the function only borrows, such as a parameter that isn't … `6b1416c2`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: List<Int> }
impl A for N { fn a(self) -> Int => self.n.len(); }
fn used(n: N) -> Int { using A = n { A.a() } }
fn kept(n: N) -> fn() -> Int { using A = n { fn() => A.a() } }
fn owned(own n: N) -> fn() -> Int { using A = n { fn() => A.a() } }
test "borrowed" {
    expect_eq(used(N { n: [1] }), 1);
    expect_eq(owned(N { n: [1, 2] })(), 2);
    expect_panics(fn() { val n = N { n: [1] }; val _ = kept(n); });
}
```

Tested by `borrowed_implementation_with_tasks` in `bootstrap/crates/link/tests/programs.rs`: while other tasks run.

## Implementations that need capabilities

### 1. impl Trait for T with C, D { … } lets the methods of the block that take self use C and D. `64821149`

```tsootr
trait Say { fn say(self) -> (); }
struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () { println(self.n); } }
fn call(p: P) -> () { p.say(); }
call(P { n: 3 });
// Output: 3
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); fn make() -> (); }
struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () {} fn make() -> () { println(1); } }
```

### 2. Creating a value of T requires every capability named by the impl blocks of T (E1001). `779fd41f`

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
fn f() -> P => P { n: 1 };
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
struct P(Int);
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
fn f() -> P => P(1);
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
struct P;
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
fn f() -> P => P;
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
variant E { A, B(Int) }
impl Say for E with Stdio { fn say(self) -> () { println(1); } }
fn f() -> E => E.A;
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
variant E { A, B(Int) }
impl Say for E with Stdio { fn say(self) -> () { println(1); } }
fn f() -> E => .B(2);
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
struct P(Int);
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
fn f() -> List<P> => [1].map(P);
```

### 3. The value keeps the implementations that are current where it is created. `9452ecf5`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: List<Int> }
impl A for N { fn a(self) -> Int => self.n.len(); }
trait Get { fn get(self) -> Int; fn end(own self) -> Int; }
struct P {}
impl Get for P with A { fn get(self) -> Int => A.a(); fn end(own self) -> Int { val n = A.a(); { val _x = self; } n + A.a() } }
val p = using A = N { n: [1, 2] } { P {} };
using A = N { n: [] } { println("{p.get()} {p.end()}"); }
// Output: 2 4
```

### 4. .copy() gives the copy the same implementations. `7eed46e4`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
trait Get { fn get(self) -> Int; }
@derive(Copy) struct P {}
impl Get for P with A { fn get(self) -> Int => A.a(); }
fn moved(own p: P) -> P => p;
fn shown(p: Get) -> Int => p.get();
val p = using A = N { n: 3 } { P {} };
val q = using A = N { n: 9 } { p.copy() };
val r = using A = N { n: 9 } { moved(q) };
val o: Int = scope { val t = spawn r.get(); t.join() };
using A = N { n: 9 } { println("{p.get()} {o} {shown(p)}"); }
// Output: 3 3 3
```

### 5. The clause is allowed only on an impl of a trait, for a struct or an enum declared in the … `02228a90`

```tsootr compile_fail E1002
struct P {}
impl P with Stdio { fn f(self) -> () {} }
```

```tsootr compile_fail E1002
trait Say { fn say(self) -> (); }
impl Say for Int with Stdio { fn say(self) -> () { println(1); } }
```

```tsootr
struct P {}
impl P { fn f(self) -> () with Stdio { println("own"); } }
P {}.f();
// Output: own
```

### 6. A method in a trait's impl can't have a capability in its own with clause that the … `d5135473`

```tsootr compile_fail E0605
trait Say { fn say(self) -> (); }
struct P {}
impl Say for P { fn say(self) -> () with Stdio { println(1); } }
```

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
trait Get { fn get(self) -> Int with A; fn kept(self) -> Int; }
struct P {}
impl Get for P with A { fn get(self) -> Int with A => A.a(); fn kept(self) -> Int => A.a(); }
val p = using A = N { n: 1 } { P {} };
using A = N { n: 2 } { println("{p.get()} {p.kept()}"); }
// Output: 2 1
```

### 7. A value that keeps an implementation can be taken apart: val Job { n, items } = job; moves … `60f8e66f`

```tsootr
capability trait Note { fn put(self, n: Int) -> (); }
struct Loud { name: Str }
impl Note for Loud with Stdio { fn put(self, n: Int) -> () { println("{self.name} {n}"); } }
impl Drop for Loud with Stdio { fn drop(mut self) -> () { println("drop {self.name}"); } }
trait Run { fn run(self) -> (); }
struct Job { n: Int, items: List<Int> }
impl Run for Job with Note { fn run(self) -> () { Note.put(self.n); } }
fn parts() -> List<Int> with Stdio {
    val job = using Note = Loud { name: "a" } { Job { n: 1, items: [2, 3] } };
    job.run();
    val Job { n, items } = job;
    println("apart {n}");
    items
}
println(parts());
// Output:
// a 1
// apart 1
// drop a
// [2, 3]
```

```tsootr compile_fail E0303
struct Job { n: Int, items: List<Int> }
impl Drop for Job with Stdio { fn drop(mut self) -> () { println(self.n); } }
fn parts(own job: Job) -> List<Int> { val Job { n, items } = job; items }
```

### 8. A type whose values keep an implementation isn't Plain (E0609). `b1abc052`

```tsootr compile_fail E0609
trait Say { fn say(self) -> (); }
@derive(Plain) struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
```

## Where capabilities come from

### 1. main holds capabilities with the system implementations: those that its with clause … `0c5ea813`

```tsootr
fn main() -> () {
    println(fs.exists("no/such/file"));
    println(env.var("NO_SUCH_VARIABLE_1") is none);
    sleep(1ms);
}
// Output:
// false
// true
```

### 2. A test holds no capability. `c2a28192`

```tsootr compile_fail E1001
test "a" { println("a"); }
```

```tsootr compile_fail E1003
test "a" with Stdio { println("a"); }
```

```tsootr
@integration
test "real files" with Fs { expect(!fs.exists("no/such/file")); }
```

### 3. A doc test holds the capabilities listed in doc tests. `367cbeb9`

```tsootr
println("printed");
println(env.var("NO_SUCH_VARIABLE_1") is none);
// Output:
// printed
// true
```

### 4. A closure keeps the capabilities available where it is created. `09d13d91`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
fn call(f: fn() -> Int) -> Int => f();
val f = using A = N { n: 1 } { fn() => A.a() };
using A = N { n: 2 } { println("{f()} {call(f)} {call(fn() => A.a())}"); }
// Output: 1 1 2
```

```tsootr
capability trait Kept { fn kept(self) -> Int; }
struct Loud { n: Int }
impl Kept for Loud { fn kept(self) -> Int => self.n; }
impl Drop for Loud with Stdio { fn drop(mut self) -> () { println("drop {self.n}"); } }
struct Later(fn() -> Int);
fn without() -> Later with Stdio { using Kept = Loud { n: 1 } { Later(fn() => 5) } }
fn with_it() -> Later with Stdio { using Kept = Loud { n: 2 } { Later(fn() => Kept.kept()) } }
{ val f = without(); println((f.0)()); }
{ val f = with_it(); println((f.0)()); }
// Output:
// drop 1
// 5
// 2
// drop 2
```

```tsootr compile_fail E1001
fn f() -> fn() -> () => fn() { println("a"); };
```

```tsootr compile_fail E0002
val f = fn() with Stdio => println("a");
```

```tsootr compile_fail E1001
fn log_it(n: Int) -> Int with Stdio { println(n); n }
fn quiet() -> List<Int> => [1, 2].map(log_it);
```

```tsootr compile_fail E1001
fn log_it(n: Int) -> Int with Stdio { println(n); n }
val TABLE: List<fn(Int) -> Int> = [log_it];
fn first() -> Int => TABLE[0](1);
```

```tsootr
fn plus(n: Int) -> Int with A => n + A.a();
val f = using A = N { n: 1 } { plus };
using A = N { n: 5 } { println("{f(1)} {[1, 2].map(plus)}"); }
// Output: 2 [6, 7]
```

### 5. spawn passes the current capabilities to the new task. `a7cf039e`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
val x = using A = N { n: 5 } { scope { val t = spawn A.a(); t.join() } };
println(x);
// Output: 5
```

```tsootr compile_fail E1001
fn f() -> () { scope { spawn println("a"); } }
```

## The rights of a program

### 1. fn main() -> () with Stdio, Fs holds Stdio and Fs, and no others. `f5a897c9`

```tsootr
fn main() -> () with Stdio, Fs { println(fs.exists("no/such/file")); }
// Output: false
```

```tsootr compile_fail E1001
fn main() -> () with Fs { println(1); }
```

```tsootr
import std/testing.{MapEnv};
fn main() -> () with Stdio {
    using Env = MapEnv.new([:]) { println(env.args().len()); }
}
// Output: 0
```

```tsootr
fn main() -> () with Std { println(env.var("NO_SUCH_VARIABLE_1") is none); }
// Output: true
```

### 2. The clause names standard capabilities only (E0125). `78f27f90`

```tsootr compile_fail E0125
capability trait Db { fn n(self) -> Int; }
fn main() -> () with Db { _ = Db.n(); }
```

### 3. A call of main requires the capabilities that main holds (E1001), and so does using it as … `3342a906`

```tsootr compile_fail E1001
fn again() -> () { main(); }
fn main() -> () with Stdio { println(1); }
```

```tsootr compile_fail E1001
fn value() -> fn() -> () => main;
fn main() -> () with Stdio { println(1); }
```

Tested by `names_the_system` in `bootstrap/crates/types/tests/caps.rs`.

### 4. The system implementations are SystemClock, SystemNet, SystemFs, SystemEnv, SystemRand, … `25342c89`

```tsootr compile_fail E1001
import std/fs.{SystemFs};
fn real() -> SystemFs with Fs => SystemFs;
fn main() -> () { _ = real(); }
```

```tsootr
import std/io.{SystemStdio};
fn say(to: SystemStdio) -> () { using Stdio = to { println("said"); } }
fn main() -> () with Stdio { say(SystemStdio); }
// Output: said
```

Tested by `names_the_system` in `bootstrap/crates/types/tests/caps.rs`.

### 5. Every test can name SystemClock, and so can every function in a file named *_test.tsr or … `0434f787`

Tested by `names_the_system` in `bootstrap/crates/types/tests/caps.rs`.

### 6. A target can lack a capability. `6fdc7d28`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`, `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 7. The arguments of main, the report of a panic and the error of a main that fails need no … `2f153ae4`

```tsootr
fn main(args: List<Str>) -> () with Stdio { println(args.len()); }
// Output: 0
```

Tested by `arguments_environment_and_exit` in `bootstrap/crates/driver/tests/cli.rs`.

### 8. System code and functions of C can reach the system without a capability. `4e6a5d3a`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 9. The capabilities are checked during compilation only. `4bf1a1b8`

Not testable: it says what the system doesn't do.

## Performance

### 1. A capability is passed implicitly, without a visible parameter. `b42c1909`

```tsootr
capability trait A { fn a(self) -> Int; }
fn plain(f: fn() -> Int) -> Int => f();
fn needs() -> Int with A => A.a();
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
println(using A = N { n: 5 } { plain(fn() => needs()) });
// Output: 5
```

### 2. When a single implementation is known for a call tree, release builds call it directly. `ca042cba`

Planned: release builds come with the optimiser, stage O of the [plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/plans/core-self-hosting-os.md).
