# EnrichPerson5


## Supported Types

### EnrichPerson1

```go
enrichPerson5 := shared.CreateEnrichPerson5EnrichPerson1(shared.EnrichPerson1{/* values here */})
```

### 

```go
enrichPerson5 := shared.CreateEnrichPerson5Str(string{/* values here */})
```

### 

```go
enrichPerson5 := shared.CreateEnrichPerson5Number(float64{/* values here */})
```

### 

```go
enrichPerson5 := shared.CreateEnrichPerson5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch enrichPerson5.Type {
	case shared.EnrichPerson5TypeEnrichPerson1:
		// enrichPerson5.EnrichPerson1 is populated
	case shared.EnrichPerson5TypeStr:
		// enrichPerson5.Str is populated
	case shared.EnrichPerson5TypeNumber:
		// enrichPerson5.Number is populated
	case shared.EnrichPerson5TypeBoolean:
		// enrichPerson5.Boolean is populated
}
```
