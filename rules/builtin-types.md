# Tests for the rules of [builtin-types.md](https://github.com/tsootr/reference/blob/main/builtin-types.md)

## How values are shown

### 1. **@derive(Debug) on a struct** shows Name { field: value, … } with the fields in … `9c7d6eba`

```tsootr
@derive(Debug) struct User { name: Str, age: Int }
@derive(Debug) struct Pair(Int, Str);
@derive(Debug) struct Empty {}
@derive(Debug) struct Unit;
@derive(Debug) struct Zed { z: Int, a: Int = 2, type: Bool }
println("{User { age: 36, name: "Ada" }:?}");
println("{Pair(1, "a"):?}");
println("{Empty {}:?} {Unit {}:?}");
println("{Zed { type: true, z: 1 }:?}");
// Output:
// User { name: "Ada", age: 36 }
// Pair(1, "a")
// Empty {} Unit {}
// Zed { z: 1, a: 2, type: true }
```

```tsootr compile_fail E0604
struct User { name: Str }
println("{User { name: "Ada" }:?}");
```

### 2. **@derive(Debug) on an enum** shows the variant name only, never the type name: Variant … `919c5fc2`

```tsootr
@derive(Debug) variant Shape { Dot, Circle(r: Int), Rect(Int, Int), Named(name: Str, at: (Int, Int)) }
println("{Shape.Dot:?}");
println("{Shape.Circle(r: 2):?}");
println("{Shape.Rect(3, 4):?}");
println("{Shape.Named(name: "a", at: (1, 2)):?}");
// Output:
// Dot
// Circle(r: 2)
// Rect(3, 4)
// Named(name: "a", at: (1, 2))
```

```tsootr
@derive(Debug, Show, Eq, Ord, Hash, Copy) variant Nothing {}
val a: Option<Nothing> = none;
println("{a:?} {a}");
// Output: none none
```

### 3. **Values inside** a derived Debug use their own Debug, so nesting shows the whole value: … `1fbbe803`

```tsootr
@derive(Debug) struct CreateUser { email: Str, admin: Bool }
@derive(Debug) variant UserCommand { Create(CreateUser), Remove }
@derive(Debug) variant Command { User(UserCommand) }
val email = "ada@example.com";
println("{Command.User(.Create(CreateUser { email: email, admin: true })):?}");
// Output: User(Create(CreateUser { email: "ada@example.com", admin: true }))
```

```tsootr
struct Money { cents: Int }
impl Show for Money { fn show(self) -> Str => "shown"; }
impl Debug for Money { fn debug(self) -> Str => "<{self.cents}>"; }
@derive(Debug) struct Order { price: Money, all: List<Money>, note: Option<Str>, sign: Char }
println("{Order { price: Money { cents: 5 }, all: [Money { cents: 6 }], note: some("a\nb"), sign: 'x' }:?}");
// Output: Order { price: <5>, all: [<6>], note: some("a\nb"), sign: 'x' }
```

```tsootr
@derive(Debug, Eq, Copy) variant Tree { Leaf, Node(SinglePtr<Tree>, Int, SinglePtr<Tree>) }
val t = Tree.Node(SinglePtr.new(.Leaf), 1, SinglePtr.new(.Node(SinglePtr.new(.Leaf), 2, SinglePtr.new(.Leaf))));
println("{t:?} {t == t.copy()}");
// Output: Node(Leaf, 1, Node(Leaf, 2, Leaf)) true
```

### 4. **@derive(Show)** is allowed only on an enum whose variants have no data, and shows the … `814ca946`

```tsootr
@derive(Show) variant Level { Info, Warn }
println("{Level.Info} {Level.Warn} {Level.Info.show().len()}");
// Output: Info Warn 4
```

```tsootr compile_fail E0603
@derive(Show) variant Shape { Dot, Circle(r: Int) }
```

```tsootr compile_fail E0603
@derive(Show) struct Money { cents: Int }
```

```tsootr compile_fail E0603
@derive(Show) struct Empty {}
```

```tsootr
@derive(Show) variant Kind<T> { A, B }
println("{Kind<Int>.A}");
// Output: A
```

### 5. **Fields.** @derive of Eq, Ord, Hash, Debug or Copy requires every field to implement the … `9017f3fe`

```tsootr
@derive(Eq, Ord, Hash, Debug, Copy) struct A { n: Int, s: Str }
@derive(Default, Debug) struct D { n: Int, s: Str, many: List<Int>, o: Option<Int>, b: Bool }
struct No { n: Int }
@derive(Default) struct Given { no: No = No { n: 7 }, n: Int }
val a = A { n: 1, s: "a" };
println(a == a.copy());
println(a < A { n: 1, s: "b" });
println(a < A { n: 0, s: "b" });
println("{D.default():?}");
println(Given.default().no.n + Given.default().n);
// Output:
// true
// true
// false
// D { n: 0, s: "", many: [], o: none, b: false }
// 7
```

