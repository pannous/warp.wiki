# YAML, TOML and INI

Configuration text read into maps and lists and written back: a practical YAML 1.2 subset (parse_yaml, parse_yaml_all, to_yaml), TOML 1.0 (parse_toml, to_toml), INI (parse_ini, to_ini; values stay texts).

```warp
use yaml
use toml
use ini
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
use yaml
parse_yaml("name: warp\nversion: 1.5\ntags: [lang, wasm]\n")
```
→ `{name: "warp", version: 1.5, tags: ["lang", "wasm"]}`

```warp
use yaml
to_yaml({name: "warp", tags: ["lang", "wasm"]})
```
→
```
name: warp
tags:
  - lang
  - wasm
```

```warp
use toml
parse_toml("title = \"demo\"\n[server]\nport = 8080\nhosts = [\"a\", \"b\"]\n")
```
→ `{title: "demo", server: {port: 8080, hosts: ['a', 'b']}}`

```warp
use toml
to_toml({title: "demo", server: {port: 8080}})
```
→
```
title = "demo"

[server]
port = 8080
```

```warp
use ini
parse_ini("debug = true\n[db]\nhost = localhost\nport = 5432\n")
```
→ `{debug: "true", db: {host: "localhost", port: "5432"}}`

```warp
use ini
to_ini({db: {host: "localhost"}})
```
→
```
[db]
host = localhost
```

Source: [lib/yaml.warp](https://github.com/pannous/warp/blob/main/lib/yaml.warp), [lib/toml.warp](https://github.com/pannous/warp/blob/main/lib/toml.warp), [lib/ini.warp](https://github.com/pannous/warp/blob/main/lib/ini.warp). Back to the [[library reference|library-reference]].
