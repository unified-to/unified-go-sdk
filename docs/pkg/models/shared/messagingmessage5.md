# MessagingMessage5


## Supported Types

### MessagingMessage1

```go
messagingMessage5 := shared.CreateMessagingMessage5MessagingMessage1(shared.MessagingMessage1{/* values here */})
```

### 

```go
messagingMessage5 := shared.CreateMessagingMessage5Str(string{/* values here */})
```

### 

```go
messagingMessage5 := shared.CreateMessagingMessage5Number(float64{/* values here */})
```

### 

```go
messagingMessage5 := shared.CreateMessagingMessage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch messagingMessage5.Type {
	case shared.MessagingMessage5TypeMessagingMessage1:
		// messagingMessage5.MessagingMessage1 is populated
	case shared.MessagingMessage5TypeStr:
		// messagingMessage5.Str is populated
	case shared.MessagingMessage5TypeNumber:
		// messagingMessage5.Number is populated
	case shared.MessagingMessage5TypeBoolean:
		// messagingMessage5.Boolean is populated
}
```
