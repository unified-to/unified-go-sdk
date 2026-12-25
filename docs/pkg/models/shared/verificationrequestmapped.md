# VerificationRequestMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
verificationRequestMapped := shared.CreateVerificationRequestMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
verificationRequestMapped := shared.CreateVerificationRequestMappedStr(string{/* values here */})
```

### 

```go
verificationRequestMapped := shared.CreateVerificationRequestMappedNumber(float64{/* values here */})
```

### 

```go
verificationRequestMapped := shared.CreateVerificationRequestMappedBoolean(bool{/* values here */})
```

### 

```go
verificationRequestMapped := shared.CreateVerificationRequestMappedArrayOfVerificationRequest5([]shared.VerificationRequest5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch verificationRequestMapped.Type {
	case shared.VerificationRequestMappedTypeMapOfAny:
		// verificationRequestMapped.MapOfAny is populated
	case shared.VerificationRequestMappedTypeStr:
		// verificationRequestMapped.Str is populated
	case shared.VerificationRequestMappedTypeNumber:
		// verificationRequestMapped.Number is populated
	case shared.VerificationRequestMappedTypeBoolean:
		// verificationRequestMapped.Boolean is populated
	case shared.VerificationRequestMappedTypeArrayOfVerificationRequest5:
		// verificationRequestMapped.ArrayOfVerificationRequest5 is populated
}
```
