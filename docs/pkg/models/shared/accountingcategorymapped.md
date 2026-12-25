# AccountingCategoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingCategoryMapped := shared.CreateAccountingCategoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingCategoryMapped := shared.CreateAccountingCategoryMappedStr(string{/* values here */})
```

### 

```go
accountingCategoryMapped := shared.CreateAccountingCategoryMappedNumber(float64{/* values here */})
```

### 

```go
accountingCategoryMapped := shared.CreateAccountingCategoryMappedBoolean(bool{/* values here */})
```

### 

```go
accountingCategoryMapped := shared.CreateAccountingCategoryMappedArrayOfAccountingCategory5([]shared.AccountingCategory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingCategoryMapped.Type {
	case shared.AccountingCategoryMappedTypeMapOfAny:
		// accountingCategoryMapped.MapOfAny is populated
	case shared.AccountingCategoryMappedTypeStr:
		// accountingCategoryMapped.Str is populated
	case shared.AccountingCategoryMappedTypeNumber:
		// accountingCategoryMapped.Number is populated
	case shared.AccountingCategoryMappedTypeBoolean:
		// accountingCategoryMapped.Boolean is populated
	case shared.AccountingCategoryMappedTypeArrayOfAccountingCategory5:
		// accountingCategoryMapped.ArrayOfAccountingCategory5 is populated
}
```
