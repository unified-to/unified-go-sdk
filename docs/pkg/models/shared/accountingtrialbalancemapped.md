# AccountingTrialbalanceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
accountingTrialbalanceMapped := shared.CreateAccountingTrialbalanceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
accountingTrialbalanceMapped := shared.CreateAccountingTrialbalanceMappedStr(string{/* values here */})
```

### 

```go
accountingTrialbalanceMapped := shared.CreateAccountingTrialbalanceMappedNumber(float64{/* values here */})
```

### 

```go
accountingTrialbalanceMapped := shared.CreateAccountingTrialbalanceMappedBoolean(bool{/* values here */})
```

### 

```go
accountingTrialbalanceMapped := shared.CreateAccountingTrialbalanceMappedArrayOfAccountingTrialbalance5([]shared.AccountingTrialbalance5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingTrialbalanceMapped.Type {
	case shared.AccountingTrialbalanceMappedTypeMapOfAny:
		// accountingTrialbalanceMapped.MapOfAny is populated
	case shared.AccountingTrialbalanceMappedTypeStr:
		// accountingTrialbalanceMapped.Str is populated
	case shared.AccountingTrialbalanceMappedTypeNumber:
		// accountingTrialbalanceMapped.Number is populated
	case shared.AccountingTrialbalanceMappedTypeBoolean:
		// accountingTrialbalanceMapped.Boolean is populated
	case shared.AccountingTrialbalanceMappedTypeArrayOfAccountingTrialbalance5:
		// accountingTrialbalanceMapped.ArrayOfAccountingTrialbalance5 is populated
}
```
