# ComputeInstance5


## Supported Types

### ComputeInstance1

```go
computeInstance5 := shared.CreateComputeInstance5ComputeInstance1(shared.ComputeInstance1{/* values here */})
```

### 

```go
computeInstance5 := shared.CreateComputeInstance5Str(string{/* values here */})
```

### 

```go
computeInstance5 := shared.CreateComputeInstance5Number(float64{/* values here */})
```

### 

```go
computeInstance5 := shared.CreateComputeInstance5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeInstance5.Type {
	case shared.ComputeInstance5TypeComputeInstance1:
		// computeInstance5.ComputeInstance1 is populated
	case shared.ComputeInstance5TypeStr:
		// computeInstance5.Str is populated
	case shared.ComputeInstance5TypeNumber:
		// computeInstance5.Number is populated
	case shared.ComputeInstance5TypeBoolean:
		// computeInstance5.Boolean is populated
}
```
