# CrmContact5


## Supported Types

### CrmContact1

```go
crmContact5 := shared.CreateCrmContact5CrmContact1(shared.CrmContact1{/* values here */})
```

### 

```go
crmContact5 := shared.CreateCrmContact5Str(string{/* values here */})
```

### 

```go
crmContact5 := shared.CreateCrmContact5Number(float64{/* values here */})
```

### 

```go
crmContact5 := shared.CreateCrmContact5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmContact5.Type {
	case shared.CrmContact5TypeCrmContact1:
		// crmContact5.CrmContact1 is populated
	case shared.CrmContact5TypeStr:
		// crmContact5.Str is populated
	case shared.CrmContact5TypeNumber:
		// crmContact5.Number is populated
	case shared.CrmContact5TypeBoolean:
		// crmContact5.Boolean is populated
}
```
