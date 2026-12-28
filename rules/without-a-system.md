# Tests for the rules about [programs without an operating system](https://github.com/tsootr/lang/blob/main/docs/rules/26-programs-without-a-system.md)

The rules `R26xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## The image

### R2601 `--target none-x64` builds a program without a system `2b8272f8`

Tested by `the_image` in `bootstrap/crates/driver/tests/bare.rs`, `the_command_line` in `bootstrap/crates/driver/tests/bare.rs`.

### R2602 Such a package has system code `c2ed3b3e`

Shown by the tests of R2601.

### R2603 `[image]` says where the program is in memory `5561ef2f`

Tested by `image_values` in `bootstrap/crates/resolve/tests/packages.rs`, `the_image` in `bootstrap/crates/driver/tests/bare.rs`.

### R2604 `main` never returns `ff09e3e8`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### R2605 `sys.start_value()` is what the loader passed `287eb812`

Shown by the tests of R2604.

### R2606 What the loader prepares `80e09f5c`

Shown by the tests of R2607.

### R2607 The program has its own stack before `main` `014b557e`

Tested by `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`, `many_boots` in `bootstrap/crates/driver/tests/boot.rs`.

Shown by the tests of R2608.

### R2608 No memory below the stack pointer is used `f5304ccb`

Tested by `nothing_below_the_stack` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`, `a_trap_after_every_instruction` in `bootstrap/crates/driver/tests/boot.rs`.

### R2609 A program with several stacks saves three numbers `2ccea4d8`

Tested by `a_whole_kernel` in `bootstrap/crates/driver/tests/boot.rs`, `flows` in `bootstrap/crates/driver/tests/boot.rs`.

### R2610 One processor runs the program `ef9cead3`

Not testable: it says what a program can expect.

## What works

### R2611 Everything that is only computation works `5b37bea5`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### R2612 What needs a system is an error `7a058504`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`.

### R2613 `main` holds no capability `6ccc8396`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`, `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### R2614 Only code that the program reaches counts `26add687`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`.

### R2615 The tests of such a package run on this computer `f2e166f3`

Tested by `the_command_line` in `bootstrap/crates/driver/tests/bare.rs`.

### R2616 `tsootr run` refuses a program without a system `4a0cbebd`

Shown by the tests of R2615.

## Memory

### R2617 A function with `@supplies(pages)` gives memory `65a71e6e`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### R2618 A program without it can't allocate `a0fa6800`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### R2619 The report of a contract then shows no values `2509679c`

Shown by the tests of R2618.

### R2620 The function that gives memory can't allocate `ff6c5227`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`.

### R2621 The runtime uses memory again `f023ed83`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### R2622 No memory is a fatal error `316e9d38`

Shown by the tests of R2621.

## The end

### R2623 A function with `@supplies(panic)` ends the program `96c6e94e`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`.

### R2624 When it is called `c7767073`

Tested by `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`, `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### R2625 What a report has `6a3d43b9`

Tested by `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`.

### R2626 A report doesn't allocate `4d3e4a9b`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### R2627 After a fatal error, the function has its own stack `344a9622`

Tested by `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`.

### R2628 At most eight panics wait for each other `045f2ddd`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

## Supplied functions

### R2629 The form of a supplied function `13993e93`

Tested by `forms_of_supplied_functions` in `bootstrap/crates/driver/tests/bare.rs`.

### R2630 `@supplies` stands in a package with system code `c2dccd2c`

Shown by the tests of R2629.

### R2631 A program has at most one function for each `599c959e`

Tested by `forms_of_supplied_functions` in `bootstrap/crates/driver/tests/bare.rs`.

### R2632 On a target with a system, `@supplies` has no effect `b2c03f61`

Tested by `the_command_line` in `bootstrap/crates/driver/tests/bare.rs`.

## Instructions of the processor

### R2633 `std/sys` has functions for single instructions `eed174b5`

Shown by the tests of R2634.

### R2634 Other targets have only `cpuid` `b01e15e8`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

### R2635 The number of a control register is known during compilation `debc305a`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

### R2636 A port has `UInt8`, `UInt16` or `UInt32` `be70a4f6`

Shown by the tests of R2635.

### R2637 The compiler keeps these instructions in order `f6a32944`

Tested by `instructions_of_the_processor` in `bootstrap/crates/driver/tests/bare.rs`.

### R2638 Some instructions are a fence for the compiler `6c3f8de1`

Not testable: the compiler keeps the order of all reads and writes, so nothing shows the difference yet.

### R2639 `wait_for_interrupt` misses no interrupt `df1f9fae`

Tested by `instructions_of_the_processor` in `bootstrap/crates/driver/tests/bare.rs`.

### R2640 `interrupts_on` is a `@system` function `51695563`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

## Interrupts

### R2641 `@interrupt` marks a function for an interrupt `a95e557d`

Tested by `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### R2642 `@interrupt` stands in a package with system code `52f1b31e`

Shown by the tests of R2641.

### R2643 `sys.interrupt_entry(f)` gives the address for the table `2445d5ab`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

### R2644 The author answers for the table of interrupts `e7ff5963`

Shown by the tests of R2643.

### R2645 The interrupted code doesn't notice an interrupt `86234358`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `interrupts` in `bootstrap/crates/driver/tests/boot.rs`.

### R2646 `sys.Interrupted` has what the processor saved `35ee847f`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `interrupts` in `bootstrap/crates/driver/tests/boot.rs`.

### R2647 `at.go_on_with(next)` changes where the code goes on `df58fc98`

Shown by the tests of R2646.

### R2648 The stack of an interrupt isn't checked `7c938db8`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### R2649 The function of an interrupt can't allocate `9b00b7f1`

Tested by `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `unknown_functions_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `contracts_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### R2650 A panic in an interrupt is a fatal error `ac4ca835`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `interrupts` in `bootstrap/crates/driver/tests/boot.rs`.

### R2651 The function of an interrupt can be called `697a7cbd`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.
