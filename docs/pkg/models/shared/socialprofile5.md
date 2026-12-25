# SocialProfile5


## Supported Types

### SocialProfile1

```go
socialProfile5 := shared.CreateSocialProfile5SocialProfile1(shared.SocialProfile1{/* values here */})
```

### 

```go
socialProfile5 := shared.CreateSocialProfile5Str(string{/* values here */})
```

### 

```go
socialProfile5 := shared.CreateSocialProfile5Number(float64{/* values here */})
```

### 

```go
socialProfile5 := shared.CreateSocialProfile5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch socialProfile5.Type {
	case shared.SocialProfile5TypeSocialProfile1:
		// socialProfile5.SocialProfile1 is populated
	case shared.SocialProfile5TypeStr:
		// socialProfile5.Str is populated
	case shared.SocialProfile5TypeNumber:
		// socialProfile5.Number is populated
	case shared.SocialProfile5TypeBoolean:
		// socialProfile5.Boolean is populated
}
```
