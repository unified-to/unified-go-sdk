# MessagingChannelMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
messagingChannelMapped := shared.CreateMessagingChannelMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
messagingChannelMapped := shared.CreateMessagingChannelMappedStr(string{/* values here */})
```

### 

```go
messagingChannelMapped := shared.CreateMessagingChannelMappedNumber(float64{/* values here */})
```

### 

```go
messagingChannelMapped := shared.CreateMessagingChannelMappedBoolean(bool{/* values here */})
```

### 

```go
messagingChannelMapped := shared.CreateMessagingChannelMappedArrayOfMessagingChannel5([]shared.MessagingChannel5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch messagingChannelMapped.Type {
	case shared.MessagingChannelMappedTypeMapOfAny:
		// messagingChannelMapped.MapOfAny is populated
	case shared.MessagingChannelMappedTypeStr:
		// messagingChannelMapped.Str is populated
	case shared.MessagingChannelMappedTypeNumber:
		// messagingChannelMapped.Number is populated
	case shared.MessagingChannelMappedTypeBoolean:
		// messagingChannelMapped.Boolean is populated
	case shared.MessagingChannelMappedTypeArrayOfMessagingChannel5:
		// messagingChannelMapped.ArrayOfMessagingChannel5 is populated
}
```
