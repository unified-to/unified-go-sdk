# CalendarCalendar5


## Supported Types

### CalendarCalendar1

```go
calendarCalendar5 := shared.CreateCalendarCalendar5CalendarCalendar1(shared.CalendarCalendar1{/* values here */})
```

### 

```go
calendarCalendar5 := shared.CreateCalendarCalendar5Str(string{/* values here */})
```

### 

```go
calendarCalendar5 := shared.CreateCalendarCalendar5Number(float64{/* values here */})
```

### 

```go
calendarCalendar5 := shared.CreateCalendarCalendar5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarCalendar5.Type {
	case shared.CalendarCalendar5TypeCalendarCalendar1:
		// calendarCalendar5.CalendarCalendar1 is populated
	case shared.CalendarCalendar5TypeStr:
		// calendarCalendar5.Str is populated
	case shared.CalendarCalendar5TypeNumber:
		// calendarCalendar5.Number is populated
	case shared.CalendarCalendar5TypeBoolean:
		// calendarCalendar5.Boolean is populated
}
```
