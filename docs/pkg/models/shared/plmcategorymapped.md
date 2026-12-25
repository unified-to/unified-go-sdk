# PlmCategoryMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
plmCategoryMapped := shared.CreatePlmCategoryMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
plmCategoryMapped := shared.CreatePlmCategoryMappedStr(string{/* values here */})
```

### 

```go
plmCategoryMapped := shared.CreatePlmCategoryMappedNumber(float64{/* values here */})
```

### 

```go
plmCategoryMapped := shared.CreatePlmCategoryMappedBoolean(bool{/* values here */})
```

### 

```go
plmCategoryMapped := shared.CreatePlmCategoryMappedArrayOfPlmCategory5([]shared.PlmCategory5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmCategoryMapped.Type {
	case shared.PlmCategoryMappedTypeMapOfAny:
		// plmCategoryMapped.MapOfAny is populated
	case shared.PlmCategoryMappedTypeStr:
		// plmCategoryMapped.Str is populated
	case shared.PlmCategoryMappedTypeNumber:
		// plmCategoryMapped.Number is populated
	case shared.PlmCategoryMappedTypeBoolean:
		// plmCategoryMapped.Boolean is populated
	case shared.PlmCategoryMappedTypeArrayOfPlmCategory5:
		// plmCategoryMapped.ArrayOfPlmCategory5 is populated
}
```
