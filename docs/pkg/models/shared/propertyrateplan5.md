# PropertyRateplan5


## Supported Types

### PropertyRateplan1

```go
propertyRateplan5 := shared.CreatePropertyRateplan5PropertyRateplan1(shared.PropertyRateplan1{/* values here */})
```

### 

```go
propertyRateplan5 := shared.CreatePropertyRateplan5Str(string{/* values here */})
```

### 

```go
propertyRateplan5 := shared.CreatePropertyRateplan5Number(float64{/* values here */})
```

### 

```go
propertyRateplan5 := shared.CreatePropertyRateplan5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyRateplan5.Type {
	case shared.PropertyRateplan5TypePropertyRateplan1:
		// propertyRateplan5.PropertyRateplan1 is populated
	case shared.PropertyRateplan5TypeStr:
		// propertyRateplan5.Str is populated
	case shared.PropertyRateplan5TypeNumber:
		// propertyRateplan5.Number is populated
	case shared.PropertyRateplan5TypeBoolean:
		// propertyRateplan5.Boolean is populated
}
```
