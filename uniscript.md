# Uniscript

Uniscript is a human readable and editable unicode encoding format which only uses ASCII characters to describe code points.

The constituents of uniscript are entities and block types.

Block types influencing the character stream would be

• languages          (greek a => α)
• modifiers          (upper A => ᴬ , italic A => 𝐴 , bold A => 𝝖 bold+italic A => 𝘼 … )
• calligraphic hands (fracture A => 𝔄 , double-struck A => 𝔸 … )
• ligature           (ligature ae => æ )
• colors             (red circle ○ => 🔴, brown heart ♡ => 🤎)
• mirroring          (reverseInPlace e => ɘ )
• text direction     (phonician a b c => 𐤂 𐤁 𐤀 )
• icons              (iconic warning ⚠ => ⚠️ emoji-style U+FE0F )
• plain              (undo all styles to ⚠️ => ⚠ 𝐴 => A text-style 0xFE0E )

Uniscript entities are case sensitive

upper a => ᵃ
upper A => ᴬ

# Representation

The textual representation of entities and blocks in Uniscript.

Simple entities can be represented as `\:` followed by the entity name:

`\:infinity == ∞`

The essential marker for the beginning of complex uniscript elements is "<:".

Enties are wrapped either in a single bracket of the form
<:entity>
or in a block of the form
<:block> entities <:/block>
For short sequences of entities there is an inline delineation
<:type entities>


# Examples

<:alpha> ⩵ α

<:fracture A>  ⩵ 𝔄

<:fracture A b c >  ⩵ 𝔄 𝔟 𝔠

<:fracture> A b c <:>  ⩵ 𝔄 𝔟 𝔠

<:greek> a b c <:/greek> ⩵ α β ζ

# Closing blocks

blocks are closed by repeating the opening type plus a slash:

<:greek> a b c <:/greek> ⩵ α β ζ

To support interoperability with xml/html the colon in <:/greek> must NOT be omitted!

# Spaces

All spaces surrounding entities are only for visual appeal, are not part of the codepoint stream and will thus not be rendered in the resulting UTF-8
representation.

# Fonts

Unicode and fonts have conceptual overlap in font faces such as bold and italic but there are also fonts rendereing a
normal A as fracture 𝔄.

In an ideal world there would be a cleaner separation between unicode entities and visual variants. This is
unfortunately out of scope. With a tiny chance uniscript would stop or even 
undo the proliferation of codepoints such as ♡ => 🤎 by adding colors as unicode control
characters instead of arbitrarily combining
a select number of entities with a select number of colors.

https://en.wikipedia.org/wiki/Unicode_control_characters

U+E0001 LANGUAGE TAG

Likewise one might reinvestige clusters such ⚠ => ⚠️ and replace those surrogates with something cleaner. These visual aspects should really never have been put
into unicode, whoever was responsible should be forced to undo these, or they should be boycotted in favor of a different approach.

Emoji-style U+FE0F control characters are fine in principle, but should be prefixed to the following character, not subfixed.

On the other hand

# IDE support

IDEs may render these brackets beautifully as
⟨alpha⟩ ⩵ α
⟨fracture A⟩ ⩵ 𝔄
⟪greek⟫ a b c ⟪/greek⟫ ⩵ α β ζ

WHY THOUGH?

List of block types:

⟪ligature⟫
⟪fracture⟫

# Entities

All entity mapping shall be defined in one human readable mapping file, which hopefully will one day evolve into a
standard. Custom entity names may be defined in an extension file.

# Block types versus entities

In general overlap between entity names and type names can be intentionally ambiguous yet yield the same result
<:double> d <:>  block type marker 'double' influencing all characters, in this case 'd' => 𝕕
<:double d>      block type double or entity 'double d' ? Irrelevant for users, the result is '𝕕'
<:double-d>      one may write entity names unambiguously with hyphens.

# uniscript names

Alternative names for uniscript considered but rejected (not ultimately?) were:
unitext plaincode plain-code pluni-code plunicode.

Not to be confused with UTF-7.

# Unicode extensions
We are hoping to see Unicode extensions to fully support operations such as
• combining characters (ligatures) e.g.  狗=⿰犭句  豢=⿱龹豕
• colorizing characters (red, green, blue, brown, pink, purple, orange, yellow, black, white, gray, ...)
• mirroring characters (reverseInPlace)
• rotation of characters
• plain (undo all styles)


https://unicode.org/L2/L2016/16018r-three-for-egyptian.pdf

>>> s = "\U00013379\U000131CB\U000133E0\U00013432\U00013216\U000132B5\U00013432\U000133CF\U00013431\U000132AA\U000\
1337A"
>>> s
'𓍹𓇋𓏠\U00013432𓈖𓊵\U00013432𓏏\U00013431𓊪𓍺'

