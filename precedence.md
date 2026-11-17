Custom precedence of custom operators is a [[first class citizen]] and key [[feature]] of the [angle](Home) programming
language. It makes many [[macros]] unnecessary and instead allows building elegant code from [[first principles]].

[[Todo]]  
Per-function precedence does NOT really increase readability or bug safety

A function written with its arguments after a blank takes the whole expression after it, up to `=`, `:=` or `->`
([[operator]]: functions group externally): `square 3 * 3` is `square(9)`, `x = square 3 * 3` is `x = square(9)`.
Write `(square 3) * 3` or `square(3) * 3` for the other reading.

# superscript signs bind higher! `x²⁺³ == x⁵` 
