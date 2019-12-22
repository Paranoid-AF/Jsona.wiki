# Jsona
The `Jsona` class contains methods for parsing JSON into `JsonaValue` and stringifying `JsonaValue` back into JSON.

## Syntax
To make use of this class, you will need to instantiate it.
Simply ``Jsona *ComeUpWithANameHere*;`` will do the work.

## Methods
### Jsona.parse()
Parses JSON into a [JsonaValue](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue).
#### Parameters
`str` string
The string to parse as JSON.

#### Return Value
**JsonaValue@** The value of the JSON (can be array or object) stored in JsonaValue.

***

### Jsona.stringify()
Converts [JsonaValue](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue) back into JSON.
#### Parameters
`head` JsonaValue@
The root of JSON object tree, also the value returned by `Jsona.parse()`.

#### Return Value
**JsonaValue@** The value of the JSON (can be array or object) stored in JsonaValue.