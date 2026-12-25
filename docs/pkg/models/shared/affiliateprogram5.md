# AffiliateProgram5


## Supported Types

### AffiliateProgram1

```go
affiliateProgram5 := shared.CreateAffiliateProgram5AffiliateProgram1(shared.AffiliateProgram1{/* values here */})
```

### 

```go
affiliateProgram5 := shared.CreateAffiliateProgram5Str(string{/* values here */})
```

### 

```go
affiliateProgram5 := shared.CreateAffiliateProgram5Number(float64{/* values here */})
```

### 

```go
affiliateProgram5 := shared.CreateAffiliateProgram5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch affiliateProgram5.Type {
	case shared.AffiliateProgram5TypeAffiliateProgram1:
		// affiliateProgram5.AffiliateProgram1 is populated
	case shared.AffiliateProgram5TypeStr:
		// affiliateProgram5.Str is populated
	case shared.AffiliateProgram5TypeNumber:
		// affiliateProgram5.Number is populated
	case shared.AffiliateProgram5TypeBoolean:
		// affiliateProgram5.Boolean is populated
}
```
