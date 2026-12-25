# AccountingOrder5


## Supported Types

### AccountingOrder1

```go
accountingOrder5 := shared.CreateAccountingOrder5AccountingOrder1(shared.AccountingOrder1{/* values here */})
```

### 

```go
accountingOrder5 := shared.CreateAccountingOrder5Str(string{/* values here */})
```

### 

```go
accountingOrder5 := shared.CreateAccountingOrder5Number(float64{/* values here */})
```

### 

```go
accountingOrder5 := shared.CreateAccountingOrder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingOrder5.Type {
	case shared.AccountingOrder5TypeAccountingOrder1:
		// accountingOrder5.AccountingOrder1 is populated
	case shared.AccountingOrder5TypeStr:
		// accountingOrder5.Str is populated
	case shared.AccountingOrder5TypeNumber:
		// accountingOrder5.Number is populated
	case shared.AccountingOrder5TypeBoolean:
		// accountingOrder5.Boolean is populated
}
```
