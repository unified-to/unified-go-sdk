# CalendarCalendarMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarCalendarMapped := shared.CreateCalendarCalendarMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarCalendarMapped := shared.CreateCalendarCalendarMappedStr(string{/* values here */})
```

### 

```go
calendarCalendarMapped := shared.CreateCalendarCalendarMappedNumber(float64{/* values here */})
```

### 

```go
calendarCalendarMapped := shared.CreateCalendarCalendarMappedBoolean(bool{/* values here */})
```

### 

```go
calendarCalendarMapped := shared.CreateCalendarCalendarMappedArrayOfCalendarCalendar5([]shared.CalendarCalendar5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarCalendarMapped.Type {
	case shared.CalendarCalendarMappedTypeMapOfAny:
		// calendarCalendarMapped.MapOfAny is populated
	case shared.CalendarCalendarMappedTypeStr:
		// calendarCalendarMapped.Str is populated
	case shared.CalendarCalendarMappedTypeNumber:
		// calendarCalendarMapped.Number is populated
	case shared.CalendarCalendarMappedTypeBoolean:
		// calendarCalendarMapped.Boolean is populated
	case shared.CalendarCalendarMappedTypeArrayOfCalendarCalendar5:
		// calendarCalendarMapped.ArrayOfCalendarCalendar5 is populated
}
```
