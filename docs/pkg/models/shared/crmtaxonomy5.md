# CrmTaxonomy5


## Supported Types

### CrmTaxonomy1

```go
crmTaxonomy5 := shared.CreateCrmTaxonomy5CrmTaxonomy1(shared.CrmTaxonomy1{/* values here */})
```

### 

```go
crmTaxonomy5 := shared.CreateCrmTaxonomy5Str(string{/* values here */})
```

### 

```go
crmTaxonomy5 := shared.CreateCrmTaxonomy5Number(float64{/* values here */})
```

### 

```go
crmTaxonomy5 := shared.CreateCrmTaxonomy5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmTaxonomy5.Type {
	case shared.CrmTaxonomy5TypeCrmTaxonomy1:
		// crmTaxonomy5.CrmTaxonomy1 is populated
	case shared.CrmTaxonomy5TypeStr:
		// crmTaxonomy5.Str is populated
	case shared.CrmTaxonomy5TypeNumber:
		// crmTaxonomy5.Number is populated
	case shared.CrmTaxonomy5TypeBoolean:
		// crmTaxonomy5.Boolean is populated
}
```
