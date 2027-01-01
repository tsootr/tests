# Tests for the rules about [versions](https://github.com/tsootr/lang/blob/main/docs/rules/30-versions.md)

The rules `R30xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

## Numbers

### R3001 Everything has one version `f7c4e602`

Tested by `version` in `bootstrap/crates/driver/tests/cli.rs`.

### R3002 Before 1.0.0, only the last number grows `f2a10d20`

Not testable: it says how later versions are numbered.

### R3003 The change log names each change `62d2ebc5`

Not testable: it says how the change log is written.

### R3004 From 1.0.0 on, a program keeps working `1dd1c3e9`

Not testable: it is a promise about later versions.

## The core

### R3005 What belongs to the core `de303a08`

Not testable: it is a definition.

### R3006 What doesn't belong to the core `417c43a4`

Not testable: it is a definition.

## Changes of the core

### R3007 The core changes in three ways `a0dd5e9e`

Tested by `frozen_programs` in `bootstrap/crates/driver/tests/frozen.rs`.

### R3008 The core is broken only for a mistake in the language `2508ddf6`

Not testable: it says how a decision is made.

### R3009 A new keyword or prelude name needs an edition `53935e84`

Not testable: it is a promise about later versions.

### R3010 A new method in the prelude is an addition `f9c7f614`

Not testable: it says how a change is named.

### R3011 A new lint that warns is an addition `5b4f7820`

Not testable: it says how a change is named.
