# EnrichCompany5


## Supported Types

### EnrichCompany1

```go
enrichCompany5 := shared.CreateEnrichCompany5EnrichCompany1(shared.EnrichCompany1{/* values here */})
```

### 

```go
enrichCompany5 := shared.CreateEnrichCompany5Str(string{/* values here */})
```

### 

```go
enrichCompany5 := shared.CreateEnrichCompany5Number(float64{/* values here */})
```

### 

```go
enrichCompany5 := shared.CreateEnrichCompany5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch enrichCompany5.Type {
	case shared.EnrichCompany5TypeEnrichCompany1:
		// enrichCompany5.EnrichCompany1 is populated
	case shared.EnrichCompany5TypeStr:
		// enrichCompany5.Str is populated
	case shared.EnrichCompany5TypeNumber:
		// enrichCompany5.Number is populated
	case shared.EnrichCompany5TypeBoolean:
		// enrichCompany5.Boolean is populated
}
```
