# CalendarBotMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarBotMapped := shared.CreateCalendarBotMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarBotMapped := shared.CreateCalendarBotMappedStr(string{/* values here */})
```

### 

```go
calendarBotMapped := shared.CreateCalendarBotMappedNumber(float64{/* values here */})
```

### 

```go
calendarBotMapped := shared.CreateCalendarBotMappedBoolean(bool{/* values here */})
```

### 

```go
calendarBotMapped := shared.CreateCalendarBotMappedArrayOfCalendarBot5([]shared.CalendarBot5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarBotMapped.Type {
	case shared.CalendarBotMappedTypeMapOfAny:
		// calendarBotMapped.MapOfAny is populated
	case shared.CalendarBotMappedTypeStr:
		// calendarBotMapped.Str is populated
	case shared.CalendarBotMappedTypeNumber:
		// calendarBotMapped.Number is populated
	case shared.CalendarBotMappedTypeBoolean:
		// calendarBotMapped.Boolean is populated
	case shared.CalendarBotMappedTypeArrayOfCalendarBot5:
		// calendarBotMapped.ArrayOfCalendarBot5 is populated
}
```
