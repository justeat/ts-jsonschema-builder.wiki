### Properties & Required Properties
Auto-generated based on property expressions.  
Leaf node must be non-object type, will be parsed according to its type;

```typescript
const schema = new Schema<Model>()
    .with(m => m.ObjProp.Lvl2ObjProp.Lvl3StrProp, /^[A-z]+\.[A-z]+$/)
    .build();
```

### Dictionaries (see [additional properties](https://json-schema.org/understanding-json-schema/reference/object.html#properties))
Nested Schema is used defining dictionaries (an object with arbitrary properties that are not defined as part of schema)

For example to define a schema for JSON:
```json
{
  "people": {
    "john": {
      "age": 50
    }
  }
}
```
Schema to validate age: 
```js
const personSchema = new Schema<Person>().with(p => p.Age, x => x >= 18;
const schema = new Schema<Model>()
    .with(m => m.People, personSchema)
    .build();
```

### Size
⚠ Not yet supported.  
Proposed implementation:
```typescript
const schema = new Schema<Model>()
    .with(m => m.ObjProp, x => x < 3)
    .build();
```
Supported operators: `==`, `===`, `>=`, `<=`, `>`, `<`

### Dependencies
⚠ Not yet supported.  
No proposed implementation.

### Pattern Properties
⚠ Not yet supported.  
No proposed implementation.
