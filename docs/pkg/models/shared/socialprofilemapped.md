# SocialProfileMapped

Values from this connection's saved field mappings, keyed by the mapping's name


## Supported Types

### 

```go
socialProfileMapped := shared.CreateSocialProfileMappedMapOfAny(map[string]any{/* values here */})
```

### 

```go
socialProfileMapped := shared.CreateSocialProfileMappedStr(string{/* values here */})
```

### 

```go
socialProfileMapped := shared.CreateSocialProfileMappedNumber(float64{/* values here */})
```

### 

```go
socialProfileMapped := shared.CreateSocialProfileMappedBoolean(bool{/* values here */})
```

### 

```go
socialProfileMapped := shared.CreateSocialProfileMappedArrayOfSocialProfile5([]shared.SocialProfile5{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialProfileMapped.Type {
	case shared.SocialProfileMappedTypeMapOfAny:
		// socialProfileMapped.MapOfAny is populated
	case shared.SocialProfileMappedTypeStr:
		// socialProfileMapped.Str is populated
	case shared.SocialProfileMappedTypeNumber:
		// socialProfileMapped.Number is populated
	case shared.SocialProfileMappedTypeBoolean:
		// socialProfileMapped.Boolean is populated
	case shared.SocialProfileMappedTypeArrayOfSocialProfile5:
		// socialProfileMapped.ArrayOfSocialProfile5 is populated
}
```
