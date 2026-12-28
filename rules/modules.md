# Tests for the rules of [modules.md](https://github.com/tsootr/reference/blob/main/modules.md)

## Modules

### 1. A module is a directory. `4c471e00`

Tested by `modules` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### 2. A module's path is its directory path. `f4827bc9`

Tested by `modules` in `bootstrap/crates/driver/tests/modules.rs`.

### 3. The order of items in a module doesn't matter: an item may be used before its declaration. `63fe4276`

```tsootr
test "before its declaration" { expect_eq(later(1), LATER); }
fn later(n: Int) -> Int => n + 1;
val LATER: Int = 2;
```

## Imports

### 1. An import is written at the top of a file and applies to that file only. `c223c722`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### 2. An import path starts with std/ (the standard library), ~ (the root module of the current … `6f8f7091`

Tested by `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### 3. import path; binds the module's last path segment, used as name.item. `604abb13`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### 4. import path.{A, b}; binds the listed items by their names. `34c4ebbb`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

### 5. import ~.{A}; imports items of the package's root module. `28297c5e`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### 6. A package imports its own modules with ~. `257e47b8`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### 7. ~ refers only to the current package. `1078de34`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`, `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### 8. There are no imports relative to the current file, and no glob imports. `e473cdf1`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### 9. An import that the file doesn't use is an error (E1208). `85454d6a`

Tested by `unused_imports` in `bootstrap/crates/resolve/tests/scopes.rs`.

### 10. A cycle of imports between modules is an error that shows the cycle (E1209). `a2d01d1d`

Tested by `import_cycles` in `bootstrap/crates/resolve/tests/scopes.rs`, `imports` in `bootstrap/crates/driver/tests/modules.rs`.

### 11. The prelude is imported into every file implicitly (std/prelude). `97c71c6a`

```tsootr
test "without an import" { val p: Path = "a/b"; expect_eq([1, 2].map(fn(n) => max(n, 2)), [2, 2]); expect_eq("{p}", "a/b"); }
```

### 12. Importing a module that the prelude already provides (import std/log;) binds the same … `ab425df2`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `unused_imports` in `bootstrap/crates/resolve/tests/scopes.rs`.

### 13. A declaration or an import in a file hides a prelude name with the same spelling, in its … `5a8bf6b2`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `prelude_names_are_hidden` in `bootstrap/crates/resolve/tests/scopes.rs`.

### 14. A name is declared once per module, and bound once per file. `300750df`

Tested by `imports` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

## Visibility

### 1. The signature of an item can't use a type that is less visible than the item. `3d4a4b87`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### 2. An implementation impl Trait for Type is visible where both Trait and Type are. `d8ca5cc0`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### 3. @internal on a pub item leaves it out of generated documentation; its visibility is … `a4e98fc6`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### 4. Black-box tests in tests/ see only what is pub (11). `2cfed767`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`, `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`.

### 5. A struct field has its own visibility, private by default. `a98db280`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### 6. The methods, functions, constants and subscripts in an impl block of a type have a … `9e48fd47`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`.

### 7. Using something outside the places that can see it is an error (E1202). `ace6daa2`

Tested by `visibility` in `bootstrap/crates/driver/tests/modules.rs`, `import_errors` in `bootstrap/crates/resolve/tests/scopes.rs`.

## Packages

### 1. A package is a directory containing tsootr.toml. `26fc5bb8`

Tested by `packages` in `bootstrap/crates/driver/tests/modules.rs`.

### 2. A package is identified by a URL-like path such as github.com/acme/billing. `32a18677`

Tested by `packages` in `bootstrap/crates/driver/tests/modules.rs`, `path_errors` in `bootstrap/crates/resolve/tests/packages.rs`.

### 3. The version of each dependency is the lowest version that satisfies every requirement in … `70286223`

Planned: packages are not downloaded yet.

### 4. Two major versions of one package are two packages (stripe and stripe/v2). `4b86e6f1`

Planned: packages are not downloaded yet.

### 5. A package has no code that runs when it is installed. `815f01c1`

Not testable: it says what a package can't have.

### 6. The packages of a workspace share one lock file and one build cache. `9b6b98a1`

Planned: packages are not downloaded yet, and there is no build cache.

### 7. A dependency with a path is the package in that directory, seen from the tsootr.toml … `0fd56efd`

Tested by `a_package_uses_others` in `bootstrap/crates/driver/tests/packages.rs`, `mistakes_with_packages` in `bootstrap/crates/driver/tests/packages.rs`.

### 8. A program contains the code of its dependencies, the files that they embed and the C … `2174e515`

Tested by `a_package_uses_others` in `bootstrap/crates/driver/tests/packages.rs`, `mistakes_with_packages` in `bootstrap/crates/driver/tests/packages.rs`.

### 9. Only the tests of a package can import what it lists in [dev-dependencies] (E1205). `fd01c61d`

Tested by `a_package_uses_others` in `bootstrap/crates/driver/tests/packages.rs`, `mistakes_with_packages` in `bootstrap/crates/driver/tests/packages.rs`.

## Editions

### 1. The edition field of tsootr.toml fixes the syntax and the lints a package is compiled … `1ca280cf`

Tested by `packages` in `bootstrap/crates/driver/tests/modules.rs`.

### 2. A compiler compiles every published edition, and packages of different editions link … `b030d31d`

Not testable: there is one edition.

### 3. Names are added to the prelude only by a new edition. `60ba8d26`

Not testable: there is one edition.
