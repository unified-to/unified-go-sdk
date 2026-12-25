# PropertyCharge5


## Supported Types

### PropertyCharge1

```go
propertyCharge5 := shared.CreatePropertyCharge5PropertyCharge1(shared.PropertyCharge1{/* values here */})
```

### 

```go
propertyCharge5 := shared.CreatePropertyCharge5Str(string{/* values here */})
```

### 

```go
propertyCharge5 := shared.CreatePropertyCharge5Number(float64{/* values here */})
```

### 

```go
propertyCharge5 := shared.CreatePropertyCharge5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyCharge5.Type {
	case shared.PropertyCharge5TypePropertyCharge1:
		// propertyCharge5.PropertyCharge1 is populated
	case shared.PropertyCharge5TypeStr:
		// propertyCharge5.Str is populated
	case shared.PropertyCharge5TypeNumber:
		// propertyCharge5.Number is populated
	case shared.PropertyCharge5TypeBoolean:
		// propertyCharge5.Boolean is populated
}
```
