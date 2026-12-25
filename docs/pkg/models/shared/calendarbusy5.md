# CalendarBusy5


## Supported Types

### CalendarBusy1

```go
calendarBusy5 := shared.CreateCalendarBusy5CalendarBusy1(shared.CalendarBusy1{/* values here */})
```

### 

```go
calendarBusy5 := shared.CreateCalendarBusy5Str(string{/* values here */})
```

### 

```go
calendarBusy5 := shared.CreateCalendarBusy5Number(float64{/* values here */})
```

### 

```go
calendarBusy5 := shared.CreateCalendarBusy5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarBusy5.Type {
	case shared.CalendarBusy5TypeCalendarBusy1:
		// calendarBusy5.CalendarBusy1 is populated
	case shared.CalendarBusy5TypeStr:
		// calendarBusy5.Str is populated
	case shared.CalendarBusy5TypeNumber:
		// calendarBusy5.Number is populated
	case shared.CalendarBusy5TypeBoolean:
		// calendarBusy5.Boolean is populated
}
```
