# ComputeRegion5


## Supported Types

### ComputeRegion1

```go
computeRegion5 := shared.CreateComputeRegion5ComputeRegion1(shared.ComputeRegion1{/* values here */})
```

### 

```go
computeRegion5 := shared.CreateComputeRegion5Str(string{/* values here */})
```

### 

```go
computeRegion5 := shared.CreateComputeRegion5Number(float64{/* values here */})
```

### 

```go
computeRegion5 := shared.CreateComputeRegion5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeRegion5.Type {
	case shared.ComputeRegion5TypeComputeRegion1:
		// computeRegion5.ComputeRegion1 is populated
	case shared.ComputeRegion5TypeStr:
		// computeRegion5.Str is populated
	case shared.ComputeRegion5TypeNumber:
		// computeRegion5.Number is populated
	case shared.ComputeRegion5TypeBoolean:
		// computeRegion5.Boolean is populated
}
```
