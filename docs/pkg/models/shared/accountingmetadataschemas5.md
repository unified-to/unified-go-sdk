# AccountingMetadataSchemas5


## Supported Types

### AccountingMetadataSchemas1

```go
accountingMetadataSchemas5 := shared.CreateAccountingMetadataSchemas5AccountingMetadataSchemas1(shared.AccountingMetadataSchemas1{/* values here */})
```

### 

```go
accountingMetadataSchemas5 := shared.CreateAccountingMetadataSchemas5Str(string{/* values here */})
```

### 

```go
accountingMetadataSchemas5 := shared.CreateAccountingMetadataSchemas5Number(float64{/* values here */})
```

### 

```go
accountingMetadataSchemas5 := shared.CreateAccountingMetadataSchemas5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingMetadataSchemas5.Type {
	case shared.AccountingMetadataSchemas5TypeAccountingMetadataSchemas1:
		// accountingMetadataSchemas5.AccountingMetadataSchemas1 is populated
	case shared.AccountingMetadataSchemas5TypeStr:
		// accountingMetadataSchemas5.Str is populated
	case shared.AccountingMetadataSchemas5TypeNumber:
		// accountingMetadataSchemas5.Number is populated
	case shared.AccountingMetadataSchemas5TypeBoolean:
		// accountingMetadataSchemas5.Boolean is populated
}
```
