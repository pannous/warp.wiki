# use cargo

Rust crates from crates.io work with one line:

```warp
use cargo strsim
strsim.levenshtein("kitten", "sitting")   // 3
```

`use crate "strsim"` is the same, and `use cargo strsim as s` picks the name.

A struct that the crate constructs becomes a handle, and its methods work on it:

```warp
use cargo regex
digits = regex.Regex("[0-9]+")
digits.replace_all("call 555 1234", "#")   // "call # #"
```

Functions of a type are written like in Rust, and a struct's public fields read like fields:

```warp
use cargo semver
version = semver.Version.parse("1.4.2")
version.minor                                       // 4
semver.VersionReq.parse(">=1.2").matches(version)   // yes
```

Errors come back as warp errors: `regex.Regex("a(")` fails with "unclosed group".

## How it works

A crate has no stable ABI of its own, so warp generates a small wrapper crate for it. The wrapper exports every public
function whose types can cross into warp: texts, numbers, bools, bytes, lists, options, results, and structs the
crate constructs. It is built once per machine into a WebAssembly component (`~/.cache/warp/crates`) and loaded like
[[wasm]] components (`use wasm "lib.wasm"`). The generated interface lies next to it, as `<crate>@<version>.wit`.

The first `use` of a crate needs cargo and `rustup target add wasm32-wasip2`, and takes 10 to 60 seconds. After that,
the crate loads at once, offline too.

A crate whose API is only traits or generics (sha2) is refused with a message that says so.
Not yet: picking a version in the `use` line, and the browser playground.
