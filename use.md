# use

`use`     keyword includes abstract high level bundles, e.g. use graphics
`import`  keyword includes other wasp/wasm/(etc?) modules semantically
`include` keyword includes other wasp/text files in place, as they are

`require` keyword is an alias for import

## Library folders

`use <name>` finds a module beside the program, else in `lib/` or a folder right in it (`lib/native/` holds the C
bindings, `use raylib`), a name found in two of those refused; a standard module's words also work without the `use`
(naming `sha256` brings hash). `lib/extra/` holds non-standard modules, used only by path or an explicit `use`, never
by their words. After its `use`, a module's qualified words may be called bare: `use json; parse "[1, 2]"` is
`json.parse`; a program's own definition of the word wins. `lib/host/` holds the modules the native driver links itself (native_host: window, sound, platform):
no program uses them, and their words (`width`, `held`) never bring them in, so a program's free `width` opens no
window. Why, and how to add a module to each folder: [[standard library|standard-library]] "Library folders".

## standard modules

A standard module (math, ...) is compiled together with the program, and only the definitions the program reaches come along;
whatever the finished module never calls is dropped. So types flow across the whole program and a small program
stays small. There is no shared std module: each program carries its own copy, which costs caching across apps but
keeps whole-program types and the size budget.

Bound at run time are only what is not known when the program is built: imported `.wasm` modules and components,
foreign calls, a site's per-route modules, and code compiled while the program runs (`run_block`).
A `.wasm` module warp compiled carries its declarations (types, defaults, overloads, rules) in its wap section, so
`use` reads it like source: [[wasm-representation]].

## your own function of the same name

A function you define with the arguments of a used module's function replaces it in your program, with a warning:

```warp
use sound
play(x) := print "mine"   // warning: play replaces sound's play(tone) …; rename yours to keep both
```

The module's own code keeps calling its own `play`. A definition with another number of arguments adds to the
module's word instead (`clamp(x)` beside math's `clamp(x, low, high)`), and modules the program needs without a `use`
(`beep` brings sound) never warn.

## which word a name means

A name means the nearest definition: a local, then a parameter, then the program's own, then a used module's, then the
standard language's. Two used modules defining one word with the same parameter types are refused, naming both places,
unless both definitions are identical; `a.twice(3)` picks module a's word. A variable named like a module hides it.

## folder, package and project scope

Other files are visible only on request (user, 2026-10-03; an automatic folder scope was tried and revised the same day):

```wasp
use folder    // every .wasp / .warp file in the folder of this file
use package   // every file below the package folder: the nearest folder holding <folder name>.wasp
use project   // every file below the project root: the nearest folder holding .git
```

A name comes from the scope only when the file binds it nowhere itself (the file wins), together with the definitions
that one needs and that file's own `use`s; files are read lazily, by name. Two files defining a used name differently
is an error naming both; the same definition in both is fine. Hidden folders, `packages/`, `target/` and nested
repositories are outside every scope. Inline code (`warp "use folder; area(3)"`) starts from the working directory.
(`test_use_scopes`, `test_folder_scope`, fixtures tests/wasp/folder_*, shapes_package, project_scope)

## packages

A name without a local module (`name.wasp` in `.`, `include`, `lib`, `src`, …) is a package of the default registry
[warp-packages](https://github.com/pannous/warp-packages): fetched once into `packages/<name>`, its `<name>.warp` loaded.

```warp
use colors
to_hex(mix(from_hex("#ff0000"), from_hex("#0000ff"), 0.5))   # "#800080"
```

The registry holds one folder per package, its versions tagged `colors@1.0.0`. A folder whose manifest `package.warp`
names a `repository` is a proxy for that repository: `use uniscript` fetches github.com/pannous/uniscript at the
proxy's version and calls its prebuilt C library through the binding beside the manifest.

```warp
// uniscript/package.warp in warp-packages
repository: pannous/uniscript
version: 1.0.10
library: "c/ffi/uniscript_c"
```

`packages.warp` in warp's repository only pins or redirects: `colors: 1.0.0` (the registry's tag),
`uniscript: "pannous/uniscript@1.0.11"`, `name: owner/repo` or a git url (its default branch), and the long form
`{repository: owner/repo, version: 1.2.3}`. On the command line it is the same program: `warp use uniscript`;
`warp fetch [name…]` fetches packages without running anything.

## Rust crates

`use cargo regex` uses a crate from crates.io: its functions are called as `regex.escape("a.b")` ([[cargo]]).

## JavaScript

`use js Math` reaches a JavaScript global: `Math.max(2, 3)` is 3. A member the web's interfaces don't declare (`document.nonsense()`) is a compile error; JavaScript's own globals such as `Math` are checked only when called. A warp function given to JavaScript is a JavaScript function: `Array.from([1, 2], x => x * 2)` is [2, 4], each call handing it as many of JavaScript's arguments as it takes. Pass a lambda or a function the program defines; a function held as `any` is refused. In the playground the program's JavaScript is the page's. Natively it runs in a hidden web view at the origin warp://localhost, so a fetch from it sends that Origin, its localStorage is its own (warp's `local[…]` is the program's database), it runs no service workers, and a function JavaScript calls can't call JavaScript itself.

## versions

```text
# one of these
use uniscript version 1.0.0   // exactly this version
use uniscript from 1.0        // this one or later
use uniscript >= 1.0          // the same
```

A module declares its own version with a top level `version 1.0.0`. A version its default branch does not satisfy
comes from the matching git tag (`v0.1.0`).

`version` is a soft keyword: a keyword only before a version (`version 1.10`, `version "1.10"`), otherwise a plain
name (`version = 2`). A number with two dots or more is a version literal: `1.2.3`, also as git tags write it: `v1.2.3`
(`v2` and `v1.2` stay names and member access).
Versions compare part by part: `1.9 < 1.10.0`, `1.2.0 == 1.2`.
A package used twice is loaded once; a second `use` asking for another version is an error naming both.

## script

`use script` turns on script mode: the os, file, net and shell words and paths without quotes (`ls ~/`), see [[script]].

`use math` is the module with readable names (`floor`, `sin`); raw C math is `use cmath`.
