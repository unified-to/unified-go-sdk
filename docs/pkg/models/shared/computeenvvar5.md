# ComputeEnvvar5


## Supported Types

### ComputeEnvvar1

```go
computeEnvvar5 := shared.CreateComputeEnvvar5ComputeEnvvar1(shared.ComputeEnvvar1{/* values here */})
```

### 

```go
computeEnvvar5 := shared.CreateComputeEnvvar5Str(string{/* values here */})
```

### 

```go
computeEnvvar5 := shared.CreateComputeEnvvar5Number(float64{/* values here */})
```

### 

```go
computeEnvvar5 := shared.CreateComputeEnvvar5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeEnvvar5.Type {
	case shared.ComputeEnvvar5TypeComputeEnvvar1:
		// computeEnvvar5.ComputeEnvvar1 is populated
	case shared.ComputeEnvvar5TypeStr:
		// computeEnvvar5.Str is populated
	case shared.ComputeEnvvar5TypeNumber:
		// computeEnvvar5.Number is populated
	case shared.ComputeEnvvar5TypeBoolean:
		// computeEnvvar5.Boolean is populated
}
```
