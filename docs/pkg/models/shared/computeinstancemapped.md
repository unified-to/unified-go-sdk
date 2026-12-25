# ComputeInstanceMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeInstanceMapped := shared.CreateComputeInstanceMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeInstanceMapped := shared.CreateComputeInstanceMappedStr(string{/* values here */})
```

### 

```go
computeInstanceMapped := shared.CreateComputeInstanceMappedNumber(float64{/* values here */})
```

### 

```go
computeInstanceMapped := shared.CreateComputeInstanceMappedBoolean(bool{/* values here */})
```

### 

```go
computeInstanceMapped := shared.CreateComputeInstanceMappedArrayOfComputeInstance5([]shared.ComputeInstance5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeInstanceMapped.Type {
	case shared.ComputeInstanceMappedTypeMapOfAny:
		// computeInstanceMapped.MapOfAny is populated
	case shared.ComputeInstanceMappedTypeStr:
		// computeInstanceMapped.Str is populated
	case shared.ComputeInstanceMappedTypeNumber:
		// computeInstanceMapped.Number is populated
	case shared.ComputeInstanceMappedTypeBoolean:
		// computeInstanceMapped.Boolean is populated
	case shared.ComputeInstanceMappedTypeArrayOfComputeInstance5:
		// computeInstanceMapped.ArrayOfComputeInstance5 is populated
}
```
