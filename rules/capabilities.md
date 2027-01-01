# Tests for the rules about [capabilities](https://github.com/tsootr/lang/blob/main/docs/rules/10-capabilities.md)

The rules `R10xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Declaring

### R1001 A capability is a trait with `capability` before it `4e1f58ac`

```tsootr
capability trait Greeter { fn name(self) -> Str; fn greet(self) -> Str => "hello {self.name()}"; }
struct Ada {}
impl Greeter for Ada { fn name(self) -> Str => "Ada"; }
fn hello() -> Str with Greeter => Greeter.greet();
println(using Greeter = Ada {} { hello() });
// Output: hello Ada
```

```tsootr compile_fail E0605
capability trait Greeter { fn name(self) -> Str; }
struct Ada {}
impl Greeter for Ada {}
```

```tsootr compile_fail E1002
capability trait Store<T> { fn get(self) -> T; }
```

```tsootr compile_fail E1002
capability trait Store { type Item; fn get(self) -> Self.Item; }
```

### R1002 The name of a capability stands for its implementation `ef2b7c15`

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

```tsootr compile_fail E0608
capability trait Num { fn get<T: Show>(self, x: T) -> Int; }
fn f() -> Int with Num => Num.get(1);
```

```tsootr compile_fail E0608
capability trait Num { fn same(self, other: Self) -> Bool; }
fn f(n: Num) -> Bool with Num => Num.same(n);
```

### R1003 Only a capability can be required or provided `9533a627`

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

```tsootr compile_fail E0124
using Nothing = 3 {}
```

```tsootr compile_fail E0124
fn f() -> () with Nowhere {}
```

### R1004 `Std` stands for every standard capability `ac0047e9`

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

```tsootr
import std/os;
import std/os.{Command, ProcessError};
fn starts() -> Int fails ProcessError with os.Programs => try Command.new("true").status();
fn any() -> Int fails ProcessError with Std => try starts();
```

```tsootr compile_fail E1001
import std/os.{Command, ProcessError};
fn starts() -> Int fails ProcessError with Process => try Command.new("true").status();
```

```tsootr compile_fail E0124
fn f() -> () with Programs {}
```

### R1005 `Gpu`, `Log` and `Metrics` aren't finished `31799573`

Planned.

### R1049 Tasks can share what a capability stands for `066b1666`

```tsootr compile_fail E0604
capability trait Num { fn get(self) -> Int; }
struct N { n: SharedPtr<Int> }
impl Num for N { fn get(self) -> Int => self.n.count(); }
```

```tsootr compile_fail E0604
capability trait Num { fn get(self) -> Int; }
struct N { n: CheckedPtr<Int> }
impl Num for N { fn get(self) -> Int => self.n.read(fn(n) => n); }
```

```tsootr compile_fail E1002
capability trait Num { fn next(mut self) -> Int; }
```

```tsootr
import std/sync.{Atomic};
capability trait Ids { fn next(self) -> Int; }
struct Counter { n: Atomic<Int> }
impl Ids for Counter {
    fn next(self) -> Int {
        loop {
            val n = self.n.load();
            if self.n.compare_swap(n, n + 1) is ok(_) { break n; }
        }
    }
}
fn shared(own ids: Ids) -> Int {
    using Ids = ids {
        scope {
            val a = spawn { for _ in 0..100 { _ = Ids.next(); } };
            for _ in 0..100 { _ = Ids.next(); }
            a.join();
        }
        Ids.next()
    }
}
println(shared(Counter { n: Atomic.new(0) }));
// Output: 200
```

## Requiring

### R1006 A function names the capabilities that it requires `67bca65d`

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

```tsootr
capability trait First { fn get(self) -> Int; }
capability trait Other { fn get(self) -> Int; }
struct Two { n: Int }
impl First for Two { fn get(self) -> Int => self.n; }
impl Other for Two { fn get(self) -> Int => self.n * 10; }
fn a() -> Int with First, Other => First.get() + Other.get();
fn b() -> Int with Other { using First = Two { n: 1 } { a() } }
println(using Other = Two { n: 2 } { b() });
// Output: 21
```

```tsootr compile_fail E1001
capability trait Num { fn get(self) -> Int; }
fn a() -> Int with Num => Num.get();
fn b() -> Int with Num => a();
fn c() -> Int => b();
```

```tsootr compile_fail E0203
fn f() -> () with Stdio, Stdio {}
```

```tsootr
fn all_and_one() -> () with Std, Stdio { println("all"); }
all_and_one();
// Output: all
```

### R1007 A function without `with` requires nothing `05f050da`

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

### R1008 `fs`, `net`, `env`, `rand` and `log` use their capability `8aeaa5b9`

```tsootr
fn f() -> Bool with Fs => fs.exists("no/such/file") || Fs.exists("no/such/file");
println(f());
// Output: false
```

## Providing

### R1009 `using` provides an implementation for a block `3d5e09e7`

```tsootr
capability trait A { fn a(self) -> Int; }
capability trait B { fn b(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
impl B for N { fn b(self) -> Int => self.n; }
println(using A = N { n: 1 }, B = N { n: 2 } { A.a() * 10 + B.b() });
// Output: 12
```

Shown by the tests of R1006.

```tsootr compile_fail E0203
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
fn f() -> Int => using A = N { n: 1 }, A = N { n: 2 } { A.a() };
```

### R1010 What `using` provides implements the capability `2b50bca6`

```tsootr compile_fail E0604
capability trait A { fn a(self) -> Int; }
using A = 3 {}
```

### R1011 `Std` can't be provided `5adb1810`

```tsootr compile_fail E0124
using Std = 3 {}
```

### R1012 The innermost `using` counts `369b5f9a`

```tsootr
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
fn deep(n: Int) -> Int with A => if n == 0 { A.a() } else { deep(n - 1) };
fn inner() -> Int with A { using A = N { n: 7 } { deep(3) } }
using A = N { n: 1 } { println("{deep(3)} {inner()} {deep(0)}"); }
// Output: 1 7 1
```

### R1013 The new implementation can use the old one `cdaebde3`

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

### R1014 `using` with a variable uses the variable itself `17e7a6aa`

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

### R1015 What keeps an implementation keeps its value alive `c093de82`

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`: the variable, with `using_and_moves.tsr`.

Shown by the tests of R1014.

### R1016 A variable that is kept can't be moved out `a401f17b`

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

### R1017 A value with nothing to clean up is copied for the block `abbb1a9f`

Shown by the tests of R1016.

### R1018 A borrowed implementation can't be kept `912cd757`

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

```tsootr
capability trait Length { fn a(self) -> Int; }
struct Items { n: List<Int> }
impl Length for Items { fn a(self) -> Int => self.n.len(); }
struct Part { n: Items }
fn part(own p: Part) -> fn() -> Int { using Length = p.n { fn() => Length.a() } }
println(isolate(fn() { _ = part(Part { n: Items { n: [1] } }); }).is_err());
// Output: true
```

### R1019 With other tasks, this panic ends the program `51e26c8d`

Tested by `borrowed_implementation_with_tasks` in `bootstrap/crates/link/tests/programs.rs`: while other tasks run.

## Implementations with capabilities

### R1020 An `impl` can name the capabilities of its methods `0804bf7c`

```tsootr
trait Say { fn say(self) -> (); }
struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () { println(self.n); } }
fn call(p: P) -> () { p.say(); }
call(P { n: 3 });
// Output: 3
```

```tsootr
struct Temp { name: Str }
impl Drop for Temp with Stdio { fn drop(mut self) -> () { println("end {self.name}"); } }
{ val _t = Temp { name: "a" }; println("in"); }
// Output:
// in
// end a
```

```tsootr compile_fail E1001
struct Temp { name: Str }
impl Drop for Temp { fn drop(mut self) -> () { println("end {self.name}"); } }
```

### R1021 A function without `self` can't use them `6ea71712`

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); fn make() -> (); }
struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () {} fn make() -> () { println(1); } }
```

### R1022 Making such a value requires the capabilities `d7727d46`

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
enum E { A, B(Int) }
impl Say for E with Stdio { fn say(self) -> () { println(1); } }
fn f() -> E => E.A;
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
enum E { A, B(Int) }
impl Say for E with Stdio { fn say(self) -> () { println(1); } }
fn f() -> E => .B(2);
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
struct P(Int);
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
fn f() -> () { val make = P; }
```

