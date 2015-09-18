* Every item has an **inventory**.
* An item's inventory is a list of items that are considered in some way "owned" by that item.
* By default, an item's inventory is empty.
* *Be careful not to confuse an item's inventory with its set of sub-items.* They may seem like similar concepts, but they are treated quite differently.
  * If it helps, consider a car analogy: if an item is like a car, think of _sub-items_ as being like parts of the car itself (the doors, the windshield, the tires, and so on) and the item's _inventory_ as being like the car's passengers, or pieces of luggage in the trunk.
* An item's inventory may include the item itself, or any of its own ancestor items.
* An item's inventory may include more than one instance of the same item.

### Conditionals
* `{[item1] has [item2]}`: item1 includes item2 in its inventory.
* `{[item1] in [item2]}`: item2 includes item1 in its inventory.
* `{[item1] has (any)}`: item1 has any items in its inventory at all.

### Actions
* `+ [item] [item.query]`: add item(s) to inventory at any position. any items that already exist at least once in the inventory *are not* added again.
* `+ [item] [item.query] ...`: add item(s) to the end of inventory list. items that already exist *are* added again.
* `+ [item] ... [item.query]`: add item(s) to the start of inventory list. items that already exist *are* added again.
* `= [item] [item.query]`: replace inventory list with only items from the given query
