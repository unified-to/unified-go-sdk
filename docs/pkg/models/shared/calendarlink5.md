# CalendarLink5


## Supported Types

### CalendarLink1

```go
calendarLink5 := shared.CreateCalendarLink5CalendarLink1(shared.CalendarLink1{/* values here */})
```

### 

```go
calendarLink5 := shared.CreateCalendarLink5Str(string{/* values here */})
```

### 

```go
calendarLink5 := shared.CreateCalendarLink5Number(float64{/* values here */})
```

### 

```go
calendarLink5 := shared.CreateCalendarLink5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarLink5.Type {
	case shared.CalendarLink5TypeCalendarLink1:
		// calendarLink5.CalendarLink1 is populated
	case shared.CalendarLink5TypeStr:
		// calendarLink5.Str is populated
	case shared.CalendarLink5TypeNumber:
		// calendarLink5.Number is populated
	case shared.CalendarLink5TypeBoolean:
		// calendarLink5.Boolean is populated
}
```
