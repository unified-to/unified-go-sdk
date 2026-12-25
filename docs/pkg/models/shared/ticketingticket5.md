# TicketingTicket5


## Supported Types

### TicketingTicket1

```go
ticketingTicket5 := shared.CreateTicketingTicket5TicketingTicket1(shared.TicketingTicket1{/* values here */})
```

### 

```go
ticketingTicket5 := shared.CreateTicketingTicket5Str(string{/* values here */})
```

### 

```go
ticketingTicket5 := shared.CreateTicketingTicket5Number(float64{/* values here */})
```

### 

```go
ticketingTicket5 := shared.CreateTicketingTicket5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingTicket5.Type {
	case shared.TicketingTicket5TypeTicketingTicket1:
		// ticketingTicket5.TicketingTicket1 is populated
	case shared.TicketingTicket5TypeStr:
		// ticketingTicket5.Str is populated
	case shared.TicketingTicket5TypeNumber:
		// ticketingTicket5.Number is populated
	case shared.TicketingTicket5TypeBoolean:
		// ticketingTicket5.Boolean is populated
}
```
