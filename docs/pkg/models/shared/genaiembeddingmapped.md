# GenaiEmbeddingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiEmbeddingMapped := shared.CreateGenaiEmbeddingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiEmbeddingMapped := shared.CreateGenaiEmbeddingMappedStr(string{/* values here */})
```

### 

```go
genaiEmbeddingMapped := shared.CreateGenaiEmbeddingMappedNumber(float64{/* values here */})
```

### 

```go
genaiEmbeddingMapped := shared.CreateGenaiEmbeddingMappedBoolean(bool{/* values here */})
```

### 

```go
genaiEmbeddingMapped := shared.CreateGenaiEmbeddingMappedArrayOfGenaiEmbedding5([]shared.GenaiEmbedding5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiEmbeddingMapped.Type {
	case shared.GenaiEmbeddingMappedTypeMapOfAny:
		// genaiEmbeddingMapped.MapOfAny is populated
	case shared.GenaiEmbeddingMappedTypeStr:
		// genaiEmbeddingMapped.Str is populated
	case shared.GenaiEmbeddingMappedTypeNumber:
		// genaiEmbeddingMapped.Number is populated
	case shared.GenaiEmbeddingMappedTypeBoolean:
		// genaiEmbeddingMapped.Boolean is populated
	case shared.GenaiEmbeddingMappedTypeArrayOfGenaiEmbedding5:
		// genaiEmbeddingMapped.ArrayOfGenaiEmbedding5 is populated
}
```
