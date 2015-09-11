* Each item defines one **pixel layer**.
* A pixel layer includes a **pixel usage mode**, a **pixel data type** and a **pixel data provider**.
* There are a fixed set of pixel data types: `none`, `rgb`, `rgba`, `intensity` and `threshold`.
* The default pixel data type is: `none`.
* Pixel usage modes can have any name, but there are some special ones that are handled specially by the system.
* The usage mode `none` means the pixel layer for this item is unused.
* If the usage mode is `none`, the pixel data type must also be `none`.
* The usage mode `visual` means that the pixel data is intended to be displayed on the screen.
* The usage mode `visible` means that the pixel data is intended as a visibility mask, which defines which parts of another pixel layer are solid and which are transparent.
* If the usage mode of a pixel layer is `visible`, its data type must be either `intensity` or `threshold`.
* The usage mode `clickable` means that the pixel data is intended as a mask which defines which parts of another pixel layer should absorb mouse events - i.e. which parts can be clicked on, obscuring whatever is underneath from being clicked on, and which parts should let clicks through.
* If the usage mode of a pixel layer is `clickable`, its data type must be `threshold`.