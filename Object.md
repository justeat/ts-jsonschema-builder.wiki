### Properties & Required Properties
Auto-generated based on property expressions.  
Leaf node must be non-object type, will be parsed according to its type;

```typescript
const schema = new Schema<Model>()
    .with(m => m.ObjProp.Lvl2ObjProp.Lvl3StrProp, /^[A-z]+\.[A-z]+$/)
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
