# PropertyHrisPayslipDeduction5


## Supported Types

### PropertyHrisPayslipDeduction1

```go
propertyHrisPayslipDeduction5 := shared.CreatePropertyHrisPayslipDeduction5PropertyHrisPayslipDeduction1(shared.PropertyHrisPayslipDeduction1{/* values here */})
```

### 

```go
propertyHrisPayslipDeduction5 := shared.CreatePropertyHrisPayslipDeduction5Str(string{/* values here */})
```

### 

```go
propertyHrisPayslipDeduction5 := shared.CreatePropertyHrisPayslipDeduction5Number(float64{/* values here */})
```

### 

```go
propertyHrisPayslipDeduction5 := shared.CreatePropertyHrisPayslipDeduction5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyHrisPayslipDeduction5.Type {
	case shared.PropertyHrisPayslipDeduction5TypePropertyHrisPayslipDeduction1:
		// propertyHrisPayslipDeduction5.PropertyHrisPayslipDeduction1 is populated
	case shared.PropertyHrisPayslipDeduction5TypeStr:
		// propertyHrisPayslipDeduction5.Str is populated
	case shared.PropertyHrisPayslipDeduction5TypeNumber:
		// propertyHrisPayslipDeduction5.Number is populated
	case shared.PropertyHrisPayslipDeduction5TypeBoolean:
		// propertyHrisPayslipDeduction5.Boolean is populated
}
```