```tsootr compile_fail E1001
trait Say { fn say(self) -> (); }
@derive(Default) struct P { n: Int }
impl Say for P with Stdio { fn say(self) -> () { println(1); } }
```

### R1023 The value uses the implementations from where it was made `aeba6693`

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

### R1024 The value keeps the implementations alive `055114ea`

Shown by the tests of R1023.

### R1025 A copy keeps the same implementations `39ab7620`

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

### R1026 Only the `impl` of a trait for a type of the module has `with` `b6255778`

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

### R1027 A method requires no more than its trait says `1139b92e`

```tsootr compile_fail E0605
trait Say { fn say(self) -> (); }
struct P {}
impl Say for P { fn say(self) -> () with Stdio { println(1); } }
```

### R1028 A capability in the method comes from the caller `920266e0`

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

### R1029 A value that keeps an implementation can be taken apart `f09e9494`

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

```tsootr compile_fail E0303
struct Job2 { n: Int, items: List<Int> }
trait Run2 { fn run(self) -> (); }
impl Run2 for Job2 with Stdio { fn run(self) -> () { println(self.n); } }
fn parts(job: Job2) -> List<Int> { val Job2 { n, items } = job; items }
```

## Where capabilities come from

### R1030 `main` starts with the implementations of the system `ef483fa2`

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

