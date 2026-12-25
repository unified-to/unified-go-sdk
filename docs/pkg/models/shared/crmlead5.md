# CrmLead5


## Supported Types

### CrmLead1

```go
crmLead5 := shared.CreateCrmLead5CrmLead1(shared.CrmLead1{/* values here */})
```

### 

```go
crmLead5 := shared.CreateCrmLead5Str(string{/* values here */})
```

### 

```go
crmLead5 := shared.CreateCrmLead5Number(float64{/* values here */})
```

### 

```go
crmLead5 := shared.CreateCrmLead5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmLead5.Type {
	case shared.CrmLead5TypeCrmLead1:
		// crmLead5.CrmLead1 is populated
	case shared.CrmLead5TypeStr:
		// crmLead5.Str is populated
	case shared.CrmLead5TypeNumber:
		// crmLead5.Number is populated
	case shared.CrmLead5TypeBoolean:
		// crmLead5.Boolean is populated
}
```
