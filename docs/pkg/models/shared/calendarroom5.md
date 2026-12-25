# CalendarRoom5


## Supported Types

### CalendarRoom1

```go
calendarRoom5 := shared.CreateCalendarRoom5CalendarRoom1(shared.CalendarRoom1{/* values here */})
```

### 

```go
calendarRoom5 := shared.CreateCalendarRoom5Str(string{/* values here */})
```

### 

```go
calendarRoom5 := shared.CreateCalendarRoom5Number(float64{/* values here */})
```

### 

```go
calendarRoom5 := shared.CreateCalendarRoom5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch calendarRoom5.Type {
	case shared.CalendarRoom5TypeCalendarRoom1:
		// calendarRoom5.CalendarRoom1 is populated
	case shared.CalendarRoom5TypeStr:
		// calendarRoom5.Str is populated
	case shared.CalendarRoom5TypeNumber:
		// calendarRoom5.Number is populated
	case shared.CalendarRoom5TypeBoolean:
		// calendarRoom5.Boolean is populated
}
```
