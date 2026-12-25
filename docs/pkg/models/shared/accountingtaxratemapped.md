# AccountingTaxrateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingTaxrateMapped := shared.CreateAccountingTaxrateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingTaxrateMapped := shared.CreateAccountingTaxrateMappedStr(string{/* values here */})
```

### 

```go
accountingTaxrateMapped := shared.CreateAccountingTaxrateMappedNumber(float64{/* values here */})
```

### 

```go
accountingTaxrateMapped := shared.CreateAccountingTaxrateMappedBoolean(bool{/* values here */})
```

### 

```go
accountingTaxrateMapped := shared.CreateAccountingTaxrateMappedArrayOfAccountingTaxrate5([]shared.AccountingTaxrate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingTaxrateMapped.Type {
	case shared.AccountingTaxrateMappedTypeMapOfAny:
		// accountingTaxrateMapped.MapOfAny is populated
	case shared.AccountingTaxrateMappedTypeStr:
		// accountingTaxrateMapped.Str is populated
	case shared.AccountingTaxrateMappedTypeNumber:
		// accountingTaxrateMapped.Number is populated
	case shared.AccountingTaxrateMappedTypeBoolean:
		// accountingTaxrateMapped.Boolean is populated
	case shared.AccountingTaxrateMappedTypeArrayOfAccountingTaxrate5:
		// accountingTaxrateMapped.ArrayOfAccountingTaxrate5 is populated
}
```
