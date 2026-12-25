# CalendarWebinar5


## Supported Types

### CalendarWebinar1

```go
calendarWebinar5 := shared.CreateCalendarWebinar5CalendarWebinar1(shared.CalendarWebinar1{/* values here */})
```

### 

```go
calendarWebinar5 := shared.CreateCalendarWebinar5Str(string{/* values here */})
```

### 

```go
calendarWebinar5 := shared.CreateCalendarWebinar5Number(float64{/* values here */})
```

### 

```go
calendarWebinar5 := shared.CreateCalendarWebinar5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarWebinar5.Type {
	case shared.CalendarWebinar5TypeCalendarWebinar1:
		// calendarWebinar5.CalendarWebinar1 is populated
	case shared.CalendarWebinar5TypeStr:
		// calendarWebinar5.Str is populated
	case shared.CalendarWebinar5TypeNumber:
		// calendarWebinar5.Number is populated
	case shared.CalendarWebinar5TypeBoolean:
		// calendarWebinar5.Boolean is populated
}
```
