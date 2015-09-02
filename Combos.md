 * A fundamental kind of action that can be done on items is to make a **combo**.
 * Making a combo involves specifying two items, and optionally a **combo type** and a **priority number**.
 * If no combo type is specified, the default is "`&`", the generic combo.
 * If no priority number is specified, the default is zero.
 * A combo has zero or more associated effects.
 * If two combos' effects are in conflict with each other, the combo with the higher priority number will override one with a lower priority number. If both combos have the same priority number, the one that was made later overrides the one made earlier.
 * There are two kinds of combo: **long combos** and **short combos**.
 * When you make a long combo, the combo is said to be **formed**, and will remain formed for some period of time until the combo is **broken**.
 * Any effects associated with a long combo are applied when it is formed and will be reversed when it is broken.
 * By contrast, when you make a short combo, it is not formed and cannot be broken - its effects are permanent and become the new normal.
 * A short combo that has no effects is a no-op - once it has happened, everything is the same as if it had not happened.
 * A long combo with no effects can still has some use, because _"is combo X currently formed?"_ can be used as a conditional check, for things happening elsewhere.
 * By default, a combo will be a short combo, with zero associated effects.