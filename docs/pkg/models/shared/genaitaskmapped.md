# GenaiTaskMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiTaskMapped := shared.CreateGenaiTaskMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiTaskMapped := shared.CreateGenaiTaskMappedStr(string{/* values here */})
```

### 

```go
genaiTaskMapped := shared.CreateGenaiTaskMappedNumber(float64{/* values here */})
```

### 

```go
genaiTaskMapped := shared.CreateGenaiTaskMappedBoolean(bool{/* values here */})
```

### 

```go
genaiTaskMapped := shared.CreateGenaiTaskMappedArrayOfGenaiTask5([]shared.GenaiTask5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiTaskMapped.Type {
	case shared.GenaiTaskMappedTypeMapOfAny:
		// genaiTaskMapped.MapOfAny is populated
	case shared.GenaiTaskMappedTypeStr:
		// genaiTaskMapped.Str is populated
	case shared.GenaiTaskMappedTypeNumber:
		// genaiTaskMapped.Number is populated
	case shared.GenaiTaskMappedTypeBoolean:
		// genaiTaskMapped.Boolean is populated
	case shared.GenaiTaskMappedTypeArrayOfGenaiTask5:
		// genaiTaskMapped.ArrayOfGenaiTask5 is populated
}
```
