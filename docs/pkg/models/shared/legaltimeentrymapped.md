# LegalTimeentryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
legalTimeentryMapped := shared.CreateLegalTimeentryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
legalTimeentryMapped := shared.CreateLegalTimeentryMappedStr(string{/* values here */})
```

### 

```go
legalTimeentryMapped := shared.CreateLegalTimeentryMappedNumber(float64{/* values here */})
```

### 

```go
legalTimeentryMapped := shared.CreateLegalTimeentryMappedBoolean(bool{/* values here */})
```

### 

```go
legalTimeentryMapped := shared.CreateLegalTimeentryMappedArrayOfLegalTimeentry5([]shared.LegalTimeentry5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalTimeentryMapped.Type {
	case shared.LegalTimeentryMappedTypeMapOfAny:
		// legalTimeentryMapped.MapOfAny is populated
	case shared.LegalTimeentryMappedTypeStr:
		// legalTimeentryMapped.Str is populated
	case shared.LegalTimeentryMappedTypeNumber:
		// legalTimeentryMapped.Number is populated
	case shared.LegalTimeentryMappedTypeBoolean:
		// legalTimeentryMapped.Boolean is populated
	case shared.LegalTimeentryMappedTypeArrayOfLegalTimeentry5:
		// legalTimeentryMapped.ArrayOfLegalTimeentry5 is populated
}
```
