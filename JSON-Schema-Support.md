# JSON Schema Support

Not all of [JSON Schema](http://json-schema.org/) is supported by Superstudio. JSON Schema is designed as a tool to help `validate client-submitted data`, but Superstudio uses JSON Schema to describe JSON which will be submitted to a consuming client. There is less uncertainty when building JSON than there is when accepting client-submitted JSON, and so many of the features of JSON Schema aren't sensible when you have complete control of the structure of the JSON being built. Since you have access to what is stored in your database, you should be able to accurately describe if there is a 1-1 relationship, or a 1-M relationship between two tables, and you should be able to accurately describe the data types of the data that will be put into the JSON being built.

We can describe the parts of JSON Schema that are sensible to use for building JSON as a subset of everything available in JSON Schema. Since it's a subset, we'll start with describing how Superstudio uses JSON Schema, followed by describing which pieces that aren't supported.

***
## Supported JSON Schema
### Values
```JSON
"user_id": {
  "type": "integer"
}
```
Key-values are supported. All types are supported, but there is a caveat: no errors will be logged if data doesn't match the type that is specified in the JSON Schema. **Superstudio assumes that you know the types of your data and will not correct you**. Superstudio only uses the type to check if this value will need quotes or not.

### Value Arrays
```JSON
"names": {
  "type": "array",
    "uniqueItems": true,
    "items": {
      "type": "string"
    }
  }
}
```
Superstudio will create arrays of values of any supported type. The caveat from values applies here as well: no errors will be logged if data doesn't match the type specified in the JSON Schema. Again: **Superstudio assumes that you know the types of your data and will not correct you**. Superstudio only uses the type to check if this value will need quotes or not.

`uniqueItems` takes a value of either `true` or `false`. If no value is specified, the default is `false`. When `true`, the array will only show unique values, and will not display repeats.

### Objects
```JSON
"related_thing": {
  "type": "object",
  "properties": {
    "id": {
      "type": "integer"
    },
  <...>
```
Key-Objects are supported. Superstudio assumes that this is something that will only happen when there is a 1-1 relationship between the two objects being described, or at least that we're only looking for one object to be the child of the parent object. **If two rows in the returned query contain two different sets of child object data, a second _parent_ object will be created, each with a different child object, because there's supposed to be a 1-1 relationship between the objects**.


### Object Arrays
```JSON
"parent_object": {
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "child_id": {
        "type": "integer"
      },
  <...>
```
Superstudio supports child object arrays. This is probably what you want to use for a 1-M relationship.

***
## Unsupported Keywords
### $schema
### propertyNames
### contains
### const
### required
### dependencies
### format
### examples
### $id
### exclusiveMinimum
### exclusiveMaximum
### uri
### uri-reference
### additionalProperties
### allOf
### anyOf
### oneOf
### not
### minLength
### maxLength
### pattern
### format
### multipleOf
### maximum
### minimum
### minProperties
### maxProperties
### dependencies
### patternProperties
### enum
### minItems
### maxItems
