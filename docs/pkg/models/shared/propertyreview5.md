# PropertyReview5


## Supported Types

### PropertyReview1

```go
propertyReview5 := shared.CreatePropertyReview5PropertyReview1(shared.PropertyReview1{/* values here */})
```

### 

```go
propertyReview5 := shared.CreatePropertyReview5Str(string{/* values here */})
```

### 

```go
propertyReview5 := shared.CreatePropertyReview5Number(float64{/* values here */})
```

### 

```go
propertyReview5 := shared.CreatePropertyReview5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyReview5.Type {
	case shared.PropertyReview5TypePropertyReview1:
		// propertyReview5.PropertyReview1 is populated
	case shared.PropertyReview5TypeStr:
		// propertyReview5.Str is populated
	case shared.PropertyReview5TypeNumber:
		// propertyReview5.Number is populated
	case shared.PropertyReview5TypeBoolean:
		// propertyReview5.Boolean is populated
}
```
