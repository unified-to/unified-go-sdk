# EnrichCompanyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
enrichCompanyMapped := shared.CreateEnrichCompanyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
enrichCompanyMapped := shared.CreateEnrichCompanyMappedStr(string{/* values here */})
```

### 

```go
enrichCompanyMapped := shared.CreateEnrichCompanyMappedNumber(float64{/* values here */})
```

### 

```go
enrichCompanyMapped := shared.CreateEnrichCompanyMappedBoolean(bool{/* values here */})
```

### 

```go
enrichCompanyMapped := shared.CreateEnrichCompanyMappedArrayOfEnrichCompany5([]shared.EnrichCompany5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch enrichCompanyMapped.Type {
	case shared.EnrichCompanyMappedTypeMapOfAny:
		// enrichCompanyMapped.MapOfAny is populated
	case shared.EnrichCompanyMappedTypeStr:
		// enrichCompanyMapped.Str is populated
	case shared.EnrichCompanyMappedTypeNumber:
		// enrichCompanyMapped.Number is populated
	case shared.EnrichCompanyMappedTypeBoolean:
		// enrichCompanyMapped.Boolean is populated
	case shared.EnrichCompanyMappedTypeArrayOfEnrichCompany5:
		// enrichCompanyMapped.ArrayOfEnrichCompany5 is populated
}
```
