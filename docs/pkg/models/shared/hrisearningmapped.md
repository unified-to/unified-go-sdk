# HrisEarningMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisEarningMapped := shared.CreateHrisEarningMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisEarningMapped := shared.CreateHrisEarningMappedStr(string{/* values here */})
```

### 

```go
hrisEarningMapped := shared.CreateHrisEarningMappedNumber(float64{/* values here */})
```

### 

```go
hrisEarningMapped := shared.CreateHrisEarningMappedBoolean(bool{/* values here */})
```

### 

```go
hrisEarningMapped := shared.CreateHrisEarningMappedArrayOfHrisEarning5([]shared.HrisEarning5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisEarningMapped.Type {
	case shared.HrisEarningMappedTypeMapOfAny:
		// hrisEarningMapped.MapOfAny is populated
	case shared.HrisEarningMappedTypeStr:
		// hrisEarningMapped.Str is populated
	case shared.HrisEarningMappedTypeNumber:
		// hrisEarningMapped.Number is populated
	case shared.HrisEarningMappedTypeBoolean:
		// hrisEarningMapped.Boolean is populated
	case shared.HrisEarningMappedTypeArrayOfHrisEarning5:
		// hrisEarningMapped.ArrayOfHrisEarning5 is populated
}
```
