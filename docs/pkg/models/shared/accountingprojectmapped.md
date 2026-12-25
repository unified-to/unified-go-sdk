# AccountingProjectMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingProjectMapped := shared.CreateAccountingProjectMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingProjectMapped := shared.CreateAccountingProjectMappedStr(string{/* values here */})
```

### 

```go
accountingProjectMapped := shared.CreateAccountingProjectMappedNumber(float64{/* values here */})
```

### 

```go
accountingProjectMapped := shared.CreateAccountingProjectMappedBoolean(bool{/* values here */})
```

### 

```go
accountingProjectMapped := shared.CreateAccountingProjectMappedArrayOfAccountingProject5([]shared.AccountingProject5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingProjectMapped.Type {
	case shared.AccountingProjectMappedTypeMapOfAny:
		// accountingProjectMapped.MapOfAny is populated
	case shared.AccountingProjectMappedTypeStr:
		// accountingProjectMapped.Str is populated
	case shared.AccountingProjectMappedTypeNumber:
		// accountingProjectMapped.Number is populated
	case shared.AccountingProjectMappedTypeBoolean:
		// accountingProjectMapped.Boolean is populated
	case shared.AccountingProjectMappedTypeArrayOfAccountingProject5:
		// accountingProjectMapped.ArrayOfAccountingProject5 is populated
}
```
