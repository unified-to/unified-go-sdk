# AccountingOrganization5


## Supported Types

### AccountingOrganization1

```go
accountingOrganization5 := shared.CreateAccountingOrganization5AccountingOrganization1(shared.AccountingOrganization1{/* values here */})
```

### 

```go
accountingOrganization5 := shared.CreateAccountingOrganization5Str(string{/* values here */})
```

### 

```go
accountingOrganization5 := shared.CreateAccountingOrganization5Number(float64{/* values here */})
```

### 

```go
accountingOrganization5 := shared.CreateAccountingOrganization5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch accountingOrganization5.Type {
	case shared.AccountingOrganization5TypeAccountingOrganization1:
		// accountingOrganization5.AccountingOrganization1 is populated
	case shared.AccountingOrganization5TypeStr:
		// accountingOrganization5.Str is populated
	case shared.AccountingOrganization5TypeNumber:
		// accountingOrganization5.Number is populated
	case shared.AccountingOrganization5TypeBoolean:
		// accountingOrganization5.Boolean is populated
}
```
