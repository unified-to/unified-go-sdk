# ComputeGputypeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeGputypeMapped := shared.CreateComputeGputypeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeGputypeMapped := shared.CreateComputeGputypeMappedStr(string{/* values here */})
```

### 

```go
computeGputypeMapped := shared.CreateComputeGputypeMappedNumber(float64{/* values here */})
```

### 

```go
computeGputypeMapped := shared.CreateComputeGputypeMappedBoolean(bool{/* values here */})
```

### 

```go
computeGputypeMapped := shared.CreateComputeGputypeMappedArrayOfComputeGputype5([]shared.ComputeGputype5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeGputypeMapped.Type {
	case shared.ComputeGputypeMappedTypeMapOfAny:
		// computeGputypeMapped.MapOfAny is populated
	case shared.ComputeGputypeMappedTypeStr:
		// computeGputypeMapped.Str is populated
	case shared.ComputeGputypeMappedTypeNumber:
		// computeGputypeMapped.Number is populated
	case shared.ComputeGputypeMappedTypeBoolean:
		// computeGputypeMapped.Boolean is populated
	case shared.ComputeGputypeMappedTypeArrayOfComputeGputype5:
		// computeGputypeMapped.ArrayOfComputeGputype5 is populated
}
```
