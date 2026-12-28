# Tests for the rules of [cli.md](https://github.com/tsootr/reference/blob/main/cli.md)

## `tsootr.toml`

### 1. A version requirement has one to three numeric parts. `f98a1229`

Tested by `version_requirements` in `bootstrap/crates/resolve/tests/packages.rs`.

### 2. package] is required, except in a file that has workspace] and describes no package of … `94f9885c`

Tested by `package_section` in `bootstrap/crates/resolve/tests/packages.rs`.

### 3. A section or a field that isn't in this table, a value of the wrong type, and a missing … `9b9957e4`

Tested by `manifest_errors` in `bootstrap/crates/resolve/tests/packages.rs`, `field_types` in `bootstrap/crates/resolve/tests/packages.rs`, `workspace_without_a_package` in `bootstrap/crates/driver/tests/cli.rs`.

### 4. The modules of a package are the directories under its src/ directory that contain .tsr … `a6b246a7`

Tested by `check_reads_the_modules` in `bootstrap/crates/driver/tests/cli.rs`, `several_binaries` in `bootstrap/crates/driver/tests/cli.rs`.

## Release builds

### 1. The program does the same as one built with --contracts=none: the same output, the same … `96903728`

Tested by `machine_code` in `bootstrap/crates/testrun/tests/docs.rs`, `frozen_programs` in `bootstrap/crates/driver/tests/frozen.rs`, `release_builds` in `bootstrap/crates/driver/tests/boot.rs`.

### 2. It is written to target/release/<name>, or to target/none-x64/release/<name> for none-x64. `a7143a90`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`, `release_builds` in `bootstrap/crates/driver/tests/boot.rs`.

### 3. --release can be used with every other flag except --contracts. `c00830f4`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

### 4. --release accepts the same programs as a build without it, and reports the same errors. `87c739fc`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

### 5. *Planned*: gdb works as described below, but shows more variables as <optimized out>. `31f12d38`

