# GenaiConversationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
genaiConversationMapped := shared.CreateGenaiConversationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
genaiConversationMapped := shared.CreateGenaiConversationMappedStr(string{/* values here */})
```

### 

```go
genaiConversationMapped := shared.CreateGenaiConversationMappedNumber(float64{/* values here */})
```

### 

```go
genaiConversationMapped := shared.CreateGenaiConversationMappedBoolean(bool{/* values here */})
```

### 

```go
genaiConversationMapped := shared.CreateGenaiConversationMappedArrayOfGenaiConversation5([]shared.GenaiConversation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch genaiConversationMapped.Type {
	case shared.GenaiConversationMappedTypeMapOfAny:
		// genaiConversationMapped.MapOfAny is populated
	case shared.GenaiConversationMappedTypeStr:
		// genaiConversationMapped.Str is populated
	case shared.GenaiConversationMappedTypeNumber:
		// genaiConversationMapped.Number is populated
	case shared.GenaiConversationMappedTypeBoolean:
		// genaiConversationMapped.Boolean is populated
	case shared.GenaiConversationMappedTypeArrayOfGenaiConversation5:
		// genaiConversationMapped.ArrayOfGenaiConversation5 is populated
}
```
