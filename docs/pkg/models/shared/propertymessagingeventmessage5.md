# PropertyMessagingEventMessage5


## Supported Types

### PropertyMessagingEventMessage1

```go
propertyMessagingEventMessage5 := shared.CreatePropertyMessagingEventMessage5PropertyMessagingEventMessage1(shared.PropertyMessagingEventMessage1{/* values here */})
```

### 

```go
propertyMessagingEventMessage5 := shared.CreatePropertyMessagingEventMessage5Str(string{/* values here */})
```

### 

```go
propertyMessagingEventMessage5 := shared.CreatePropertyMessagingEventMessage5Number(float64{/* values here */})
```

### 

```go
propertyMessagingEventMessage5 := shared.CreatePropertyMessagingEventMessage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyMessagingEventMessage5.Type {
	case shared.PropertyMessagingEventMessage5TypePropertyMessagingEventMessage1:
		// propertyMessagingEventMessage5.PropertyMessagingEventMessage1 is populated
	case shared.PropertyMessagingEventMessage5TypeStr:
		// propertyMessagingEventMessage5.Str is populated
	case shared.PropertyMessagingEventMessage5TypeNumber:
		// propertyMessagingEventMessage5.Number is populated
	case shared.PropertyMessagingEventMessage5TypeBoolean:
		// propertyMessagingEventMessage5.Boolean is populated
}
```
