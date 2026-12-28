# Tests for the rules about [the runtime](https://github.com/tsootr/lang/blob/main/docs/rules/28-runtime.md)

The rules `R28xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Tasks

### R2801 A program has several workers `d098eda6`

Tested by `workers_are_threads` in `bootstrap/crates/driver/tests/debugger.rs`, `ends_on_several_workers` in `bootstrap/crates/link/tests/programs.rs`.

### R2802 A task that computes gives way to others `050514c7`

Tested by `giving_way` in `bootstrap/crates/link/tests/programs.rs`.

### R2803 A task that waits leaves its worker to others `1b93368a`

Tested by `waits_for_input` in `bootstrap/crates/link/tests/programs.rs`, `sleeping` in `bootstrap/crates/link/tests/programs.rs`.

### R2804 The order in which tasks run isn't fixed `e7e19eaa`

Not testable: it says what a program can't rely on.

### R2805 `TSOOTR_IO` chooses how files are read on Linux `b0bbff80`

Tested by `from_tasks` in `bootstrap/crates/driver/tests/interop.rs`.

## The end of a program

### R2806 The exit status of a program `ad56f211`

Tested by `arguments_environment_and_exit` in `bootstrap/crates/driver/tests/cli.rs`, `files` in `bootstrap/crates/link/tests/programs.rs`, `ends_on_several_workers` in `bootstrap/crates/link/tests/programs.rs`.

### R2807 An error of `main` is printed `c94e7cc2`

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`.

### R2808 The report of a panic `002df54e`

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`, `stack_overflow` in `bootstrap/crates/link/tests/programs.rs`.

### R2812 A deadlock ends the program `28ba15b2`

Tested by `ends_on_several_workers` in `bootstrap/crates/link/tests/programs.rs`.

### R2809 A fatal error ends the program at once `7733893c`

Tested by `files` in `bootstrap/crates/link/tests/programs.rs`, `stack_overflow` in `bootstrap/crates/link/tests/programs.rs`.

### R2810 A signal cancels the program `3282e9ed`

Planned.

### R2811 A program can show its tasks `c88c44dc`

Planned.
