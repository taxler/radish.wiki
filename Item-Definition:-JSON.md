This is the simplest JSON item data document:

    {}

It's also useless, providing no information about the item at all.

### Unit Value

A JSON number or `true`/`false` value on its own will be understood as setting the equivalent [[unit value|Item Unit Values]] for the item:

    3000

&nbsp;

    false

In order to specify more than the unit value, you can use a JSON object where the key `"self"` is used for the unit value field.

For example, this is equivalent to `3000` on its own:

    {"self": 3000}

A JSON string value on its own will be interpreted as plain text &mdash; _not_ as a unit value indicator string.

For example, this will be understood to be "3000" as a text value, not 3000 as a number value:

    "3000"

If you want to use a unit value indicator string, use this construction:

    {"self": {"!": "3000"}}

The object with the `"!"` key should not include any other key/value pairs.

Instead of `"!"` you can specify the name of one of the specialized, text-based unit value types:

* `"!query"`
* `"!path"`

For example, these are equivalent:

    {"self": {"!": "[this.is.an.item.query.string]"}}

&nbsp;

    {"self": {"!query": "this.is.an.item.query.string"}}

Note that the `[` square brackets `]` are dropped when you specify that this is known to be an item query string.

(TODO: numbers with units?)

### Null Handling

As there is no direct equivalent to `null` as a unit value, attempting to use `null` in this way will instead result in an entry being added to `extra_json_data` where the key is `"self"` and the value is `null`.

### Sub-Items

To specify sub-items, use object keys that are valid item names:

    {
        "sub-item-1": {},
        "sub-item-2": {}
    }

A JSON array is interpreted as equivalent to an object where the keys are "1", "2" etc. Note that this is unlike actual JavaScript arrays that start from zero.

For example:

    ["apples", "oranges", "pears"]

...is equivalent to:

    {
        "1": "apples",
        "2": "oranges",
        "3": "pears"
    }

### Custom Values

To add values that are not interpreted by the item system, but are instead stored in the `extra_json_data` collection of the parent item, simply use an object key that:
* ...is not a valid item name
* ...is not "`self`"
* ...does not begin with `!`

By convention, a key name with `[[double square brackets]]` is recommended.

For example:

    {
        "[[extra]]": {
            "this": ["part of", "the document", "is ignored!"],
            "we can put": "whatever we like here"
        }
    }
