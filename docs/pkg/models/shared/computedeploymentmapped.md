# ComputeDeploymentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeDeploymentMapped := shared.CreateComputeDeploymentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeDeploymentMapped := shared.CreateComputeDeploymentMappedStr(string{/* values here */})
```

### 

```go
computeDeploymentMapped := shared.CreateComputeDeploymentMappedNumber(float64{/* values here */})
```

### 

```go
computeDeploymentMapped := shared.CreateComputeDeploymentMappedBoolean(bool{/* values here */})
```

### 

```go
computeDeploymentMapped := shared.CreateComputeDeploymentMappedArrayOfComputeDeployment5([]shared.ComputeDeployment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeDeploymentMapped.Type {
	case shared.ComputeDeploymentMappedTypeMapOfAny:
		// computeDeploymentMapped.MapOfAny is populated
	case shared.ComputeDeploymentMappedTypeStr:
		// computeDeploymentMapped.Str is populated
	case shared.ComputeDeploymentMappedTypeNumber:
		// computeDeploymentMapped.Number is populated
	case shared.ComputeDeploymentMappedTypeBoolean:
		// computeDeploymentMapped.Boolean is populated
	case shared.ComputeDeploymentMappedTypeArrayOfComputeDeployment5:
		// computeDeploymentMapped.ArrayOfComputeDeployment5 is populated
}
```
