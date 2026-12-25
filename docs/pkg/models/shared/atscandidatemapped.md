# AtsCandidateMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
atsCandidateMapped := shared.CreateAtsCandidateMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
atsCandidateMapped := shared.CreateAtsCandidateMappedStr(string{/* values here */})
```

### 

```go
atsCandidateMapped := shared.CreateAtsCandidateMappedNumber(float64{/* values here */})
```

### 

```go
atsCandidateMapped := shared.CreateAtsCandidateMappedBoolean(bool{/* values here */})
```

### 

```go
atsCandidateMapped := shared.CreateAtsCandidateMappedArrayOfAtsCandidate5([]shared.AtsCandidate5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch atsCandidateMapped.Type {
	case shared.AtsCandidateMappedTypeMapOfAny:
		// atsCandidateMapped.MapOfAny is populated
	case shared.AtsCandidateMappedTypeStr:
		// atsCandidateMapped.Str is populated
	case shared.AtsCandidateMappedTypeNumber:
		// atsCandidateMapped.Number is populated
	case shared.AtsCandidateMappedTypeBoolean:
		// atsCandidateMapped.Boolean is populated
	case shared.AtsCandidateMappedTypeArrayOfAtsCandidate5:
		// atsCandidateMapped.ArrayOfAtsCandidate5 is populated
}
```
