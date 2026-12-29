# Tests for the rules about [the layout](https://github.com/tsootr/lang/blob/main/docs/rules/31-layout.md)

The rules `R31xx`. How an entry is found, and what the word at its end is for, is explained in [memory](memory.md).

The tests are in `lang/src/fmt/fmt_test.tsr`, and each of them also shows that a second pass changes nothing. `bootstrap` has the examples of `bootstrap/crates/fmt/tests/rules.rs`.

## What it does to a file

### R3101 A level is 4 spaces `9dfcd721`

Tested by `R3101: a level is 4 spaces` in `lang/src/fmt/fmt_test.tsr`.

### R3102 A line has at most 100 characters `592145b7`

Tested by `R3102: a line has at most 100 characters` in `lang/src/fmt/fmt_test.tsr`.

### R3103 Lines end without spaces `6571cf68`

Tested by `R3103: lines end without spaces` in `lang/src/fmt/fmt_test.tsr`.

### R3104 A file with a syntax error isn't changed `0864abdd`

Tested by `fmt_formats_and_checks` in `bootstrap/crates/driver/tests/cli.rs`.

### R3105 The layout doesn't depend on how the code was laid out `b2936e2a`

Tested by `R3105: the layout of the file doesn't count` in `lang/src/fmt/fmt_test.tsr`.

### R3106 Formatting changes only spaces, commas and the order of imports `ac0984bc`

Tested by `R3106: only commas are added and removed` in `lang/src/fmt/fmt_test.tsr`.

### R3107 One blank line stays `532e1855`

Tested by `R3107: one blank line stays` in `lang/src/fmt/fmt_test.tsr`.

### R3108 Some blank lines are removed `5e1a474d`

Tested by `R3108: some blank lines are removed` in `lang/src/fmt/fmt_test.tsr`.

### R3109 A blank line follows the imports `26c1a1a4`

Tested by `R3109: a blank line follows the imports` in `lang/src/fmt/fmt_test.tsr`.

## Comments

### R3110 A comment on a line of its own stays there `03683042`

Tested by `R3110: a comment on a line of its own stays there` in `lang/src/fmt/fmt_test.tsr`.

### R3111 A comment behind code stays behind it `a00093ca`

Tested by `R3111: a comment behind code stays behind it` in `lang/src/fmt/fmt_test.tsr`.

### R3112 Comments behind code stand in one column `0077c0c0`

Tested by `R3112: comments behind code stand in one column` in `lang/src/fmt/fmt_test.tsr`.

### R3113 A `/* … */` stays where it is `99514fe0`

Tested by `R3113: a block comment stays where it is` in `lang/src/fmt/fmt_test.tsr`.

### R3114 The text of a comment is never changed `16582a2a`

Tested by `R3114: the text of a comment is never changed` in `lang/src/fmt/fmt_test.tsr`.

## Spaces

### R3115 A space stands on both sides of an operator between two values `7475c220`

Tested by `R3115: a space stands on both sides of an operator` in `lang/src/fmt/fmt_test.tsr`.

### R3116 A space follows `,`, `:` and `;` `9515ee6e`

Tested by `R3116: a space follows a comma, a colon and a semicolon` in `lang/src/fmt/fmt_test.tsr`.

### R3117 No space stands inside `( )`, `[ ]` and `< >` `62a3a2e9`

Tested by `R3117: no space stands inside brackets` in `lang/src/fmt/fmt_test.tsr`.

### R3118 A space stands inside `{ }` on one line `46d63c15`

Tested by `R3118: a space stands inside braces` in `lang/src/fmt/fmt_test.tsr`.

### R3119 No space stands around `.`, `?.`, `..` and `..=` `49296a1a`

Tested by `R3119: no space stands around a dot or behind a prefix` in `lang/src/fmt/fmt_test.tsr`.

### R3120 A space stands between two words `dbfe0a7b`

Tested by `R3120: a space stands between two words` in `lang/src/fmt/fmt_test.tsr`.

## Where lines end

### R3121 A form is on one line if it fits `9ad70be0`

Tested by `R3121: what is around breaks first` in `lang/src/fmt/fmt_test.tsr`.

### R3122 A broken list has a line for each part `2b1aecf9`

Tested by `R3122: a broken list has a line for each part` in `lang/src/fmt/fmt_test.tsr`.

### R3123 A broken list of numbers fills its lines `fb058aac`

Tested by `R3123: a broken list of numbers fills its lines` in `lang/src/fmt/fmt_test.tsr`.

