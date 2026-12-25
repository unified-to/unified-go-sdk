# AccountingOrganizationMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingOrganizationMapped := shared.CreateAccountingOrganizationMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingOrganizationMapped := shared.CreateAccountingOrganizationMappedStr(string{/* values here */})
```

### 

```go
accountingOrganizationMapped := shared.CreateAccountingOrganizationMappedNumber(float64{/* values here */})
```

### 

```go
accountingOrganizationMapped := shared.CreateAccountingOrganizationMappedBoolean(bool{/* values here */})
```

### 

```go
accountingOrganizationMapped := shared.CreateAccountingOrganizationMappedArrayOfAccountingOrganization5([]shared.AccountingOrganization5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingOrganizationMapped.Type {
	case shared.AccountingOrganizationMappedTypeMapOfAny:
		// accountingOrganizationMapped.MapOfAny is populated
	case shared.AccountingOrganizationMappedTypeStr:
		// accountingOrganizationMapped.Str is populated
	case shared.AccountingOrganizationMappedTypeNumber:
		// accountingOrganizationMapped.Number is populated
	case shared.AccountingOrganizationMappedTypeBoolean:
		// accountingOrganizationMapped.Boolean is populated
	case shared.AccountingOrganizationMappedTypeArrayOfAccountingOrganization5:
		// accountingOrganizationMapped.ArrayOfAccountingOrganization5 is populated
}
```
