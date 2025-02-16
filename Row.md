`Row` is a class representing a single `<row>` element of a [Worksheet](Worksheet).

# Properties
| Name   | Type | Description | Notes
| ------ | ----- | ----- | --- |
| `index` | Number | The logical row number | Parsed `rawIndex`
| `node` | [XMLNode](https://github.com/do-/node-xml-toolkit/wiki/XMLNode) | The source element | 
| `num` | Number | Physical row number | Counted while parsing, may be less than `index` |
| `parent` | [Worksheet](Worksheet) | The containing worksheet | 
| `rawIndex` | String | The logical row number | The `"r"` attribute value
