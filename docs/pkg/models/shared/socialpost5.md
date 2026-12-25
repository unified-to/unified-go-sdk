# SocialPost5


## Supported Types

### SocialPost1

```go
socialPost5 := shared.CreateSocialPost5SocialPost1(shared.SocialPost1{/* values here */})
```

### 

```go
socialPost5 := shared.CreateSocialPost5Str(string{/* values here */})
```

### 

```go
socialPost5 := shared.CreateSocialPost5Number(float64{/* values here */})
```

### 

```go
socialPost5 := shared.CreateSocialPost5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialPost5.Type {
	case shared.SocialPost5TypeSocialPost1:
		// socialPost5.SocialPost1 is populated
	case shared.SocialPost5TypeStr:
		// socialPost5.Str is populated
	case shared.SocialPost5TypeNumber:
		// socialPost5.Number is populated
	case shared.SocialPost5TypeBoolean:
		// socialPost5.Boolean is populated
}
```
