# TicketingTicketMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ticketingTicketMapped := shared.CreateTicketingTicketMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ticketingTicketMapped := shared.CreateTicketingTicketMappedStr(string{/* values here */})
```

### 

```go
ticketingTicketMapped := shared.CreateTicketingTicketMappedNumber(float64{/* values here */})
```

### 

```go
ticketingTicketMapped := shared.CreateTicketingTicketMappedBoolean(bool{/* values here */})
```

### 

```go
ticketingTicketMapped := shared.CreateTicketingTicketMappedArrayOfTicketingTicket5([]shared.TicketingTicket5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingTicketMapped.Type {
	case shared.TicketingTicketMappedTypeMapOfAny:
		// ticketingTicketMapped.MapOfAny is populated
	case shared.TicketingTicketMappedTypeStr:
		// ticketingTicketMapped.Str is populated
	case shared.TicketingTicketMappedTypeNumber:
		// ticketingTicketMapped.Number is populated
	case shared.TicketingTicketMappedTypeBoolean:
		// ticketingTicketMapped.Boolean is populated
	case shared.TicketingTicketMappedTypeArrayOfTicketingTicket5:
		// ticketingTicketMapped.ArrayOfTicketingTicket5 is populated
}
```
