# AccountingQuote5


## Supported Types

### AccountingQuote1

```go
accountingQuote5 := shared.CreateAccountingQuote5AccountingQuote1(shared.AccountingQuote1{/* values here */})
```

### 

```go
accountingQuote5 := shared.CreateAccountingQuote5Str(string{/* values here */})
```

### 

```go
accountingQuote5 := shared.CreateAccountingQuote5Number(float64{/* values here */})
```

### 

```go
accountingQuote5 := shared.CreateAccountingQuote5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingQuote5.Type {
	case shared.AccountingQuote5TypeAccountingQuote1:
		// accountingQuote5.AccountingQuote1 is populated
	case shared.AccountingQuote5TypeStr:
		// accountingQuote5.Str is populated
	case shared.AccountingQuote5TypeNumber:
		// accountingQuote5.Number is populated
	case shared.AccountingQuote5TypeBoolean:
		// accountingQuote5.Boolean is populated
}
```
