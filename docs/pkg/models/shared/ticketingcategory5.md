# TicketingCategory5


## Supported Types

### TicketingCategory1

```go
ticketingCategory5 := shared.CreateTicketingCategory5TicketingCategory1(shared.TicketingCategory1{/* values here */})
```

### 

```go
ticketingCategory5 := shared.CreateTicketingCategory5Str(string{/* values here */})
```

### 

```go
ticketingCategory5 := shared.CreateTicketingCategory5Number(float64{/* values here */})
```

### 

```go
ticketingCategory5 := shared.CreateTicketingCategory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingCategory5.Type {
	case shared.TicketingCategory5TypeTicketingCategory1:
		// ticketingCategory5.TicketingCategory1 is populated
	case shared.TicketingCategory5TypeStr:
		// ticketingCategory5.Str is populated
	case shared.TicketingCategory5TypeNumber:
		// ticketingCategory5.Number is populated
	case shared.TicketingCategory5TypeBoolean:
		// ticketingCategory5.Boolean is populated
}
```
