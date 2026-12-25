# PropertyGuest5


## Supported Types

### PropertyGuest1

```go
propertyGuest5 := shared.CreatePropertyGuest5PropertyGuest1(shared.PropertyGuest1{/* values here */})
```

### 

```go
propertyGuest5 := shared.CreatePropertyGuest5Str(string{/* values here */})
```

### 

```go
propertyGuest5 := shared.CreatePropertyGuest5Number(float64{/* values here */})
```

### 

```go
propertyGuest5 := shared.CreatePropertyGuest5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyGuest5.Type {
	case shared.PropertyGuest5TypePropertyGuest1:
		// propertyGuest5.PropertyGuest1 is populated
	case shared.PropertyGuest5TypeStr:
		// propertyGuest5.Str is populated
	case shared.PropertyGuest5TypeNumber:
		// propertyGuest5.Number is populated
	case shared.PropertyGuest5TypeBoolean:
		// propertyGuest5.Boolean is populated
}
```
