# PropertyWorkorderMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyWorkorderMapped := shared.CreatePropertyWorkorderMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyWorkorderMapped := shared.CreatePropertyWorkorderMappedStr(string{/* values here */})
```

### 

```go
propertyWorkorderMapped := shared.CreatePropertyWorkorderMappedNumber(float64{/* values here */})
```

### 

```go
propertyWorkorderMapped := shared.CreatePropertyWorkorderMappedBoolean(bool{/* values here */})
```

### 

```go
propertyWorkorderMapped := shared.CreatePropertyWorkorderMappedArrayOfPropertyWorkorder5([]shared.PropertyWorkorder5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyWorkorderMapped.Type {
	case shared.PropertyWorkorderMappedTypeMapOfAny:
		// propertyWorkorderMapped.MapOfAny is populated
	case shared.PropertyWorkorderMappedTypeStr:
		// propertyWorkorderMapped.Str is populated
	case shared.PropertyWorkorderMappedTypeNumber:
		// propertyWorkorderMapped.Number is populated
	case shared.PropertyWorkorderMappedTypeBoolean:
		// propertyWorkorderMapped.Boolean is populated
	case shared.PropertyWorkorderMappedTypeArrayOfPropertyWorkorder5:
		// propertyWorkorderMapped.ArrayOfPropertyWorkorder5 is populated
}
```
