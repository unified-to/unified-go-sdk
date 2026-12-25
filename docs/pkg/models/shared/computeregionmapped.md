# ComputeRegionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeRegionMapped := shared.CreateComputeRegionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeRegionMapped := shared.CreateComputeRegionMappedStr(string{/* values here */})
```

### 

```go
computeRegionMapped := shared.CreateComputeRegionMappedNumber(float64{/* values here */})
```

### 

```go
computeRegionMapped := shared.CreateComputeRegionMappedBoolean(bool{/* values here */})
```

### 

```go
computeRegionMapped := shared.CreateComputeRegionMappedArrayOfComputeRegion5([]shared.ComputeRegion5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeRegionMapped.Type {
	case shared.ComputeRegionMappedTypeMapOfAny:
		// computeRegionMapped.MapOfAny is populated
	case shared.ComputeRegionMappedTypeStr:
		// computeRegionMapped.Str is populated
	case shared.ComputeRegionMappedTypeNumber:
		// computeRegionMapped.Number is populated
	case shared.ComputeRegionMappedTypeBoolean:
		// computeRegionMapped.Boolean is populated
	case shared.ComputeRegionMappedTypeArrayOfComputeRegion5:
		// computeRegionMapped.ArrayOfComputeRegion5 is populated
}
```
