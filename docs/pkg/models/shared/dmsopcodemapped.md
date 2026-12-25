# DmsOpcodeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
dmsOpcodeMapped := shared.CreateDmsOpcodeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
dmsOpcodeMapped := shared.CreateDmsOpcodeMappedStr(string{/* values here */})
```

### 

```go
dmsOpcodeMapped := shared.CreateDmsOpcodeMappedNumber(float64{/* values here */})
```

### 

```go
dmsOpcodeMapped := shared.CreateDmsOpcodeMappedBoolean(bool{/* values here */})
```

### 

```go
dmsOpcodeMapped := shared.CreateDmsOpcodeMappedArrayOfDmsOpcode5([]shared.DmsOpcode5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch dmsOpcodeMapped.Type {
	case shared.DmsOpcodeMappedTypeMapOfAny:
		// dmsOpcodeMapped.MapOfAny is populated
	case shared.DmsOpcodeMappedTypeStr:
		// dmsOpcodeMapped.Str is populated
	case shared.DmsOpcodeMappedTypeNumber:
		// dmsOpcodeMapped.Number is populated
	case shared.DmsOpcodeMappedTypeBoolean:
		// dmsOpcodeMapped.Boolean is populated
	case shared.DmsOpcodeMappedTypeArrayOfDmsOpcode5:
		// dmsOpcodeMapped.ArrayOfDmsOpcode5 is populated
}
```
