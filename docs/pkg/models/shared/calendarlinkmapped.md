# CalendarLinkMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarLinkMapped := shared.CreateCalendarLinkMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarLinkMapped := shared.CreateCalendarLinkMappedStr(string{/* values here */})
```

### 

```go
calendarLinkMapped := shared.CreateCalendarLinkMappedNumber(float64{/* values here */})
```

### 

```go
calendarLinkMapped := shared.CreateCalendarLinkMappedBoolean(bool{/* values here */})
```

### 

```go
calendarLinkMapped := shared.CreateCalendarLinkMappedArrayOfCalendarLink5([]shared.CalendarLink5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarLinkMapped.Type {
	case shared.CalendarLinkMappedTypeMapOfAny:
		// calendarLinkMapped.MapOfAny is populated
	case shared.CalendarLinkMappedTypeStr:
		// calendarLinkMapped.Str is populated
	case shared.CalendarLinkMappedTypeNumber:
		// calendarLinkMapped.Number is populated
	case shared.CalendarLinkMappedTypeBoolean:
		// calendarLinkMapped.Boolean is populated
	case shared.CalendarLinkMappedTypeArrayOfCalendarLink5:
		// calendarLinkMapped.ArrayOfCalendarLink5 is populated
}
```
