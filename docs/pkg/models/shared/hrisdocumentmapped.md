# HrisDocumentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisDocumentMapped := shared.CreateHrisDocumentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisDocumentMapped := shared.CreateHrisDocumentMappedStr(string{/* values here */})
```

### 

```go
hrisDocumentMapped := shared.CreateHrisDocumentMappedNumber(float64{/* values here */})
```

### 

```go
hrisDocumentMapped := shared.CreateHrisDocumentMappedBoolean(bool{/* values here */})
```

### 

```go
hrisDocumentMapped := shared.CreateHrisDocumentMappedArrayOfHrisDocument5([]shared.HrisDocument5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisDocumentMapped.Type {
	case shared.HrisDocumentMappedTypeMapOfAny:
		// hrisDocumentMapped.MapOfAny is populated
	case shared.HrisDocumentMappedTypeStr:
		// hrisDocumentMapped.Str is populated
	case shared.HrisDocumentMappedTypeNumber:
		// hrisDocumentMapped.Number is populated
	case shared.HrisDocumentMappedTypeBoolean:
		// hrisDocumentMapped.Boolean is populated
	case shared.HrisDocumentMappedTypeArrayOfHrisDocument5:
		// hrisDocumentMapped.ArrayOfHrisDocument5 is populated
}
```
