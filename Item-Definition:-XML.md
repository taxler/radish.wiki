This is the simplest XML item data document:

    <self/>

It's also useless, providing no information about the item at all.

### Unit Value

To specify the [[unit value|Item Unit Values]] of an item, use a unit item indicator string as the text content:

    <self>3000</self>

Alternatively, you can use the `self` attribute, though this looks a bit odd when the name of the element is also `self`:

    <self self="3000"/>

It is an error to have both a `self` attribute and text content on the same item element.

To force the unit value to be interpreted in a particular way, add an `xmlns:(prefix)` for the content type's namespace value, i.e.:

* `xmlns:text="radish:item/text"`
* `xmlns:number="radish:item/number"`
* `xmlns:boolean="radish:item/boolean"`
* `xmlns:query="radish:item/query"`
* `xmlns:path="radish:item/shape-path"`

...and then use this prefix on the element itself:

    <text:self xmlns:text="radish:item/text">3000</self>

This example will set the unit value to "3000" as text, instead of 3000 as a number.

Note that you only need to set the `xmlns:text` attribute once, on the root element, and then the `text:` prefix can be used throughout the document. (There's no harm in setting it on every element where the prefix is used, if you want to, though.)

Similarly, to set the unit value content type for the `self` attribute instead of the element text content:

    <self xmlns:text="radish:item/text" text:self="3000"/>

If you have a `<self/>` element inside another element, its attributes and content are applied to the parent.

For example, this is equivalent to `<self>3000</self>`:

    <self><self>3000</self></self>

### Sub-Items

To specify sub-items, use child elements:

    <self>
        <sub-item-1/>
        <sub-item-2/>
    </self>

Here, the element names are used as item names.

You can also override the item name by making sure `xmlns:override="radish:override"` is set on the root element, and then using `override:name` attributes on the child elements:

    <self xmlns:override="radish:override">
        <item override:name="21-jump-street"/>
        <item override:name="22-jump-street"/>
    </self>

These are valid item names, but XML element names cannot start with a number, so we *need* to use the `override:name` method for this example to work.

Note that the sub-items of an item must all have unique names. If you have several child elements with the same name, the attributes and content of each of them will be *combined* into a single item. So this:

    <self>
        <sub-item attribute1="value1">
            <sub-sub-item-1/>
        </sub-item>
        <sub-item attribute2="value2">
            <sub-sub-item-2/>
        </sub-item>
    </self>

...is equivalent to this:

    <self>
        <sub-item attribute1="value1" attribute2="value2">
            <sub-sub-item-1/>
            <sub-sub-item-2/>
        </sub-item>
    </self>

### Custom Elements & Attributes

To add an element that is not interpreted as a sub-item but instead stored in the `extra_xml_data` collection of the parent item, give it the attribute `xmlns=''`:

    <self>
        <not-a-sub-item xmlns=''>
           everything inside here is ignored!
           <even-this/>
        </not-a-sub-item>
    </self>

Similarly, to add ignored attributes to the parent item element:

    <self xmlns:extra='' extra:this-attribute="ignored"/>

It is valid to treat the entire document as "extra" by setting `xmlns=''` on the root element:

    <my-custom-xml xmlns=''>
        Blah blah blah...
    </my-custom-xml>

Note that it does not have to be `xmlns=''` &mdash; you could use *any* namespace value for `xmlns` that is not `radish:item` or one that begins `radish:item/`... for the same effect.

### Scripting

You can define script blocks for an item by first making sure that `xmlns:script="radish:script"` is set on the root element, and then adding elements using the `script:` prefix, where the name of the element is the same as the file extension of the supported scripting language:

* `lua`: Lua

For example:

    <self xmlns:script="radish:script">
        <script:lua>
            -- <![CDATA[

            -- (... Lua code goes here ...)

            -- ]]>
        </script:lua>
    </self>

It is recommended (but not mandatory) that you use `<![CDATA[` ... `]]>` XML CDATA blocks to surround script contents, to avoid cases where special XML characters like `&` and `<` are misinterpreted when you use them in your script code. Inside a CDATA block, these characters do not mean anything special.

Note that doing that means you need to avoid having the 3-character sequence `]]>` anywhere in your code, or it will be interpreted as the end of the CDATA block. You may be able to get around this by breaking up this sequence of characters with a space, but if there's no avoiding it you will have to use this ugly construction: `]]>]]&gt;<![CDATA[`

### XML Namespace Guide

#### `radish:item`
If applied to an element, describes an item with the same name as the element _unless_:

* ...it is the root element of the document, or
* ...an attribute `name` of namespace `radish:override` is also applied to the element.

The text content of the element, if any, is interpreted as a unit value indicator string to set the item's unit value.

If applied to the `self` attribute of an element, the value of the attribute is treated as a unit value indicator string to set the item's unit value.

If applied to any other attribute of an element, the name of the attribute is understood as the name of a sub-item, and the value of the attribute is interpreted as a unit value indicator string for the sub-item's unit value.

`radish:item` is also the default namespace applied like an implicit `xmlns` attribute to the root element, _unless_:
* ...the root element specifies its own `xmlns` attribute, or
* ...the root element specifies an `xmlns:(prefix)` attribute where that prefix is applied to the element name itself, and the namespace that it sets *is not* `radish:item` or any namespace that begins `radish:item/`...

#### `radish:item/text`
An extension to `radish:item` that specifies that the text content or attribute value should be interpreted as plain text. If there is no `self` attribute or text content, the unit value will be an empty text string.

#### `radish:item/number`
An extension to `radish:item` that specifies that the value of the attribute or the text content of the element that it is applied to should be interpreted as a number. If there is no `self` attribute or text content, the unit value will be zero.

#### `radish:item/boolean`
An extension to `radish:item` that specifies that the value of the attribute or the text content of the element that it is applied to should be interpreted as `true` or `false`. If there is no `self` attribute or text content, the unit value will be `false`.

#### `radish:item/query`
An extension to `radish:item` that specifies that the value of the attribute or the text content of the element that it is applied to should be interpreted as an item query string. If there is no `self` attribute or text content, the unit value will be a query string that always matches zero items.

#### `radish:item/shape-path`
An extension to `radish:item` that specifies that the value of the attribute or the text content of the element that it is applied to should be interpreted as a [[shape path|Shape Paths]]. If there is no `self` attribute or text content, the unit value will be an empty shape path.

#### `radish:override`
Applies only to specific attributes:

* `name` &rarr; overrides the element's name as the item name.

#### `radish:script`
When applied to elements, the name of the element must be the file extension of a supported scripting language, and the text content is parsed as script code in that language.

(TODO: attribute event handlers?)

#### *(anything else)*
"Extra" elements and attributes, to be handled in custom scripting rather than by the item system.
