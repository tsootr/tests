# Tests for the rules of [system-layer.md](https://github.com/tsootr/reference/blob/main/system-layer.md)

## Permission

### 1. A package may contain system code, and import std/sys, when its tsootr.toml says so. `87d4b19e`

Tested by `permission_for_system_code` in `bootstrap/crates/driver/tests/packages.rs`, `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 2. The package that is built names in allow every package with system code that it depends … `8e7df0fa`

Tested by `permission_for_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 3. There is no argument of tsootr build for this. `b2608a1e`

Not testable: it says what `tsootr build` doesn't have.

### 4. A single .tsr file has no tsootr.toml, so it can't contain system code. `aab6f311`

Tested by `permission_for_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

## Marks

### 1. @system { … } is a block in which system code is allowed. `936f63c7`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 2. @system on a function says that the *caller* has to make sure of something. `068b6754`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 3. The body of a @system function is ordinary code. `50b047cb`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 4. The built-in functions of sys, and the methods that read or write at an address, are … `6374fd61`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 5. A comment that begins with Safety: stands before each block and in the documentation of … `7bcb988a`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

### 6. An address can appear in the signature of a pub function only if the function is @system … `07fa22d9`

Tested by `marks_of_system_code` in `bootstrap/crates/driver/tests/packages.rs`.

## Addresses and tasks

### 1. sys.Ptr<T> and sys.PtrMut<T> aren't Send, and neither is a type that contains one. `7bf2b5a2`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### 2. @system impl Send for Type {} says that a type is Send although it contains addresses. `c6d92703`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### 3. Whoever writes it promises two things: a value can be used and destroyed by another task … `5f132d7d`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### 4. The promise is only about the addresses. `0b309acc`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

### 5. An address that was turned into a number with addr() is a number, and numbers are Send. `70410c2a`

Tested by `addresses_and_tasks` in `bootstrap/crates/driver/tests/packages.rs`.

## What system code has to leave true

### 1. Every value is valid for its type: a Bool is 0 or 1, a Str is UTF-8, an enum has one of … `60e50b00`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 2. Every value has one owner, and is destroyed at most once. `a2cf1ff7`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 3. While a value is being changed, nothing else reads or changes it. `cce3b375`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 4. Memory is returned once, with the size it was taken with, and isn't used afterwards. `809a3a23`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 5. An address from with_ptr isn't kept after the call. `f9b09387`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 6. Several threads or processors use the same memory only through atomics, or while one of … `2f9a4db1`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 7. A task or thread continues only after its registers are saved completely. `e926e429`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

### 8. Code that an interrupt enters doesn't allocate, and doesn't wait for a lock that the … `4a300a6f`

Not testable: the author of the system code makes sure of it, and the compiler can't check it.

## Memory layout

### 1. @repr(C, overlay) places every field at the start, like a union in C, for memory that is … `6024972c`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### 2. A value of such a struct is written with exactly one field (E0210): Word { whole: 5 }. `f42599a2`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### 3. Reading a field of it is allowed only in a @system block (E1901), also by a pattern, … `aca82704`

Tested by `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### 4. sys.size_of<T>() and sys.align_of<T>() give the size and the alignment of a type, in … `aef80a5e`

Tested by `programs` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### 5. sys.offset_of<T>("field") gives the byte at which a field starts. `dcabafae`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, `wrong_uses` in `bootstrap/crates/driver/tests/layout.rs`.

### 6. read and write of an address work at every byte, so they can be used for a field of a … `c8d91d08`

Tested by `compares_with_a_c_compiler` in `bootstrap/crates/driver/tests/layout.rs`, which changes packed fields at every byte.

### 7. There are no fields of single bits. `e4ed9110`

Not testable: it says what the language doesn't have.

### 8. sys.static_of<T>(align: 4096) gives memory whose address is a multiple of align, a power … `1a5f9054`

Tested by `aligned_memory` in `bootstrap/crates/driver/tests/bare.rs`.

## Memory access

### 1. sys.allocate(size) gives the address of new memory with size bytes, aligned to 16, and … `145cc19e`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`, `allocate_nothing` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### 2. p.volatile_read() and p.volatile_write(x) are for the registers of a device. `7336570f`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`, `one_access_each` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### 3. A volatile access says nothing to other threads. `623e0dbf`

