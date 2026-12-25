# HrisLocationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisLocationMapped := shared.CreateHrisLocationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisLocationMapped := shared.CreateHrisLocationMappedStr(string{/* values here */})
```

### 

```go
hrisLocationMapped := shared.CreateHrisLocationMappedNumber(float64{/* values here */})
```

### 

```go
hrisLocationMapped := shared.CreateHrisLocationMappedBoolean(bool{/* values here */})
```

### 

```go
hrisLocationMapped := shared.CreateHrisLocationMappedArrayOfHrisLocation5([]shared.HrisLocation5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisLocationMapped.Type {
	case shared.HrisLocationMappedTypeMapOfAny:
		// hrisLocationMapped.MapOfAny is populated
	case shared.HrisLocationMappedTypeStr:
		// hrisLocationMapped.Str is populated
	case shared.HrisLocationMappedTypeNumber:
		// hrisLocationMapped.Number is populated
	case shared.HrisLocationMappedTypeBoolean:
		// hrisLocationMapped.Boolean is populated
	case shared.HrisLocationMappedTypeArrayOfHrisLocation5:
		// hrisLocationMapped.ArrayOfHrisLocation5 is populated
}
```
