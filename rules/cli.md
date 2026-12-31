# Tests for the rules about [the tool `tsootr`](https://github.com/tsootr/lang/blob/main/docs/rules/29-tool.md)

The rules `R29xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## `tsootr.toml`

### R2901 The sections of `tsootr.toml` `053f5de9`

Tested by `manifest_errors` in `bootstrap/crates/resolve/tests/packages.rs`, `field_types` in `bootstrap/crates/resolve/tests/packages.rs`, `workspace_without_a_package` in `bootstrap/crates/driver/tests/cli.rs`.

### R2902 `[package]` is required `d7d943a7`

Tested by `package_section` in `bootstrap/crates/resolve/tests/packages.rs`.

### R2903 A version of a dependency has one to three numbers `fc3f83a4`

Tested by `version_requirements` in `bootstrap/crates/resolve/tests/packages.rs`.

### R2904 The programs of a package `2aae6563`

Shown by the tests of R2905.

### R2905 The modules of a package are under `src/` `c109a50f`

Tested by `check_reads_the_modules` in `bootstrap/crates/driver/tests/cli.rs`, `several_binaries` in `bootstrap/crates/driver/tests/cli.rs`.

### R2906 `*_test.tsr` files are only for tests `585384ce`

Shown by the tests of R2905.

## Building

### R2907 `tsootr build` checks, then writes the programs `faa69f60`

Tested by `build_writes_a_program` in `bootstrap/crates/driver/tests/cli.rs`, `several_binaries` in `bootstrap/crates/driver/tests/cli.rs`.

### R2908 `--emit=obj` writes an object file `373ac081`

Tested by `build_writes_a_program` in `bootstrap/crates/driver/tests/cli.rs`.

### R2909 `--strip` leaves out what a debugger needs `1336b2ad`

Tested by `build_writes_a_program` in `bootstrap/crates/driver/tests/cli.rs`.

### R2910 `--target` chooses the system of the program `c112966d`

Planned.

### R2911 The same source gives the same program `c8984463`

Tested by `the_same_source_gives_the_same_program` in `bootstrap/crates/driver/tests/packages.rs`.

### R2912 `--release` builds a faster program `d6b5b344`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`, `release_builds` in `bootstrap/crates/driver/tests/boot.rs`.

### R2913 A release build checks no contract `c7e48f42`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

### R2914 A release build does the same otherwise `b88b9727`

Tested by `machine_code` in `bootstrap/crates/testrun/tests/docs.rs`, `frozen_programs` in `bootstrap/crates/driver/tests/frozen.rs`, `release_builds` in `bootstrap/crates/driver/tests/boot.rs`.

### R2915 A release build reports the same errors `be9efad1`

Tested by `release_builds` in `bootstrap/crates/driver/tests/cli.rs`.

### R2916 `gdb` shows a program by its source `d23efc9a`

Tested by `a_release_build` in `bootstrap/crates/driver/tests/debugger.rs`, `source_files_are_named_from_the_package` in `bootstrap/crates/driver/tests/debugger.rs`, `variables` in `bootstrap/crates/driver/tests/debugger.rs`, `stops_at_lines_and_steps` in `bootstrap/crates/driver/tests/debugger.rs`, `finish_leaves_the_library` in `bootstrap/crates/driver/tests/debugger.rs`, `workers_are_threads` in `bootstrap/crates/driver/tests/debugger.rs`.

### R2917 A program has a script that shows its values `d2631613`

Tested by `variables` in `bootstrap/crates/driver/tests/debugger.rs`, `values_as_tsootr_writes_them` in `bootstrap/crates/driver/tests/debugger.rs`.

## Checking and running

### R2918 `tsootr check` reports every error `748d37da`

Tested by `check_reports_errors_as_text_and_json` in `bootstrap/crates/driver/tests/cli.rs`, `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`.

### R2919 A check includes the tests `1ce58447`

Tested by `check_reads_the_modules` in `bootstrap/crates/driver/tests/cli.rs`.

### R2920 Errors of the grammar are reported alone `ef476643`

Tested by `check_reports_syntax_errors_alone` in `bootstrap/crates/driver/tests/cli.rs`, `check_reports_the_manifest_and_warnings` in `bootstrap/crates/driver/tests/cli.rs`.

