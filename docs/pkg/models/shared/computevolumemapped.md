# ComputeVolumeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeVolumeMapped := shared.CreateComputeVolumeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeVolumeMapped := shared.CreateComputeVolumeMappedStr(string{/* values here */})
```

### 

```go
computeVolumeMapped := shared.CreateComputeVolumeMappedNumber(float64{/* values here */})
```

### 

```go
computeVolumeMapped := shared.CreateComputeVolumeMappedBoolean(bool{/* values here */})
```

### 

```go
computeVolumeMapped := shared.CreateComputeVolumeMappedArrayOfComputeVolume5([]shared.ComputeVolume5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeVolumeMapped.Type {
	case shared.ComputeVolumeMappedTypeMapOfAny:
		// computeVolumeMapped.MapOfAny is populated
	case shared.ComputeVolumeMappedTypeStr:
		// computeVolumeMapped.Str is populated
	case shared.ComputeVolumeMappedTypeNumber:
		// computeVolumeMapped.Number is populated
	case shared.ComputeVolumeMappedTypeBoolean:
		// computeVolumeMapped.Boolean is populated
	case shared.ComputeVolumeMappedTypeArrayOfComputeVolume5:
		// computeVolumeMapped.ArrayOfComputeVolume5 is populated
}
```
