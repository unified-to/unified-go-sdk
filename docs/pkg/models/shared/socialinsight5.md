# SocialInsight5


## Supported Types

### SocialInsight1

```go
socialInsight5 := shared.CreateSocialInsight5SocialInsight1(shared.SocialInsight1{/* values here */})
```

### 

```go
socialInsight5 := shared.CreateSocialInsight5Str(string{/* values here */})
```

### 

```go
socialInsight5 := shared.CreateSocialInsight5Number(float64{/* values here */})
```

### 

```go
socialInsight5 := shared.CreateSocialInsight5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialInsight5.Type {
	case shared.SocialInsight5TypeSocialInsight1:
		// socialInsight5.SocialInsight1 is populated
	case shared.SocialInsight5TypeStr:
		// socialInsight5.Str is populated
	case shared.SocialInsight5TypeNumber:
		// socialInsight5.Number is populated
	case shared.SocialInsight5TypeBoolean:
		// socialInsight5.Boolean is populated
}
```
