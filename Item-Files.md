* An **item folder** is a folder on the filesystem that represents an item.
* Each file and sub-folder contained in an item folder is used to define the structure, name and properties of the item's sub-items (and sub-items of sub-items, and so on.)
* The exception to this is any file and folder with a name that starts with a _double square bracket_ `[[` which gets completely ignored by the system.
 * They usually also end with a double square bracket `]]` by convention, but this is not strictly necessary.
 * These are useful for folders that contain material that are useful to the designer and you want to keep closeby, but cannot be directly used by the system, like design documents, Photoshop files, Audacity projects, etc.
 * They are also useful for quick notes or comments that are short enough to fit in a filename, using an empty file called something like:  
`[[ Remember to add more mystery to this location ]].txt`
* The **Universe folder** is an item folder named `universe` that represents the Universe.
