# CalendarEventMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarEventMapped := shared.CreateCalendarEventMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarEventMapped := shared.CreateCalendarEventMappedStr(string{/* values here */})
```

### 

```go
calendarEventMapped := shared.CreateCalendarEventMappedNumber(float64{/* values here */})
```

### 

```go
calendarEventMapped := shared.CreateCalendarEventMappedBoolean(bool{/* values here */})
```

### 

```go
calendarEventMapped := shared.CreateCalendarEventMappedArrayOfCalendarEvent5([]shared.CalendarEvent5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarEventMapped.Type {
	case shared.CalendarEventMappedTypeMapOfAny:
		// calendarEventMapped.MapOfAny is populated
	case shared.CalendarEventMappedTypeStr:
		// calendarEventMapped.Str is populated
	case shared.CalendarEventMappedTypeNumber:
		// calendarEventMapped.Number is populated
	case shared.CalendarEventMappedTypeBoolean:
		// calendarEventMapped.Boolean is populated
	case shared.CalendarEventMappedTypeArrayOfCalendarEvent5:
		// calendarEventMapped.ArrayOfCalendarEvent5 is populated
}
```
