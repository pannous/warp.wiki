# Paths

File paths as text, POSIX style: join, parts, normalizing, relative paths and glob matching (*, ?, **, [abc]); nothing touches the disk.

```warp
use path
```

## Examples

```warp
path_join("docs", "intro.md")
```
→ `docs/intro.md`

```warp
dirname("/usr/local/bin/warp")
```
→ `/usr/local/bin`

```warp
stem("archive.tar.gz")
```
→ `archive.tar`

```warp
extension("archive.tar.gz")
```
→ `.gz`

```warp
normalize_path("a/./b/../c")
```
→ `a/c`

```warp
relative_path("/a/b/c", "/a/d")
```
→ `../../d`

```warp
glob_match("src/**/*.warp", "src/lib/math.warp")
```
→ `yes`

Source: [lib/path.warp](https://github.com/pannous/warp/blob/main/lib/path.warp). Back to the [[library reference|library-reference]].
