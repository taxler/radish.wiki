 * An **intensity mask** is a graphical layer that is _grayscale_ (i.e. each pixel is black, white or a shade of gray) and not usually directly rendered to the screen, but instead gets used to affect how other things are rendered or calculated by the system.
 * Intensity masks are a kind of item property. They are affected by the item's [local transform matrix](Item Transform Matrix) in the same way as graphical elements that are rendered to the screen.
 * The **zero intensity mask** is a predefined mask in which all pixels are black.
 * The **full intensity mask** is a predefined mask in which all pixels are white.
 * An intensity mask can be created...
   * ...for a given intensity value, such that every pixel has that intensity.
   * ...from a semitransparent bitmap by extracting the alpha channel as a grayscale image. Pixels beyond the edges of the bitmap will all be black.
   * ...from an opaque bitmap by converting the image to grayscale. Pixels beyond the edges of the bitmap will all be black.
   * ...from a [shape path](Shape Paths) such that any pixel fully enclosed by the path is 100% intensity, any pixel outside the path is 0% intensity. The edges of the shape will usually not be anti-aliased.
   * ...from the definition of a linear or radial gradient.
 * An intensity mask can also be derived from existing masks:
   * **Inverting** a mask: The intensity of each pixel is inverted - 0% to 100%, 100% to 0%, 25% to 75%, and so on.
   * **Adding** an intensity value to a mask: Every pixel is increased by this amount, clamped to 100%.
   * **Adding** 2 masks: Each pixel is the sum of the two source pixels at the same position, clamped to 100%.
   * **Multiplying** a mask by an intensity value: Each pixel is multiplied by this factor.
   * **Multiplying** 2 masks: Each pixel is the result of multiplying the two source pixels.
   * **Subtracting** 2 masks: The same as multiplying mask A by an inverted version of mask B.
 * The **visible** and **clickable** masks are two basic properties of an item.
 * Visible is a grayscale mask where black is completely invisible, white is completely visible and 50% gray is translucent 50% opacity.
 * Clickable is a binary black & white mask where black means not clickable and white means clickable.
 * Assigning `true` to either is the equivalent of a completely white mask, `false` is a completely black mask.
 * By default, an item's visible mask is completely white, and its clickable mask is completely black.
 * An item that is based on a bitmap image that is opaque (i.e. does not have an alpha channel) will by default have a white rectangle of the same dimensions and position as the image for both its visible mask and its clickable mask.
 * An item that is based on a bitmap image that _does_ have an alpha channel will by default have the image's alpha channel converted to a grayscale image and used as the visible mask, and the same mask will be converted to a black & white mask by using a threshold of 50%