# Programs that keep working

Each folder has the example programs as they were at a [version](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#versions) of the language: those that this version could compile. Every compiler checks them, runs their tests, and compares what the single files write with their `// Output:` lines.

The copies stay as they are. They use the standard library, which isn't frozen: when a change of it breaks a copy, the copy is corrected in the same step, and the change log says so. When a change of the core breaks one, the [rules for such changes](https://github.com/tsootr/lang/blob/main/docs/rules/README.md#versions--changes-of-the-core) hold.
