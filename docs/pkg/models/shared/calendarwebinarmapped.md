# CalendarWebinarMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarWebinarMapped := shared.CreateCalendarWebinarMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarWebinarMapped := shared.CreateCalendarWebinarMappedStr(string{/* values here */})
```

### 

```go
calendarWebinarMapped := shared.CreateCalendarWebinarMappedNumber(float64{/* values here */})
```

### 

```go
calendarWebinarMapped := shared.CreateCalendarWebinarMappedBoolean(bool{/* values here */})
```

### 

```go
calendarWebinarMapped := shared.CreateCalendarWebinarMappedArrayOfCalendarWebinar5([]shared.CalendarWebinar5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarWebinarMapped.Type {
	case shared.CalendarWebinarMappedTypeMapOfAny:
		// calendarWebinarMapped.MapOfAny is populated
	case shared.CalendarWebinarMappedTypeStr:
		// calendarWebinarMapped.Str is populated
	case shared.CalendarWebinarMappedTypeNumber:
		// calendarWebinarMapped.Number is populated
	case shared.CalendarWebinarMappedTypeBoolean:
		// calendarWebinarMapped.Boolean is populated
	case shared.CalendarWebinarMappedTypeArrayOfCalendarWebinar5:
		// calendarWebinarMapped.ArrayOfCalendarWebinar5 is populated
}
```
