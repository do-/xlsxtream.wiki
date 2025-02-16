`Row` is a class representing a single `<row>` element of a [Worksheet](Worksheet).

# Properties
| Name   | Type | Description | Notes
| ------ | ----- | ----- | --- |
| `cells` | ...[Cell](Cell) | Cells iterator |
| `index` | Number | Logical row number | Parsed `rawIndex`
| `node` | [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) | The source element | 
| `num` | Number | Physical row number | Counted while parsing, may be less than `index` |
| `parent` | [Worksheet](Worksheet) | The containing worksheet | 
| `rawIndex` | String | Logical row number source | The `"r"` attribute value
