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

### $ref
Superstudio has partial support for the `$ref` key. You can use the `$ref` keyword to put the entirety of another JSON schema file in place of the `$ref` key/value in a JSON schema. **It's up to you to avoid circular referencing**, Superstudio won't stop you from doing that, but there are no guarantees for what will happen if you try to generate a mapping class out of a circularly referencing set of schemas.

In the JSON schema specification, there's two parts to the value that's defined with the key `$ref`, a part which comes before a `#` and the part which comes after. Superstudio only supports the part that comes before, and will ignore everything after.

***
## Unsupported Keywords
### $schema
Although Superstudio generates schemas with a `v4` schema specified, the gem doesn't use that version anywhere. There have been a couple of releases since v4, but it looks like many of the decisions that were made were of low quality. It's difficult to justify declaring a higher version, when the version after v4 decided to make `id` a reserved keyword for JSON schemas, when almost any data model that uses [surrogate keys](https://en.wikipedia.org/wiki/Surrogate_key) (like `ActiveRecord` does) will use an incrementing column called `id`.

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
`additionalProperties` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### allOf
`allOf` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### anyOf
`anyOf` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### oneOf
`oneOf` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### not
`not` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### minLength
`minLength` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### maxLength
`mazLength` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### pattern

### format

### multipleOf
`multipleOf` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### maximum
`maximum` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### minimum
`minimum` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### minProperties
`minProperties` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### maxProperties
`maxProperties` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### dependencies
`dependencies` is not supported because Superstudio assumes you know what's in your data, and you should know what you want to return in your JSON.

### patternProperties

### enum
`enum` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### minItems
`minItems` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.

### maxItems
`maxItems` is not supported because Superstudio assumes you know what's in your data, and restrictions like this should be handled by the way you create your queries - not by your JSON builder.