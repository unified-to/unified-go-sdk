# ComputeServiceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeServiceMapped := shared.CreateComputeServiceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeServiceMapped := shared.CreateComputeServiceMappedStr(string{/* values here */})
```

### 

```go
computeServiceMapped := shared.CreateComputeServiceMappedNumber(float64{/* values here */})
```

### 

```go
computeServiceMapped := shared.CreateComputeServiceMappedBoolean(bool{/* values here */})
```

### 

```go
computeServiceMapped := shared.CreateComputeServiceMappedArrayOfComputeService5([]shared.ComputeService5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeServiceMapped.Type {
	case shared.ComputeServiceMappedTypeMapOfAny:
		// computeServiceMapped.MapOfAny is populated
	case shared.ComputeServiceMappedTypeStr:
		// computeServiceMapped.Str is populated
	case shared.ComputeServiceMappedTypeNumber:
		// computeServiceMapped.Number is populated
	case shared.ComputeServiceMappedTypeBoolean:
		// computeServiceMapped.Boolean is populated
	case shared.ComputeServiceMappedTypeArrayOfComputeService5:
		// computeServiceMapped.ArrayOfComputeService5 is populated
}
```
