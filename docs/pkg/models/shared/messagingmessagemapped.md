# MessagingMessageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
messagingMessageMapped := shared.CreateMessagingMessageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
messagingMessageMapped := shared.CreateMessagingMessageMappedStr(string{/* values here */})
```

### 

```go
messagingMessageMapped := shared.CreateMessagingMessageMappedNumber(float64{/* values here */})
```

### 

```go
messagingMessageMapped := shared.CreateMessagingMessageMappedBoolean(bool{/* values here */})
```

### 

```go
messagingMessageMapped := shared.CreateMessagingMessageMappedArrayOfMessagingMessage5([]shared.MessagingMessage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch messagingMessageMapped.Type {
	case shared.MessagingMessageMappedTypeMapOfAny:
		// messagingMessageMapped.MapOfAny is populated
	case shared.MessagingMessageMappedTypeStr:
		// messagingMessageMapped.Str is populated
	case shared.MessagingMessageMappedTypeNumber:
		// messagingMessageMapped.Number is populated
	case shared.MessagingMessageMappedTypeBoolean:
		// messagingMessageMapped.Boolean is populated
	case shared.MessagingMessageMappedTypeArrayOfMessagingMessage5:
		// messagingMessageMapped.ArrayOfMessagingMessage5 is populated
}
```
