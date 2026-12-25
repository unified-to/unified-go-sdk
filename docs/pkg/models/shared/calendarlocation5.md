# CalendarLocation5


## Supported Types

### CalendarLocation1

```go
calendarLocation5 := shared.CreateCalendarLocation5CalendarLocation1(shared.CalendarLocation1{/* values here */})
```

### 

```go
calendarLocation5 := shared.CreateCalendarLocation5Str(string{/* values here */})
```

### 

```go
calendarLocation5 := shared.CreateCalendarLocation5Number(float64{/* values here */})
```

### 

```go
calendarLocation5 := shared.CreateCalendarLocation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarLocation5.Type {
	case shared.CalendarLocation5TypeCalendarLocation1:
		// calendarLocation5.CalendarLocation1 is populated
	case shared.CalendarLocation5TypeStr:
		// calendarLocation5.Str is populated
	case shared.CalendarLocation5TypeNumber:
		// calendarLocation5.Number is populated
	case shared.CalendarLocation5TypeBoolean:
		// calendarLocation5.Boolean is populated
}
```
