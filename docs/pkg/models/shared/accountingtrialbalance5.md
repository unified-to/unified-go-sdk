# AccountingTrialbalance5


## Supported Types

### AccountingTrialbalance1

```go
accountingTrialbalance5 := shared.CreateAccountingTrialbalance5AccountingTrialbalance1(shared.AccountingTrialbalance1{/* values here */})
```

### 

```go
accountingTrialbalance5 := shared.CreateAccountingTrialbalance5Str(string{/* values here */})
```

### 

```go
accountingTrialbalance5 := shared.CreateAccountingTrialbalance5Number(float64{/* values here */})
```

### 

```go
accountingTrialbalance5 := shared.CreateAccountingTrialbalance5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingTrialbalance5.Type {
	case shared.AccountingTrialbalance5TypeAccountingTrialbalance1:
		// accountingTrialbalance5.AccountingTrialbalance1 is populated
	case shared.AccountingTrialbalance5TypeStr:
		// accountingTrialbalance5.Str is populated
	case shared.AccountingTrialbalance5TypeNumber:
		// accountingTrialbalance5.Number is populated
	case shared.AccountingTrialbalance5TypeBoolean:
		// accountingTrialbalance5.Boolean is populated
}
```
