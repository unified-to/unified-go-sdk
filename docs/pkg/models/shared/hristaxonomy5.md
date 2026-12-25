# HrisTaxonomy5


## Supported Types

### HrisTaxonomy1

```go
hrisTaxonomy5 := shared.CreateHrisTaxonomy5HrisTaxonomy1(shared.HrisTaxonomy1{/* values here */})
```

### 

```go
hrisTaxonomy5 := shared.CreateHrisTaxonomy5Str(string{/* values here */})
```

### 

```go
hrisTaxonomy5 := shared.CreateHrisTaxonomy5Number(float64{/* values here */})
```

### 

```go
hrisTaxonomy5 := shared.CreateHrisTaxonomy5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch hrisTaxonomy5.Type {
	case shared.HrisTaxonomy5TypeHrisTaxonomy1:
		// hrisTaxonomy5.HrisTaxonomy1 is populated
	case shared.HrisTaxonomy5TypeStr:
		// hrisTaxonomy5.Str is populated
	case shared.HrisTaxonomy5TypeNumber:
		// hrisTaxonomy5.Number is populated
	case shared.HrisTaxonomy5TypeBoolean:
		// hrisTaxonomy5.Boolean is populated
}
```
