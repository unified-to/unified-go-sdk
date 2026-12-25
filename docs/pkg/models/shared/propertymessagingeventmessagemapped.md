# PropertyMessagingEventMessageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyMessagingEventMessageMapped := shared.CreatePropertyMessagingEventMessageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyMessagingEventMessageMapped := shared.CreatePropertyMessagingEventMessageMappedStr(string{/* values here */})
```

### 

```go
propertyMessagingEventMessageMapped := shared.CreatePropertyMessagingEventMessageMappedNumber(float64{/* values here */})
```

### 

```go
propertyMessagingEventMessageMapped := shared.CreatePropertyMessagingEventMessageMappedBoolean(bool{/* values here */})
```

### 

```go
propertyMessagingEventMessageMapped := shared.CreatePropertyMessagingEventMessageMappedArrayOfPropertyMessagingEventMessage5([]shared.PropertyMessagingEventMessage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyMessagingEventMessageMapped.Type {
	case shared.PropertyMessagingEventMessageMappedTypeMapOfAny:
		// propertyMessagingEventMessageMapped.MapOfAny is populated
	case shared.PropertyMessagingEventMessageMappedTypeStr:
		// propertyMessagingEventMessageMapped.Str is populated
	case shared.PropertyMessagingEventMessageMappedTypeNumber:
		// propertyMessagingEventMessageMapped.Number is populated
	case shared.PropertyMessagingEventMessageMappedTypeBoolean:
		// propertyMessagingEventMessageMapped.Boolean is populated
	case shared.PropertyMessagingEventMessageMappedTypeArrayOfPropertyMessagingEventMessage5:
		// propertyMessagingEventMessageMapped.ArrayOfPropertyMessagingEventMessage5 is populated
}
```
