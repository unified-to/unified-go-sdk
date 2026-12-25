# HrisEmployeeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisEmployeeMapped := shared.CreateHrisEmployeeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisEmployeeMapped := shared.CreateHrisEmployeeMappedStr(string{/* values here */})
```

### 

```go
hrisEmployeeMapped := shared.CreateHrisEmployeeMappedNumber(float64{/* values here */})
```

### 

```go
hrisEmployeeMapped := shared.CreateHrisEmployeeMappedBoolean(bool{/* values here */})
```

### 

```go
hrisEmployeeMapped := shared.CreateHrisEmployeeMappedArrayOfHrisEmployee5([]shared.HrisEmployee5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisEmployeeMapped.Type {
	case shared.HrisEmployeeMappedTypeMapOfAny:
		// hrisEmployeeMapped.MapOfAny is populated
	case shared.HrisEmployeeMappedTypeStr:
		// hrisEmployeeMapped.Str is populated
	case shared.HrisEmployeeMappedTypeNumber:
		// hrisEmployeeMapped.Number is populated
	case shared.HrisEmployeeMappedTypeBoolean:
		// hrisEmployeeMapped.Boolean is populated
	case shared.HrisEmployeeMappedTypeArrayOfHrisEmployee5:
		// hrisEmployeeMapped.ArrayOfHrisEmployee5 is populated
}
```
