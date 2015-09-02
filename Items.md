 * The Universe is an item.
 * Each item has a name.
 * The Universe's name is: `universe`
 * An item's name may not contain whitespace, or the following characters:  
`. , : ; ! & | ( ) [ ] { } < > " \ / * ? | @ # + =`
 * Each item contains zero or more sub-items.
 * An item may not contain itself as a sub-item, or as a sub-item of a sub-item, and so on.
 * The ordering of sub-items contained by an item is a consistent, predictable sequence.
 * The ordering of sub-items will usually be a [natural sort order](https://en.wikipedia.org/wiki/Natural_sort_order) on the items' names.
 * The ordering of sub-items may be explicitly modified on a per-case basis.
 * An item may not directly contain two different sub-items with the same name.
 * If multiple definitions describe an item with the same name and the same containing item, those definitions should be considered to be partial definitions of the same item, and therefore should be effectively merged into a single definition.
 * Each item provides a namespace.
 * The Universe's namespace is: `universe.​`
 * A sub-item's namespace is the containing item's namespace, followed by the sub-item's name, followed by a dot: `.`
 * Each item has an absolute identifier, also known as the item's id.
 * The Universe's absolute identifier is: `universe`
 * A sub-item's absolute identifier is the containing item's namespace, followed by the sub-item's name.
