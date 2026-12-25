# ComputeService5


## Supported Types

### ComputeService1

```go
computeService5 := shared.CreateComputeService5ComputeService1(shared.ComputeService1{/* values here */})
```

### 

```go
computeService5 := shared.CreateComputeService5Str(string{/* values here */})
```

### 

```go
computeService5 := shared.CreateComputeService5Number(float64{/* values here */})
```

### 

```go
computeService5 := shared.CreateComputeService5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeService5.Type {
	case shared.ComputeService5TypeComputeService1:
		// computeService5.ComputeService1 is populated
	case shared.ComputeService5TypeStr:
		// computeService5.Str is populated
	case shared.ComputeService5TypeNumber:
		// computeService5.Number is populated
	case shared.ComputeService5TypeBoolean:
		// computeService5.Boolean is populated
}
```
