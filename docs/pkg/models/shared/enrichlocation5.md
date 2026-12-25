# EnrichLocation5


## Supported Types

### EnrichLocation1

```go
enrichLocation5 := shared.CreateEnrichLocation5EnrichLocation1(shared.EnrichLocation1{/* values here */})
```

### 

```go
enrichLocation5 := shared.CreateEnrichLocation5Str(string{/* values here */})
```

### 

```go
enrichLocation5 := shared.CreateEnrichLocation5Number(float64{/* values here */})
```

### 

```go
enrichLocation5 := shared.CreateEnrichLocation5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch enrichLocation5.Type {
	case shared.EnrichLocation5TypeEnrichLocation1:
		// enrichLocation5.EnrichLocation1 is populated
	case shared.EnrichLocation5TypeStr:
		// enrichLocation5.Str is populated
	case shared.EnrichLocation5TypeNumber:
		// enrichLocation5.Number is populated
	case shared.EnrichLocation5TypeBoolean:
		// enrichLocation5.Boolean is populated
}
```
