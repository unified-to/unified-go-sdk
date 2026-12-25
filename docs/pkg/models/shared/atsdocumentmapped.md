# AtsDocumentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsDocumentMapped := shared.CreateAtsDocumentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsDocumentMapped := shared.CreateAtsDocumentMappedStr(string{/* values here */})
```

### 

```go
atsDocumentMapped := shared.CreateAtsDocumentMappedNumber(float64{/* values here */})
```

### 

```go
atsDocumentMapped := shared.CreateAtsDocumentMappedBoolean(bool{/* values here */})
```

### 

```go
atsDocumentMapped := shared.CreateAtsDocumentMappedArrayOfAtsDocument5([]shared.AtsDocument5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsDocumentMapped.Type {
	case shared.AtsDocumentMappedTypeMapOfAny:
		// atsDocumentMapped.MapOfAny is populated
	case shared.AtsDocumentMappedTypeStr:
		// atsDocumentMapped.Str is populated
	case shared.AtsDocumentMappedTypeNumber:
		// atsDocumentMapped.Number is populated
	case shared.AtsDocumentMappedTypeBoolean:
		// atsDocumentMapped.Boolean is populated
	case shared.AtsDocumentMappedTypeArrayOfAtsDocument5:
		// atsDocumentMapped.ArrayOfAtsDocument5 is populated
}
```
