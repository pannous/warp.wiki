# Compress

DEFLATE (RFC 1951) and its gzip (RFC 1952) and zlib (RFC 1950) wrappers in pure warp.

```warp
use compress
```

Every word takes text (as UTF-8) or a list of bytes and returns a list of bytes; `from_utf8` reads one as text. `compress` and `decompress` are zlib's.

## Examples

```warp
from_utf8(gunzip(gzip("hello")))
```
→ `hello`

```warp
from_utf8(decompress(compress("hello")))
```
→ `hello`

```warp
from_utf8(inflate(deflate("x")))
```
→ `x`

```warp
decompress(compress("hello")) == to_utf8("hello")
```
→ `yes`

```warp
adler32("Wikipedia")
```
→ `300286872`

Public words: `deflate`, `inflate`, `gzip`, `gunzip`, `compress`, `decompress` and `adler32`. Corrupt input raises, saying what is wrong. CRC-32 is `use hash`'s `crc32`.

Source: [lib/compress.warp](https://github.com/pannous/warp/blob/main/lib/compress.warp). Back to the [[library reference|library-reference]].
