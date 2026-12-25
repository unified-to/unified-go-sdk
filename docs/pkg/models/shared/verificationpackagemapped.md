# VerificationPackageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
verificationPackageMapped := shared.CreateVerificationPackageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
verificationPackageMapped := shared.CreateVerificationPackageMappedStr(string{/* values here */})
```

### 

```go
verificationPackageMapped := shared.CreateVerificationPackageMappedNumber(float64{/* values here */})
```

### 

```go
verificationPackageMapped := shared.CreateVerificationPackageMappedBoolean(bool{/* values here */})
```

### 

```go
verificationPackageMapped := shared.CreateVerificationPackageMappedArrayOfVerificationPackage5([]shared.VerificationPackage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch verificationPackageMapped.Type {
	case shared.VerificationPackageMappedTypeMapOfAny:
		// verificationPackageMapped.MapOfAny is populated
	case shared.VerificationPackageMappedTypeStr:
		// verificationPackageMapped.Str is populated
	case shared.VerificationPackageMappedTypeNumber:
		// verificationPackageMapped.Number is populated
	case shared.VerificationPackageMappedTypeBoolean:
		// verificationPackageMapped.Boolean is populated
	case shared.VerificationPackageMappedTypeArrayOfVerificationPackage5:
		// verificationPackageMapped.ArrayOfVerificationPackage5 is populated
}
```
