# CalendarBusyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarBusyMapped := shared.CreateCalendarBusyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarBusyMapped := shared.CreateCalendarBusyMappedStr(string{/* values here */})
```

### 

```go
calendarBusyMapped := shared.CreateCalendarBusyMappedNumber(float64{/* values here */})
```

### 

```go
calendarBusyMapped := shared.CreateCalendarBusyMappedBoolean(bool{/* values here */})
```

### 

```go
calendarBusyMapped := shared.CreateCalendarBusyMappedArrayOfCalendarBusy5([]shared.CalendarBusy5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarBusyMapped.Type {
	case shared.CalendarBusyMappedTypeMapOfAny:
		// calendarBusyMapped.MapOfAny is populated
	case shared.CalendarBusyMappedTypeStr:
		// calendarBusyMapped.Str is populated
	case shared.CalendarBusyMappedTypeNumber:
		// calendarBusyMapped.Number is populated
	case shared.CalendarBusyMappedTypeBoolean:
		// calendarBusyMapped.Boolean is populated
	case shared.CalendarBusyMappedTypeArrayOfCalendarBusy5:
		// calendarBusyMapped.ArrayOfCalendarBusy5 is populated
}
```
