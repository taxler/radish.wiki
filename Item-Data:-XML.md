This is the simplest item data document:

    <self/>

### Unit Value

To specify the [[unit value|Item Unit Values]] of an item, use a unit item indicator string as the text content:

    <self>3000</self>

Alternatively, you can use the `self` attribute, though this looks a bit odd when the name of the element is also `self`:

    <self self="3000"/>

It is an error to have both a `self` attribute and text content on the same item element.

To force the unit value to be interpreted in a particular way, add an `xmlns:(prefix)` for the content type's namespace value, i.e.:

* `radish:text`
* `radish:number`
* `radish:itemquery`

...and then use this prefix on the `self` attribute:

    <self xmlns:text="radish:text" text:self="3000" />

This example will set the unit value to "3000" as text, instead of 3000 as a number.

Note that you only need to set the `xmlns:text` attribute once, on the root element, and then the `text:` prefix can be used throughout the document. (There's no harm in setting it on every element where the prefix is used, if you want to, though.)

To set the unit value content type for the element text content instead of `self` attribute, make sure the `xmlns:meta="radish:meta"` attribute is set, and then set the `meta:contentns` attribute to the content type namespace:

    <self xmlns:meta="radish:meta" meta:contentns="radish:text">3000</self>

If you have a `<self/>` element inside another element, its attributes and content are applied to the parent. For example, this is equivalent to `<self>3000</self>`:

    <self><self>3000</self></self>

### Sub-Items

To specify sub-items, use child elements:

    <self>
        <sub-item-1/>
        <sub-item-2/>
    </self>

Here, the element names are used as item names.

You can also override the item name by making sure `xmlns:meta="radish:meta"` is set on the root element, and then using `meta:name` attributes on the child elements:

    <self xmlns:meta="radish:meta">
        <item meta:name="sub-item-1"/>
        <item meta:name="sub-item=2"/>
    </self>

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

It is valid to treat the entire document as "extra" by setting `xmlns=""` on the root element:

    <my-custom-xml xmlns=''>
        Blah blah blah...
    </my-custom-xml>
