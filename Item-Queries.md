 * An item query is similar to an item identifier, but it refers to a set of items (that may be an empty set) instead of one specific item.
 * If an item query ends with `.**` then:
  * ...split off the rest of the query and evaluate it as its own item query to get a set of items;
  * ...get a second set of items that have at least one ancestor in this first set;
  * ...this second set of items is the result of the query.
 * 
 * In an item query, the star symbol `*` can be used as part or all of an item name in order to match items with any series of characters in place of the star.
  * For example, `a.b*b` could match `a.bob`, `a.bib` and `a.blob`, while `a.*` would match every sub-item of item "a"
 * The double star `**` can be used in place of a whole item name to indicate any sequence of one or more item names separated by dots.
  * For example, the item query `a.**.b` could include `a.b`, `a.x.b`, `a.x.y.z.b`, and any other item with the name "b" that has an ancestor with the name "a".