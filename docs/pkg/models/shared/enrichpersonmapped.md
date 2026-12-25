# EnrichPersonMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
enrichPersonMapped := shared.CreateEnrichPersonMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
enrichPersonMapped := shared.CreateEnrichPersonMappedStr(string{/* values here */})
```

### 

```go
enrichPersonMapped := shared.CreateEnrichPersonMappedNumber(float64{/* values here */})
```

### 

```go
enrichPersonMapped := shared.CreateEnrichPersonMappedBoolean(bool{/* values here */})
```

### 

```go
enrichPersonMapped := shared.CreateEnrichPersonMappedArrayOfEnrichPerson5([]shared.EnrichPerson5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch enrichPersonMapped.Type {
	case shared.EnrichPersonMappedTypeMapOfAny:
		// enrichPersonMapped.MapOfAny is populated
	case shared.EnrichPersonMappedTypeStr:
		// enrichPersonMapped.Str is populated
	case shared.EnrichPersonMappedTypeNumber:
		// enrichPersonMapped.Number is populated
	case shared.EnrichPersonMappedTypeBoolean:
		// enrichPersonMapped.Boolean is populated
	case shared.EnrichPersonMappedTypeArrayOfEnrichPerson5:
		// enrichPersonMapped.ArrayOfEnrichPerson5 is populated
}
```
