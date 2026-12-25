# SocialReview5


## Supported Types

### SocialReview1

```go
socialReview5 := shared.CreateSocialReview5SocialReview1(shared.SocialReview1{/* values here */})
```

### 

```go
socialReview5 := shared.CreateSocialReview5Str(string{/* values here */})
```

### 

```go
socialReview5 := shared.CreateSocialReview5Number(float64{/* values here */})
```

### 

```go
socialReview5 := shared.CreateSocialReview5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialReview5.Type {
	case shared.SocialReview5TypeSocialReview1:
		// socialReview5.SocialReview1 is populated
	case shared.SocialReview5TypeStr:
		// socialReview5.Str is populated
	case shared.SocialReview5TypeNumber:
		// socialReview5.Number is populated
	case shared.SocialReview5TypeBoolean:
		// socialReview5.Boolean is populated
}
```
