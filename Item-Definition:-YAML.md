
If no primary namespace is specified for a YAML document, it is implicitly set to `tag:radish:`.

If no non-specific tag is specified, it is `tag:radish:item`.

### YAML Tag Guide

#### `tag:radish:item`
The value is expected to be scalar, and is interpreted as a unit value string.

(TODO: fix up `!item [item.query.string]` if it is interpreted as a sequence?)

#### `tag:radish:item/text`
The value is interpreted as plain text. If there is no value, it is interpreted as zero-length text.

#### `tag:radish:item/number`
The value is interpreted as a number. If there is no value, it is interpreted as zero.

#### `tag:radish:item/boolean`
The value is interpreted as `true` or `false`. If there is no value, it is interpreted as false.

#### `tag:radish:item/query`
The value is interpreted as a [[query string|Item Queries]]. If there is no value, it is interpreted as a query that always matches zero items.

#### `tag:radish:item/path`
The value is interpreted as a [[shape path|Shape Paths]]. If there is no value, it is interpreted as a zero-length path.
