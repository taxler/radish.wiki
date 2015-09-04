 * An **intensity mask** is a graphical layer that is _grayscale_ (i.e. each pixel is black, white or a shade of gray) and not usually directly rendered to the screen, but instead gets used to affect how other things are rendered or calculated by the system.
 * The **zero intensity mask** is a predefined mask in which all pixels are black.
 * The **full intensity mask** is a predefined mask in which all pixels are white.
 * An intensity mask can be created...
   * ...for a given intensity value, such that every pixel has that intensity.
   * ...from a bitmap by converting the image to grayscale. Pixels beyond the edges of the bitmap will all be black.
   * ...from a bitmap by extracting the alpha channel as a grayscale image. Pixels beyond the edges of the bitmap will all be black.
   * ...from a [shape path](Shape Paths) such that any pixel fully enclosed by the path is 100% intensity, any pixel outside the path is 0% intensity. The edges of the shape will usually not be anti-aliased.
   * ...from the definition of a linear or radial gradient.
 * An intensity mask can also be derived from existing masks:
   * Applying a **transform matrix** to a mask: The contents of the original mask will be moved, rotated, scaled or skewed.
   * **Inverting** a mask: The intensity of each pixel is subtracted from 100%, so 0% becomes 100%, 100% to 0%, 25% to 75%, and so on.
   * **Adding** 2 masks: Each pixel is the sum of the two source pixels at the same position, clamped to 100%.
   * **Multiplying** 2 masks: Each pixel is the result of multiplying the two source pixels.
   * **Subtracting** 2 masks: The same as multiplying mask A by an inverted version of mask B.
 * Adding/multiplying/subtracting a mask by/from an intensity factor (like 50%) should be considered the same as doing so with a mask that has that intensity value for every pixel.

### Intensity Threshold Masks
 * An **intensity threshold mask** is an intensity mask coupled with a **threshold value** that turns the grayscale mask into a black-and-white, binary true/false mask.
 * The threshold value is the minimum value to be considered "true".
 * By default the threshold value will be 50%.
 * Setting the threshold value to 100% will mean that only 100% intensity will be considered "true", and anything less - even 99% - will be considered "false".
 * Setting the threshold value to 0% or less will mean that every pixel in the mask will be "true".
 * Setting the threshold value to greater than 100% will mean that every pixel in the mask will be "false".

### Intensity Masks as Item Properties
 * The item property **clickable** is an intensity threshold mask.
 * The clickable mask indicates which pixels are considered "part of the item" when the mouse hovers over it, therefore potentially obscuring other item(s) from being clicked on.
 * By default, the clickable mask of an item will be the addition of the clickable masks of every sub-item contained by the item, or the zero intensity mask if there are no sub-items.
 * If the item represents a bitmap image, then:
   * ...if the image has an alpha channel, the clickable mask will be that alpha channel converted to a grayscale image;
   * ...otherwise, the clickable mask will be a rectangle of the same width and height of the bitmap, as a [shape path](Shape Paths).
 * The item property **visible** is an intensity mask.
 * The visible mask indicates which pixels are considered "part of the item" when the item is rendered to screen, therefore potentially obscuring other item(s) from being seen.
 * By default, the visible mask of an item will be the addition of the visible masks of every sub-item contained by the item, or the zero intensity mask if there are no sub-items.
 * If the item represents a bitmap image, then:
   * ...if the image has an alpha channel, the visible mask will be that alpha channel converted to a grayscale image;
   * ...otherwise, the visible mask will be a rectangle of the same width and height of the bitmap, as a [shape path](Shape Paths).
