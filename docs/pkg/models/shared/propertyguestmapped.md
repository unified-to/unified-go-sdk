# PropertyGuestMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyGuestMapped := shared.CreatePropertyGuestMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyGuestMapped := shared.CreatePropertyGuestMappedStr(string{/* values here */})
```

### 

```go
propertyGuestMapped := shared.CreatePropertyGuestMappedNumber(float64{/* values here */})
```

### 

```go
propertyGuestMapped := shared.CreatePropertyGuestMappedBoolean(bool{/* values here */})
```

### 

```go
propertyGuestMapped := shared.CreatePropertyGuestMappedArrayOfPropertyGuest5([]shared.PropertyGuest5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyGuestMapped.Type {
	case shared.PropertyGuestMappedTypeMapOfAny:
		// propertyGuestMapped.MapOfAny is populated
	case shared.PropertyGuestMappedTypeStr:
		// propertyGuestMapped.Str is populated
	case shared.PropertyGuestMappedTypeNumber:
		// propertyGuestMapped.Number is populated
	case shared.PropertyGuestMappedTypeBoolean:
		// propertyGuestMapped.Boolean is populated
	case shared.PropertyGuestMappedTypeArrayOfPropertyGuest5:
		// propertyGuestMapped.ArrayOfPropertyGuest5 is populated
}
```
