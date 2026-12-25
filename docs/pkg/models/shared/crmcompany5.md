# CrmCompany5


## Supported Types

### CrmCompany1

```go
crmCompany5 := shared.CreateCrmCompany5CrmCompany1(shared.CrmCompany1{/* values here */})
```

### 

```go
crmCompany5 := shared.CreateCrmCompany5Str(string{/* values here */})
```

### 

```go
crmCompany5 := shared.CreateCrmCompany5Number(float64{/* values here */})
```

### 

```go
crmCompany5 := shared.CreateCrmCompany5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmCompany5.Type {
	case shared.CrmCompany5TypeCrmCompany1:
		// crmCompany5.CrmCompany1 is populated
	case shared.CrmCompany5TypeStr:
		// crmCompany5.Str is populated
	case shared.CrmCompany5TypeNumber:
		// crmCompany5.Number is populated
	case shared.CrmCompany5TypeBoolean:
		// crmCompany5.Boolean is populated
}
```
