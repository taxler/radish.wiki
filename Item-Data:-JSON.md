This is the simplest JSON item data document:

    {}

It's also useless, providing no information about the item at all.

### Unit Value

A JSON number or `true`/`false` value on its own will be understood as setting the equivalent [[unit value|Item Unit Values]] for the item:

    3000

&nbsp;

    false

In order to specify more than the unit value, you can use a JSON object, where the key `"="` is used for the unit value. For example, this is equivalent to `3000` on its own:

    {"=": 3000}

A JSON string value on its own will be interpreted as plain text &mdash; _not_ as a unit value indicator string.

For example:

    "3000"

This will be understood to be "3000" as a text value, not 3000 as a number value.

In order to interpret a value as a unit value indicator string, use this construction:

    {"=": {"!": "3000"}}

The object with the `"!"` key should not include any other key/value pairs.

Instead of `"!"` you can specify the name one of the specialized, text-based unit value types:

* `"!query"`
* `"!path"`

For example, these are equivalent:

    {"=": {"!": "[this.is.an.item.query.string]"}}

&nbsp;

    {"=": {"!query": "this.is.an.item.query.string"}}

Note that the `[` square brackets `]` are dropped when you specify that this is known to be an item query string.

TODO: numbers with units?