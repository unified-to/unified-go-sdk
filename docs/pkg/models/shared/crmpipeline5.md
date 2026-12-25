# CrmPipeline5


## Supported Types

### CrmPipeline1

```go
crmPipeline5 := shared.CreateCrmPipeline5CrmPipeline1(shared.CrmPipeline1{/* values here */})
```

### 

```go
crmPipeline5 := shared.CreateCrmPipeline5Str(string{/* values here */})
```

### 

```go
crmPipeline5 := shared.CreateCrmPipeline5Number(float64{/* values here */})
```

### 

```go
crmPipeline5 := shared.CreateCrmPipeline5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch crmPipeline5.Type {
	case shared.CrmPipeline5TypeCrmPipeline1:
		// crmPipeline5.CrmPipeline1 is populated
	case shared.CrmPipeline5TypeStr:
		// crmPipeline5.Str is populated
	case shared.CrmPipeline5TypeNumber:
		// crmPipeline5.Number is populated
	case shared.CrmPipeline5TypeBoolean:
		// crmPipeline5.Boolean is populated
}
```
