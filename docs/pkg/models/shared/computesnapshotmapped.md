# ComputeSnapshotMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
computeSnapshotMapped := shared.CreateComputeSnapshotMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
computeSnapshotMapped := shared.CreateComputeSnapshotMappedStr(string{/* values here */})
```

### 

```go
computeSnapshotMapped := shared.CreateComputeSnapshotMappedNumber(float64{/* values here */})
```

### 

```go
computeSnapshotMapped := shared.CreateComputeSnapshotMappedBoolean(bool{/* values here */})
```

### 

```go
computeSnapshotMapped := shared.CreateComputeSnapshotMappedArrayOfComputeSnapshot5([]shared.ComputeSnapshot5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch computeSnapshotMapped.Type {
	case shared.ComputeSnapshotMappedTypeMapOfAny:
		// computeSnapshotMapped.MapOfAny is populated
	case shared.ComputeSnapshotMappedTypeStr:
		// computeSnapshotMapped.Str is populated
	case shared.ComputeSnapshotMappedTypeNumber:
		// computeSnapshotMapped.Number is populated
	case shared.ComputeSnapshotMappedTypeBoolean:
		// computeSnapshotMapped.Boolean is populated
	case shared.ComputeSnapshotMappedTypeArrayOfComputeSnapshot5:
		// computeSnapshotMapped.ArrayOfComputeSnapshot5 is populated
}
```
