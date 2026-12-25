# PropertyRateplanMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyRateplanMapped := shared.CreatePropertyRateplanMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyRateplanMapped := shared.CreatePropertyRateplanMappedStr(string{/* values here */})
```

### 

```go
propertyRateplanMapped := shared.CreatePropertyRateplanMappedNumber(float64{/* values here */})
```

### 

```go
propertyRateplanMapped := shared.CreatePropertyRateplanMappedBoolean(bool{/* values here */})
```

### 

```go
propertyRateplanMapped := shared.CreatePropertyRateplanMappedArrayOfPropertyRateplan5([]shared.PropertyRateplan5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyRateplanMapped.Type {
	case shared.PropertyRateplanMappedTypeMapOfAny:
		// propertyRateplanMapped.MapOfAny is populated
	case shared.PropertyRateplanMappedTypeStr:
		// propertyRateplanMapped.Str is populated
	case shared.PropertyRateplanMappedTypeNumber:
		// propertyRateplanMapped.Number is populated
	case shared.PropertyRateplanMappedTypeBoolean:
		// propertyRateplanMapped.Boolean is populated
	case shared.PropertyRateplanMappedTypeArrayOfPropertyRateplan5:
		// propertyRateplanMapped.ArrayOfPropertyRateplan5 is populated
}
```
