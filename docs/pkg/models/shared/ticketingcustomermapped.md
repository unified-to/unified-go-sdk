# TicketingCustomerMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ticketingCustomerMapped := shared.CreateTicketingCustomerMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ticketingCustomerMapped := shared.CreateTicketingCustomerMappedStr(string{/* values here */})
```

### 

```go
ticketingCustomerMapped := shared.CreateTicketingCustomerMappedNumber(float64{/* values here */})
```

### 

```go
ticketingCustomerMapped := shared.CreateTicketingCustomerMappedBoolean(bool{/* values here */})
```

### 

```go
ticketingCustomerMapped := shared.CreateTicketingCustomerMappedArrayOfTicketingCustomer5([]shared.TicketingCustomer5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingCustomerMapped.Type {
	case shared.TicketingCustomerMappedTypeMapOfAny:
		// ticketingCustomerMapped.MapOfAny is populated
	case shared.TicketingCustomerMappedTypeStr:
		// ticketingCustomerMapped.Str is populated
	case shared.TicketingCustomerMappedTypeNumber:
		// ticketingCustomerMapped.Number is populated
	case shared.TicketingCustomerMappedTypeBoolean:
		// ticketingCustomerMapped.Boolean is populated
	case shared.TicketingCustomerMappedTypeArrayOfTicketingCustomer5:
		// ticketingCustomerMapped.ArrayOfTicketingCustomer5 is populated
}
```
