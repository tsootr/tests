# Tests for the rules about [modules and packages](https://github.com/tsootr/lang/blob/main/docs/rules/12-modules.md)

The rules `R12xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Modules

### R1201 A module is a directory `0ca612d0`

Tested by `modules` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### R1202 The order of declarations doesn't matter `df97db08`

```tsootr
test "before its declaration" { expect_eq(later(1), LATER); }
fn later(n: Int) -> Int => n + 1;
val LATER: Int = 2;
```

### R1203 A name is declared once in a module `69929328`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### R1204 Derives have names of their own `e13ff8d8`

Tested by `body_errors` in `bootstrap/crates/types/tests/bodies.rs`.

## Imports

### R1205 An import is at the top of a file and holds for it alone `11fa3e3c`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### R1206 How the path of an import starts `a8a1f9fe`

Tested by `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

```tsootr compile_fail E1205
import nowhere/users;
```

### R1207 The imported module exists `402e3bb2`

```tsootr compile_fail E1206
import std/nowhere;
```

### R1208 `import a/b;` binds `b` `2c85cf54`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### R1209 `as` gives another name `f22f854e`

```tsootr
import std/http.{Request as Req};
fn f(r: Req) -> () {}
```

Shown by the tests of R1208.

### R1210 A module whose name isn't an identifier needs `as` `77a2366e`

```tsootr compile_fail E1211
import github.com/acme/zstd-sys;
```

Shown by the tests of R1208.

### R1211 `import a/b.{C, d};` binds items `4cd23770`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

```tsootr
import std/sync.{Atomic};
println(Atomic.new(3).load());
// Output: 3
```

### R1212 An imported item exists `e5e5e195`

```tsootr compile_fail E1207
import std/http.{Nothing};
```

Shown by the tests of R1211.

### R1213 A package imports its own modules with `~` `81652898`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### R1214 How messages name a module `a5e778cd`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`, `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### R1215 No import is relative, and none takes everything `5431d907`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### R1216 An import that the file doesn't use is an error `34d8ecb8`

Tested by `unused_imports` in `bootstrap/crates/resolve/tests/scopes.rs`, `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### R1217 Modules don't import each other in a circle `04949535`

Tested by `import_cycles` in `bootstrap/crates/resolve/tests/scopes.rs`, `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### R1218 The imports of `*_test.tsr` files don't count for a circle `101935d1`

Shown by the tests of R1217.

### R1219 A module of the prelude can be imported `c1935612`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `unused_imports` in `bootstrap/crates/resolve/tests/scopes.rs`.

### R1220 An import can hide a name of the prelude `b875cf47`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `prelude_names_are_hidden` in `bootstrap/crates/resolve/tests/scopes.rs`.

### R1221 A name is bound once in a file `a68485cc`

```tsootr compile_fail E1210
import std/http.{Request, Request};
fn f(r: Request) -> () {}
```

```tsootr compile_fail E1210
import std/http.{Request};
struct Request {}
fn f(r: Request) -> () {}
```

Shown by the tests of R1203.

## Visibility

### R1222 Who can see an item `6f549890`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### R1223 The members of an `impl` have a visibility of their own `1947ab55`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### R1224 The members of a trait are as visible as the trait `5b731d6f`

Shown by the tests of R1223. That `pub` is an error is tested by `each of these declarations is one mistake` in `lang/src/syntax/syntax_test.tsr`.

### R1249 A declaration in a function has no `pub` `a915feff`

```tsootr compile_fail E0002
fn f() -> () { pub fn g() -> () {} }
```

```tsootr compile_fail E0002
fn f() -> () { @inline pub fn g() -> () {} }
```

```tsootr
fn main() -> () {
    fn double(n: Int) -> Int => n * 2;
    println(double(2));
}
// Output:
// 4
```

### R1225 An implementation is visible where its trait and its type are `d27d88a6`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### R1226 A private method hides nothing outside its module `1778a38e`

Shown by the tests of R1223.

### R1227 A signature uses only types that its users can see `be2f2806`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### R1228 `@internal` leaves a `pub` item out of the documentation `2546c3ac`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### R1229 The files in `tests/` see only what is `pub` `0fb20a2c`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`, `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`.

### R1230 A directory in `tests/` is a module for tests `aa0aea50`

Shown by the tests of R1229.

### R1231 A directory in `tests/` with a `tsootr.toml` is a package of its own `5aecb0ca`

Shown by the tests of R1229.

## Packages

### R1232 A package is a directory with `tsootr.toml` `38ba6cf1`

Tested by `packages` in `bootstrap/crates/driver/tests/modules.rs`.

### R1233 The name of a package is a path `8ea5cce3`

Tested by `packages` in `bootstrap/crates/driver/tests/modules.rs`, `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### R1234 A build takes the lowest version that is enough `879521d2`

Planned.

### R1235 Two major versions are two packages `a045ec2a`

Planned.

### R1236 Installing a package runs none of its code `a59159a4`

Not testable: it says what a package can't have.

### R1237 The packages of a workspace share a lock file and a cache `9f4e9070`

Planned.

### R1250 Each member of a workspace has a package `4bb0e518`

Tested by `a_member_that_does_not_exist` in `bootstrap/crates/driver/tests/packages.rs`.

### R1238 `path` names the directory of a dependency `ab82a183`

Tested by `a_package_uses_others` in `bootstrap/crates/driver/tests/packages.rs`, `mistakes_with_packages` in `bootstrap/crates/driver/tests/packages.rs`.

### R1239 A dependency without `path` can't be used yet `4fc0b1ce`

Planned.

### R1240 Packages don't depend on each other in a circle `e3a3da75`

Shown by the tests of R1238.

### R1241 A build has one package of each name `953a3d7a`

Shown by the tests of R1238.

### R1242 A program contains what its dependencies need `47dbc9bf`

Tested by `a_package_uses_others` in `bootstrap/crates/driver/tests/packages.rs`, `mistakes_with_packages` in `bootstrap/crates/driver/tests/packages.rs`.

### R1243 Lints of a dependency aren't reported `f002c2ab`

Shown by the tests of R1242.

### R1244 Only tests use `[dev-dependencies]` `e1cdb1c2`

Tested by `a_package_uses_others` in `bootstrap/crates/driver/tests/packages.rs`, `mistakes_with_packages` in `bootstrap/crates/driver/tests/packages.rs`.

### R1245 The users of a package don't need its `[dev-dependencies]` `669b5ee1`

Shown by the tests of R1244.

## Editions

### R1246 The `edition` of a package fixes its syntax `33e8f30c`

Tested by `packages` in `bootstrap/crates/driver/tests/modules.rs`.

### R1247 A compiler knows every edition `20ced0e0`

Not testable: there is one edition.

### R1248 The prelude grows only with an edition `e60cca4e`

Not testable: there is one edition.
