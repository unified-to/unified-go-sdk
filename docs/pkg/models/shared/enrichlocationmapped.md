# EnrichLocationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
enrichLocationMapped := shared.CreateEnrichLocationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
enrichLocationMapped := shared.CreateEnrichLocationMappedStr(string{/* values here */})
```

### 

```go
enrichLocationMapped := shared.CreateEnrichLocationMappedNumber(float64{/* values here */})
```

### 

```go
enrichLocationMapped := shared.CreateEnrichLocationMappedBoolean(bool{/* values here */})
```

### 

```go
enrichLocationMapped := shared.CreateEnrichLocationMappedArrayOfEnrichLocation5([]shared.EnrichLocation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch enrichLocationMapped.Type {
	case shared.EnrichLocationMappedTypeMapOfAny:
		// enrichLocationMapped.MapOfAny is populated
	case shared.EnrichLocationMappedTypeStr:
		// enrichLocationMapped.Str is populated
	case shared.EnrichLocationMappedTypeNumber:
		// enrichLocationMapped.Number is populated
	case shared.EnrichLocationMappedTypeBoolean:
		// enrichLocationMapped.Boolean is populated
	case shared.EnrichLocationMappedTypeArrayOfEnrichLocation5:
		// enrichLocationMapped.ArrayOfEnrichLocation5 is populated
}
```
