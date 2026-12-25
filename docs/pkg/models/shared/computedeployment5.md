# ComputeDeployment5


## Supported Types

### ComputeDeployment1

```go
computeDeployment5 := shared.CreateComputeDeployment5ComputeDeployment1(shared.ComputeDeployment1{/* values here */})
```

### 

```go
computeDeployment5 := shared.CreateComputeDeployment5Str(string{/* values here */})
```

### 

```go
computeDeployment5 := shared.CreateComputeDeployment5Number(float64{/* values here */})
```

### 

```go
computeDeployment5 := shared.CreateComputeDeployment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeDeployment5.Type {
	case shared.ComputeDeployment5TypeComputeDeployment1:
		// computeDeployment5.ComputeDeployment1 is populated
	case shared.ComputeDeployment5TypeStr:
		// computeDeployment5.Str is populated
	case shared.ComputeDeployment5TypeNumber:
		// computeDeployment5.Number is populated
	case shared.ComputeDeployment5TypeBoolean:
		// computeDeployment5.Boolean is populated
}
```
