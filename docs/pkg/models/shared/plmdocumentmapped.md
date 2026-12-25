# PlmDocumentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
plmDocumentMapped := shared.CreatePlmDocumentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
plmDocumentMapped := shared.CreatePlmDocumentMappedStr(string{/* values here */})
```

### 

```go
plmDocumentMapped := shared.CreatePlmDocumentMappedNumber(float64{/* values here */})
```

### 

```go
plmDocumentMapped := shared.CreatePlmDocumentMappedBoolean(bool{/* values here */})
```

### 

```go
plmDocumentMapped := shared.CreatePlmDocumentMappedArrayOfPlmDocument5([]shared.PlmDocument5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmDocumentMapped.Type {
	case shared.PlmDocumentMappedTypeMapOfAny:
		// plmDocumentMapped.MapOfAny is populated
	case shared.PlmDocumentMappedTypeStr:
		// plmDocumentMapped.Str is populated
	case shared.PlmDocumentMappedTypeNumber:
		// plmDocumentMapped.Number is populated
	case shared.PlmDocumentMappedTypeBoolean:
		// plmDocumentMapped.Boolean is populated
	case shared.PlmDocumentMappedTypeArrayOfPlmDocument5:
		// plmDocumentMapped.ArrayOfPlmDocument5 is populated
}
```
