# PropertyHrisPayslipDeductionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyHrisPayslipDeductionMapped := shared.CreatePropertyHrisPayslipDeductionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyHrisPayslipDeductionMapped := shared.CreatePropertyHrisPayslipDeductionMappedStr(string{/* values here */})
```

### 

```go
propertyHrisPayslipDeductionMapped := shared.CreatePropertyHrisPayslipDeductionMappedNumber(float64{/* values here */})
```

### 

```go
propertyHrisPayslipDeductionMapped := shared.CreatePropertyHrisPayslipDeductionMappedBoolean(bool{/* values here */})
```

### 

```go
propertyHrisPayslipDeductionMapped := shared.CreatePropertyHrisPayslipDeductionMappedArrayOfPropertyHrisPayslipDeduction5([]shared.PropertyHrisPayslipDeduction5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyHrisPayslipDeductionMapped.Type {
	case shared.PropertyHrisPayslipDeductionMappedTypeMapOfAny:
		// propertyHrisPayslipDeductionMapped.MapOfAny is populated
	case shared.PropertyHrisPayslipDeductionMappedTypeStr:
		// propertyHrisPayslipDeductionMapped.Str is populated
	case shared.PropertyHrisPayslipDeductionMappedTypeNumber:
		// propertyHrisPayslipDeductionMapped.Number is populated
	case shared.PropertyHrisPayslipDeductionMappedTypeBoolean:
		// propertyHrisPayslipDeductionMapped.Boolean is populated
	case shared.PropertyHrisPayslipDeductionMappedTypeArrayOfPropertyHrisPayslipDeduction5:
		// propertyHrisPayslipDeductionMapped.ArrayOfPropertyHrisPayslipDeduction5 is populated
}
```
