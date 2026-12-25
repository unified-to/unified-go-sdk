# PropertyPayment5


## Supported Types

### PropertyPayment1

```go
propertyPayment5 := shared.CreatePropertyPayment5PropertyPayment1(shared.PropertyPayment1{/* values here */})
```

### 

```go
propertyPayment5 := shared.CreatePropertyPayment5Str(string{/* values here */})
```

### 

```go
propertyPayment5 := shared.CreatePropertyPayment5Number(float64{/* values here */})
```

### 

```go
propertyPayment5 := shared.CreatePropertyPayment5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyPayment5.Type {
	case shared.PropertyPayment5TypePropertyPayment1:
		// propertyPayment5.PropertyPayment1 is populated
	case shared.PropertyPayment5TypeStr:
		// propertyPayment5.Str is populated
	case shared.PropertyPayment5TypeNumber:
		// propertyPayment5.Number is populated
	case shared.PropertyPayment5TypeBoolean:
		// propertyPayment5.Boolean is populated
}
```
