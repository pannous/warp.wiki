Comments in Wasp are either Java style `//` or bash style `#` or blocks `/*…*/` `/#…#/`

Comments and code position (line number + column) are kept in the [[meta]] of the node they belong to: a comment above an item, or one ending its line, belongs to that item.

A special kind of comments which are also ignored in code analysis are:

# Documentation comments `///` `##` `/** **/`

These may be used in automatic documentation generation but MUST NOT INFLUENCE any code behaviour.

Use [[annotation]]s for [[meta]] behaviour which may be effectful.
`# text` is the preferred comment; `//` comments work, `warp format hash-comments` rewrites them, and the linter hints
on them. A `#` glued to what follows is the count, not a comment: `s = "abc"; #s` is 3. `#!`, `##` and
`#use`/`#include`/`#import` lines stay comments and directives. Because `//` starts a comment (except right after `:`, as in a URL), floor division is
spelled `/!` (`7 /! 2` is 3), see [[operator]].

Block comments nest: `/* a /* b */ still comment */`. A comment counts as a blank between two items:
`y/* c */=0` is `y = 0`. A `//` right after a colon is no comment, so a bare URL stays whole: `u = http://x.com/a // c`.
A `#` starts a comment only after a blank or at a line start, and before a blank, `!` or `#`.

Two statements on one line need a `;` between them: `print 1    print 2` is an error.
