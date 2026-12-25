# SigningDocumentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
signingDocumentMapped := shared.CreateSigningDocumentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
signingDocumentMapped := shared.CreateSigningDocumentMappedStr(string{/* values here */})
```

### 

```go
signingDocumentMapped := shared.CreateSigningDocumentMappedNumber(float64{/* values here */})
```

### 

```go
signingDocumentMapped := shared.CreateSigningDocumentMappedBoolean(bool{/* values here */})
```

### 

```go
signingDocumentMapped := shared.CreateSigningDocumentMappedArrayOfSigningDocument5([]shared.SigningDocument5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch signingDocumentMapped.Type {
	case shared.SigningDocumentMappedTypeMapOfAny:
		// signingDocumentMapped.MapOfAny is populated
	case shared.SigningDocumentMappedTypeStr:
		// signingDocumentMapped.Str is populated
	case shared.SigningDocumentMappedTypeNumber:
		// signingDocumentMapped.Number is populated
	case shared.SigningDocumentMappedTypeBoolean:
		// signingDocumentMapped.Boolean is populated
	case shared.SigningDocumentMappedTypeArrayOfSigningDocument5:
		// signingDocumentMapped.ArrayOfSigningDocument5 is populated
}
```
