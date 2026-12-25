# PlmChangeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
plmChangeMapped := shared.CreatePlmChangeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
plmChangeMapped := shared.CreatePlmChangeMappedStr(string{/* values here */})
```

### 

```go
plmChangeMapped := shared.CreatePlmChangeMappedNumber(float64{/* values here */})
```

### 

```go
plmChangeMapped := shared.CreatePlmChangeMappedBoolean(bool{/* values here */})
```

### 

```go
plmChangeMapped := shared.CreatePlmChangeMappedArrayOfPlmChange5([]shared.PlmChange5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch plmChangeMapped.Type {
	case shared.PlmChangeMappedTypeMapOfAny:
		// plmChangeMapped.MapOfAny is populated
	case shared.PlmChangeMappedTypeStr:
		// plmChangeMapped.Str is populated
	case shared.PlmChangeMappedTypeNumber:
		// plmChangeMapped.Number is populated
	case shared.PlmChangeMappedTypeBoolean:
		// plmChangeMapped.Boolean is populated
	case shared.PlmChangeMappedTypeArrayOfPlmChange5:
		// plmChangeMapped.ArrayOfPlmChange5 is populated
}
```
