# AccountingCreditmemo5


## Supported Types

### AccountingCreditmemo1

```go
accountingCreditmemo5 := shared.CreateAccountingCreditmemo5AccountingCreditmemo1(shared.AccountingCreditmemo1{/* values here */})
```

### 

```go
accountingCreditmemo5 := shared.CreateAccountingCreditmemo5Str(string{/* values here */})
```

### 

```go
accountingCreditmemo5 := shared.CreateAccountingCreditmemo5Number(float64{/* values here */})
```

### 

```go
accountingCreditmemo5 := shared.CreateAccountingCreditmemo5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingCreditmemo5.Type {
	case shared.AccountingCreditmemo5TypeAccountingCreditmemo1:
		// accountingCreditmemo5.AccountingCreditmemo1 is populated
	case shared.AccountingCreditmemo5TypeStr:
		// accountingCreditmemo5.Str is populated
	case shared.AccountingCreditmemo5TypeNumber:
		// accountingCreditmemo5.Number is populated
	case shared.AccountingCreditmemo5TypeBoolean:
		// accountingCreditmemo5.Boolean is populated
}
```
