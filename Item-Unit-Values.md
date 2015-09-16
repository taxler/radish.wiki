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

### JSON
* JSON values correspond to unit values in the following way:
 * `true`, `false`, *(string)*, *(number)* &rarr; unit value same as the JSON value;
 * `{"=": 3}` &rarr; same as `3` on its own;
 * `{"->": "item.query.string"}` &rarr; item query for the given string.
* JSON structure corresponds to item structure in the following way:
 * `{"sub_item": {}}` &rarr; a sub-item of name "sub_item" exists.
 * `{"sub_item": 3}` &rarr; a sub-item of name "sub_item" exists and has the unit value 3.
 * `[1, 2, 3]` &rarr; identical to `{"1": 1, "2": 2, "3": 3}`.
* If a JSON object key is not `=`, `->` or a valid item name, the key/value pair is added to the item's `extra_json_fields` collection.
* If a JSON value is `null`, this is also appended to `extra_json_fields`, with a key of `=`.

### XML
* If the xml root element does not explicitly set its namespace, either through an `xmlns` default namespace attribute or `xmlns:(prefix)` where *(prefix)* is the root element's prefix, implicitly add `xmlns="radish:item"` to it.
* An xml element with namespace `radish:item` will:
 * Use the name of the element as the item name, unless:
   * ...it is overridden by a `name` attribute of namespace `radish:meta`.
   * ...the item is the root of the document. By convention, this should be the name of the existing item that this data definition document is being applied to, or "self". maybe show a warning somewhere if the name is anything else.
 * Have child elements of the same namespace interpreted as sub-items.
 * Have non-whitespace text content interpreted as a unit value indicator string, unless:
   * An attribute `contentns` of namespace `radish:meta` is set - this is the content namespace which should be `radish:text` to force the content to be interpreted as text, etc.
 * Have a `self` attribute of namespace `radish:item` interpreted as a unit value indicator string.
 * It is an error to have both text content and a `self` attribute on an item element.
* The `self` attribute with namespace `radish:item` will be interpreted as a unit value indicator string
* A sub-item with the name "sub-item" exists:
 * `<self> <sub_item/> </self>`
* A sub-item with the name "sub-item" exists, and has the number `3` as its unit value:
 * `<self> <sub_item>3</sub_item> </self>`
 * `<self> <sub_item self="3"/> </self>`
 * `<self sub_item="3"/>`
* A sub-item with the name "sub-item" exists, and has the text string "`3`" as its unit value:
 * `<self sub_item="^3" />`
 * `<self xmlns:text="radish:text" text:sub_item="3" />`
* A sub-item with the name "sub-item" exists, and has the item query "`a.b.c`" as its unit value:
 * `<self sub_item="[a.b.c]" />`
 * `<self xmlns:itemquery="radish:itemquery" itemquery:sub_item="a.b.c" />`
* Any attribute or node (except whitespace and comments) that does not have a namespace URI in the `radish:` scheme is added to the item's `extra_xml_nodes` collection.
* Each entry in `extra_xml_nodes` has the node type, name, value and namespace URI.
 * Node type is one of `attribute`, `element`, `text` or `cdata`.
 * The node value of an element will be its own set of nodes, otherwise it will be a text string.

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