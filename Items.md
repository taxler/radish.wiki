 * **The Universe** is an **item**.
 * Each item has a **name**.
 * The Universe's name is: "`universe`"
 * An item's name must be at least one character long, and may not contain whitespace, or any of the following characters:  
`. , : ; ! & | ( ) [ ] { } < > " \ / * ? | @ # + =`
 * Each item contains zero or more **sub-items**.
 * The **ancestor items** of a given item - unless it is the Universe - are its container item and its container item's ancestor items.
 * The Universe has zero ancestor items.
 * An item cannot be one of its own ancestors.
 * The ordering of sub-items contained by a given item is a stable, consistent sequence.
 * The ordering of sub-items will usually be a [natural sort order](https://en.wikipedia.org/wiki/Natural_sort_order) on the items' names.
 * The ordering of sub-items may be explicitly modified on a per-case basis.
 * An item may not directly contain two different sub-items with the same name.
 * If multiple definitions describe an item with the same name and the same containing item, those definitions should be considered to be partial definitions of the same item, and therefore should be effectively merged into a single definition.
 * Each item provides a **namespace**.
 * The Universe's namespace is: "`universe.​`" (including the final dot)
 * A sub-item's namespace is the containing item's namespace, followed by the sub-item's name, followed by a dot: `.`
 * Each item has an **absolute identifier**, also known as the item's **id**.
 * The Universe's absolute identifier is: "`universe`"
 * A sub-item's absolute identifier is the containing item's namespace, followed by the sub-item's name.
 * As well as absolute identifiers, there are [[relative identifiers|Relative Identifiers]].
