# PropertyUnittype5


## Supported Types

### PropertyUnittype1

```go
propertyUnittype5 := shared.CreatePropertyUnittype5PropertyUnittype1(shared.PropertyUnittype1{/* values here */})
```

### 

```go
propertyUnittype5 := shared.CreatePropertyUnittype5Str(string{/* values here */})
```

### 

```go
propertyUnittype5 := shared.CreatePropertyUnittype5Number(float64{/* values here */})
```

### 

```go
propertyUnittype5 := shared.CreatePropertyUnittype5Boolean(bool{/* values here */})
```

## Union Discrimination

Use the `Type` field to determine which variant is active, then access the corresponding field:

```go
switch propertyUnittype5.Type {
	case shared.PropertyUnittype5TypePropertyUnittype1:
		// propertyUnittype5.PropertyUnittype1 is populated
	case shared.PropertyUnittype5TypeStr:
		// propertyUnittype5.Str is populated
	case shared.PropertyUnittype5TypeNumber:
		// propertyUnittype5.Number is populated
	case shared.PropertyUnittype5TypeBoolean:
		// propertyUnittype5.Boolean is populated
}
```
