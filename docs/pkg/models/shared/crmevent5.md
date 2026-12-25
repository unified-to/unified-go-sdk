# CrmEvent5


## Supported Types

### CrmEvent1

```go
crmEvent5 := shared.CreateCrmEvent5CrmEvent1(shared.CrmEvent1{/* values here */})
```

### 

```go
crmEvent5 := shared.CreateCrmEvent5Str(string{/* values here */})
```

### 

```go
crmEvent5 := shared.CreateCrmEvent5Number(float64{/* values here */})
```

### 

```go
crmEvent5 := shared.CreateCrmEvent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmEvent5.Type {
	case shared.CrmEvent5TypeCrmEvent1:
		// crmEvent5.CrmEvent1 is populated
	case shared.CrmEvent5TypeStr:
		// crmEvent5.Str is populated
	case shared.CrmEvent5TypeNumber:
		// crmEvent5.Number is populated
	case shared.CrmEvent5TypeBoolean:
		// crmEvent5.Boolean is populated
}
```
