# GenaiDecisionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiDecisionMapped := shared.CreateGenaiDecisionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiDecisionMapped := shared.CreateGenaiDecisionMappedStr(string{/* values here */})
```

### 

```go
genaiDecisionMapped := shared.CreateGenaiDecisionMappedNumber(float64{/* values here */})
```

### 

```go
genaiDecisionMapped := shared.CreateGenaiDecisionMappedBoolean(bool{/* values here */})
```

### 

```go
genaiDecisionMapped := shared.CreateGenaiDecisionMappedArrayOfGenaiDecision5([]shared.GenaiDecision5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiDecisionMapped.Type {
	case shared.GenaiDecisionMappedTypeMapOfAny:
		// genaiDecisionMapped.MapOfAny is populated
	case shared.GenaiDecisionMappedTypeStr:
		// genaiDecisionMapped.Str is populated
	case shared.GenaiDecisionMappedTypeNumber:
		// genaiDecisionMapped.Number is populated
	case shared.GenaiDecisionMappedTypeBoolean:
		// genaiDecisionMapped.Boolean is populated
	case shared.GenaiDecisionMappedTypeArrayOfGenaiDecision5:
		// genaiDecisionMapped.ArrayOfGenaiDecision5 is populated
}
```
