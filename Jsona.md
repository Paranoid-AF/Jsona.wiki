# Jsona
`Jsona` is a namespace containing functions for parsing JSON into `Value` and stringifying `Value` back into JSON, and a class called [JsonaValue](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue) for storage of data.

## Functions
### Jsona::parse()
Parses JSON into a [JsonaValue](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue).
#### Parameters
`str` string
The string to parse as JSON.

#### Return Value
**Value@** The value of the JSON (can be array or object) stored in JsonaValue.

***

### Jsona::stringify()
Converts [JsonaValue](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue) back into a JSON string.
#### Parameters
`head` Value@
The root of JSON object tree, also the value returned by `Jsona.parse()`.

#### Return Value
**Value@** A string containing the value of the JSON (can be array or object) stored in JsonaValue.