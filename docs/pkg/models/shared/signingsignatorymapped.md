# SigningSignatoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
signingSignatoryMapped := shared.CreateSigningSignatoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
signingSignatoryMapped := shared.CreateSigningSignatoryMappedStr(string{/* values here */})
```

### 

```go
signingSignatoryMapped := shared.CreateSigningSignatoryMappedNumber(float64{/* values here */})
```

### 

```go
signingSignatoryMapped := shared.CreateSigningSignatoryMappedBoolean(bool{/* values here */})
```

### 

```go
signingSignatoryMapped := shared.CreateSigningSignatoryMappedArrayOfSigningSignatory5([]shared.SigningSignatory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch signingSignatoryMapped.Type {
	case shared.SigningSignatoryMappedTypeMapOfAny:
		// signingSignatoryMapped.MapOfAny is populated
	case shared.SigningSignatoryMappedTypeStr:
		// signingSignatoryMapped.Str is populated
	case shared.SigningSignatoryMappedTypeNumber:
		// signingSignatoryMapped.Number is populated
	case shared.SigningSignatoryMappedTypeBoolean:
		// signingSignatoryMapped.Boolean is populated
	case shared.SigningSignatoryMappedTypeArrayOfSigningSignatory5:
		// signingSignatoryMapped.ArrayOfSigningSignatory5 is populated
}
```
