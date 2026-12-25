# CalendarBot5


## Supported Types

### CalendarBot1

```go
calendarBot5 := shared.CreateCalendarBot5CalendarBot1(shared.CalendarBot1{/* values here */})
```

### 

```go
calendarBot5 := shared.CreateCalendarBot5Str(string{/* values here */})
```

### 

```go
calendarBot5 := shared.CreateCalendarBot5Number(float64{/* values here */})
```

### 

```go
calendarBot5 := shared.CreateCalendarBot5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarBot5.Type {
	case shared.CalendarBot5TypeCalendarBot1:
		// calendarBot5.CalendarBot1 is populated
	case shared.CalendarBot5TypeStr:
		// calendarBot5.Str is populated
	case shared.CalendarBot5TypeNumber:
		// calendarBot5.Number is populated
	case shared.CalendarBot5TypeBoolean:
		// calendarBot5.Boolean is populated
}
```
