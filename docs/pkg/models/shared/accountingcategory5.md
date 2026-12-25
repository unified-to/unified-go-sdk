# AccountingCategory5


## Supported Types

### AccountingCategory1

```go
accountingCategory5 := shared.CreateAccountingCategory5AccountingCategory1(shared.AccountingCategory1{/* values here */})
```

### 

```go
accountingCategory5 := shared.CreateAccountingCategory5Str(string{/* values here */})
```

### 

```go
accountingCategory5 := shared.CreateAccountingCategory5Number(float64{/* values here */})
```

### 

```go
accountingCategory5 := shared.CreateAccountingCategory5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingCategory5.Type {
	case shared.AccountingCategory5TypeAccountingCategory1:
		// accountingCategory5.AccountingCategory1 is populated
	case shared.AccountingCategory5TypeStr:
		// accountingCategory5.Str is populated
	case shared.AccountingCategory5TypeNumber:
		// accountingCategory5.Number is populated
	case shared.AccountingCategory5TypeBoolean:
		// accountingCategory5.Boolean is populated
}
```
