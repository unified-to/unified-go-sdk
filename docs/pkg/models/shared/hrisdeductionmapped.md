# HrisDeductionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
hrisDeductionMapped := shared.CreateHrisDeductionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
hrisDeductionMapped := shared.CreateHrisDeductionMappedStr(string{/* values here */})
```

### 

```go
hrisDeductionMapped := shared.CreateHrisDeductionMappedNumber(float64{/* values here */})
```

### 

```go
hrisDeductionMapped := shared.CreateHrisDeductionMappedBoolean(bool{/* values here */})
```

### 

```go
hrisDeductionMapped := shared.CreateHrisDeductionMappedArrayOfHrisDeduction5([]shared.HrisDeduction5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisDeductionMapped.Type {
	case shared.HrisDeductionMappedTypeMapOfAny:
		// hrisDeductionMapped.MapOfAny is populated
	case shared.HrisDeductionMappedTypeStr:
		// hrisDeductionMapped.Str is populated
	case shared.HrisDeductionMappedTypeNumber:
		// hrisDeductionMapped.Number is populated
	case shared.HrisDeductionMappedTypeBoolean:
		// hrisDeductionMapped.Boolean is populated
	case shared.HrisDeductionMappedTypeArrayOfHrisDeduction5:
		// hrisDeductionMapped.ArrayOfHrisDeduction5 is populated
}
```
