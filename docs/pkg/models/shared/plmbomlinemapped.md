# PlmBomlineMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
plmBomlineMapped := shared.CreatePlmBomlineMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
plmBomlineMapped := shared.CreatePlmBomlineMappedStr(string{/* values here */})
```

### 

```go
plmBomlineMapped := shared.CreatePlmBomlineMappedNumber(float64{/* values here */})
```

### 

```go
plmBomlineMapped := shared.CreatePlmBomlineMappedBoolean(bool{/* values here */})
```

### 

```go
plmBomlineMapped := shared.CreatePlmBomlineMappedArrayOfPlmBomline5([]shared.PlmBomline5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmBomlineMapped.Type {
	case shared.PlmBomlineMappedTypeMapOfAny:
		// plmBomlineMapped.MapOfAny is populated
	case shared.PlmBomlineMappedTypeStr:
		// plmBomlineMapped.Str is populated
	case shared.PlmBomlineMappedTypeNumber:
		// plmBomlineMapped.Number is populated
	case shared.PlmBomlineMappedTypeBoolean:
		// plmBomlineMapped.Boolean is populated
	case shared.PlmBomlineMappedTypeArrayOfPlmBomline5:
		// plmBomlineMapped.ArrayOfPlmBomline5 is populated
}
```
