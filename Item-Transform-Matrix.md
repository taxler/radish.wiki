* The **local transform matrix** is a fundamental property of an item.
* An item's local transform matrix describes its position, rotation angle, scaling factors, and/or skew factors in 2D space.
* Every item except the Universe has an **origin item**.
* The origin item is the item that the local transform is relative to - so that, for example, if an item's local position is at `(50, 50)` and its origin item's position is at `(25, 25)`, the position it will actually appear at is `(75, 75)`.
* The origin item must be one of the item's ancestors, usually its direct container.
* The **global transform matrix** of a (non-Universe) item is found by taking the origin item's global transform matrix, and [multiplying](https://en.wikipedia.org/wiki/Matrix_multiplication) it with the local transform matrix.
* The global transform matrix of the Universe is the identity matrix - i.e. no rotation, scaling by 1x1, position at `(0,0)`.
