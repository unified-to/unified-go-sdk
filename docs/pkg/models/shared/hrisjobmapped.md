# HrisJobMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisJobMapped := shared.CreateHrisJobMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisJobMapped := shared.CreateHrisJobMappedStr(string{/* values here */})
```

### 

```go
hrisJobMapped := shared.CreateHrisJobMappedNumber(float64{/* values here */})
```

### 

```go
hrisJobMapped := shared.CreateHrisJobMappedBoolean(bool{/* values here */})
```

### 

```go
hrisJobMapped := shared.CreateHrisJobMappedArrayOfHrisJob5([]shared.HrisJob5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisJobMapped.Type {
	case shared.HrisJobMappedTypeMapOfAny:
		// hrisJobMapped.MapOfAny is populated
	case shared.HrisJobMappedTypeStr:
		// hrisJobMapped.Str is populated
	case shared.HrisJobMappedTypeNumber:
		// hrisJobMapped.Number is populated
	case shared.HrisJobMappedTypeBoolean:
		// hrisJobMapped.Boolean is populated
	case shared.HrisJobMappedTypeArrayOfHrisJob5:
		// hrisJobMapped.ArrayOfHrisJob5 is populated
}
```
