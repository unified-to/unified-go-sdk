# GenaiAgentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiAgentMapped := shared.CreateGenaiAgentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiAgentMapped := shared.CreateGenaiAgentMappedStr(string{/* values here */})
```

### 

```go
genaiAgentMapped := shared.CreateGenaiAgentMappedNumber(float64{/* values here */})
```

### 

```go
genaiAgentMapped := shared.CreateGenaiAgentMappedBoolean(bool{/* values here */})
```

### 

```go
genaiAgentMapped := shared.CreateGenaiAgentMappedArrayOfGenaiAgent5([]shared.GenaiAgent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiAgentMapped.Type {
	case shared.GenaiAgentMappedTypeMapOfAny:
		// genaiAgentMapped.MapOfAny is populated
	case shared.GenaiAgentMappedTypeStr:
		// genaiAgentMapped.Str is populated
	case shared.GenaiAgentMappedTypeNumber:
		// genaiAgentMapped.Number is populated
	case shared.GenaiAgentMappedTypeBoolean:
		// genaiAgentMapped.Boolean is populated
	case shared.GenaiAgentMappedTypeArrayOfGenaiAgent5:
		// genaiAgentMapped.ArrayOfGenaiAgent5 is populated
}
```
