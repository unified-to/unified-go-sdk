# PropertyBuildingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyBuildingMapped := shared.CreatePropertyBuildingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyBuildingMapped := shared.CreatePropertyBuildingMappedStr(string{/* values here */})
```

### 

```go
propertyBuildingMapped := shared.CreatePropertyBuildingMappedNumber(float64{/* values here */})
```

### 

```go
propertyBuildingMapped := shared.CreatePropertyBuildingMappedBoolean(bool{/* values here */})
```

### 

```go
propertyBuildingMapped := shared.CreatePropertyBuildingMappedArrayOfPropertyBuilding5([]shared.PropertyBuilding5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyBuildingMapped.Type {
	case shared.PropertyBuildingMappedTypeMapOfAny:
		// propertyBuildingMapped.MapOfAny is populated
	case shared.PropertyBuildingMappedTypeStr:
		// propertyBuildingMapped.Str is populated
	case shared.PropertyBuildingMappedTypeNumber:
		// propertyBuildingMapped.Number is populated
	case shared.PropertyBuildingMappedTypeBoolean:
		// propertyBuildingMapped.Boolean is populated
	case shared.PropertyBuildingMappedTypeArrayOfPropertyBuilding5:
		// propertyBuildingMapped.ArrayOfPropertyBuilding5 is populated
}
```
