# PropertyResidentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyResidentMapped := shared.CreatePropertyResidentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyResidentMapped := shared.CreatePropertyResidentMappedStr(string{/* values here */})
```

### 

```go
propertyResidentMapped := shared.CreatePropertyResidentMappedNumber(float64{/* values here */})
```

### 

```go
propertyResidentMapped := shared.CreatePropertyResidentMappedBoolean(bool{/* values here */})
```

### 

```go
propertyResidentMapped := shared.CreatePropertyResidentMappedArrayOfPropertyResident5([]shared.PropertyResident5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyResidentMapped.Type {
	case shared.PropertyResidentMappedTypeMapOfAny:
		// propertyResidentMapped.MapOfAny is populated
	case shared.PropertyResidentMappedTypeStr:
		// propertyResidentMapped.Str is populated
	case shared.PropertyResidentMappedTypeNumber:
		// propertyResidentMapped.Number is populated
	case shared.PropertyResidentMappedTypeBoolean:
		// propertyResidentMapped.Boolean is populated
	case shared.PropertyResidentMappedTypeArrayOfPropertyResident5:
		// propertyResidentMapped.ArrayOfPropertyResident5 is populated
}
```
