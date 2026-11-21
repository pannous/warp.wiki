Wasp syntax is identical for data and code, which is executable data.

It is a general tree format which can express anything:

### html
```text
form{                                 
  //comment                          
  div{ class:"form-group"             
    label{ for:email                  
      "Email address:"                
    }
    input{ type:email id:email}     
  }
  button{ class:['btn' 'btn-info']  
    'Submit'                        
  }
}
```

### [[Warp]] ast

Hello World in Warp is  
`"Hello World"`

The deep formal reason why this is a valid program is that the last object in a [[block]] is its [[return]] value and
the last [[result]] in the root block of the main file is printed.

Fibonacci in Warp is

```
fibonacci number = if number<2 : 1 else fibonacci(number - 1) + fibonacci it - 2
```

Note how [[number]] simulataneously acts as [[type]] and [[variable]] name. This [[invention]] is called [[matching]] by
type name. Note how the unique [[argument]] `number` can be accessed via `it` keyword and brackets are optional

[Auto typed](type-inference) fibonacci in Warp is

```
fib := if it<2 : 1 else fib(it-1) + fib it - 2
```

A typical [[class]] [[record]] with [[optional]] fields can be expressed like this

```
class contact {
 name 
 email?
 phone?
 address {
  street
  city
  zip?
 }
}
```

## How text is read

Letters of any script, digits (not first), `_` and `$` make a word: `größe`, `名前`, `x1_y`, `$cond`. A run of other
symbols, `+ - * / = < > ! ? . ~ ^ & | ¬ ± × ÷ → ≤ …`, makes an operator; brackets, quotes, `,` and `;` are neither.
Only the characters tell a word from an operator, never a list of names: `a+b` is `a + b`, and `a==b`, `a<=b`,
`a=>b` each read their glyphs as one operator.

A blank is a space or a tab. Blanks after an opening bracket, before a closing one or at the end of a line mean
nothing. A stray closer and an unclosed opener are errors: `]` and `(1 2` do not read.

A trailing separator is dropped: `[1, 2,]` is `[1, 2]`. A comma at the end of a line continues the row, so
`[1, 2,⏎3, 4,⏎]` is one list of four and `[1, 2⏎3, 4]` is two rows.

## Indentation

A line indented deeper than the line before opens a block, `a⏎  b⏎  c` is `a{b⏎c}`, and a shallower line closes it.
The block is the curly list of its lines, glued to the line before: `f(x)⏎  y` and `f(x){y}` are the same. After a
colon at the end of a line it is the value of the key: `a:⏎  b⏎  c` is `a: {b⏎c}`. An operator at the end of a line
continues the phrase on the lines indented below it:

    y = 1 +
        2 +
        3

Indent with tabs or with a consistent number of spaces; a text that mixes them is an error, and so is a line that
matches no level above it. Empty lines and comment lines change nothing. Inside brackets indentation means nothing:
`a{⏎  b,c}` is `a{b,c}`.

## Type lists

A word glued to `<` whose content is only types up to a `>` is a type list: `list<int>`, `map<text, (int) -> int>`,
`list<int?>`. Anything else is a comparison: `x<y and y>z`. Where both readings fit, `a<b>c`, the compiler refuses
and asks for blanks around `<` and `>` if comparisons were meant.
