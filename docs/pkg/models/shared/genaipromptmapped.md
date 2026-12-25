# GenaiPromptMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiPromptMapped := shared.CreateGenaiPromptMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiPromptMapped := shared.CreateGenaiPromptMappedStr(string{/* values here */})
```

### 

```go
genaiPromptMapped := shared.CreateGenaiPromptMappedNumber(float64{/* values here */})
```

### 

```go
genaiPromptMapped := shared.CreateGenaiPromptMappedBoolean(bool{/* values here */})
```

### 

```go
genaiPromptMapped := shared.CreateGenaiPromptMappedArrayOfGenaiPrompt5([]shared.GenaiPrompt5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiPromptMapped.Type {
	case shared.GenaiPromptMappedTypeMapOfAny:
		// genaiPromptMapped.MapOfAny is populated
	case shared.GenaiPromptMappedTypeStr:
		// genaiPromptMapped.Str is populated
	case shared.GenaiPromptMappedTypeNumber:
		// genaiPromptMapped.Number is populated
	case shared.GenaiPromptMappedTypeBoolean:
		// genaiPromptMapped.Boolean is populated
	case shared.GenaiPromptMappedTypeArrayOfGenaiPrompt5:
		// genaiPromptMapped.ArrayOfGenaiPrompt5 is populated
}
```
