# MessagingEvent5


## Supported Types

### MessagingEvent1

```go
messagingEvent5 := shared.CreateMessagingEvent5MessagingEvent1(shared.MessagingEvent1{/* values here */})
```

### 

```go
messagingEvent5 := shared.CreateMessagingEvent5Str(string{/* values here */})
```

### 

```go
messagingEvent5 := shared.CreateMessagingEvent5Number(float64{/* values here */})
```

### 

```go
messagingEvent5 := shared.CreateMessagingEvent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch messagingEvent5.Type {
	case shared.MessagingEvent5TypeMessagingEvent1:
		// messagingEvent5.MessagingEvent1 is populated
	case shared.MessagingEvent5TypeStr:
		// messagingEvent5.Str is populated
	case shared.MessagingEvent5TypeNumber:
		// messagingEvent5.Number is populated
	case shared.MessagingEvent5TypeBoolean:
		// messagingEvent5.Boolean is populated
}
```
