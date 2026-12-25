# ComputeKeyMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeKeyMapped := shared.CreateComputeKeyMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeKeyMapped := shared.CreateComputeKeyMappedStr(string{/* values here */})
```

### 

```go
computeKeyMapped := shared.CreateComputeKeyMappedNumber(float64{/* values here */})
```

### 

```go
computeKeyMapped := shared.CreateComputeKeyMappedBoolean(bool{/* values here */})
```

### 

```go
computeKeyMapped := shared.CreateComputeKeyMappedArrayOfComputeKey5([]shared.ComputeKey5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeKeyMapped.Type {
	case shared.ComputeKeyMappedTypeMapOfAny:
		// computeKeyMapped.MapOfAny is populated
	case shared.ComputeKeyMappedTypeStr:
		// computeKeyMapped.Str is populated
	case shared.ComputeKeyMappedTypeNumber:
		// computeKeyMapped.Number is populated
	case shared.ComputeKeyMappedTypeBoolean:
		// computeKeyMapped.Boolean is populated
	case shared.ComputeKeyMappedTypeArrayOfComputeKey5:
		// computeKeyMapped.ArrayOfComputeKey5 is populated
}
```
