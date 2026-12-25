# RepoBranchMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
repoBranchMapped := shared.CreateRepoBranchMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
repoBranchMapped := shared.CreateRepoBranchMappedStr(string{/* values here */})
```

### 

```go
repoBranchMapped := shared.CreateRepoBranchMappedNumber(float64{/* values here */})
```

### 

```go
repoBranchMapped := shared.CreateRepoBranchMappedBoolean(bool{/* values here */})
```

### 

```go
repoBranchMapped := shared.CreateRepoBranchMappedArrayOfRepoBranch5([]shared.RepoBranch5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch repoBranchMapped.Type {
	case shared.RepoBranchMappedTypeMapOfAny:
		// repoBranchMapped.MapOfAny is populated
	case shared.RepoBranchMappedTypeStr:
		// repoBranchMapped.Str is populated
	case shared.RepoBranchMappedTypeNumber:
		// repoBranchMapped.Number is populated
	case shared.RepoBranchMappedTypeBoolean:
		// repoBranchMapped.Boolean is populated
	case shared.RepoBranchMappedTypeArrayOfRepoBranch5:
		// repoBranchMapped.ArrayOfRepoBranch5 is populated
}
```
