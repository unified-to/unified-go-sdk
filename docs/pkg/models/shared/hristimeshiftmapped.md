# HrisTimeshiftMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisTimeshiftMapped := shared.CreateHrisTimeshiftMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisTimeshiftMapped := shared.CreateHrisTimeshiftMappedStr(string{/* values here */})
```

### 

```go
hrisTimeshiftMapped := shared.CreateHrisTimeshiftMappedNumber(float64{/* values here */})
```

### 

```go
hrisTimeshiftMapped := shared.CreateHrisTimeshiftMappedBoolean(bool{/* values here */})
```

### 

```go
hrisTimeshiftMapped := shared.CreateHrisTimeshiftMappedArrayOfHrisTimeshift5([]shared.HrisTimeshift5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTimeshiftMapped.Type {
	case shared.HrisTimeshiftMappedTypeMapOfAny:
		// hrisTimeshiftMapped.MapOfAny is populated
	case shared.HrisTimeshiftMappedTypeStr:
		// hrisTimeshiftMapped.Str is populated
	case shared.HrisTimeshiftMappedTypeNumber:
		// hrisTimeshiftMapped.Number is populated
	case shared.HrisTimeshiftMappedTypeBoolean:
		// hrisTimeshiftMapped.Boolean is populated
	case shared.HrisTimeshiftMappedTypeArrayOfHrisTimeshift5:
		// hrisTimeshiftMapped.ArrayOfHrisTimeshift5 is populated
}
```
