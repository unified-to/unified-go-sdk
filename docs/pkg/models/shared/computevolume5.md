# ComputeVolume5


## Supported Types

### ComputeVolume1

```go
computeVolume5 := shared.CreateComputeVolume5ComputeVolume1(shared.ComputeVolume1{/* values here */})
```

### 

```go
computeVolume5 := shared.CreateComputeVolume5Str(string{/* values here */})
```

### 

```go
computeVolume5 := shared.CreateComputeVolume5Number(float64{/* values here */})
```

### 

```go
computeVolume5 := shared.CreateComputeVolume5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeVolume5.Type {
	case shared.ComputeVolume5TypeComputeVolume1:
		// computeVolume5.ComputeVolume1 is populated
	case shared.ComputeVolume5TypeStr:
		// computeVolume5.Str is populated
	case shared.ComputeVolume5TypeNumber:
		// computeVolume5.Number is populated
	case shared.ComputeVolume5TypeBoolean:
		// computeVolume5.Boolean is populated
}
```