### R2921 `--format json` writes one object for each error `a4321ebe`

Tested by `check_reports_errors_as_text_and_json` in `bootstrap/crates/driver/tests/cli.rs`.

### R2922 The exit status of a command `4a02819f`

Tested by `check_takes_files_and_workspaces` in `bootstrap/crates/driver/tests/cli.rs`, `check_reports_the_manifest_and_warnings` in `bootstrap/crates/driver/tests/cli.rs`.

### R2923 `tsootr run` checks and runs a program `6044821c`

Tested by `arguments_environment_and_exit` in `bootstrap/crates/driver/tests/cli.rs`.

### R2924 `tsootr run` and a built program do the same `fdf87133`

Tested by `both_ways_are_compared` in `bootstrap/crates/testrun/tests/docs.rs`, and in `lang` by `tools/compare`, which builds each program.

### R2925 `--contracts` chooses the contracts that are checked `2445a636`

Tested by `run_checks_the_contracts_that_the_mode_says` in `bootstrap/crates/driver/tests/cli.rs`.

### R2926 `tsootr test --docs` tests the examples of documentation `d84595b2`

Tested by `test_docs_checks_pages` in `bootstrap/crates/driver/tests/cli.rs`. The mixture of forms, by `R2926: an example mixes imports, declarations and statements` in `lang/src/syntax/view_expressions_test.tsr`.

### R2927 `tsootr test --json` writes one object for each test `38fd5bd3`

Tested by `json` in `bootstrap/crates/testrun/tests/run.rs`.

### R2928 `tsootr fmt` writes the one layout `797d8c68`

Tested by `fmt_formats_and_checks` in `bootstrap/crates/driver/tests/cli.rs`.

### R2929 `TSOOTR_STD` names another standard library `cae62895`

Tested by `errors_of_the_standard_library` in `bootstrap/crates/driver/tests/cli.rs`.

### R2949 The standard library is beside the compiler `8c4268e0`

Planned.

### R2930 A command that isn't built is refused `e3efbeed`

Tested by `unknown_command` in `bootstrap/crates/driver/tests/cli.rs`.

## `tsootr audit --system`

### R2931 The list has each mark of system code `27e6e3c1`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`, `refuses_what_it_cant_list` in `bootstrap/crates/driver/tests/audit.rs`.

### R2932 The list has every package with system code `62dee235`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### R2933 The list counts the lines of system code `1c54f529`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

### R2934 Tests and the standard library are left out `5ed09e08`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`, `lists_the_standard_library` in `bootstrap/crates/driver/tests/audit.rs`, `refuses_what_it_cant_list` in `bootstrap/crates/driver/tests/audit.rs`.

### R2935 The list needs files that can be read `8516c438`

Tested by `refuses_what_it_cant_list` in `bootstrap/crates/driver/tests/audit.rs`.

### R2936 The list as JSON `3b9f3c48`

Tested by `lists_system_code` in `bootstrap/crates/driver/tests/audit.rs`.

## `tsootr audit --caps`

### R2937 The list has the capabilities of a program `6ca133de`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### R2938 The list compares them with the `with` of `main` `3e4ad60b`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### R2939 The list has the packages that need no capability `89468bcb`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### R2940 The program has no errors `319e10e3`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

### R2941 The list as JSON `e39a3606`

Tested by `lists_the_rights_of_a_program` in `bootstrap/crates/driver/tests/audit.rs`.

## Lints

### R2942 A lint reports what is probably a mistake `dc973967`

Shown by the tests of R2943.

### R2943 A lint has a level `1cb00f1f`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### R2944 The lints and their levels `cc2f0cf5`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

Shown by the tests of R2946.

### R2945 `[lints]` names only lints that exist `76683ce1`

Tested by `lints_have_levels` in `bootstrap/crates/driver/tests/cli.rs`.

### R2946 What `unread-variable` reports `b636c569`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### R2947 What `prefer-val` reports `331415e4`

Tested by `lints_find_mistakes` in `bootstrap/crates/driver/tests/cli.rs`.

### R2948 Lints leave out the code of derives `f29138bb`

Tested by `lints_leave_out_derived_code` in `bootstrap/crates/driver/tests/cli.rs`.
