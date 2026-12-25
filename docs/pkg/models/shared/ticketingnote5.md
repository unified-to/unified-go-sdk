# TicketingNote5


## Supported Types

### TicketingNote1

```go
ticketingNote5 := shared.CreateTicketingNote5TicketingNote1(shared.TicketingNote1{/* values here */})
```

### 

```go
ticketingNote5 := shared.CreateTicketingNote5Str(string{/* values here */})
```

### 

```go
ticketingNote5 := shared.CreateTicketingNote5Number(float64{/* values here */})
```

### 

```go
ticketingNote5 := shared.CreateTicketingNote5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingNote5.Type {
	case shared.TicketingNote5TypeTicketingNote1:
		// ticketingNote5.TicketingNote1 is populated
	case shared.TicketingNote5TypeStr:
		// ticketingNote5.Str is populated
	case shared.TicketingNote5TypeNumber:
		// ticketingNote5.Number is populated
	case shared.TicketingNote5TypeBoolean:
		// ticketingNote5.Boolean is populated
}
```
