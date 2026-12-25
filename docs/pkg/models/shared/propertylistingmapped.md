# PropertyListingMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyListingMapped := shared.CreatePropertyListingMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyListingMapped := shared.CreatePropertyListingMappedStr(string{/* values here */})
```

### 

```go
propertyListingMapped := shared.CreatePropertyListingMappedNumber(float64{/* values here */})
```

### 

```go
propertyListingMapped := shared.CreatePropertyListingMappedBoolean(bool{/* values here */})
```

### 

```go
propertyListingMapped := shared.CreatePropertyListingMappedArrayOfPropertyListing5([]shared.PropertyListing5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyListingMapped.Type {
	case shared.PropertyListingMappedTypeMapOfAny:
		// propertyListingMapped.MapOfAny is populated
	case shared.PropertyListingMappedTypeStr:
		// propertyListingMapped.Str is populated
	case shared.PropertyListingMappedTypeNumber:
		// propertyListingMapped.Number is populated
	case shared.PropertyListingMappedTypeBoolean:
		// propertyListingMapped.Boolean is populated
	case shared.PropertyListingMappedTypeArrayOfPropertyListing5:
		// propertyListingMapped.ArrayOfPropertyListing5 is populated
}
```
