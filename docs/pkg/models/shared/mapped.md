# Mapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
mapped := shared.CreateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
mapped := shared.CreateMappedStr(string{/* values here */})
```

### 

```go
mapped := shared.CreateMappedNumber(float64{/* values here */})
```

### 

```go
mapped := shared.CreateMappedBoolean(bool{/* values here */})
```

### 

```go
mapped := shared.CreateMappedArrayOf5([]shared.Five{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch mapped.Type {
	case shared.MappedTypeMapOfAny:
		// mapped.MapOfAny is populated
	case shared.MappedTypeStr:
		// mapped.Str is populated
	case shared.MappedTypeNumber:
		// mapped.Number is populated
	case shared.MappedTypeBoolean:
		// mapped.Boolean is populated
	case shared.MappedTypeArrayOf5:
		// mapped.ArrayOf5 is populated
}
```
