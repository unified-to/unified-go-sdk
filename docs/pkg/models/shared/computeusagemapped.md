# ComputeUsageMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeUsageMapped := shared.CreateComputeUsageMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeUsageMapped := shared.CreateComputeUsageMappedStr(string{/* values here */})
```

### 

```go
computeUsageMapped := shared.CreateComputeUsageMappedNumber(float64{/* values here */})
```

### 

```go
computeUsageMapped := shared.CreateComputeUsageMappedBoolean(bool{/* values here */})
```

### 

```go
computeUsageMapped := shared.CreateComputeUsageMappedArrayOfComputeUsage5([]shared.ComputeUsage5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeUsageMapped.Type {
	case shared.ComputeUsageMappedTypeMapOfAny:
		// computeUsageMapped.MapOfAny is populated
	case shared.ComputeUsageMappedTypeStr:
		// computeUsageMapped.Str is populated
	case shared.ComputeUsageMappedTypeNumber:
		// computeUsageMapped.Number is populated
	case shared.ComputeUsageMappedTypeBoolean:
		// computeUsageMapped.Boolean is populated
	case shared.ComputeUsageMappedTypeArrayOfComputeUsage5:
		// computeUsageMapped.ArrayOfComputeUsage5 is populated
}
```
