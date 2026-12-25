# AccountingProject5


## Supported Types

### AccountingProject1

```go
accountingProject5 := shared.CreateAccountingProject5AccountingProject1(shared.AccountingProject1{/* values here */})
```

### 

```go
accountingProject5 := shared.CreateAccountingProject5Str(string{/* values here */})
```

### 

```go
accountingProject5 := shared.CreateAccountingProject5Number(float64{/* values here */})
```

### 

```go
accountingProject5 := shared.CreateAccountingProject5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingProject5.Type {
	case shared.AccountingProject5TypeAccountingProject1:
		// accountingProject5.AccountingProject1 is populated
	case shared.AccountingProject5TypeStr:
		// accountingProject5.Str is populated
	case shared.AccountingProject5TypeNumber:
		// accountingProject5.Number is populated
	case shared.AccountingProject5TypeBoolean:
		// accountingProject5.Boolean is populated
}
```
