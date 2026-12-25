# ComputeUsage5


## Supported Types

### ComputeUsage1

```go
computeUsage5 := shared.CreateComputeUsage5ComputeUsage1(shared.ComputeUsage1{/* values here */})
```

### 

```go
computeUsage5 := shared.CreateComputeUsage5Str(string{/* values here */})
```

### 

```go
computeUsage5 := shared.CreateComputeUsage5Number(float64{/* values here */})
```

### 

```go
computeUsage5 := shared.CreateComputeUsage5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeUsage5.Type {
	case shared.ComputeUsage5TypeComputeUsage1:
		// computeUsage5.ComputeUsage1 is populated
	case shared.ComputeUsage5TypeStr:
		// computeUsage5.Str is populated
	case shared.ComputeUsage5TypeNumber:
		// computeUsage5.Number is populated
	case shared.ComputeUsage5TypeBoolean:
		// computeUsage5.Boolean is populated
}
```
