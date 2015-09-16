* Each item has a **unit value**.
* A unit value can be `true`, `false`, a number, a line of plain text, a block of plain text (i.e. many lines), a [[shape path|Shape Paths]], or an [[item query|Item Queries]].
* By default, an item's unit value is `true`.
* Each unit value has a corresponding **truth value**.
* The unit values `true` & `false` are the same thing as truth values.
* The truth value for numbers is found by consulting the item method `is_number_true(value)`.
* The default implementation of `is_number_true(value)` will *always* return `true`.
* The truth value for text is found by consulting the item method `is_text_true(value)`.
* The default implementation of `is_text_true(value)` will *always* return `true`.
* An item query's truth value will be:
 * `true` if the query matches *the item itself*;
 * `true` if *at least one* of its matched items has a truth value of `true`;
 * otherwise, `false`.
* A unit item can be described with a **unit value indicator string**:
 * If the first character of an indicator string is a caret `^` then this is removed, and the rest is interpreted as plain text;
 * If an indicator string is enclosed in `[` square brackets `]` then the part between these characters is interpreted as an item query;
 * If an indicator string is exactly "`true`" or "`false`" then it indicates the obvious unit value, `true` or `false`;
 * If an indicator string can be parsed as a shape path, then it is that shape path;
 * If an indicator string can be parsed as a number (e.g. `3.5` or `-10`) then it indicates this number value;
 * Otherwise, the whole indicator string is interpreted as text.
* An item can have a **unit value lock**:
 * A **type lock** will only allow the item's unit value to be a value of the specified type, e.g. must be a number.
 * A **whitelist lock** will only allow the item's unit value to be one of a fixed list of values.
 * A **blacklist lock** will not allow the item's unit value to be any of a fixed list of values.
 * A **boundary lock** will compare to a reference value, and will only allow a value if it is more `>`, less `<`, more-or-equal `>=` or less-or-equal `<=`. 
* An item can have a **unit type** property, but only if its unit value is a number.
 * A unit type has a name (`millisecond`, `dollar`), a plural (`milliseconds`, `dollars`) and one or more format strings (`(x)ms`, `$(x)`)
 * A unit type can also specify conversions to other unit types, e.g. seconds to milliseconds by multiplying by 1000.

### YAML
* If no primary namespace is specified for a document, it is implicitly set to `tag:radish:`
 * This means the local tag prefix e.g. `!itemquery` can be used
* For a `tag:yaml.org,2002:map` mapping:
 * Where a key is tagged `tag:yaml.org,2002:str` and the key content is a valid item name, the value represents a sub-item with that name;
 * Where the key is tagged `tag:radish:self` (ignoring the key content - if it has any, maybe warn the user somewhere that it is being ignored), the value represents this item's own unit value;
 * A key with any other tag means the key/value pair is added to the context item's `extra_yaml_values` collection.
* For a `tag:yaml.org,2002:seq` sequence:
 * Equivalent to a map where each element's key is `!<tag:yaml.org,2002:str> "1"`, `!<tag:yaml.org,2002:str> "2"` etc.
* How YAML value tags map to item unit values:
 * `tag:yaml.org,2002:bool` &rarr; `true` / `false`
 * `tag:yaml.org,2002:int`, `tag:yaml.org,2002:float` &rarr; number
 * `tag:yaml.org,2002:str` &rarr; text
 * `tag:radish:itemquery` &rarr; item query string
 * *(anything else)* &rarr; added to the item's `extra_yaml_values` collection, with a key of `!<tag:radish:self>`