# Css
Some of these operations could also be achieved with CSS extensions
Also see [[#Fonts]] below

# Alternative format

An alternative format with the same concepts of entities and block types could be considered:

\:alpha
\:fracture Hello \:

Also revigorating and extending the HTML entity encoding format could be possible to encompass the comprehensive list of unicode codepoint entities with english
names plus block type modifiers as declared above.

&ligature; ae &end-ligature;

# There is no such thing as plaintext

https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/

So when using uniscript the encoding always needs to be explicit.

For example, in the future instead of tagging web pages with
<meta charset="utf-8">
One might use 
<meta charset="uniscript">
.

# Special remark

All texts containing "<:" as a character sequence not inteded as control signal need to encode it (similar to &amp; within html entities).

One proper encoding of "<:" would be <:less>: or <:<> or <<:colon> or <<::>

Usually free standing "<" characters need NOT be encoded as <:less> because only the combination of "<:" forms a uniscript control signal. Likewise the
character ">" NEVER needs to be encoded as <:greater> because ">" does not influence the unicode control flow except as closing entity/block marker AFTER
the "<:" marker.

Since entity names are ascii only, there is no difficulty in parsing <:alpha> > <:beta> as α > β

# Html entities

Entities are similar to HTML but use a different encoding <:alpha> vs &alpha;
HTML entities with cryptic names (&dopf; 𝕕 ) are supported for backwards compatibility but are strongly discouraged.
Uniscript entities are much more comprehensive and all cryptic abbreviations have one ore more equivalent descriptive long english entity names. For example
&dopf; 𝕕 has unicode entity name <:double d>

&Lang; U+027EA ⟪ entity
&Rang; U+027EB ⟫ entity
&lang; U+027E8 ⟨ entity
&rang; U+027E9 ⟩ entity

&fr; &fracture;
&opf; &???;
&dopf; U+1D555 𝕕 entity

&DoubleType; 𝕕 ¨ ⇓ …

&Agrave; U+000C0 À entity
&agrave; U+000E0 à entity
&atilde; U+000E3 ã entity
&Assign; U+02254 ≔ entity
&ast; U+0002A * entity
&and; U+02227 ∧ entity
&angle; U+02220 ∠ entity
&aelig; U+000E6 æ entity

&aleph; U+02135 ℵ entity
&alpha; U+003B1 α entity
&because; U+02235 ∵ entity

&bigodot; U+02A00 ⨀ entity
&bigoplus; U+02A01 ⨁ entity
&bigotimes; U+02A02 ⨂ entity
&bigsqcup; U+02A06 ⨆ entity
&bigstar; U+02605 ★ entity
&bigvee; U+022C1 ⋁ entity
&bigwedge; U+022C0 ⋀ entity
&block; U+02588 █ entity

&blacksquare; U+025AA ▪ entity
&blacktriangle; U+025B4 ▴ entity
&blank; U+02423 ␣ entity NOT BLANK;)

&bottom; U+022A5 ⊥ entity
&bullet; U+02022 • entity
&centerdot; U+000B7 · entity

&check; U+02713 ✓ entity
&checkmark; U+02713 ✓ entity

&CircleMinus; U+02296 ⊖ entity
&CirclePlus; U+02295 ⊕ entity
&CircleTimes; U+02297 ⊗ entity

&clubs; U+02663 ♣ entity
&clubsuit; U+02663 ♣ entity
&Colon; U+02237 ∷ entity
&colon; U+0003A    :  entity
&copy; U+000A9 © entity
&Cross; U+02A2F ⨯ entity
&cup; U+0222A ∪ entity
&dash; U+02010 ‐ entity
&deg; U+000B0 ° entity

&diamond; U+022C4 ⋄ entity
&diamondsuit; U+02666 ♦ entity

&div; U+000F7 ÷ entity
&divide; U+000F7 ÷ entity

&dollar; U+00024 $ entity

&DoubleDot; U+000A8 ¨ entity
&DoubleDownArrow; U+021D3 ⇓ entity
&Dot; U+000A8 ¨ entity
&dot; U+002D9 ˙ entity

&downarrow; U+02193 ↓ entity

&eth; U+000F0 ð entity
&exist; U+02203 ∃ entity
&Exists; U+02203 ∃ entity

&forall; U+02200 ∀ entity

&frac12; U+000BD ½ entity
&half; U+000BD ½ entity
…

&hearts; U+02665 ♥ entity
&heartsuit; U+02665 ♥ entity
&hyphen; U+02010 ‐ entity

&in; U+02208 ∈ entity

&int; U+0222B ∫ entity ⚠️
&integers; U+02124 ℤ entity
&Integral; U+0222B ∫ entity

&it; U+02062 ⁢ entity ⚠️ ??

&kappa; U+003BA κ entity
&lambda; U+003BB λ entity

# abbreviations

open [[questions]] :

• Should partial entity names be completed by the IDE or also be allowed in uniscript \:nat \:hyph \:alp ?

