# PropertyUnitMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyUnitMapped := shared.CreatePropertyUnitMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyUnitMapped := shared.CreatePropertyUnitMappedStr(string{/* values here */})
```

### 

```go
propertyUnitMapped := shared.CreatePropertyUnitMappedNumber(float64{/* values here */})
```

### 

```go
propertyUnitMapped := shared.CreatePropertyUnitMappedBoolean(bool{/* values here */})
```

### 

```go
propertyUnitMapped := shared.CreatePropertyUnitMappedArrayOfPropertyUnit5([]shared.PropertyUnit5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyUnitMapped.Type {
	case shared.PropertyUnitMappedTypeMapOfAny:
		// propertyUnitMapped.MapOfAny is populated
	case shared.PropertyUnitMappedTypeStr:
		// propertyUnitMapped.Str is populated
	case shared.PropertyUnitMappedTypeNumber:
		// propertyUnitMapped.Number is populated
	case shared.PropertyUnitMappedTypeBoolean:
		// propertyUnitMapped.Boolean is populated
	case shared.PropertyUnitMappedTypeArrayOfPropertyUnit5:
		// propertyUnitMapped.ArrayOfPropertyUnit5 is populated
}
```
