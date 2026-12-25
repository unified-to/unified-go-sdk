# AccountingAgedpayableMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingAgedpayableMapped := shared.CreateAccountingAgedpayableMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingAgedpayableMapped := shared.CreateAccountingAgedpayableMappedStr(string{/* values here */})
```

### 

```go
accountingAgedpayableMapped := shared.CreateAccountingAgedpayableMappedNumber(float64{/* values here */})
```

### 

```go
accountingAgedpayableMapped := shared.CreateAccountingAgedpayableMappedBoolean(bool{/* values here */})
```

### 

```go
accountingAgedpayableMapped := shared.CreateAccountingAgedpayableMappedArrayOfAccountingAgedpayable5([]shared.AccountingAgedpayable5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingAgedpayableMapped.Type {
	case shared.AccountingAgedpayableMappedTypeMapOfAny:
		// accountingAgedpayableMapped.MapOfAny is populated
	case shared.AccountingAgedpayableMappedTypeStr:
		// accountingAgedpayableMapped.Str is populated
	case shared.AccountingAgedpayableMappedTypeNumber:
		// accountingAgedpayableMapped.Number is populated
	case shared.AccountingAgedpayableMappedTypeBoolean:
		// accountingAgedpayableMapped.Boolean is populated
	case shared.AccountingAgedpayableMappedTypeArrayOfAccountingAgedpayable5:
		// accountingAgedpayableMapped.ArrayOfAccountingAgedpayable5 is populated
}
```
