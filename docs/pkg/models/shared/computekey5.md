# ComputeKey5


## Supported Types

### ComputeKey1

```go
computeKey5 := shared.CreateComputeKey5ComputeKey1(shared.ComputeKey1{/* values here */})
```

### 

```go
computeKey5 := shared.CreateComputeKey5Str(string{/* values here */})
```

### 

```go
computeKey5 := shared.CreateComputeKey5Number(float64{/* values here */})
```

### 

```go
computeKey5 := shared.CreateComputeKey5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeKey5.Type {
	case shared.ComputeKey5TypeComputeKey1:
		// computeKey5.ComputeKey1 is populated
	case shared.ComputeKey5TypeStr:
		// computeKey5.Str is populated
	case shared.ComputeKey5TypeNumber:
		// computeKey5.Number is populated
	case shared.ComputeKey5TypeBoolean:
		// computeKey5.Boolean is populated
}
```
