# GenaiMemoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiMemoryMapped := shared.CreateGenaiMemoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiMemoryMapped := shared.CreateGenaiMemoryMappedStr(string{/* values here */})
```

### 

```go
genaiMemoryMapped := shared.CreateGenaiMemoryMappedNumber(float64{/* values here */})
```

### 

```go
genaiMemoryMapped := shared.CreateGenaiMemoryMappedBoolean(bool{/* values here */})
```

### 

```go
genaiMemoryMapped := shared.CreateGenaiMemoryMappedArrayOfGenaiMemory5([]shared.GenaiMemory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiMemoryMapped.Type {
	case shared.GenaiMemoryMappedTypeMapOfAny:
		// genaiMemoryMapped.MapOfAny is populated
	case shared.GenaiMemoryMappedTypeStr:
		// genaiMemoryMapped.Str is populated
	case shared.GenaiMemoryMappedTypeNumber:
		// genaiMemoryMapped.Number is populated
	case shared.GenaiMemoryMappedTypeBoolean:
		// genaiMemoryMapped.Boolean is populated
	case shared.GenaiMemoryMappedTypeArrayOfGenaiMemory5:
		// genaiMemoryMapped.ArrayOfGenaiMemory5 is populated
}
```
