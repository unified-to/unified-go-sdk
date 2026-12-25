# TicketingCategoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
ticketingCategoryMapped := shared.CreateTicketingCategoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
ticketingCategoryMapped := shared.CreateTicketingCategoryMappedStr(string{/* values here */})
```

### 

```go
ticketingCategoryMapped := shared.CreateTicketingCategoryMappedNumber(float64{/* values here */})
```

### 

```go
ticketingCategoryMapped := shared.CreateTicketingCategoryMappedBoolean(bool{/* values here */})
```

### 

```go
ticketingCategoryMapped := shared.CreateTicketingCategoryMappedArrayOfTicketingCategory5([]shared.TicketingCategory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch ticketingCategoryMapped.Type {
	case shared.TicketingCategoryMappedTypeMapOfAny:
		// ticketingCategoryMapped.MapOfAny is populated
	case shared.TicketingCategoryMappedTypeStr:
		// ticketingCategoryMapped.Str is populated
	case shared.TicketingCategoryMappedTypeNumber:
		// ticketingCategoryMapped.Number is populated
	case shared.TicketingCategoryMappedTypeBoolean:
		// ticketingCategoryMapped.Boolean is populated
	case shared.TicketingCategoryMappedTypeArrayOfTicketingCategory5:
		// ticketingCategoryMapped.ArrayOfTicketingCategory5 is populated
}
```
