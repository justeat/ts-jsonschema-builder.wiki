### List validation
⚠ Not yet supported.  
No proposed implementation:

### Tuple validation

```typescript
const schema = new Schema<Model>()
    .with(m => m.ArrayProp, new ArraySchema({
        items: [1, 2],
        additionalItems: false
    })))
    .build();
```

### Length
```typescript
const schema = new Schema<Model>()
    .with(m => m.ArrayProp, new ArraySchema({
        length: x < 3
    }))
    .build();
```
Supported operators: `==`, `===`, `>=`, `<=`, `>`, `<`

### Uniqueness
```typescript
const schema = new Schema<Model>()
    .with(m => m.ArrayProp, new ArraySchema({
        uniqueItems: false
    }))
    .build();
```
