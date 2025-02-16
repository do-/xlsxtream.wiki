`Cell` is a class representing a single `<c>` element of a [Row](Row).

# Properties
| Name   | Type | Description | Notes
| ------ | ----- | ----- | --- |
| `index` | Number | Logical row number | `rawIndex` parsed with [a1ToColIndex](https://github.com/do-/xlsxtream/wiki/Utils#a1tocolindex)
| `node` | [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) | The source element | 
| `parent` | [Row](Row) | The containing row | 
| `rawIndex` | String | Logical row number source | The `"r"` attribute value

# Methods
## `valueOf ()`
This synchronous no-arguments method returns a String representing the cell's datum.