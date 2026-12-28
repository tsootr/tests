# Tests for the language

A test for each numbered rule of the [language reference](https://github.com/tsootr/reference/blob/main/README.md). They say what is right for every compiler of Tsootr, and contain no mark for one of them: each compiler keeps its own list of what it can't do yet.

`rules/` has a page for each page of the reference, and an entry for each rule. How an entry is written is described in [tests for the rules](https://github.com/tsootr/bootstrap/blob/main/docs/internals/specs/doc-tests.md#tests-for-the-rules).

`frozen/` has copies of the example programs, which have to keep working ([more](frozen/README.md)).

The compiler in [bootstrap](https://github.com/tsootr/bootstrap/blob/main/README.md) runs them, and has this repository as a submodule. There are no checks here.

## Licence

[MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), as you choose.
