# SocialComment5


## Supported Types

### SocialComment1

```go
socialComment5 := shared.CreateSocialComment5SocialComment1(shared.SocialComment1{/* values here */})
```

### 

```go
socialComment5 := shared.CreateSocialComment5Str(string{/* values here */})
```

### 

```go
socialComment5 := shared.CreateSocialComment5Number(float64{/* values here */})
```

### 

```go
socialComment5 := shared.CreateSocialComment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialComment5.Type {
	case shared.SocialComment5TypeSocialComment1:
		// socialComment5.SocialComment1 is populated
	case shared.SocialComment5TypeStr:
		// socialComment5.Str is populated
	case shared.SocialComment5TypeNumber:
		// socialComment5.Number is populated
	case shared.SocialComment5TypeBoolean:
		// socialComment5.Boolean is populated
}
```
