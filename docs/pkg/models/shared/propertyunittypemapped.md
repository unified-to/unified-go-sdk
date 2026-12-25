# PropertyUnittypeMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyUnittypeMapped := shared.CreatePropertyUnittypeMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyUnittypeMapped := shared.CreatePropertyUnittypeMappedStr(string{/* values here */})
```

### 

```go
propertyUnittypeMapped := shared.CreatePropertyUnittypeMappedNumber(float64{/* values here */})
```

### 

```go
propertyUnittypeMapped := shared.CreatePropertyUnittypeMappedBoolean(bool{/* values here */})
```

### 

```go
propertyUnittypeMapped := shared.CreatePropertyUnittypeMappedArrayOfPropertyUnittype5([]shared.PropertyUnittype5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyUnittypeMapped.Type {
	case shared.PropertyUnittypeMappedTypeMapOfAny:
		// propertyUnittypeMapped.MapOfAny is populated
	case shared.PropertyUnittypeMappedTypeStr:
		// propertyUnittypeMapped.Str is populated
	case shared.PropertyUnittypeMappedTypeNumber:
		// propertyUnittypeMapped.Number is populated
	case shared.PropertyUnittypeMappedTypeBoolean:
		// propertyUnittypeMapped.Boolean is populated
	case shared.PropertyUnittypeMappedTypeArrayOfPropertyUnittype5:
		// propertyUnittypeMapped.ArrayOfPropertyUnittype5 is populated
}
```