Not testable: it says what a volatile access doesn't promise.

### 4. An atomic operation takes a sys.Order as its last argument, which is known during … `0547d4ce`

Tested by `accesses` in `bootstrap/crates/driver/tests/memory.rs`, `one_access_each` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### 5. atomic_load can't have .Release or .AcquireRelease, and atomic_store can't have .Acquire … `de22bb79`

Tested by `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### 6. sys.fence(order) orders the reads and writes around it, volatile ones too, without an … `06d52235`

Tested by `one_access_each` in `bootstrap/crates/driver/tests/memory.rs`, `refused` in `bootstrap/crates/driver/tests/memory.rs`.

### 7. Atomic<T> of std/sync has no orders. `db971dce`

Not testable: it says what the type doesn't have.

### 8. sys.lend_at(at, f) lends the value at the address at to f, and gives the result or the … `007a7dcd`

Tested by `lent_in_place` in `bootstrap/crates/driver/tests/memory.rs`, `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `lent_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

## The image

### 1. A binary for none-x64 is an ELF file without a table of libraries: … `36513085`

Tested by `the_image` in `bootstrap/crates/driver/tests/bare.rs`, `the_command_line` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. image] in tsootr.toml says where the program is in memory. `8adac561`

Tested by `image_values` in `bootstrap/crates/resolve/tests/packages.rs`, `the_image` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. The program starts with main, which takes nothing, returns Never and has no fails clause … `a0508f02`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### 4. Before main, the program goes to its own stack. `1bad1e8c`

Tested by `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`, `many_boots` in `bootstrap/crates/driver/tests/boot.rs`.

### 5. The program never uses memory below the stack pointer, so an interrupt can use the same … `c2c4ec43`

Tested by `nothing_below_the_stack` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`, `a_trap_after_every_instruction` in `bootstrap/crates/driver/tests/boot.rs`.

### 6. Three UInt that begin at sys.stack_limit() belong to the running stack: the limit, how far … `4d140e7d`

Tested by `a_whole_kernel` in `bootstrap/crates/driver/tests/boot.rs`, `flows` in `bootstrap/crates/driver/tests/boot.rs`.

### 7. One processor runs the program. `c5d7969d`

Not testable: it says what a program may expect.

## What the target has

### 1. Everything that is only computation works: numbers, texts, collections, closures, traits, … `c72e3caa`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. These need a system, and using them is an error that names the place (E1906): tasks … `c4cf299e`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. main holds no capability, because no system provides one. `50ed0b97`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`, `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### 4. Only code that the program can reach counts. `45c3bbf4`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`.

### 5. tsootr test builds the tests of the package for this computer, where they can use … `c5a3b211`

Tested by `the_command_line` in `bootstrap/crates/driver/tests/bare.rs`.

## Memory

### 1. The runtime asks a function of the program for memory: the one with @supplies(pages). `d0f02cac`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. A program without such a function can't allocate. `bc1b43c5`

Tested by `what_the_target_lacks` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. The supplying function can't allocate itself, also not through other functions (E1907). `f8575f8f`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`.

### 4. The runtime divides the memory into blocks and uses them again. `b3475a04`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

## The end of a program

### 1. The program has one function with @supplies(panic). `63cb1000`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. The runtime calls it when a panic reaches the end of main, after every defer and drop has … `83489ba6`

