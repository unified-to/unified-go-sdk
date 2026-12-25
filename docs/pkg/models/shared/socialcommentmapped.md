# SocialCommentMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
socialCommentMapped := shared.CreateSocialCommentMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
socialCommentMapped := shared.CreateSocialCommentMappedStr(string{/* values here */})
```

### 

```go
socialCommentMapped := shared.CreateSocialCommentMappedNumber(float64{/* values here */})
```

### 

```go
socialCommentMapped := shared.CreateSocialCommentMappedBoolean(bool{/* values here */})
```

### 

```go
socialCommentMapped := shared.CreateSocialCommentMappedArrayOfSocialComment5([]shared.SocialComment5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialCommentMapped.Type {
	case shared.SocialCommentMappedTypeMapOfAny:
		// socialCommentMapped.MapOfAny is populated
	case shared.SocialCommentMappedTypeStr:
		// socialCommentMapped.Str is populated
	case shared.SocialCommentMappedTypeNumber:
		// socialCommentMapped.Number is populated
	case shared.SocialCommentMappedTypeBoolean:
		// socialCommentMapped.Boolean is populated
	case shared.SocialCommentMappedTypeArrayOfSocialComment5:
		// socialCommentMapped.ArrayOfSocialComment5 is populated
}
```