Planned: with the optimiser, stage O of the [plan](https://github.com/tsootr/bootstrap/blob/main/docs/internals/plans/core-self-hosting-os.md).

## Debugging

### 1. The program names its source files as seen from the package, so start gdb there. `a4c25d24`

Tested by `source_files_are_named_from_the_package` in `bootstrap/crates/driver/tests/debugger.rs`.

### 2. print takes the names of variables, fields such as user.name, and arithmetic. `3dbdcd4c`

Tested by `variables` in `bootstrap/crates/driver/tests/debugger.rs`.

### 3. A variable that has no value at this point is shown as <optimized out>: before its … `3c9acb43`

Tested by `variables` in `bootstrap/crates/driver/tests/debugger.rs`.

### 4. The program contains a script that writes values as Tsootr does, such as "a", "b"] and … `9232d994`

Tested by `variables` in `bootstrap/crates/driver/tests/debugger.rs`, `values_as_tsootr_writes_them` in `bootstrap/crates/driver/tests/debugger.rs`.

### 5. step goes into the functions of the program and of most modules of the standard library, … `bb57c270`

Tested by `stops_at_lines_and_steps` in `bootstrap/crates/driver/tests/debugger.rs`, `finish_leaves_the_library` in `bootstrap/crates/driver/tests/debugger.rs`.

### 6. Each worker is a thread for gdb. `b4b92ff1`

Tested by `workers_are_threads` in `bootstrap/crates/driver/tests/debugger.rs`.

## `tsootr check`

### 1. Without a path, it checks the package of the current directory: the nearest directory, … `33e915e4`

Tested by `check_reports_errors_as_text_and_json` in `bootstrap/crates/driver/tests/cli.rs`, `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`.

### 2. A path to a .tsr file checks the package the file belongs to. `8f487c3b`

Tested by `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`.

### 3. The files checked are those under src/, including *_test.tsr. `f2c38d0d`

Tested by `check_reads_the_modules` in `bootstrap/crates/driver/tests/cli.rs`.

### 4. When a file has syntax errors (E0002), only the syntax errors of the package and the … `99c15a98`

Tested by `check_reports_syntax_errors_alone` in `bootstrap/crates/driver/tests/cli.rs`, `check_reports_the_manifest_and_warnings` in `bootstrap/crates/driver/tests/cli.rs`.

### 5. The errors are written as text to standard error, followed by their number. `ffcbb2fe`

Tested by `check_reports_errors_as_text_and_json` in `bootstrap/crates/driver/tests/cli.rs`.

### 6. The exit code is 0 without errors, 1 with errors, and 2 when the check couldn't run, for … `51132928`

Tested by `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`, `check_reports_the_manifest_and_warnings` in `bootstrap/crates/driver/tests/cli.rs`.

## `tsootr audit --system`

### 1. The path means the same as for tsootr check. `fcca9c81`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`, `refuses_what_it_cant_list` in `bootstrap/crates/driver/tests/audit.rs`.

### 2. The list has the package, or each member of the workspace, and then every package it … `da73b44d`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 3. A package with system code is listed whether or not allow names it, so that it can be … `a6b5c1c5`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 4. An entry is a @system function, a @system block or a @system impl. `36ddf79f`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 5. An entry has its place, what it is, and its Safety: text without that word. `fc6ad5d9`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 6. Code that only tests use is left out: test blocks and files named *_test.tsr. `8e573bc1`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 7. A line of code is a line with more than spaces and comments. `47f1363b`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 8. The standard library is the same for every program, so the list doesn't have it. `8bd10868`

Tested by `lists_the_standard_library` in `bootstrap/crates/driver/tests/audit.rs`, `refuses_what_it_cant_list` in `bootstrap/crates/driver/tests/audit.rs`.

### 9. Functions of C aren't listed. `5148d5f3`

Not testable: it says what the list doesn't have.

### 10. The list goes to standard output. `c5f0b823`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### 11. The package doesn't have to be free of errors, but every file has to parse. `a5ff9972`

Tested by `refuses_what_it_cant_list` in `bootstrap/crates/driver/tests/audit.rs`.

## `tsootr audit --caps`

### 1. The path, --bin and --target mean the same as for tsootr build. `2d690d9e`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 2. A capability is used when code of main requires it from outside, by the rules of E1001. `573a2e39`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 3. A capability has the first place in main that requires it. `b0980e11`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 4. When main has a clause, the list also has the capabilities that it names and doesn't use, … `76d873e9`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 5. A package is listed with "system code" when it has system] code = true, and with … `ab0273fe`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 6. The program has to be free of errors, also of those that its target causes for its … `d7123d7a`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### 7. With --format json, the list is one JSON object per line and nothing else. `41d53f32`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

## Lints

### 1. A lint has one of three levels. `7f7e82cb`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### 2. A name in lints] that is no lint is an error (E1204). `4910c2b0`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### 3. Lints look only at the code of the package, and not at what derives generate. `a340ab0d`

Tested by `lints_leave_out_derived_code` in `bootstrap/crates/driver/tests/cli.rs`.

### 4. unread-variable is about a variable of a val or mut statement whose value nothing reads. `f4e118ea`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 5. prefer-val is about a statement mut name = …; when nothing assigns to the variable again, … `5ea20626`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 6. unused-label is about the label of a loop that no break and no continue names. `d1757216`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 7. large-plain is about a type with @derive(Plain) whose values have more than 64 bytes. `3e122ce4`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 8. committed-only is about @only on a test. `964a4af2`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### 9. unnamed-literal-arg is about a Bool or a number in a call, where nothing says what it is … `e2c177ec`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 10. pub-error-type is about a public function of a library that fails Error (errors). `ed6a2453`

Tested by `a_library_names_its_errors` in `bootstrap/crates/driver/tests/cli.rs`.

### 11. needless-catch is about a catch after an expression that can't fail (errors). `2cb4815f`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### 12. unchecked-block is about a bench or a fuzz block. `9b27b250`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.