### R1031 A test holds no capability `0d2bc1c8`

```tsootr compile_fail E1001
test "a" { println("a"); }
```

### R1032 Only an `@integration` test names capabilities `0e5b8608`

```tsootr compile_fail E1003
test "a" with Stdio { println("a"); }
```

Tested by `errors_in_declarations` in `bootstrap/crates/testrun/tests/run.rs`, `attributes` in `bootstrap/crates/testrun/tests/run.rs`.

### R1033 An `@integration` test holds the real implementations `3e9b402f`

```tsootr
@integration
test "real files" with Fs { expect(!fs.exists("no/such/file")); }
```

```tsootr compile_fail E0125
capability trait Printer { fn print(self) -> (); }
@integration
test "a real printer" with Printer { Printer.print(); }
```

### R1034 A closure keeps the implementations that it needs `f1822d6f`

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

### R1035 A function as a value works like a closure `154ba3c8`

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
capability trait A { fn a(self) -> Int; }
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
fn plus(n: Int) -> Int with A => n + A.a();
val f = using A = N { n: 1 } { plus };
using A = N { n: 5 } { println("{f(1)} {[1, 2].map(plus)}"); }
// Output: 2 [6, 7]
```

### R1036 A task holds the capabilities of its `spawn` `27ad7250`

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

### R1037 An example in the documentation holds capabilities `d7b5bf32`

```tsootr
println("printed");
println(env.var("NO_SUCH_VARIABLE_1") is none);
// Output:
// printed
// true
```

## The rights of a program

### R1038 The `with` of `main` limits the program `372e00f9`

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

### R1039 Using `main` requires its capabilities `98949eaf`

```tsootr compile_fail E1001
fn again() -> () { main(); }
fn main() -> () with Stdio { println(1); }
```

```tsootr compile_fail E1001
fn value() -> fn() -> () => main;
fn main() -> () with Stdio { println(1); }
```

Tested by `names_the_system` in `bootstrap/crates/types/tests/caps.rs`.

### R1040 The implementations of the system are named only where the capability is real `e27dcfb5`

```tsootr compile_fail E1001
import std/fs.{SystemFs};
fn real() -> SystemFs with Fs => SystemFs;
fn main() -> () { _ = real(); }
```

```tsootr compile_fail E1001
import std/os.{Programs, SystemPrograms};
fn real() -> SystemPrograms with Programs => SystemPrograms;
```

```tsootr
import std/io.{SystemStdio};
fn say(to: SystemStdio) -> () { using Stdio = to { println("said"); } }
fn main() -> () with Stdio { say(SystemStdio); }
// Output: said
```

Tested by `names_the_system` in `bootstrap/crates/types/tests/caps.rs`.

### R1041 Code for tests can name `SystemClock` `f238a348`

Tested by `names_the_system` in `bootstrap/crates/types/tests/caps.rs`.

### R1042 A target can lack capabilities `9c16d9f8`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`, `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### R1043 What `main` does without a capability `9d0aba44`

```tsootr
fn main(args: List<Str>) -> () with Stdio { println(args.len()); }
// Output: 0
```

Tested by `arguments_environment_and_exit` in `bootstrap/crates/driver/tests/cli.rs`.

### R1044 System code and C aren't checked `672e7c38`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### R1048 A program that is started isn't limited `a3b9b72f`

Tested by `no_capability_limits_a_program` in `bootstrap/crates/driver/tests/network.rs`.

### R1045 Capabilities are checked only during compilation `397d8ca5`

Not testable: it says what the system doesn't do.

### R1046 A function without `with` receives nothing `47c6b65a`

```tsootr
capability trait A { fn a(self) -> Int; }
fn plain(f: fn() -> Int) -> Int => f();
fn needs() -> Int with A => A.a();
struct N { n: Int }
impl A for N { fn a(self) -> Int => self.n; }
println(using A = N { n: 5 } { plain(fn() => needs()) });
// Output: 5
```

### R1047 A capability with one implementation costs no indirect call `4fb483f2`

Planned.
