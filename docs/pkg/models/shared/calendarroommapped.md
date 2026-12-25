# CalendarRoomMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarRoomMapped := shared.CreateCalendarRoomMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarRoomMapped := shared.CreateCalendarRoomMappedStr(string{/* values here */})
```

### 

```go
calendarRoomMapped := shared.CreateCalendarRoomMappedNumber(float64{/* values here */})
```

### 

```go
calendarRoomMapped := shared.CreateCalendarRoomMappedBoolean(bool{/* values here */})
```

### 

```go
calendarRoomMapped := shared.CreateCalendarRoomMappedArrayOfCalendarRoom5([]shared.CalendarRoom5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarRoomMapped.Type {
	case shared.CalendarRoomMappedTypeMapOfAny:
		// calendarRoomMapped.MapOfAny is populated
	case shared.CalendarRoomMappedTypeStr:
		// calendarRoomMapped.Str is populated
	case shared.CalendarRoomMappedTypeNumber:
		// calendarRoomMapped.Number is populated
	case shared.CalendarRoomMappedTypeBoolean:
		// calendarRoomMapped.Boolean is populated
	case shared.CalendarRoomMappedTypeArrayOfCalendarRoom5:
		// calendarRoomMapped.ArrayOfCalendarRoom5 is populated
}
```
