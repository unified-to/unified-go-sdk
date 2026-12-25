# GenaiModelMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiModelMapped := shared.CreateGenaiModelMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiModelMapped := shared.CreateGenaiModelMappedStr(string{/* values here */})
```

### 

```go
genaiModelMapped := shared.CreateGenaiModelMappedNumber(float64{/* values here */})
```

### 

```go
genaiModelMapped := shared.CreateGenaiModelMappedBoolean(bool{/* values here */})
```

### 

```go
genaiModelMapped := shared.CreateGenaiModelMappedArrayOfGenaiModel5([]shared.GenaiModel5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiModelMapped.Type {
	case shared.GenaiModelMappedTypeMapOfAny:
		// genaiModelMapped.MapOfAny is populated
	case shared.GenaiModelMappedTypeStr:
		// genaiModelMapped.Str is populated
	case shared.GenaiModelMappedTypeNumber:
		// genaiModelMapped.Number is populated
	case shared.GenaiModelMappedTypeBoolean:
		// genaiModelMapped.Boolean is populated
	case shared.GenaiModelMappedTypeArrayOfGenaiModel5:
		// genaiModelMapped.ArrayOfGenaiModel5 is populated
}
```
