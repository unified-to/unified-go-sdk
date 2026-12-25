# PropertyReviewMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
propertyReviewMapped := shared.CreatePropertyReviewMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
propertyReviewMapped := shared.CreatePropertyReviewMappedStr(string{/* values here */})
```

### 

```go
propertyReviewMapped := shared.CreatePropertyReviewMappedNumber(float64{/* values here */})
```

### 

```go
propertyReviewMapped := shared.CreatePropertyReviewMappedBoolean(bool{/* values here */})
```

### 

```go
propertyReviewMapped := shared.CreatePropertyReviewMappedArrayOfPropertyReview5([]shared.PropertyReview5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyReviewMapped.Type {
	case shared.PropertyReviewMappedTypeMapOfAny:
		// propertyReviewMapped.MapOfAny is populated
	case shared.PropertyReviewMappedTypeStr:
		// propertyReviewMapped.Str is populated
	case shared.PropertyReviewMappedTypeNumber:
		// propertyReviewMapped.Number is populated
	case shared.PropertyReviewMappedTypeBoolean:
		// propertyReviewMapped.Boolean is populated
	case shared.PropertyReviewMappedTypeArrayOfPropertyReview5:
		// propertyReviewMapped.ArrayOfPropertyReview5 is populated
}
```
