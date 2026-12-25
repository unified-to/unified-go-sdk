# CrmDeal5


## Supported Types

### CrmDeal1

```go
crmDeal5 := shared.CreateCrmDeal5CrmDeal1(shared.CrmDeal1{/* values here */})
```

### 

```go
crmDeal5 := shared.CreateCrmDeal5Str(string{/* values here */})
```

### 

```go
crmDeal5 := shared.CreateCrmDeal5Number(float64{/* values here */})
```

### 

```go
crmDeal5 := shared.CreateCrmDeal5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmDeal5.Type {
	case shared.CrmDeal5TypeCrmDeal1:
		// crmDeal5.CrmDeal1 is populated
	case shared.CrmDeal5TypeStr:
		// crmDeal5.Str is populated
	case shared.CrmDeal5TypeNumber:
		// crmDeal5.Number is populated
	case shared.CrmDeal5TypeBoolean:
		// crmDeal5.Boolean is populated
}
```
