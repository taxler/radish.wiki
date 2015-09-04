* The **resolution box** of an item is a property that describes the width & height of the graphical area that it expects to be seen in.
* An item's resolution box is expressed in the form "(width)x(height)", e.g. `640x480` or `1366x768`.
* An item's resolution box can also be `any`, which means the item has no expectation about the size of the context and should just be shown at its natural size.
* The resolution box of the Universe is `any` by default.
* If an item does not specify its own resolution, this property is inherited from the item's container.
* Setting a resolution also implies the **aspect ratio** property of the item.
* The aspect ratio is expressed in the form "(horizontal):(vertical)", for example, `4:3` for resolution `800x600` (or `320x240`, or `1024x768`...)

### How Display Properties of the Universe Affect the Host Window
* If the resolution box of the Universe is "`any`":
 * ...the position co-ordinate in the top-left corner of the window area is `(0, 0)`;
 * ...the position co-ordinate in the bottom-right corner is the same as the window area's width & height, in pixels.
* If the resolution of the Universe is set to a box size:
  * The minimum size of the host window area is set to the box size.
  * The resolution box is always centered inside the window area.
  * If the Universe has the "**crop to resolution box**" property set to `true`, any part of the window area outside the Universe item's resolution box is unclickable and filled black.
  * By default, the Universe has the "crop to resolution box" property set to `true`.
  * If the **size multiplier** property of the Universe is set to `none`, graphics are always rendered at their natural size.
  * If the size multiplier property of the Universe is set to `whole`, graphics are only scaled up by the largest whole multiplier (i.e. doubled, tripled...) that will still fit inside the available window area.
  * If the size multiplier property of the Universe is set to `any`, graphics are scaled up as much as possible while still keeping the same aspect ratio and still fitting inside the available window area.
