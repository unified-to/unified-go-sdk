# CalendarEvent5


## Supported Types

### CalendarEvent1

```go
calendarEvent5 := shared.CreateCalendarEvent5CalendarEvent1(shared.CalendarEvent1{/* values here */})
```

### 

```go
calendarEvent5 := shared.CreateCalendarEvent5Str(string{/* values here */})
```

### 

```go
calendarEvent5 := shared.CreateCalendarEvent5Number(float64{/* values here */})
```

### 

```go
calendarEvent5 := shared.CreateCalendarEvent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarEvent5.Type {
	case shared.CalendarEvent5TypeCalendarEvent1:
		// calendarEvent5.CalendarEvent1 is populated
	case shared.CalendarEvent5TypeStr:
		// calendarEvent5.Str is populated
	case shared.CalendarEvent5TypeNumber:
		// calendarEvent5.Number is populated
	case shared.CalendarEvent5TypeBoolean:
		// calendarEvent5.Boolean is populated
}
```
