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
### `getLastRow`
This asynchronous no-arguments method fast forwards to the last worksheet's `<row ...>` element and returns it as a [Row](Row) instance.

```js
const lastRow = await ws.getLastRow ()
if (lastRow.index > 10000) throw Error ('Size limit exceeded')
```

### `getObjectStream`
This asynchronous no-arguments method returns an instance of object mode readable stream representing the worksheet's rows. For each `<row ...>`, an Array of Strings is returned.

```js
const rowsAsArrays = await ws.getObjectStream ()
for await (const [A, B, C] of rowsAsArrays) {
  console.log (`A=${A}, B=${B}, C=${C}`)
  console.log (` (read ${worksheet.position} of ${worksheet.size} bytes)`)
}
```
## Advanced usage
### `getRowStream`
This asynchronous no-arguments method returns an object mode [readable stream](https://nodejs.org/docs/latest/api/stream.html#readable-streams) of [Row](Row) instances corresponding to the worksheet's `<row ...>` elements. 
```js
const rows = await ws.getRowStream ()

for await (const row of rows) /*if (row.index > 1)*/ {
// process it
}
```

### `getXMLNodeStream`
This asynchronous no-arguments method returns an object mode [readable stream](https://nodejs.org/docs/latest/api/stream.html#readable-streams) of [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode)s representing the worksheet's `<row ...>` elements. 
```js
const nodes = await ws.getXMLNodeStream ()

for await (const {localName, attributes, children} of nodes) /*if (localName === THE_WANTED_ONE)*/ {
// process it
}
```

### `getXMLStream`
This asynchronous no-arguments method returns a binary [readable stream](https://nodejs.org/docs/latest/api/stream.html#readable-streams) representing the worksheet's XML source: a single ZIP entry.

```js
const is = await ws.getXMLStream ()
await new Promise ((ok, fail) => {  
    is
      .on ('error', fail)
      .on ('end', ok)
      .on ('data', chunk => {/*process it*/})
}
```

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
