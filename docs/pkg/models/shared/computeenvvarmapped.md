# ComputeEnvvarMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeEnvvarMapped := shared.CreateComputeEnvvarMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeEnvvarMapped := shared.CreateComputeEnvvarMappedStr(string{/* values here */})
```

### 

```go
computeEnvvarMapped := shared.CreateComputeEnvvarMappedNumber(float64{/* values here */})
```

### 

```go
computeEnvvarMapped := shared.CreateComputeEnvvarMappedBoolean(bool{/* values here */})
```

### 

```go
computeEnvvarMapped := shared.CreateComputeEnvvarMappedArrayOfComputeEnvvar5([]shared.ComputeEnvvar5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeEnvvarMapped.Type {
	case shared.ComputeEnvvarMappedTypeMapOfAny:
		// computeEnvvarMapped.MapOfAny is populated
	case shared.ComputeEnvvarMappedTypeStr:
		// computeEnvvarMapped.Str is populated
	case shared.ComputeEnvvarMappedTypeNumber:
		// computeEnvvarMapped.Number is populated
	case shared.ComputeEnvvarMappedTypeBoolean:
		// computeEnvvarMapped.Boolean is populated
	case shared.ComputeEnvvarMappedTypeArrayOfComputeEnvvar5:
		// computeEnvvarMapped.ArrayOfComputeEnvvar5 is populated
}
```
