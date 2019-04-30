### Specific value
```typescript
const schema = new Schema<Model>()
    .with(m => m.StringProp, "specificValue")
    .build();
```

### Length
```typescript
const schema = new Schema<Model>()
    .with(m => m.StringProp, x => x.length >= 10)
    .build();
```
Supported operators: `==`, `===`, `>=`, `<=`, `>`, `<`

### Regular Expressions
```typescript
const schema = new Schema<Model>()
    .with(m => m.StringProp, /^[A-z]+\.[A-z]+$/)
    .build();
```

### Format
```typescript
const schema = new Schema<Model>()
    .with(m => m.StringProp, new StringSchema({
        format: "date-time"
    }))
    // or
    .with(m => m.StringProp, new StringSchema({
        format: "ipv4"
    }))
    .build();
```