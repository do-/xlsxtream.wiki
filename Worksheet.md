`Worksheet` is a class representing data necessary to read the contents of a single [Workbook](Workbook)'s sheet (but not the contents itself).

# Constructor
You don't call it directly: all possible instances are created when loading a [Workbook](Workbook). Application have to only access to sheets:
* either by number (normally, 0: for single sheet books)
* or by visible name;
```js
const worksheet = workbook.sheetByName.Sheet1
// const worksheet = workbook.sheets [0]
```

# Methods
## `getObjectStream`
This asynchronous no-arguments method returns an instance of object mode readable stream representing the worksheet's rows. For each `<row ...>`, an Object (normally, Array of Strings, see `toObject` below) is returned.

### `toObject`
This synchronous method takes an [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) representing a `<row ...>` element and returns the object to be read from the stream. The default implementation returns the array of the parent workbook's `getCellValue`' results for each child element. Application developers may opt to redefine this method in place.

# Properties
## General purpose
| Name   | Description | Notes
| ------ | ----- | -- |

## For internal use
| Name   | Description | Notes
| ------ | ----- | -- |
