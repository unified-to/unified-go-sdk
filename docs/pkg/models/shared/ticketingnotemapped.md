# TicketingNoteMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ticketingNoteMapped := shared.CreateTicketingNoteMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ticketingNoteMapped := shared.CreateTicketingNoteMappedStr(string{/* values here */})
```

### 

```go
ticketingNoteMapped := shared.CreateTicketingNoteMappedNumber(float64{/* values here */})
```

### 

```go
ticketingNoteMapped := shared.CreateTicketingNoteMappedBoolean(bool{/* values here */})
```

### 

```go
ticketingNoteMapped := shared.CreateTicketingNoteMappedArrayOfTicketingNote5([]shared.TicketingNote5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingNoteMapped.Type {
	case shared.TicketingNoteMappedTypeMapOfAny:
		// ticketingNoteMapped.MapOfAny is populated
	case shared.TicketingNoteMappedTypeStr:
		// ticketingNoteMapped.Str is populated
	case shared.TicketingNoteMappedTypeNumber:
		// ticketingNoteMapped.Number is populated
	case shared.TicketingNoteMappedTypeBoolean:
		// ticketingNoteMapped.Boolean is populated
	case shared.TicketingNoteMappedTypeArrayOfTicketingNote5:
		// ticketingNoteMapped.ArrayOfTicketingNote5 is populated
}
```
