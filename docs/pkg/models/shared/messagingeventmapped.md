# MessagingEventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
messagingEventMapped := shared.CreateMessagingEventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
messagingEventMapped := shared.CreateMessagingEventMappedStr(string{/* values here */})
```

### 

```go
messagingEventMapped := shared.CreateMessagingEventMappedNumber(float64{/* values here */})
```

### 

```go
messagingEventMapped := shared.CreateMessagingEventMappedBoolean(bool{/* values here */})
```

### 

```go
messagingEventMapped := shared.CreateMessagingEventMappedArrayOfMessagingEvent5([]shared.MessagingEvent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch messagingEventMapped.Type {
	case shared.MessagingEventMappedTypeMapOfAny:
		// messagingEventMapped.MapOfAny is populated
	case shared.MessagingEventMappedTypeStr:
		// messagingEventMapped.Str is populated
	case shared.MessagingEventMappedTypeNumber:
		// messagingEventMapped.Number is populated
	case shared.MessagingEventMappedTypeBoolean:
		// messagingEventMapped.Boolean is populated
	case shared.MessagingEventMappedTypeArrayOfMessagingEvent5:
		// messagingEventMapped.ArrayOfMessagingEvent5 is populated
}
```
