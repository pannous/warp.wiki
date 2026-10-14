# The warp command

`warp app.warp` runs a program; `warp eval '…'` runs a line of code; `warp help` lists every command.
`warp '2+3'` runs code too, even when it starts with a command's name as a variable: `warp 'lower = "abc"; lower'`
gives "abc", not the `lower` command.

```sh
warp app.warp              # run it
warp build app.warp        # the executable app plus app.wasm next to it
warp dev page.warp         # serve a page, reloaded when it changes
warp serve app.warp        # serve its page and routes
warp app page.warp         # show its page in a window of its own (macOS web view)
```

`warp build` makes a standalone executable (no warp needed to run it) and writes the WebAssembly module beside it;
`--wasm` makes only the module, `--exe` only the executable. A page program builds into an app that shows its page.
A plain run writes no executable unless `WARP_EXECUTABLE=1` is set.

## Warnings

`--no-hints`, `--warnings=<level>` and `--strict[=<level>]` choose which warnings show and which fail: [[warning]].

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
write("../x.txt", "a")     // writing ../x.txt through ..: … only inside the state folder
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
