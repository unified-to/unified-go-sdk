# HrisDeviceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisDeviceMapped := shared.CreateHrisDeviceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisDeviceMapped := shared.CreateHrisDeviceMappedStr(string{/* values here */})
```

### 

```go
hrisDeviceMapped := shared.CreateHrisDeviceMappedNumber(float64{/* values here */})
```

### 

```go
hrisDeviceMapped := shared.CreateHrisDeviceMappedBoolean(bool{/* values here */})
```

### 

```go
hrisDeviceMapped := shared.CreateHrisDeviceMappedArrayOfHrisDevice5([]shared.HrisDevice5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisDeviceMapped.Type {
	case shared.HrisDeviceMappedTypeMapOfAny:
		// hrisDeviceMapped.MapOfAny is populated
	case shared.HrisDeviceMappedTypeStr:
		// hrisDeviceMapped.Str is populated
	case shared.HrisDeviceMappedTypeNumber:
		// hrisDeviceMapped.Number is populated
	case shared.HrisDeviceMappedTypeBoolean:
		// hrisDeviceMapped.Boolean is populated
	case shared.HrisDeviceMappedTypeArrayOfHrisDevice5:
		// hrisDeviceMapped.ArrayOfHrisDevice5 is populated
}
```
