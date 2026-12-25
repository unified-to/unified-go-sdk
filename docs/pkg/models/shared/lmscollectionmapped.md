# LmsCollectionMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
lmsCollectionMapped := shared.CreateLmsCollectionMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
lmsCollectionMapped := shared.CreateLmsCollectionMappedStr(string{/* values here */})
```

### 

```go
lmsCollectionMapped := shared.CreateLmsCollectionMappedNumber(float64{/* values here */})
```

### 

```go
lmsCollectionMapped := shared.CreateLmsCollectionMappedBoolean(bool{/* values here */})
```

### 

```go
lmsCollectionMapped := shared.CreateLmsCollectionMappedArrayOfLmsCollection5([]shared.LmsCollection5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsCollectionMapped.Type {
	case shared.LmsCollectionMappedTypeMapOfAny:
		// lmsCollectionMapped.MapOfAny is populated
	case shared.LmsCollectionMappedTypeStr:
		// lmsCollectionMapped.Str is populated
	case shared.LmsCollectionMappedTypeNumber:
		// lmsCollectionMapped.Number is populated
	case shared.LmsCollectionMappedTypeBoolean:
		// lmsCollectionMapped.Boolean is populated
	case shared.LmsCollectionMappedTypeArrayOfLmsCollection5:
		// lmsCollectionMapped.ArrayOfLmsCollection5 is populated
}
```
