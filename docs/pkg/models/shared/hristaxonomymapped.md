# HrisTaxonomyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisTaxonomyMapped := shared.CreateHrisTaxonomyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisTaxonomyMapped := shared.CreateHrisTaxonomyMappedStr(string{/* values here */})
```

### 

```go
hrisTaxonomyMapped := shared.CreateHrisTaxonomyMappedNumber(float64{/* values here */})
```

### 

```go
hrisTaxonomyMapped := shared.CreateHrisTaxonomyMappedBoolean(bool{/* values here */})
```

### 

```go
hrisTaxonomyMapped := shared.CreateHrisTaxonomyMappedArrayOfHrisTaxonomy5([]shared.HrisTaxonomy5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTaxonomyMapped.Type {
	case shared.HrisTaxonomyMappedTypeMapOfAny:
		// hrisTaxonomyMapped.MapOfAny is populated
	case shared.HrisTaxonomyMappedTypeStr:
		// hrisTaxonomyMapped.Str is populated
	case shared.HrisTaxonomyMappedTypeNumber:
		// hrisTaxonomyMapped.Number is populated
	case shared.HrisTaxonomyMappedTypeBoolean:
		// hrisTaxonomyMapped.Boolean is populated
	case shared.HrisTaxonomyMappedTypeArrayOfHrisTaxonomy5:
		// hrisTaxonomyMapped.ArrayOfHrisTaxonomy5 is populated
}
```