### R3124 A blank line between two parts breaks a list `cac060d9`

Tested by `R3124: a blank line breaks a list` in `lang/src/fmt/fmt_test.tsr`.

### R3125 The last argument can have the ends of the lines `9c35f057`

Tested by `R3125: the last argument can have the ends of the lines` in `lang/src/fmt/fmt_test.tsr`.

### R3126 A tuple with one part keeps its comma `ff6d7f39`

Tested by `R3126: a tuple with one part keeps its comma` in `lang/src/fmt/fmt_test.tsr`.

### R3127 Attributes and invariants break a struct or an enum `11146e97`

Tested by `R3127: attributes and invariants break a struct or an enum` in `lang/src/fmt/fmt_test.tsr`.

### R3128 The body of a declaration is always broken `9af22dfc`

Tested by `R3128: the body of a declaration is always broken`, `R3128: the body of a subscript is always broken` in `lang/src/fmt/fmt_test.tsr`.

### R3129 Another block is on one line if one statement is in it `983bbe25`

Tested by `R3129: another block is on one line if one statement is in it` in `lang/src/fmt/fmt_test.tsr`.

### R3130 The branches of an `if` are all on one line, or none is `c730f632`

Tested by `R3130: the branches of an if are all on one line, or none is` in `lang/src/fmt/fmt_test.tsr`.

### R3131 Members and arms have lines of their own `d75654fa`

Tested by `R3131: members and arms have lines of their own` in `lang/src/fmt/fmt_test.tsr`.

### R3132 A comma follows an arm `1364422e`

Tested by `R3132: a comma follows an arm that doesn't end with a block` in `lang/src/fmt/fmt_test.tsr`.

### R3133 A `catch` with one arm can be on one line `578324ed`

Tested by `R3133: a catch with one arm can be on one line` in `lang/src/fmt/fmt_test.tsr`.

### R3134 A line begins with the operator `9ff13e6d`

Tested by `R3134: a line begins with the operator`, `R3134: operators of another level stay together` in `lang/src/fmt/fmt_test.tsr`.

### R3135 A line begins with the `|` between patterns `83e7de16`

Tested by `R3135: a line begins with the | between patterns` in `lang/src/fmt/fmt_test.tsr`.

### R3136 Three calls or more have a line each `8c5dcb7b`

Tested by `R3136: three calls or more have a line each` in `lang/src/fmt/fmt_test.tsr`.

### R3137 The first call stays with a short name `51545a75`

Tested by `R3137: the first call stays with a short name` in `lang/src/fmt/fmt_test.tsr`.

### R3138 `fails` and `with` stay on the line of the function `f53841ef`

Tested by `R3138: fails and with stay on the line of the function` in `lang/src/fmt/fmt_test.tsr`.

### R3139 Otherwise each clause has a line `0bd4c254`

Tested by `R3139: otherwise each clause has a line` in `lang/src/fmt/fmt_test.tsr`.

### R3140 `=> value;` follows the function on its line `5f2d5d4a`

Tested by `R3140: a short body follows the function on its line` in `lang/src/fmt/fmt_test.tsr`.

### R3141 Each attribute of a declaration has a line `eb681a05`

Tested by `R3141: each attribute of a declaration has a line` in `lang/src/fmt/fmt_test.tsr`.

## Imports

### R3142 Imports stand in three groups `9c27602f`

Tested by `R3142: imports stand in three groups` in `lang/src/fmt/fmt_test.tsr`.

### R3143 A group is sorted by path `a43abdfe`

Tested by `R3143: a group is sorted by path` in `lang/src/fmt/fmt_test.tsr`.

### R3144 The names in an import are sorted `ee4a03c0`

Tested by `R3144: the names in an import are sorted` in `lang/src/fmt/fmt_test.tsr`.

### R3145 A comment above an import moves with it `f7d9b229`

Tested by `R3145: a comment above an import moves with it` in `lang/src/fmt/fmt_test.tsr`.

### R3146 An import that nothing uses stays `b61cebe8`

Tested by `R3146: an import that nothing uses stays` in `lang/src/fmt/fmt_test.tsr`.

## What is never changed

### R3147 Texts are never changed `d161d421`

Tested by `R3147: texts are never changed` in `lang/src/fmt/fmt_test.tsr`.

### R3148 The code in a `quote` isn't changed `4ba72802`

Tested by `R3148: the code in a quote isn't changed` in `lang/src/fmt/fmt_test.tsr`.
