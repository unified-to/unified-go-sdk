# SocialReviewMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
socialReviewMapped := shared.CreateSocialReviewMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
socialReviewMapped := shared.CreateSocialReviewMappedStr(string{/* values here */})
```

### 

```go
socialReviewMapped := shared.CreateSocialReviewMappedNumber(float64{/* values here */})
```

### 

```go
socialReviewMapped := shared.CreateSocialReviewMappedBoolean(bool{/* values here */})
```

### 

```go
socialReviewMapped := shared.CreateSocialReviewMappedArrayOfSocialReview5([]shared.SocialReview5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialReviewMapped.Type {
	case shared.SocialReviewMappedTypeMapOfAny:
		// socialReviewMapped.MapOfAny is populated
	case shared.SocialReviewMappedTypeStr:
		// socialReviewMapped.Str is populated
	case shared.SocialReviewMappedTypeNumber:
		// socialReviewMapped.Number is populated
	case shared.SocialReviewMappedTypeBoolean:
		// socialReviewMapped.Boolean is populated
	case shared.SocialReviewMappedTypeArrayOfSocialReview5:
		// socialReviewMapped.ArrayOfSocialReview5 is populated
}
```
