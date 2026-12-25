# PropertyMessagingEventChannel5


## Supported Types

### PropertyMessagingEventChannel1

```go
propertyMessagingEventChannel5 := shared.CreatePropertyMessagingEventChannel5PropertyMessagingEventChannel1(shared.PropertyMessagingEventChannel1{/* values here */})
```

### 

```go
propertyMessagingEventChannel5 := shared.CreatePropertyMessagingEventChannel5Str(string{/* values here */})
```

### 

```go
propertyMessagingEventChannel5 := shared.CreatePropertyMessagingEventChannel5Number(float64{/* values here */})
```

### 

```go
propertyMessagingEventChannel5 := shared.CreatePropertyMessagingEventChannel5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyMessagingEventChannel5.Type {
	case shared.PropertyMessagingEventChannel5TypePropertyMessagingEventChannel1:
		// propertyMessagingEventChannel5.PropertyMessagingEventChannel1 is populated
	case shared.PropertyMessagingEventChannel5TypeStr:
		// propertyMessagingEventChannel5.Str is populated
	case shared.PropertyMessagingEventChannel5TypeNumber:
		// propertyMessagingEventChannel5.Number is populated
	case shared.PropertyMessagingEventChannel5TypeBoolean:
		// propertyMessagingEventChannel5.Boolean is populated
}
```
