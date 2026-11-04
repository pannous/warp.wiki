# XML

A non-validating XML 1.0 reader into element maps, ElementTree-like path queries (xml_find, xml_find_all), xml_text and a writer that round-trips.

```warp
use xml
```

## Examples

Each result was printed by running `use <module>`, the lines before the last, then `print(…)` of the last line; texts print without quotes.

```warp
xml_text(xml_find(parse_xml("<feed><entry><title>Hello</title></entry><entry><title>World</title></entry></feed>"), "entry/title"))
```
→ `Hello`

```warp
xml_find_all(parse_xml("<feed><entry id='1'/><entry id='2'/></feed>"), "entry").map(e => e["attributes"]["id"])
```
→ `['1', '2']`

```warp
to_xml(parse_xml("<a x=\"1\"><b>t &amp; u</b></a>"))
```
→ `<a x="1"><b>t &amp; u</b></a>`

Source: [lib/xml.warp](https://github.com/pannous/warp/blob/main/lib/xml.warp). Back to the [[library reference|library-reference]].
