# AccountingContact5


## Supported Types

### AccountingContact1

```go
accountingContact5 := shared.CreateAccountingContact5AccountingContact1(shared.AccountingContact1{/* values here */})
```

### 

```go
accountingContact5 := shared.CreateAccountingContact5Str(string{/* values here */})
```

### 

```go
accountingContact5 := shared.CreateAccountingContact5Number(float64{/* values here */})
```

### 

```go
accountingContact5 := shared.CreateAccountingContact5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingContact5.Type {
	case shared.AccountingContact5TypeAccountingContact1:
		// accountingContact5.AccountingContact1 is populated
	case shared.AccountingContact5TypeStr:
		// accountingContact5.Str is populated
	case shared.AccountingContact5TypeNumber:
		// accountingContact5.Number is populated
	case shared.AccountingContact5TypeBoolean:
		// accountingContact5.Boolean is populated
}
```
