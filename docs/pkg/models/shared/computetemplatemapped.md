# ComputeTemplateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeTemplateMapped := shared.CreateComputeTemplateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeTemplateMapped := shared.CreateComputeTemplateMappedStr(string{/* values here */})
```

### 

```go
computeTemplateMapped := shared.CreateComputeTemplateMappedNumber(float64{/* values here */})
```

### 

```go
computeTemplateMapped := shared.CreateComputeTemplateMappedBoolean(bool{/* values here */})
```

### 

```go
computeTemplateMapped := shared.CreateComputeTemplateMappedArrayOfComputeTemplate5([]shared.ComputeTemplate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeTemplateMapped.Type {
	case shared.ComputeTemplateMappedTypeMapOfAny:
		// computeTemplateMapped.MapOfAny is populated
	case shared.ComputeTemplateMappedTypeStr:
		// computeTemplateMapped.Str is populated
	case shared.ComputeTemplateMappedTypeNumber:
		// computeTemplateMapped.Number is populated
	case shared.ComputeTemplateMappedTypeBoolean:
		// computeTemplateMapped.Boolean is populated
	case shared.ComputeTemplateMappedTypeArrayOfComputeTemplate5:
		// computeTemplateMapped.ArrayOfComputeTemplate5 is populated
}
```
