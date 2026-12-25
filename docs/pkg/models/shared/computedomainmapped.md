# ComputeDomainMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeDomainMapped := shared.CreateComputeDomainMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeDomainMapped := shared.CreateComputeDomainMappedStr(string{/* values here */})
```

### 

```go
computeDomainMapped := shared.CreateComputeDomainMappedNumber(float64{/* values here */})
```

### 

```go
computeDomainMapped := shared.CreateComputeDomainMappedBoolean(bool{/* values here */})
```

### 

```go
computeDomainMapped := shared.CreateComputeDomainMappedArrayOfComputeDomain5([]shared.ComputeDomain5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeDomainMapped.Type {
	case shared.ComputeDomainMappedTypeMapOfAny:
		// computeDomainMapped.MapOfAny is populated
	case shared.ComputeDomainMappedTypeStr:
		// computeDomainMapped.Str is populated
	case shared.ComputeDomainMappedTypeNumber:
		// computeDomainMapped.Number is populated
	case shared.ComputeDomainMappedTypeBoolean:
		// computeDomainMapped.Boolean is populated
	case shared.ComputeDomainMappedTypeArrayOfComputeDomain5:
		// computeDomainMapped.ArrayOfComputeDomain5 is populated
}
```
