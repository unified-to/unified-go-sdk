# SocialInsightMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
socialInsightMapped := shared.CreateSocialInsightMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
socialInsightMapped := shared.CreateSocialInsightMappedStr(string{/* values here */})
```

### 

```go
socialInsightMapped := shared.CreateSocialInsightMappedNumber(float64{/* values here */})
```

### 

```go
socialInsightMapped := shared.CreateSocialInsightMappedBoolean(bool{/* values here */})
```

### 

```go
socialInsightMapped := shared.CreateSocialInsightMappedArrayOfSocialInsight5([]shared.SocialInsight5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialInsightMapped.Type {
	case shared.SocialInsightMappedTypeMapOfAny:
		// socialInsightMapped.MapOfAny is populated
	case shared.SocialInsightMappedTypeStr:
		// socialInsightMapped.Str is populated
	case shared.SocialInsightMappedTypeNumber:
		// socialInsightMapped.Number is populated
	case shared.SocialInsightMappedTypeBoolean:
		// socialInsightMapped.Boolean is populated
	case shared.SocialInsightMappedTypeArrayOfSocialInsight5:
		// socialInsightMapped.ArrayOfSocialInsight5 is populated
}
```
