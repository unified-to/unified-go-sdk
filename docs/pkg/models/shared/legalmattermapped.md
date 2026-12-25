# LegalMatterMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
legalMatterMapped := shared.CreateLegalMatterMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
legalMatterMapped := shared.CreateLegalMatterMappedStr(string{/* values here */})
```

### 

```go
legalMatterMapped := shared.CreateLegalMatterMappedNumber(float64{/* values here */})
```

### 

```go
legalMatterMapped := shared.CreateLegalMatterMappedBoolean(bool{/* values here */})
```

### 

```go
legalMatterMapped := shared.CreateLegalMatterMappedArrayOfLegalMatter5([]shared.LegalMatter5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch legalMatterMapped.Type {
	case shared.LegalMatterMappedTypeMapOfAny:
		// legalMatterMapped.MapOfAny is populated
	case shared.LegalMatterMappedTypeStr:
		// legalMatterMapped.Str is populated
	case shared.LegalMatterMappedTypeNumber:
		// legalMatterMapped.Number is populated
	case shared.LegalMatterMappedTypeBoolean:
		// legalMatterMapped.Boolean is populated
	case shared.LegalMatterMappedTypeArrayOfLegalMatter5:
		// legalMatterMapped.ArrayOfLegalMatter5 is populated
}
```
