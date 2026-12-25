# HrisPayslip5


## Supported Types

### HrisPayslip1

```go
hrisPayslip5 := shared.CreateHrisPayslip5HrisPayslip1(shared.HrisPayslip1{/* values here */})
```

### 

```go
hrisPayslip5 := shared.CreateHrisPayslip5Str(string{/* values here */})
```

### 

```go
hrisPayslip5 := shared.CreateHrisPayslip5Number(float64{/* values here */})
```

### 

```go
hrisPayslip5 := shared.CreateHrisPayslip5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisPayslip5.Type {
	case shared.HrisPayslip5TypeHrisPayslip1:
		// hrisPayslip5.HrisPayslip1 is populated
	case shared.HrisPayslip5TypeStr:
		// hrisPayslip5.Str is populated
	case shared.HrisPayslip5TypeNumber:
		// hrisPayslip5.Number is populated
	case shared.HrisPayslip5TypeBoolean:
		// hrisPayslip5.Boolean is populated
}
```
