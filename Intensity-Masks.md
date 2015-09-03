 * An **intensity mask** is a graphical layer that is _grayscale_ (i.e. each pixel is black, white or a shade of gray) and not usually directly rendered to the screen, but instead gets used to affect how other things are rendered or calculated by the system.
 * Intensity masks are a kind of item property. They are affected by the item's [local transform matrix](Item Transform Matrix) in the same way as graphical elements that are rendered to the screen.
 * The **zero intensity mask** is a predefined mask in which all pixels are black.
 * The **full intensity mask** is a predefined mask in which all pixels are white.
 * An intensity mask can be created for a given intensity value, such that every pixel has that intensity.
 * An intensity mask can be created from a semitransparent bitmap by extracting the alpha channel as a grayscale image. Pixels beyond the edges of the bitmap will all be black.
 * An intensity mask can be created from an opaque bitmap by converting the image to grayscale. Pixels beyond the edges of the bitmap will all be black.
 * An intensity mask can be created from a [shape path](Shape Paths) such that any pixel fully enclosed by the path is 100% intensity, any pixel outside the path is 0% intensity. The edges of the shape will usually not be anti-aliased.
 * An intensity mask can be created from the definition of a linear or radial gradient.
 * An intensity mask can be **inverted**. The result is a new intensity mask where the black pixels have been changed to white, the white pixels to black, and so on.
 * Two intensity masks can be **added** together. The result is a new intensity mask where each pixel's intensity is the sum of the two source mask pixels at this position, clamped to 100%.
 * Two intensity masks can be **multiplied** together. The result is a new intensity mask where each pixel's intensity is the multiplication of the two source pixels.
 * An intensity mask can be **subtracted** from another. Subtracting mask B from mask A is the same as multiplying mask A by an inverted version of mask B.
 * An intensity mask can be multiplied by/added to/subtracted to/subtracted from a constant factor, which creates a new mask in which this operation is applied to every pixel from the original mask.
 * The **visible** and **clickable** masks are two basic properties of an item.
 * Visible is a grayscale mask where black is completely invisible, white is completely visible and 50% gray is translucent 50% opacity.
 * Clickable is a binary black & white mask where black means not clickable and white means clickable.
 * Assigning `true` to either is the equivalent of a completely white mask, `false` is a completely black mask.
 * By default, an item's visible mask is completely white, and its clickable mask is completely black.
 * An item that is based on a bitmap image that is opaque (i.e. does not have an alpha channel) will by default have a white rectangle of the same dimensions and position as the image for both its visible mask and its clickable mask.
 * An item that is based on a bitmap image that _does_ have an alpha channel will by default have the image's alpha channel converted to a grayscale image and used as the visible mask, and the same mask will be converted to a black & white mask by using a threshold of 50%