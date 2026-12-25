# MessagingChannel5


## Supported Types

### MessagingChannel1

```go
messagingChannel5 := shared.CreateMessagingChannel5MessagingChannel1(shared.MessagingChannel1{/* values here */})
```

### 

```go
messagingChannel5 := shared.CreateMessagingChannel5Str(string{/* values here */})
```

### 

```go
messagingChannel5 := shared.CreateMessagingChannel5Number(float64{/* values here */})
```

### 

```go
messagingChannel5 := shared.CreateMessagingChannel5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch messagingChannel5.Type {
	case shared.MessagingChannel5TypeMessagingChannel1:
		// messagingChannel5.MessagingChannel1 is populated
	case shared.MessagingChannel5TypeStr:
		// messagingChannel5.Str is populated
	case shared.MessagingChannel5TypeNumber:
		// messagingChannel5.Number is populated
	case shared.MessagingChannel5TypeBoolean:
		// messagingChannel5.Boolean is populated
}
```
