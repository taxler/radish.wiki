 * An **intensity mask** is a graphical layer that is _grayscale_ (i.e. each pixel is black, white or a shade of gray) and not usually directly rendered to the screen, but instead gets used to affect how other things are rendered or calculated by the system.
 * Intensity masks are a kind of item property. They are affected by the item's [local transform matrix](Item Transform Matrix) in the same way as graphical elements that are rendered to the screen.
 * The **visible** and **clickable** masks are two basic properties of an item.
 * Visible is a grayscale mask where black is completely invisible, white is completely visible and 50% gray is translucent 50% opacity.
 * Clickable is a binary black & white mask where black means not clickable and white means clickable.
 * Assigning `true` to either is the equivalent of a completely white mask, `false` is a completely black mask.
 * By default, an item's visible mask is completely white, and its clickable mask is completely black.
 * An item that is based on a bitmap image that is opaque (i.e. does not have an alpha channel) will by default have a white rectangle of the same dimensions and position as the image for both its visible mask and its clickable mask.
 * An item that is based on a bitmap image that _does_ have an alpha channel will by default have the image's alpha channel converted to a grayscale image and used as the visible mask, and the same mask will be converted to a black & white mask by using a threshold of 50%