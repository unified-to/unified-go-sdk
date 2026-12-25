# AccountingPurchasereceipt5


## Supported Types

### AccountingPurchasereceipt1

```go
accountingPurchasereceipt5 := shared.CreateAccountingPurchasereceipt5AccountingPurchasereceipt1(shared.AccountingPurchasereceipt1{/* values here */})
```

### 

```go
accountingPurchasereceipt5 := shared.CreateAccountingPurchasereceipt5Str(string{/* values here */})
```

### 

```go
accountingPurchasereceipt5 := shared.CreateAccountingPurchasereceipt5Number(float64{/* values here */})
```

### 

```go
accountingPurchasereceipt5 := shared.CreateAccountingPurchasereceipt5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingPurchasereceipt5.Type {
	case shared.AccountingPurchasereceipt5TypeAccountingPurchasereceipt1:
		// accountingPurchasereceipt5.AccountingPurchasereceipt1 is populated
	case shared.AccountingPurchasereceipt5TypeStr:
		// accountingPurchasereceipt5.Str is populated
	case shared.AccountingPurchasereceipt5TypeNumber:
		// accountingPurchasereceipt5.Number is populated
	case shared.AccountingPurchasereceipt5TypeBoolean:
		// accountingPurchasereceipt5.Boolean is populated
}
```