```tsootr compile_fail E0604
struct No {}
@derive(Eq) struct A { n: Int, no: No }
```

```tsootr compile_fail E0604
@derive(Eq) struct No {}
@derive(Eq, Ord) struct A { no: No }
```

```tsootr compile_fail E0604
@derive(Eq, Hash) struct A { x: Float }
```

```tsootr compile_fail E0604
struct No {}
@derive(Debug) variant A { X, Y(No) }
```

```tsootr compile_fail E0604
struct No {}
@derive(Copy) struct A { all: List<No> }
```

```tsootr compile_fail E0604
struct No {}
@derive(Default) struct A { no: No }
```

### 6. **Required traits.** A type that derives Ord or Hash must also implement Eq, and one that … `82df3499`

```tsootr
struct A { n: Int, note: Str }
impl Eq for A { fn eq(self, other: Self) -> Bool => self.n == other.n; }
@derive(Eq, Ord) struct B(Int);
@derive(Hash) struct C(Int);
impl Eq for C { fn eq(self, other: Self) -> Bool => self.0 == other.0; }
@derive(Error) @{ msg: "no" } struct No {}
impl Debug for No { fn debug(self) -> Str => "by hand"; }
println(B(1) < B(2));
mut seen = Set.of([C(1), C(1), C(2)]);
println(seen.len());
println("{No {}} {No {}:?}");
// Output:
// true
// 2
// no by hand
```

```tsootr compile_fail E0604
@derive(Ord) struct A { n: Int }
```

```tsootr compile_fail E0604
@derive(Hash) struct A { n: Int }
```

```tsootr compile_fail E0604
@derive(Error) @{ msg: "no" } struct A {}
```

### 7. **Type parameters.** A generic type has a derived trait for the type arguments that … `444a0374`

```tsootr
@derive(Eq, Debug, Copy) struct Pair<T> { a: T, b: T }
struct No { n: Int }
@derive(Eq, Debug, Default) struct Row<comptime N: Int> { all: [Int; N] }
val p = Pair { a: 1, b: 2 };
println(p == p.copy());
println("{p:?}");
val no = Pair { a: No { n: 1 }, b: No { n: 2 } };
println(no.a.n + no.b.n);
val row = Row { all: [1, 2, 3] };
println("{row:?} {row == Row { all: [1, 2, 4] }} {Row<2>.default():?}");
// Output:
// true
// Pair { a: 1, b: 2 }
// 3
// Row { all: [1, 2, 3] } false Row { all: [0, 0] }
```

```tsootr compile_fail E0604
@derive(Eq) struct Pair<T> { a: T, b: T }
struct No {}
println(Pair { a: No {}, b: No {} } == Pair { a: No {}, b: No {} });
```

```tsootr compile_fail E0604
@derive(Debug) struct Next<I: Iterator> { item: Option<I.Item> }
```

```tsootr
@derive(Debug) struct Next<I: Iterator> where I.Item: Debug { item: Option<I.Item> }
```

```tsootr compile_fail E0604
struct No {}
@derive(Eq) struct Id<T> { n: Int }
println(Id<No> { n: 1 } == Id<No> { n: 1 });
```

```tsootr
struct Heavy { all: List<Int> }
@derive(Plain) struct Id<T> { n: Int }
val a = Id<Heavy> { n: 1 };
val b = a;
println(a.n + b.n);
// Output: 2
```

```tsootr
@derive(Error, Debug) @{ msg: "bad {value}" } struct Bad<T> { value: T }
fn f() -> () fails Bad<Int> { fail Bad { value: 3 }; }
f() catch { e => println("{e} {e:?}") };
// Output: bad 3 Bad { value: 3 }
```

```tsootr compile_fail E0604
@derive(Debug) struct No {}
@derive(Error, Debug) @{ msg: "bad" } struct Bad<T> { value: T }
fn f() -> () fails Bad<No> { fail Bad { value: No {} }; }
```

```tsootr compile_fail E0604
@derive(Show) variant No { A }
@derive(Error, Debug) @{ msg: "bad" } struct Bad<T> { value: T }
fn f() -> () fails Bad<No> { fail Bad { value: No.A }; }
```

### 8. **@derive(Default) on an enum** gives the first variant without data. `26873e26`

```tsootr
@derive(Default, Debug) variant Mode { Custom(Int), Fast, Slow }
@derive(Default, Debug) struct Conf { mode: Mode, n: Int }
println("{Mode.default():?} {Conf.default():?}");
// Output: Fast Conf { mode: Fast, n: 0 }
```

```tsootr compile_fail E0604
@derive(Default) variant Mode { Custom(Int), Named(name: Str) }
```

```tsootr compile_fail E0604
@derive(Default) variant Nothing {}
```

```tsootr compile_fail E0604
struct No {}
@derive(Default) variant Maybe<T> { Nope, Yes(T) }
fn made<T: Default>() -> T => T.default();
val a: Maybe<No> = made();
```