Tested by `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`, `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. report.lines(f) calls f with each line of the text that other programs write to standard … `2903a990`

Tested by `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`.

### 4. A report never allocates, and neither can the function that shows it (E1907). `6fb746d7`

Tested by `what_the_program_supplies` in `bootstrap/crates/driver/tests/bare.rs`, `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`, `panics_without_memory` in `bootstrap/crates/driver/tests/bare.rs`.

### 5. After a fatal error, the function runs on a small stack of its own, 16 KB, because the … `7081e4cc`

Tested by `ends_at_once` in `bootstrap/crates/driver/tests/bare.rs`.

### 6. At most eight panics can wait for each other, each caught by an isolate in a drop that … `c883bc46`

Tested by `memory_from_the_program` in `bootstrap/crates/driver/tests/bare.rs`.

## Instructions of the processor

### 1. These functions exist for none-x64. `643861ed`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. The number of a control register is known during compilation. `39263a98`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. The compiler never removes such a call, repeats it, or moves it past another one or past … `ec75e536`

Tested by `instructions_of_the_processor` in `bootstrap/crates/driver/tests/bare.rs`.

### 4. interrupts_off, interrupts_on, wait_for_interrupt, load_segments and write_control are … `a5b43759`

Not testable: the compiler keeps the order of all reads and writes, so nothing shows the difference yet.

### 5. No interrupt can come between the two instructions of wait_for_interrupt. `735c7941`

Tested by `instructions_of_the_processor` in `bootstrap/crates/driver/tests/bare.rs`.

### 6. interrupts_on is a @system function and interrupts_off isn't: turning them on lets other … `f644f3ed`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

## Interrupts

### 1. A function with @interrupt takes a sys.Interrupted, and a UInt as well when the processor … `93744c83`

Tested by `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. sys.interrupt_entry(f) gives the address of the entry of f, the name of such a function … `36e1124f`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. The entry saves every register that compiled code uses, those for floats included, and … `773447e8`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `interrupts` in `bootstrap/crates/driver/tests/boot.rs`.

### 4. sys.Interrupted is a @repr(C) struct with what the processor saved: address, … `d39a5931`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `interrupts` in `bootstrap/crates/driver/tests/boot.rs`.

### 5. The function runs on the stack that the processor chose: the interrupted one, or one that … `a890bb8c`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### 6. The function can't allocate, by the rules of @no_alloc but with the error E1908, … `6762e4e2`

Tested by `wrong_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `unknown_functions_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `contracts_in_interrupts` in `bootstrap/crates/driver/tests/bare.rs`.

### 7. A panic in it never reaches the interrupted code. `3fd55e47`

Tested by `interrupts` in `bootstrap/crates/driver/tests/bare.rs`, `interrupts` in `bootstrap/crates/driver/tests/boot.rs`.

### 8. Other code can call such a function like any other, with sys.Interrupted.example(), whose … `44d74ede`

Tested by `wrong_instructions` in `bootstrap/crates/driver/tests/bare.rs`.

## Functions that the program supplies

### 1. @supplies(pages) and @supplies(panic) stand on a function without type parameters, with … `3a0071ff`

Tested by `forms_of_supplied_functions` in `bootstrap/crates/driver/tests/bare.rs`.

### 2. A program has at most one function for each. `ada2ed06`

Tested by `forms_of_supplied_functions` in `bootstrap/crates/driver/tests/bare.rs`.

### 3. On a target with a system they have no effect. `3e865af6`

Tested by `the_command_line` in `bootstrap/crates/driver/tests/bare.rs`.

## Testing system code

### 1. tsootr test has --sys-check on when the package has code = true, and --no-sys-check turns … `2d8d7d50`

Tested by `in_tests` in `bootstrap/crates/driver/tests/memory.rs`, `not_in_a_finished_program` in `bootstrap/crates/driver/tests/memory.rs`, `accesses` in `bootstrap/crates/driver/tests/memory.rs`.

### 2. It checks all system code of the program, also that of dependencies and of the standard … `196303a9`

Tested by `in_tests` in `bootstrap/crates/driver/tests/memory.rs`, `mistakes` in `bootstrap/crates/driver/tests/memory.rs`. The CI also runs the compiled programs of the link crate with the checks.

### 3. It finds an access to memory that is not, or no longer, in use: before or behind a block, … `67195ac7`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`.

### 4. It knows the blocks of sys.allocate, sys.with_ptr and sys.static_of, and those of … `a13b117e`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`.

### 5. A package that divides such memory itself says so with sys.mark_free(p, size) and … `d634bc13`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `no_mistakes` in `bootstrap/crates/driver/tests/memory.rs`.

### 6. A mistake isn't a panic: no drop and no defer runs, because memory may already be wrong. `516b4ac3`

Tested by `mistakes` in `bootstrap/crates/driver/tests/memory.rs`, `in_tests` in `bootstrap/crates/driver/tests/memory.rs`.

### 7. A test that passes isn't a proof. `b43275ac`

Not testable: it says what the check doesn't find.
