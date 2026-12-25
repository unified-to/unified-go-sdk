# PropertyAvailability5


## Supported Types

### PropertyAvailability1

```go
propertyAvailability5 := shared.CreatePropertyAvailability5PropertyAvailability1(shared.PropertyAvailability1{/* values here */})
```

### 

```go
propertyAvailability5 := shared.CreatePropertyAvailability5Str(string{/* values here */})
```

### 

```go
propertyAvailability5 := shared.CreatePropertyAvailability5Number(float64{/* values here */})
```

### 

```go
propertyAvailability5 := shared.CreatePropertyAvailability5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyAvailability5.Type {
	case shared.PropertyAvailability5TypePropertyAvailability1:
		// propertyAvailability5.PropertyAvailability1 is populated
	case shared.PropertyAvailability5TypeStr:
		// propertyAvailability5.Str is populated
	case shared.PropertyAvailability5TypeNumber:
		// propertyAvailability5.Number is populated
	case shared.PropertyAvailability5TypeBoolean:
		// propertyAvailability5.Boolean is populated
}
```
