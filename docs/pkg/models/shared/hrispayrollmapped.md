# HrisPayrollMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisPayrollMapped := shared.CreateHrisPayrollMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisPayrollMapped := shared.CreateHrisPayrollMappedStr(string{/* values here */})
```

### 

```go
hrisPayrollMapped := shared.CreateHrisPayrollMappedNumber(float64{/* values here */})
```

### 

```go
hrisPayrollMapped := shared.CreateHrisPayrollMappedBoolean(bool{/* values here */})
```

### 

```go
hrisPayrollMapped := shared.CreateHrisPayrollMappedArrayOfHrisPayroll5([]shared.HrisPayroll5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisPayrollMapped.Type {
	case shared.HrisPayrollMappedTypeMapOfAny:
		// hrisPayrollMapped.MapOfAny is populated
	case shared.HrisPayrollMappedTypeStr:
		// hrisPayrollMapped.Str is populated
	case shared.HrisPayrollMappedTypeNumber:
		// hrisPayrollMapped.Number is populated
	case shared.HrisPayrollMappedTypeBoolean:
		// hrisPayrollMapped.Boolean is populated
	case shared.HrisPayrollMappedTypeArrayOfHrisPayroll5:
		// hrisPayrollMapped.ArrayOfHrisPayroll5 is populated
}
```
