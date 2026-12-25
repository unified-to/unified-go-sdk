# CommerceReviewMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
commerceReviewMapped := shared.CreateCommerceReviewMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
commerceReviewMapped := shared.CreateCommerceReviewMappedStr(string{/* values here */})
```

### 

```go
commerceReviewMapped := shared.CreateCommerceReviewMappedNumber(float64{/* values here */})
```

### 

```go
commerceReviewMapped := shared.CreateCommerceReviewMappedBoolean(bool{/* values here */})
```

### 

```go
commerceReviewMapped := shared.CreateCommerceReviewMappedArrayOfCommerceReview5([]shared.CommerceReview5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch commerceReviewMapped.Type {
	case shared.CommerceReviewMappedTypeMapOfAny:
		// commerceReviewMapped.MapOfAny is populated
	case shared.CommerceReviewMappedTypeStr:
		// commerceReviewMapped.Str is populated
	case shared.CommerceReviewMappedTypeNumber:
		// commerceReviewMapped.Number is populated
	case shared.CommerceReviewMappedTypeBoolean:
		// commerceReviewMapped.Boolean is populated
	case shared.CommerceReviewMappedTypeArrayOfCommerceReview5:
		// commerceReviewMapped.ArrayOfCommerceReview5 is populated
}
```
