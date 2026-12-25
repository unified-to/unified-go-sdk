# SigningTemplateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
signingTemplateMapped := shared.CreateSigningTemplateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
signingTemplateMapped := shared.CreateSigningTemplateMappedStr(string{/* values here */})
```

### 

```go
signingTemplateMapped := shared.CreateSigningTemplateMappedNumber(float64{/* values here */})
```

### 

```go
signingTemplateMapped := shared.CreateSigningTemplateMappedBoolean(bool{/* values here */})
```

### 

```go
signingTemplateMapped := shared.CreateSigningTemplateMappedArrayOfSigningTemplate5([]shared.SigningTemplate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch signingTemplateMapped.Type {
	case shared.SigningTemplateMappedTypeMapOfAny:
		// signingTemplateMapped.MapOfAny is populated
	case shared.SigningTemplateMappedTypeStr:
		// signingTemplateMapped.Str is populated
	case shared.SigningTemplateMappedTypeNumber:
		// signingTemplateMapped.Number is populated
	case shared.SigningTemplateMappedTypeBoolean:
		// signingTemplateMapped.Boolean is populated
	case shared.SigningTemplateMappedTypeArrayOfSigningTemplate5:
		// signingTemplateMapped.ArrayOfSigningTemplate5 is populated
}
```
