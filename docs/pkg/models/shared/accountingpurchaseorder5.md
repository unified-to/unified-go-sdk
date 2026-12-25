# AccountingPurchaseorder5


## Supported Types

### AccountingPurchaseorder1

```go
accountingPurchaseorder5 := shared.CreateAccountingPurchaseorder5AccountingPurchaseorder1(shared.AccountingPurchaseorder1{/* values here */})
```

### 

```go
accountingPurchaseorder5 := shared.CreateAccountingPurchaseorder5Str(string{/* values here */})
```

### 

```go
accountingPurchaseorder5 := shared.CreateAccountingPurchaseorder5Number(float64{/* values here */})
```

### 

```go
accountingPurchaseorder5 := shared.CreateAccountingPurchaseorder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingPurchaseorder5.Type {
	case shared.AccountingPurchaseorder5TypeAccountingPurchaseorder1:
		// accountingPurchaseorder5.AccountingPurchaseorder1 is populated
	case shared.AccountingPurchaseorder5TypeStr:
		// accountingPurchaseorder5.Str is populated
	case shared.AccountingPurchaseorder5TypeNumber:
		// accountingPurchaseorder5.Number is populated
	case shared.AccountingPurchaseorder5TypeBoolean:
		// accountingPurchaseorder5.Boolean is populated
}
```
