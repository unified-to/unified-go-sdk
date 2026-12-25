# HrisPayslipMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisPayslipMapped := shared.CreateHrisPayslipMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisPayslipMapped := shared.CreateHrisPayslipMappedStr(string{/* values here */})
```

### 

```go
hrisPayslipMapped := shared.CreateHrisPayslipMappedNumber(float64{/* values here */})
```

### 

```go
hrisPayslipMapped := shared.CreateHrisPayslipMappedBoolean(bool{/* values here */})
```

### 

```go
hrisPayslipMapped := shared.CreateHrisPayslipMappedArrayOfHrisPayslip5([]shared.HrisPayslip5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisPayslipMapped.Type {
	case shared.HrisPayslipMappedTypeMapOfAny:
		// hrisPayslipMapped.MapOfAny is populated
	case shared.HrisPayslipMappedTypeStr:
		// hrisPayslipMapped.Str is populated
	case shared.HrisPayslipMappedTypeNumber:
		// hrisPayslipMapped.Number is populated
	case shared.HrisPayslipMappedTypeBoolean:
		// hrisPayslipMapped.Boolean is populated
	case shared.HrisPayslipMappedTypeArrayOfHrisPayslip5:
		// hrisPayslipMapped.ArrayOfHrisPayslip5 is populated
}
```
