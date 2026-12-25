# LmsContent5


## Supported Types

### LmsContent1

```go
lmsContent5 := shared.CreateLmsContent5LmsContent1(shared.LmsContent1{/* values here */})
```

### 

```go
lmsContent5 := shared.CreateLmsContent5Str(string{/* values here */})
```

### 

```go
lmsContent5 := shared.CreateLmsContent5Number(float64{/* values here */})
```

### 

```go
lmsContent5 := shared.CreateLmsContent5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch lmsContent5.Type {
	case shared.LmsContent5TypeLmsContent1:
		// lmsContent5.LmsContent1 is populated
	case shared.LmsContent5TypeStr:
		// lmsContent5.Str is populated
	case shared.LmsContent5TypeNumber:
		// lmsContent5.Number is populated
	case shared.LmsContent5TypeBoolean:
		// lmsContent5.Boolean is populated
}
```
