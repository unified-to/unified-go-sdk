# PlmPartMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
plmPartMapped := shared.CreatePlmPartMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
plmPartMapped := shared.CreatePlmPartMappedStr(string{/* values here */})
```

### 

```go
plmPartMapped := shared.CreatePlmPartMappedNumber(float64{/* values here */})
```

### 

```go
plmPartMapped := shared.CreatePlmPartMappedBoolean(bool{/* values here */})
```

### 

```go
plmPartMapped := shared.CreatePlmPartMappedArrayOfPlmPart5([]shared.PlmPart5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmPartMapped.Type {
	case shared.PlmPartMappedTypeMapOfAny:
		// plmPartMapped.MapOfAny is populated
	case shared.PlmPartMappedTypeStr:
		// plmPartMapped.Str is populated
	case shared.PlmPartMappedTypeNumber:
		// plmPartMapped.Number is populated
	case shared.PlmPartMappedTypeBoolean:
		// plmPartMapped.Boolean is populated
	case shared.PlmPartMappedTypeArrayOfPlmPart5:
		// plmPartMapped.ArrayOfPlmPart5 is populated
}
```
