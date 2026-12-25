# PropertyProspectMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyProspectMapped := shared.CreatePropertyProspectMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyProspectMapped := shared.CreatePropertyProspectMappedStr(string{/* values here */})
```

### 

```go
propertyProspectMapped := shared.CreatePropertyProspectMappedNumber(float64{/* values here */})
```

### 

```go
propertyProspectMapped := shared.CreatePropertyProspectMappedBoolean(bool{/* values here */})
```

### 

```go
propertyProspectMapped := shared.CreatePropertyProspectMappedArrayOfPropertyProspect5([]shared.PropertyProspect5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyProspectMapped.Type {
	case shared.PropertyProspectMappedTypeMapOfAny:
		// propertyProspectMapped.MapOfAny is populated
	case shared.PropertyProspectMappedTypeStr:
		// propertyProspectMapped.Str is populated
	case shared.PropertyProspectMappedTypeNumber:
		// propertyProspectMapped.Number is populated
	case shared.PropertyProspectMappedTypeBoolean:
		// propertyProspectMapped.Boolean is populated
	case shared.PropertyProspectMappedTypeArrayOfPropertyProspect5:
		// propertyProspectMapped.ArrayOfPropertyProspect5 is populated
}
```
