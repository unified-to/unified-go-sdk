# UcCallMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ucCallMapped := shared.CreateUcCallMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ucCallMapped := shared.CreateUcCallMappedStr(string{/* values here */})
```

### 

```go
ucCallMapped := shared.CreateUcCallMappedNumber(float64{/* values here */})
```

### 

```go
ucCallMapped := shared.CreateUcCallMappedBoolean(bool{/* values here */})
```

### 

```go
ucCallMapped := shared.CreateUcCallMappedArrayOfUcCall5([]shared.UcCall5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ucCallMapped.Type {
	case shared.UcCallMappedTypeMapOfAny:
		// ucCallMapped.MapOfAny is populated
	case shared.UcCallMappedTypeStr:
		// ucCallMapped.Str is populated
	case shared.UcCallMappedTypeNumber:
		// ucCallMapped.Number is populated
	case shared.UcCallMappedTypeBoolean:
		// ucCallMapped.Boolean is populated
	case shared.UcCallMappedTypeArrayOfUcCall5:
		// ucCallMapped.ArrayOfUcCall5 is populated
}
```
