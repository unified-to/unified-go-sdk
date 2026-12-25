# AccountingTaxrate5


## Supported Types

### AccountingTaxrate1

```go
accountingTaxrate5 := shared.CreateAccountingTaxrate5AccountingTaxrate1(shared.AccountingTaxrate1{/* values here */})
```

### 

```go
accountingTaxrate5 := shared.CreateAccountingTaxrate5Str(string{/* values here */})
```

### 

```go
accountingTaxrate5 := shared.CreateAccountingTaxrate5Number(float64{/* values here */})
```

### 

```go
accountingTaxrate5 := shared.CreateAccountingTaxrate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingTaxrate5.Type {
	case shared.AccountingTaxrate5TypeAccountingTaxrate1:
		// accountingTaxrate5.AccountingTaxrate1 is populated
	case shared.AccountingTaxrate5TypeStr:
		// accountingTaxrate5.Str is populated
	case shared.AccountingTaxrate5TypeNumber:
		// accountingTaxrate5.Number is populated
	case shared.AccountingTaxrate5TypeBoolean:
		// accountingTaxrate5.Boolean is populated
}
```
