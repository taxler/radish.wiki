* An **item folder** is a folder on the filesystem that represents an item.
* An **item definition filename** is a name for a file or folder that is, in itself, used to define the structure, name and properties for one or more items.
* In an item folder, each file and sub-folder that has a valid item definition filename is automatically used in this way.
* The exception to this is any file and folder with a name that starts with a _double square bracket_ `[[` which gets completely ignored by the system.
 * They usually also end with a double square bracket `]]` by convention, but this is not strictly necessary.
 * These are useful for folders that contain material that are useful to the designer to be kept closeby, but cannot be directly used by the system - like design documents, Photoshop files, Audacity projects, and so on.
 * They are also useful for quick notes or comments that are short enough to fit in a filename, using an empty file called something like:  
`[[ Remember to add more mystery to this location ]].txt`
* Any file or folder in an item folder that does not have a valid item definition filename and does not start with a double square bracket `[[` is reported as an error by the system, and should be moved or renamed.
* The **Universe folder** is an item folder named `universe` that represents the Universe.
* The Universe folder is a sub-folder of the project folder.
* The item that an item folder represents is called the **folder item**.
* If an item definition filename is `(self)`, it refers to the folder item.
* If an item definition filename is a valid item name, it refers to a sub-item of the folder item.
* If an item definition filename ends with a dot `.` followed by a valid item name, then:
 * ...the rest of the filename is itself interpreted as an item definition filename;
 * ...the item referred to by this has a sub-item, with the name given after the dot `.`;
 * ...the original item definition filename refers to this sub-item.
* If an item definition filename ends with a dot `.` followed by a _balanced pair_ of `(` parentheses `)`, then:
 * ...the rest of the filename is itself interpreted as an item definition filename;
 * ...the contents of the parentheses are interpreted as an item modifier;
 * ...the item modifier is applied to the item referred to by the first part;
 * ...the original item definition filename refers to the modified item.
* If a folder has an item definition filename, it is an item folder where the folder item is the item referred to by the filename.
* An item definition filename is similar to a relative identifier, with the containing folder item as the context item.