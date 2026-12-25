# ComputeGputype5


## Supported Types

### ComputeGputype1

```go
computeGputype5 := shared.CreateComputeGputype5ComputeGputype1(shared.ComputeGputype1{/* values here */})
```

### 

```go
computeGputype5 := shared.CreateComputeGputype5Str(string{/* values here */})
```

### 

```go
computeGputype5 := shared.CreateComputeGputype5Number(float64{/* values here */})
```

### 

```go
computeGputype5 := shared.CreateComputeGputype5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeGputype5.Type {
	case shared.ComputeGputype5TypeComputeGputype1:
		// computeGputype5.ComputeGputype1 is populated
	case shared.ComputeGputype5TypeStr:
		// computeGputype5.Str is populated
	case shared.ComputeGputype5TypeNumber:
		// computeGputype5.Number is populated
	case shared.ComputeGputype5TypeBoolean:
		// computeGputype5.Boolean is populated
}
```
