# SocialPostMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
socialPostMapped := shared.CreateSocialPostMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
socialPostMapped := shared.CreateSocialPostMappedStr(string{/* values here */})
```

### 

```go
socialPostMapped := shared.CreateSocialPostMappedNumber(float64{/* values here */})
```

### 

```go
socialPostMapped := shared.CreateSocialPostMappedBoolean(bool{/* values here */})
```

### 

```go
socialPostMapped := shared.CreateSocialPostMappedArrayOfSocialPost5([]shared.SocialPost5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialPostMapped.Type {
	case shared.SocialPostMappedTypeMapOfAny:
		// socialPostMapped.MapOfAny is populated
	case shared.SocialPostMappedTypeStr:
		// socialPostMapped.Str is populated
	case shared.SocialPostMappedTypeNumber:
		// socialPostMapped.Number is populated
	case shared.SocialPostMappedTypeBoolean:
		// socialPostMapped.Boolean is populated
	case shared.SocialPostMappedTypeArrayOfSocialPost5:
		// socialPostMapped.ArrayOfSocialPost5 is populated
}
```
