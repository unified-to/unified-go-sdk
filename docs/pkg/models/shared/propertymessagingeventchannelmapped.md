# PropertyMessagingEventChannelMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyMessagingEventChannelMapped := shared.CreatePropertyMessagingEventChannelMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyMessagingEventChannelMapped := shared.CreatePropertyMessagingEventChannelMappedStr(string{/* values here */})
```

### 

```go
propertyMessagingEventChannelMapped := shared.CreatePropertyMessagingEventChannelMappedNumber(float64{/* values here */})
```

### 

```go
propertyMessagingEventChannelMapped := shared.CreatePropertyMessagingEventChannelMappedBoolean(bool{/* values here */})
```

### 

```go
propertyMessagingEventChannelMapped := shared.CreatePropertyMessagingEventChannelMappedArrayOfPropertyMessagingEventChannel5([]shared.PropertyMessagingEventChannel5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyMessagingEventChannelMapped.Type {
	case shared.PropertyMessagingEventChannelMappedTypeMapOfAny:
		// propertyMessagingEventChannelMapped.MapOfAny is populated
	case shared.PropertyMessagingEventChannelMappedTypeStr:
		// propertyMessagingEventChannelMapped.Str is populated
	case shared.PropertyMessagingEventChannelMappedTypeNumber:
		// propertyMessagingEventChannelMapped.Number is populated
	case shared.PropertyMessagingEventChannelMappedTypeBoolean:
		// propertyMessagingEventChannelMapped.Boolean is populated
	case shared.PropertyMessagingEventChannelMappedTypeArrayOfPropertyMessagingEventChannel5:
		// propertyMessagingEventChannelMapped.ArrayOfPropertyMessagingEventChannel5 is populated
}
```
