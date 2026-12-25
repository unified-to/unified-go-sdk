# HrisAttendance5


## Supported Types

### HrisAttendance1

```go
hrisAttendance5 := shared.CreateHrisAttendance5HrisAttendance1(shared.HrisAttendance1{/* values here */})
```

### 

```go
hrisAttendance5 := shared.CreateHrisAttendance5Str(string{/* values here */})
```

### 

```go
hrisAttendance5 := shared.CreateHrisAttendance5Number(float64{/* values here */})
```

### 

```go
hrisAttendance5 := shared.CreateHrisAttendance5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisAttendance5.Type {
	case shared.HrisAttendance5TypeHrisAttendance1:
		// hrisAttendance5.HrisAttendance1 is populated
	case shared.HrisAttendance5TypeStr:
		// hrisAttendance5.Str is populated
	case shared.HrisAttendance5TypeNumber:
		// hrisAttendance5.Number is populated
	case shared.HrisAttendance5TypeBoolean:
		// hrisAttendance5.Boolean is populated
}
```
