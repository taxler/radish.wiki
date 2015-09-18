* The simplest form of **item modifier** is `property=value`
* Here `property` is the item name of a sub-item, and `value` is a [[unit value indicator string|Item Unit Values]].
* `value` may include characters that are either URL-encoded (e.g. `%2F` for `/`) or XML/HTML-encoded (e.g. `&quot;` for `"`).
  * If `value` includes a percentage sign `%` that is not part of a URL-encoded character, or an ampersand `&` that is not part of an XML/HTML entity, this does not cause an error and these characters are simply interpreted as themselves.
  * Plus symbols `+` are always interpreted as themselves, never as URL-encoded spaces.
* A modifier of the form `@value1,value2` is equivalent to the two modifiers `x=value1` & `y=value2`