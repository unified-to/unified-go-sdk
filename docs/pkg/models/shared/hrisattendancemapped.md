# HrisAttendanceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisAttendanceMapped := shared.CreateHrisAttendanceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisAttendanceMapped := shared.CreateHrisAttendanceMappedStr(string{/* values here */})
```

### 

```go
hrisAttendanceMapped := shared.CreateHrisAttendanceMappedNumber(float64{/* values here */})
```

### 

```go
hrisAttendanceMapped := shared.CreateHrisAttendanceMappedBoolean(bool{/* values here */})
```

### 

```go
hrisAttendanceMapped := shared.CreateHrisAttendanceMappedArrayOfHrisAttendance5([]shared.HrisAttendance5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisAttendanceMapped.Type {
	case shared.HrisAttendanceMappedTypeMapOfAny:
		// hrisAttendanceMapped.MapOfAny is populated
	case shared.HrisAttendanceMappedTypeStr:
		// hrisAttendanceMapped.Str is populated
	case shared.HrisAttendanceMappedTypeNumber:
		// hrisAttendanceMapped.Number is populated
	case shared.HrisAttendanceMappedTypeBoolean:
		// hrisAttendanceMapped.Boolean is populated
	case shared.HrisAttendanceMappedTypeArrayOfHrisAttendance5:
		// hrisAttendanceMapped.ArrayOfHrisAttendance5 is populated
}
```
