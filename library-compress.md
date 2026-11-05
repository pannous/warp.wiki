# Compress

DEFLATE (RFC 1951) and its gzip (RFC 1952) and zlib (RFC 1950) wrappers in pure warp.

```warp
use compress
```

Compress/decompress words take text (as UTF-8) or a list of bytes and return a byte list. A `_text` sibling is the same as the bytes form, then decoded as UTF-8 text: `inflate_text` / `inflate`, `gunzip_text` / `gunzip`, `zlib_decompress_text` / `zlib_decompress`.

## Examples

```warp
gunzip_text(gzip("hello"))
```
→ `hello`

```warp
zlib_decompress_text(zlib_compress("hello"))
```
→ `hello`

```warp
inflate_text(deflate("x"))
```
→ `x`

```warp
zlib_decompress(zlib_compress("hello")) == to_utf8("hello")
```
→ `yes`

```warp
adler32("Wikipedia")
```
→ `300286872`

Public verbs include `deflate`, `inflate`, `inflate_text`, `gzip`, `gunzip`, `gunzip_text`, `zlib_compress`, `zlib_decompress`, `zlib_decompress_text`, and `adler32`. Corrupt input raises, saying what is wrong. CRC-32 is `use hash`'s `crc32`.

Source: [lib/compress.warp](https://github.com/pannous/warp/blob/main/lib/compress.warp). Back to the [[library reference|library-reference]].
