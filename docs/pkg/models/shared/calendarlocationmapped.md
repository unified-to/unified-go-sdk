# CalendarLocationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarLocationMapped := shared.CreateCalendarLocationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarLocationMapped := shared.CreateCalendarLocationMappedStr(string{/* values here */})
```

### 

```go
calendarLocationMapped := shared.CreateCalendarLocationMappedNumber(float64{/* values here */})
```

### 

```go
calendarLocationMapped := shared.CreateCalendarLocationMappedBoolean(bool{/* values here */})
```

### 

```go
calendarLocationMapped := shared.CreateCalendarLocationMappedArrayOfCalendarLocation5([]shared.CalendarLocation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarLocationMapped.Type {
	case shared.CalendarLocationMappedTypeMapOfAny:
		// calendarLocationMapped.MapOfAny is populated
	case shared.CalendarLocationMappedTypeStr:
		// calendarLocationMapped.Str is populated
	case shared.CalendarLocationMappedTypeNumber:
		// calendarLocationMapped.Number is populated
	case shared.CalendarLocationMappedTypeBoolean:
		// calendarLocationMapped.Boolean is populated
	case shared.CalendarLocationMappedTypeArrayOfCalendarLocation5:
		// calendarLocationMapped.ArrayOfCalendarLocation5 is populated
}
```
