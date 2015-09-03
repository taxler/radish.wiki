 * An **item query** looks similar to an item identifier, but it refers to a **set** of items (possibly an empty set) instead of one specific item.
 * An item query is evaluated against a **context item**.
   * If no context item is specified, it will be the Universe.
 * With item queries we have a concept of **partial names**, which are otherwise-valid item names where the star symbol `*` can be used as a _wildcard_ in place of any sequence of characters (including none at all).
   * For example, the partial name `b*b` would mean an item with any name that starts and ends with a lower-case `b`, like `bob`, `bib` and `blob`.
   * In particular, the partial name `*` will match an item with any name at all.
 * An item query can be broken down into a series of **query parts**, each of which take in a set of items as input and generate a set of items as output.
* The output from each part is the input for the next part, moving left-to-right until the final part where the output set is used as the overall result.
 * If an item query begins with an item name/partial name, then this is a special case where the starting set will be all items that both match this name and have the context item as an _ancestor_. The rest of the query is evaluated as a series of query parts based on this starting set.
   * If you want to only match sub-items of the context item (and not sub-items of sub-items, etc.) then just add a dot `.` to the beginning of the query.
 * If the item query begins with a dot `.`, then the starting set will contain only the context item itself, and the whole query will be evaluated as a series of query parts.
 * Otherwise, if the item query does not begin with a dot or a valid partial name, the item query will be treated as if it started with an extra dot before continuing.
 * If a query part is `.(self)`, then the output set is the same as the input set.
 * If a query part is `.(container)`, then the output set includes the container of every item in the input set (or at least, every item that _has_ a container).
 * If a query part is `.(ancestors)`, then the output set includes the ancestors of every item in the input set.
 * If a query part is `.(descendants)`, then the output set includes every item that has an ancestor in the input set.
 * If a query part is a dot `.` followed by an item name/partial name, then the output set includes items that both have match this name, and also are direct sub-items of any of the items found in the input set.
 * If a query part contains at least one bar `|`, then:
  * ...the query part is split into two - before and after the first `|`;
  * ...both sides are separately evaluated as query parts on the same input set;
  * ...the combined union of both sides' output sets becomes the query part's output set.
 * Note that the item query `a.b.c` can be thought of as equivalent to:  
`.(self)|(descendants).a.b.c`  
...and the item query `.a.b.c` as equivalent to:  
`.(self).a.b.c`
 * To get the set of items that are "in scope" to be referred to by name by relative identifiers for the context item, you can use:  
`.(self)|(ancestors).*`  
Note that this might include items that would be hidden from a relative identifier by an item with the same name from a more closely nested scope.