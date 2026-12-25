# AccountingVendorcredit5


## Supported Types

### AccountingVendorcredit1

```go
accountingVendorcredit5 := shared.CreateAccountingVendorcredit5AccountingVendorcredit1(shared.AccountingVendorcredit1{/* values here */})
```

### 

```go
accountingVendorcredit5 := shared.CreateAccountingVendorcredit5Str(string{/* values here */})
```

### 

```go
accountingVendorcredit5 := shared.CreateAccountingVendorcredit5Number(float64{/* values here */})
```

### 

```go
accountingVendorcredit5 := shared.CreateAccountingVendorcredit5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingVendorcredit5.Type {
	case shared.AccountingVendorcredit5TypeAccountingVendorcredit1:
		// accountingVendorcredit5.AccountingVendorcredit1 is populated
	case shared.AccountingVendorcredit5TypeStr:
		// accountingVendorcredit5.Str is populated
	case shared.AccountingVendorcredit5TypeNumber:
		// accountingVendorcredit5.Number is populated
	case shared.AccountingVendorcredit5TypeBoolean:
		// accountingVendorcredit5.Boolean is populated
}
```
