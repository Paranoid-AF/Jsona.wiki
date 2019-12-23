# JsonaValue
The `Jsona` class is how values in JSON will be stored. Every single value created by Jsona is actually stored in `JsonaValue`, even arrays and objects in JSON are converted to arrays and dictionaries of `JsonaValue`.

## Syntax
There are currently 7 ways of instantiation, depending on which type this object will store.

`JsonaValue()` - Initialize with null.

`JsonaValue(bool value)` - Initialize with a boolean value.

`JsonaValue(string value)` - Initialize with a string value.

`JsonaValue(int value)` - Initialize with a integer value.

`JsonaValue(double value)` - Initialize with a real number value.

`JsonaValue(array<JsonaValue@> value)` - Initialize with an array.

`JsonaValue(dictionary value)` - Initialize with a dictionary.

## Enum
Constants refer to a specific type of value.
```
enum JsonaValueType{
  OBJECT_VALUE = 1,
  ARRAY_VALUE = 2,
  BOOLEAN_VALUE = 4,
  STRING_VALUE = 8,
  INT_VALUE = 16,
  REAL_VALUE = 32,
  NULL_VALUE = 64
}
```

## Methods
### set
Changes the stored value to another value.

`void set()` - Set to null.

`void set(bool value)` - Set to a boolean value.

`void set(string value)` - Set to a string value.

`void set(int value)` - Set to a integer value.

`void set(double value)` - Set to a real number value.

`void set(array<JsonaValue@> value)` - Set to an array.

`void set(dictionary value)` - Set to a dictionary.

### type
Gets which type the store value is.
`JsonaValueType type()` - Gets which type the store value is. See more about **JsonaValueType** [here](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue#Enum).

### get
Gets the stored value. However, you should always [get the value type](https://github.com/Paranoid-AF/Jsona/wiki/JsonaValue#type) to use the correct method before getting the value, unless you're confident about that.
(There's no method for null type, as...null is null, null never changes.)

`bool getBool()` - Get a boolean value.

`string getString()` - Get a string value.

`int getInt()` - Get a integer value.

`double getReal()` - Get a real number value.

`array<JsonaValue@>@ getArray()` - Get an array.

`dictionary@ getObject()` - Get a dictionary.

**NOTE:** It's recommended to use handles to array / dictionary, so when you modify the values within the array / dictionary, that array / dictionary in JsonaValue will also be modified. In this case, you won't need to use `set` methods every time you modify a value in the array / dictionary. This is bidirectional data flow, and it also saves memory. 

Example:
  dictionary@ dic = val.getObject();
  dic["node"] = JsonaValue("paranoid_af");

The key is that `@`.

### Operator Overloads
For ease of access, JsonaValue overloads index operators, as you might want your code stylised like this:
```
variable[0]["key"][0]["key1"] // Not working though.
```
In this case, JsonaValue accesses the value inside the array / dictionary for you. So you will always get the result as a JsonaValue. Get and set are both supported.

**However**, due to limitation of AngelScript, you have to access an array value with a numeric string.
```
variable["0"]["key"]["0"]["key1"] // This works.
```