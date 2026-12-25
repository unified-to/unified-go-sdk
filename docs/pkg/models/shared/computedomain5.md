# ComputeDomain5


## Supported Types

### ComputeDomain1

```go
computeDomain5 := shared.CreateComputeDomain5ComputeDomain1(shared.ComputeDomain1{/* values here */})
```

### 

```go
computeDomain5 := shared.CreateComputeDomain5Str(string{/* values here */})
```

### 

```go
computeDomain5 := shared.CreateComputeDomain5Number(float64{/* values here */})
```

### 

```go
computeDomain5 := shared.CreateComputeDomain5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeDomain5.Type {
	case shared.ComputeDomain5TypeComputeDomain1:
		// computeDomain5.ComputeDomain1 is populated
	case shared.ComputeDomain5TypeStr:
		// computeDomain5.Str is populated
	case shared.ComputeDomain5TypeNumber:
		// computeDomain5.Number is populated
	case shared.ComputeDomain5TypeBoolean:
		// computeDomain5.Boolean is populated
}
```
