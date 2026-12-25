# CalendarRecording5


## Supported Types

### CalendarRecording1

```go
calendarRecording5 := shared.CreateCalendarRecording5CalendarRecording1(shared.CalendarRecording1{/* values here */})
```

### 

```go
calendarRecording5 := shared.CreateCalendarRecording5Str(string{/* values here */})
```

### 

```go
calendarRecording5 := shared.CreateCalendarRecording5Number(float64{/* values here */})
```

### 

```go
calendarRecording5 := shared.CreateCalendarRecording5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarRecording5.Type {
	case shared.CalendarRecording5TypeCalendarRecording1:
		// calendarRecording5.CalendarRecording1 is populated
	case shared.CalendarRecording5TypeStr:
		// calendarRecording5.Str is populated
	case shared.CalendarRecording5TypeNumber:
		// calendarRecording5.Number is populated
	case shared.CalendarRecording5TypeBoolean:
		// calendarRecording5.Boolean is populated
}
```
