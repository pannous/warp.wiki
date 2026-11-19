# wasm-representation

Warp is wasm native: 

Everything is in the language is designed around the capabilities and constraints of WASM, and maps natively and directly wherever it makes sense, without being limited by the current state.

Whatever wasm already expresses, we take by convention from wasm’s standard sections. Only what wasm erases goes into our wap section, and we write that as plain warp [[data]].

By convention, from wasm itself:

- Names: wasm’s standard name section already holds names for functions, locals, types and fields. Tools such as browser devtools and wasm-objdump read it. We use it instead of inventing our own.
- Public versus private: exported means public; anything not exported stays inside the module.
- Dependencies: each module a file uses becomes the module name of its imports, so the import section already lists them.
- Top-level statements: they become the wasm start function.
- Classes: a class’s shape comes from its GC struct type plus the type and field names in the name section.
- Source positions: the existing sourceMappingURL convention, rather than our own scheme.

Explicit, in the wap section, because wasm erases it:

- Real types. wasm can’t tell int from bool, char or an enum case, or text from a list. They all become an integer or an array reference. So we store each export’s full signature: parameter names and types, results, and optional types.
- Default parameter values. A caller needs them to call f(x) when f has y = 1.
- Overload sets: which exports are overloads of one name, such as + for numbers and for texts. Export names stay plain, which keeps JavaScript callers happy; the grouping goes in the section.
- Enum cases and class field defaults.
- Rules, operators and aliases the module declares. A use brings in syntax too, and none of that is in the compiled code.
- Generic or inlinable functions as source. A function over any list can’t be precompiled for every element type, so its body goes along as warp text and the importer compiles a copy for its own types. The same goes for 
- Constants the importer folds in at compile time.
- Facts that change how callers type, such as “never returns”.
- A version warp.build stamp section: the compiler hash, the layout version of values in memory, and the source hash, so a stale module is refused loudly. 
- Doc comments of exported functions, a separate section that a release build can strip.

Format: The wap section is a header file in warp format: the module’s declarations as plain warp text, for example `export add(a: int, b: int = 1) as int`, plus its rules and enums. The reader then runs the normal reader and declare stages on it. That needs no new binary format and no second schema, and reading a .wasm reuses about 90% of reading a .wap
TODO: All modules must declare the header in exactly the correct format so that we can just copy it into the module.

A declaration is `export` and a signature without a body: the body is in the module's code. Without the word, `add(a: int, b: int = 1) as int` would read as a call converted to int, so the word keeps the header plain warp that reads one way. `export` is the existing word for what a module shows (decision library-word-visibility); what a module does not export is private, so a header needs no `private`. `import` is kept for the other direction: a function a program declares that some module without a header supplies (a foreign call).

A built-in needs no keyword of its own: it is already declared like any function, its body a primitive, `char(code: int): char := prim i32_wrap_i64(code)` (wap/preload). Its header line keeps that body, as any inlinable body does, so the importer emits the wasm instruction in place instead of a call.
