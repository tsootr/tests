# Tests for the rules of [versions.md](https://github.com/tsootr/reference/blob/main/versions.md)

## Versions

### 1. The reference, the standard library and the compiler have one version together. `6193c627`

Tested by `version` in `bootstrap/crates/driver/tests/cli.rs`.

### 2. Before 1.0.0, only the last number grows. `5e92d800`

Not testable: it says how later versions are numbered.

### 3. The change log lists each version with its date, and each change under one of four … `e3dfd34d`

Not testable: it says how the change log is written.

### 4. From 1.0.0 on, all later versions with the same first number accept each program of the … `2a3ed56d`

Not testable: it is a promise about later versions.

## The core

### 1. The core is what these pages say: names and bindings, expressions, functions, types, … `95eaf382`

Not testable: it is a definition.

### 2. These belong to the core as well: the prelude, std/sync, the format of tsootr.toml, the … `dd778dbc`

Not testable: it is a definition.

### 3. These don't belong to the core, also where a page of the core mentions them: `84770ee3`

Not testable: it is a definition.

## Changes of the core

### 1. The core changes in three ways only: `9a08a8df`

Tested by `frozen_programs` in `bootstrap/crates/driver/tests/frozen.rs`.

### 2. The core is broken only to remove a mistake of the language that can't be corrected in … `255b319f`

Not testable: it says how a decision is made.

### 3. A new keyword, or a new name in the prelude, isn't an addition. `1b01c3ab`

Not testable: it is a promise about later versions.

### 4. A new method of a type or a trait in the prelude is an addition, although a program can … `7de6af61`

Not testable: it says how a change is named.

### 5. A new lint that gives a warning is an addition. `1be9ec21`

Not testable: it says how a change is named.
