 * The Universe is an item.
 * Each item has a name.
 * The Universe's name is: "`universe`"
 * An item's name must be at least one character long, and may not contain whitespace, or any of the following characters:  
`. , : ; ! & | ( ) [ ] { } < > " \ / * ? | @ # + =`
 * Each item contains zero or more sub-items.
 * The ancestor items of a given item - unless it is the Universe - are its container item and its container item's ancestor items.
 * The Universe has zero ancestor items.
 * An item cannot be one of its own ancestors.
 * The ordering of sub-items contained by a given item is a consistent, predictable sequence.
 * The ordering of sub-items will usually be a [natural sort order](https://en.wikipedia.org/wiki/Natural_sort_order) on the items' names.
 * The ordering of sub-items may be explicitly modified on a per-case basis.
 * An item may not directly contain two different sub-items with the same name.
 * If multiple definitions describe an item with the same name and the same containing item, those definitions should be considered to be partial definitions of the same item, and therefore should be effectively merged into a single definition.
 * Each item provides a namespace.
 * The Universe's namespace is: "`universe.​`" (including the final dot)
 * A sub-item's namespace is the containing item's namespace, followed by the sub-item's name, followed by a dot: `.`
 * Each item has an absolute identifier, also known as the item's id.
 * The Universe's absolute identifier is: "`universe`"
 * A sub-item's absolute identifier is the containing item's namespace, followed by the sub-item's name.
 * As well as absolute identifiers, there are relative identifiers. These identify items in relation to a given context item.
 * If a relative identifier is "`(self)`", then it refers to the context item itself.
 * If a relative identifier is "`(container)`", then it refers to the item that contains the context item.
 * If a relative identifier is a valid item name, then:
  * ...if it is the name of one of the context item's sub-items, it refers to that sub-item;
  * ...otherwise - unless the context item is the Universe - re-apply this relative identifier, shifting the context "one level up", from this item to its containing item.
  * (If the context item *is* the Universe, then this relative identifier is invalid for this context.)
 * If a relative identifier contains at least one dot "`.`" then:
  * ...the identifier is split into two parts - before and after the *final* dot, ignoring any previous dots;
  * ...the first part is itself applied as a relative identifier, on the same context item;
  * ...the second part is used as the name of a sub-item, contained by the item referred to by the first part.
  * This sub-item is the item referred to by the original relative identifier.
 * An item query is similar to an item identifier, but it refers to a set of items (that may be an empty set) instead of one specific item.
 * Any valid item identifier is also a valid item query, that describes a set with that one item in it.
 * In an item query, the star symbol `*` can be used as part or all of an item name in order to match items with any series of characters in place of the star.
  * For example, `a.b*b` could match `a.bob`, `a.bib` and `a.blob`, while `a.*` would match every sub-item of item "a"
 * The double star `**` can be used in place of a whole item name to indicate any sequence of one or more item names separated by dots.
  * For example, the item query `a.**.b` could include `a.b`, `a.x.b`, `a.x.y.z.b`, and any other item with the name "b" that has an ancestor with the name "a".