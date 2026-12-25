# HrisPaycodeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisPaycodeMapped := shared.CreateHrisPaycodeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisPaycodeMapped := shared.CreateHrisPaycodeMappedStr(string{/* values here */})
```

### 

```go
hrisPaycodeMapped := shared.CreateHrisPaycodeMappedNumber(float64{/* values here */})
```

### 

```go
hrisPaycodeMapped := shared.CreateHrisPaycodeMappedBoolean(bool{/* values here */})
```

### 

```go
hrisPaycodeMapped := shared.CreateHrisPaycodeMappedArrayOfHrisPaycode5([]shared.HrisPaycode5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisPaycodeMapped.Type {
	case shared.HrisPaycodeMappedTypeMapOfAny:
		// hrisPaycodeMapped.MapOfAny is populated
	case shared.HrisPaycodeMappedTypeStr:
		// hrisPaycodeMapped.Str is populated
	case shared.HrisPaycodeMappedTypeNumber:
		// hrisPaycodeMapped.Number is populated
	case shared.HrisPaycodeMappedTypeBoolean:
		// hrisPaycodeMapped.Boolean is populated
	case shared.HrisPaycodeMappedTypeArrayOfHrisPaycode5:
		// hrisPaycodeMapped.ArrayOfHrisPaycode5 is populated
}
```
