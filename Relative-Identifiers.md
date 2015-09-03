 * As opposed to absolute identifiers, a **relative identifier** identifies an item in relation to a given **context item**.
 * If a relative identifier is "`(self)`" or "`.(self)`", then it refers to the context item itself.
 * If a relative identifier is "`(container)`" or "`.(container)`", then it refers to the item that contains the context item.
 * If a relative identifier is a valid item name, then:
  * ...if it is the name of one of the context item's sub-items, it refers to that sub-item;
  * ...otherwise - unless the context item is the Universe - re-apply this relative identifier, shifting the context "one level up", from this item to its containing item.
    * If the context item *is* the Universe at this point, it means this identifier is invalid.
 * If a relative identifier is a dot `.` followed by a valid item name, then it refers to an item that both has this name and is a direct sub-item of the context item.
 * If a relative identifier ends with `.(self)` then cut this part off and re-run the rest as the relative identifier instead.
 * If a relative identifier ends with `.(container)` then use the rest as a relative identifier to get an item, and then get this item's containing item.
 * Otherwise, if a relative identifier contains at least one dot `.` then:
  * ...split the identifier in two parts - before and after the *final* dot, ignoring any previous dots;
  * ...the first part is itself applied as a relative identifier, on the same context item;
  * ...the second part is used as the name of a sub-item, contained by the item referred to by the first part.
  * This sub-item is the item referred to by the original relative identifier.
