 * An **item query** looks similar to an item identifier, but it refers to a **set** of items (possibly an empty set) instead of one specific item.
 * An item query is evaluated against a **context item**.
   * Unless otherwise specified, the context item will be the Universe.
 * An item query consists of a series of **parts** separated by `.` dots.
 * When an item query is evaluated, each part of the query is consulted left-to-right in turn, each generating a set of items based on the previous set of items, and the output set from the final part is the result of the query.
 * The first part of the query starts with an input set that contains one item: the context item.
 * If a query part is `(self)`, then the output set is the same as the input set.
 * If a query part is `(container)`, then the output set includes the container of every item in the input set (or at least, every item that _has_ a container).
 * If a query part is `(ancestors)`, then the output set includes the ancestors of every item in the input set.
 * If a query part is a valid item name, then:
  * ...if this is also the _first_ query part, then the output set will include items that both have this name and are sub-items of the context item _or any of its ancestors_;
    * (To override this, and be sure to only include sub-items from the context item itself and _not_ any of its ancestors, start your query with `(self).subitemname` instead of just `subitemname`.)
  * ...otherwise, the output set includes items that both have this name, and are sub-items of any of the items found in the input set.
 * If a query part contains at least one bar `|`, then:
  * ...the query part is split into two - before and after the first `|`;
  * ...both sides are separately evaluated as query parts on the same input set;
  * ...the combined union of both sides' output sets becomes the query part's output set.
 * If a query part contains at least one star symbol `*`, then:
  * ...if the part is `*`, then the output set includes all sub-items of any of the items in the input set;
  * ...if the part is `**`, then the output set includes items that have at least one ancestor in the input set;
  * ...otherwise, the output set includes items that are both sub-items of any of the items in the input set, and also have a name that matches this query part with each `*` replaced by any sequence of characters (including none).
    * For example, a query part `bad*` could include items with names `baddie`, `badger` and `badminton`; the query part `b*l*n` could include items `babylon`, `brooklyn`, `balloon` and `bloodstain`.