# PropertyWorkorder5


## Supported Types

### PropertyWorkorder1

```go
propertyWorkorder5 := shared.CreatePropertyWorkorder5PropertyWorkorder1(shared.PropertyWorkorder1{/* values here */})
```

### 

```go
propertyWorkorder5 := shared.CreatePropertyWorkorder5Str(string{/* values here */})
```

### 

```go
propertyWorkorder5 := shared.CreatePropertyWorkorder5Number(float64{/* values here */})
```

### 

```go
propertyWorkorder5 := shared.CreatePropertyWorkorder5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyWorkorder5.Type {
	case shared.PropertyWorkorder5TypePropertyWorkorder1:
		// propertyWorkorder5.PropertyWorkorder1 is populated
	case shared.PropertyWorkorder5TypeStr:
		// propertyWorkorder5.Str is populated
	case shared.PropertyWorkorder5TypeNumber:
		// propertyWorkorder5.Number is populated
	case shared.PropertyWorkorder5TypeBoolean:
		// propertyWorkorder5.Boolean is populated
}
```
