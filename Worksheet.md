`Worksheet` is a class representing data necessary to read the contents of a single [Workbook](Workbook)'s sheet (but not the contents itself).

# Constructor
You don't call it directly: all possible instances are created when loading a [Workbook](Workbook). Application code should only access to sheets:
* either by number (normally, 0: for single sheet books)
* or by visible name;
```js
const worksheet = workbook.sheetByName.Sheet1
// const worksheet = workbook.sheets [0]
```

# Methods
## Basic usage
### `getObjectStream`
This asynchronous no-arguments method returns an instance of object mode readable stream representing the worksheet's rows. For each `<row ...>`, an Object (normally, Array of Strings, see `toObject` below) is returned.

```js
const rows = await ws.getObjectStream ()

for await (const [A, B, C] of rows) {
  console.log (`A=${A}, B=${B}, C=${C}`)
  console.log (` (read ${worksheet.position} of ${worksheet.size} bytes)`)
}
```
## Advanced usage
### `toObject`
This synchronous method takes an [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) representing a `<row ...>` element and returns the object to be read from the stream. The default implementation returns the array of the parent workbook's `getCellValue`' results for each child element. Application developers may opt to redefine this method in place.

### `getXMLNodeStream`
This asynchronous no-arguments method returns an instance of object mode readable stream of [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode)s representing the worksheet's `<row ...>` elements. 

### `getXMLStream`
This asynchronous no-arguments method returns an instance of binary readable stream representing the worksheet's XML source.

# Properties
## General purpose
| Name   | Description | Notes
| ------ | ----- | -- |
| `size` | The size of `sheet${n}.xml`, in bytes, BigInt | Uncompressed
| `position` | Number of bytes read so far, BigInt | May be used to report the progress

## For internal use
| Name   | Description | Notes
| ------ | ----- | -- |
| `book` | The parent [Workbook](Workbook) instance | 
| `id` | The relationship id of this worksheet | 
| `path` | The path to this worksheet's ZIP entry | 
