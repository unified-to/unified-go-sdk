# CalendarRecordingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
calendarRecordingMapped := shared.CreateCalendarRecordingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
calendarRecordingMapped := shared.CreateCalendarRecordingMappedStr(string{/* values here */})
```

### 

```go
calendarRecordingMapped := shared.CreateCalendarRecordingMappedNumber(float64{/* values here */})
```

### 

```go
calendarRecordingMapped := shared.CreateCalendarRecordingMappedBoolean(bool{/* values here */})
```

### 

```go
calendarRecordingMapped := shared.CreateCalendarRecordingMappedArrayOfCalendarRecording5([]shared.CalendarRecording5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarRecordingMapped.Type {
	case shared.CalendarRecordingMappedTypeMapOfAny:
		// calendarRecordingMapped.MapOfAny is populated
	case shared.CalendarRecordingMappedTypeStr:
		// calendarRecordingMapped.Str is populated
	case shared.CalendarRecordingMappedTypeNumber:
		// calendarRecordingMapped.Number is populated
	case shared.CalendarRecordingMappedTypeBoolean:
		// calendarRecordingMapped.Boolean is populated
	case shared.CalendarRecordingMappedTypeArrayOfCalendarRecording5:
		// calendarRecordingMapped.ArrayOfCalendarRecording5 is populated
}
```
