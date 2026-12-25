# PropertyConversationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyConversationMapped := shared.CreatePropertyConversationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyConversationMapped := shared.CreatePropertyConversationMappedStr(string{/* values here */})
```

### 

```go
propertyConversationMapped := shared.CreatePropertyConversationMappedNumber(float64{/* values here */})
```

### 

```go
propertyConversationMapped := shared.CreatePropertyConversationMappedBoolean(bool{/* values here */})
```

### 

```go
propertyConversationMapped := shared.CreatePropertyConversationMappedArrayOfPropertyConversation5([]shared.PropertyConversation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyConversationMapped.Type {
	case shared.PropertyConversationMappedTypeMapOfAny:
		// propertyConversationMapped.MapOfAny is populated
	case shared.PropertyConversationMappedTypeStr:
		// propertyConversationMapped.Str is populated
	case shared.PropertyConversationMappedTypeNumber:
		// propertyConversationMapped.Number is populated
	case shared.PropertyConversationMappedTypeBoolean:
		// propertyConversationMapped.Boolean is populated
	case shared.PropertyConversationMappedTypeArrayOfPropertyConversation5:
		// propertyConversationMapped.ArrayOfPropertyConversation5 is populated
}
```
