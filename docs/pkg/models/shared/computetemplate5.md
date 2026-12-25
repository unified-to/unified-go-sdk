# ComputeTemplate5


## Supported Types

### ComputeTemplate1

```go
computeTemplate5 := shared.CreateComputeTemplate5ComputeTemplate1(shared.ComputeTemplate1{/* values here */})
```

### 

```go
computeTemplate5 := shared.CreateComputeTemplate5Str(string{/* values here */})
```

### 

```go
computeTemplate5 := shared.CreateComputeTemplate5Number(float64{/* values here */})
```

### 

```go
computeTemplate5 := shared.CreateComputeTemplate5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeTemplate5.Type {
	case shared.ComputeTemplate5TypeComputeTemplate1:
		// computeTemplate5.ComputeTemplate1 is populated
	case shared.ComputeTemplate5TypeStr:
		// computeTemplate5.Str is populated
	case shared.ComputeTemplate5TypeNumber:
		// computeTemplate5.Number is populated
	case shared.ComputeTemplate5TypeBoolean:
		// computeTemplate5.Boolean is populated
}
```
