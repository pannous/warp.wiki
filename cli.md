# The warp command

`warp app.warp` runs a program; `warp eval '…'` runs a line of code; `warp help` lists every command.
`warp '2+3'` runs code too, even when it starts with a command's name as a variable: `warp 'lower = "abc"; lower'`
gives "abc", not the `lower` command.

```sh
warp app.warp              # run it
warp build app.warp        # the executable app, with the runtime.wasm and modules/ it loads beside it
warp build --site page.warp  # the page as a static site, site/ beside it (--site=<folder>), any static host serves it
warp dev page.warp         # serve a page, reloaded when it changes
warp serve app.warp        # serve its page and routes
warp app page.warp         # show its page in a window of its own (macOS web view)
```

`warp build` makes a standalone executable (no warp needed to run it), with the modules it loads at run time beside it;
`--wasm` makes the WebAssembly modules instead (app.wasm, app.full.wasm, app.mod.wasm). Later (decision build-kinds-detected): `warp build` detects the kind of program, so a page program builds into an app
that shows its page, and a program with routes builds a server; no option word.
`--wasm`'s compile gives three modules:
- `app.full.wasm`: the program with warp's whole runtime copied in front of it, as compiled
- `app.wasm`: that one trimmed: what the program never reaches of the runtime is dropped and the rest optimized, by
  Binaryen's `wasm-opt` (`brew install binaryen`). `--trim=unused` only drops, `--trim=none` keeps it as compiled
- `app.mod.wasm`: the program alone, importing the runtime from `runtime.wasm` (beside warp), which a host instantiates
  once and shares between programs; warp runs it so, as the browser playground does
A plain run (`warp app.warp`, `warp run app.warp`) writes no files.
An executable calls C functions as warp does (`use c`, `use sqlite3`): it carries their signatures, which the compiler
keeps in the module, and loads the library where it runs.
Later: a page program's build also writes app.wasm for a web page, with the modules it imports as .wasm files beside it.

## Formatting

`warp format app.warp` writes the one canonical layout of warp code in place; give it files or folders.
`warp lint` is the same command.

```sh
warp format samples            # rewrite every .warp file below samples/
warp format check app.warp     # only list what would change: app.warp:3: layout: <rule>, exit 1 if anything would
warp format hash-comments a.warp   # also turn // comments into # comments
warp beautify app.warp         # the layout plus the best-practice rewrites (so far: // comments become #)
warp format help               # the usage
```

The layout: tabs, `name: value` (a parameter's type too: `area(width: int, height: int)`), every binary operator
spaced (`x = a + b * 2`), one space after a comma, list separators as written. Formatting never changes what a
program means: whitespace can be meaning in warp (`f it-1`, `1 -1`), so every change is checked by parsing before
and after, and one that would change the program is left out. A file that does not parse is reported and kept.

Soft hints come with every run but never fail it: abbreviations (`cnt` → count) and `//` comments (`#` reads better; `//` is a
comment, floor division is `/!` or `÷`); a hint that `warp beautify` resolves names that command with the file. Only warp files are changed: `.warp` and `.wasp` files and scripts whose
first line is a `#!` line running warp. Folders named `golf/` are skipped (code golf counts bytes).

The options are words, not `--flags`: see the [[style guide|style-guide]].

## Warnings

`--no-hints`, `--warnings=<level>` and `--strict[=<level>]` choose which warnings show and which fail: [[warning]].

## Options

`warp help options` lists them, each before the command or file: `--no-window` (no window: a painting is written as a
PNG; or `WARP_WINDOW=0`), `--mute` (no sound, or `WARP_SOUND=0`), `--no-hints`, `--lib <folder>` (compile with that
lib/), `--backtrace`, `--profile`; `warp fuel <steps> app.warp` counts steps. A CI machine runs with `--no-window
--mute`. Everything else a program chooses is written in the program, never in an environment variable.

## Build modes

A word before the program picks the build mode, as C's `-O` levels do: `warp release app.warp`.

| mode | errors name their file:line | numbers | built module |
|---|---|---|---|
| `debug` (the default) | yes, in used files and library modules too | exact | optimized |
| `release` | no | exact | optimized |
| `fast` | no | ints wrap at 64 bits, no runtime checks | optimized |
| `small` | no | exact | smallest (`wasm-opt -Oz`) |

`warp fails.warp` says `index out of range … at fails.warp:5:2`; `warp release fails.warp` says the same without the
place. `--fast` is an older spelling of `warp fast`.

## Exit status

A whole-number result is the program's exit status: a file ending in `42` exits with 42, so a script can tell the
shell how it went. Any other result, a float too, exits 0; a failed run exits 1.

## Other programs

`exec sh "ls -l"` runs a command (without a shell) and gives what it printed; a failing command is an error with its
exit status.

## Sandbox

`warp --sandbox program.warp` runs a program you do not trust, as hosted programs run: it reaches the network
(`fetch`), but writes files only inside the state folder (the working directory, `..` and symbolic links refused) and
starts no process, sound player, MIDI sender or C library. A refused word is the error "capability denied", naming
the flag:

```text
exec sh "echo hi"          // os.exec needs the process capability, which warp --sandbox does not grant
write(../x.txt, "a")       // writing ../x.txt through ..: … only inside the state folder
```

## Proofs

`warp verify file.warp` tests and proves the file's [[laws]] with Lean. `warp types file.warp` shows the program in [[W0]],
warp's type model proved in Lean, and compares the model's verdict and value with warp's own:

```text
W0: [.bind "x" .var none (.int (3)) false, …]
model: Accepted("int")
warp: Accepted
```

The first run builds the model, which takes minutes (card types-first-run).
