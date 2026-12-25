# TicketingCustomer5


## Supported Types

### TicketingCustomer1

```go
ticketingCustomer5 := shared.CreateTicketingCustomer5TicketingCustomer1(shared.TicketingCustomer1{/* values here */})
```

### 

```go
ticketingCustomer5 := shared.CreateTicketingCustomer5Str(string{/* values here */})
```

### 

```go
ticketingCustomer5 := shared.CreateTicketingCustomer5Number(float64{/* values here */})
```

### 

```go
ticketingCustomer5 := shared.CreateTicketingCustomer5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingCustomer5.Type {
	case shared.TicketingCustomer5TypeTicketingCustomer1:
		// ticketingCustomer5.TicketingCustomer1 is populated
	case shared.TicketingCustomer5TypeStr:
		// ticketingCustomer5.Str is populated
	case shared.TicketingCustomer5TypeNumber:
		// ticketingCustomer5.Number is populated
	case shared.TicketingCustomer5TypeBoolean:
		// ticketingCustomer5.Boolean is populated
}
```
