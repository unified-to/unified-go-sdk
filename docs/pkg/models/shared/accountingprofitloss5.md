# AccountingProfitloss5


## Supported Types

### AccountingProfitloss1

```go
accountingProfitloss5 := shared.CreateAccountingProfitloss5AccountingProfitloss1(shared.AccountingProfitloss1{/* values here */})
```

### 

```go
accountingProfitloss5 := shared.CreateAccountingProfitloss5Str(string{/* values here */})
```

### 

```go
accountingProfitloss5 := shared.CreateAccountingProfitloss5Number(float64{/* values here */})
```

### 

```go
accountingProfitloss5 := shared.CreateAccountingProfitloss5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingProfitloss5.Type {
	case shared.AccountingProfitloss5TypeAccountingProfitloss1:
		// accountingProfitloss5.AccountingProfitloss1 is populated
	case shared.AccountingProfitloss5TypeStr:
		// accountingProfitloss5.Str is populated
	case shared.AccountingProfitloss5TypeNumber:
		// accountingProfitloss5.Number is populated
	case shared.AccountingProfitloss5TypeBoolean:
		// accountingProfitloss5.Boolean is populated
}
```
