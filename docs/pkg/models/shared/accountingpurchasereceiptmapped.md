# AccountingPurchasereceiptMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingPurchasereceiptMapped := shared.CreateAccountingPurchasereceiptMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingPurchasereceiptMapped := shared.CreateAccountingPurchasereceiptMappedStr(string{/* values here */})
```

### 

```go
accountingPurchasereceiptMapped := shared.CreateAccountingPurchasereceiptMappedNumber(float64{/* values here */})
```

### 

```go
accountingPurchasereceiptMapped := shared.CreateAccountingPurchasereceiptMappedBoolean(bool{/* values here */})
```

### 

```go
accountingPurchasereceiptMapped := shared.CreateAccountingPurchasereceiptMappedArrayOfAccountingPurchasereceipt5([]shared.AccountingPurchasereceipt5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingPurchasereceiptMapped.Type {
	case shared.AccountingPurchasereceiptMappedTypeMapOfAny:
		// accountingPurchasereceiptMapped.MapOfAny is populated
	case shared.AccountingPurchasereceiptMappedTypeStr:
		// accountingPurchasereceiptMapped.Str is populated
	case shared.AccountingPurchasereceiptMappedTypeNumber:
		// accountingPurchasereceiptMapped.Number is populated
	case shared.AccountingPurchasereceiptMappedTypeBoolean:
		// accountingPurchasereceiptMapped.Boolean is populated
	case shared.AccountingPurchasereceiptMappedTypeArrayOfAccountingPurchasereceipt5:
		// accountingPurchasereceiptMapped.ArrayOfAccountingPurchasereceipt5 is populated
}
```
