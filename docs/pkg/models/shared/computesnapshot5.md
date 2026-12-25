# ComputeSnapshot5


## Supported Types

### ComputeSnapshot1

```go
computeSnapshot5 := shared.CreateComputeSnapshot5ComputeSnapshot1(shared.ComputeSnapshot1{/* values here */})
```

### 

```go
computeSnapshot5 := shared.CreateComputeSnapshot5Str(string{/* values here */})
```

### 

```go
computeSnapshot5 := shared.CreateComputeSnapshot5Number(float64{/* values here */})
```

### 

```go
computeSnapshot5 := shared.CreateComputeSnapshot5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeSnapshot5.Type {
	case shared.ComputeSnapshot5TypeComputeSnapshot1:
		// computeSnapshot5.ComputeSnapshot1 is populated
	case shared.ComputeSnapshot5TypeStr:
		// computeSnapshot5.Str is populated
	case shared.ComputeSnapshot5TypeNumber:
		// computeSnapshot5.Number is populated
	case shared.ComputeSnapshot5TypeBoolean:
		// computeSnapshot5.Boolean is populated
}
```
