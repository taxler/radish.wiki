 * A fundamental form of action that can be performed on items is to make a combo.
 * Making a combo involves specifying two items, and optionally a combo type.
 * If no combo type is specified, the default is "`&`".
 * A combo has zero or more associated effects.
 * There are two kinds of combo: long combos and short combos.
 * When you make a long combo, the combo is said to be *formed*, and will remain formed for some period of time until the combo is *broken*. Any effects associated with the combo are applied when it is formed and will be reversed when it is broken.
 * By contrast, when you make a short combo, it is not formed and cannot be broken - its effects are permanent and become the new normal.
 * A short combo that has no effects is a no-op - once it has happened, everything is the same as if it had not happened.
 * A long combo with no effects can still has some use, because _"is combo X currently formed?"_ can be used as a conditional for things happening elsewhere.
 * By default, a combo will be a short combo, with zero associated effects.